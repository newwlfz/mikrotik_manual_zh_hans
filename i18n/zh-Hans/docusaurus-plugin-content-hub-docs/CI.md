---

translated_at: "2026-12-20T03:52:29.405Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# CI 与自动更新 {#ci-and-automatic-updates}

> **状态 — 翻译工具链已迁移至各语言仓库。** 本枢纽仓库（`repo_en`）不再包含
> 翻译命令：`translate:*`、`verify:llm` 和 `pipeline:translate` 已从 `package.json`
> 中移除，枢纽的 `harvest` / `derive` / `apply-known-translations` 入口也已删除。
> 工具链的权威副本位于 `templates/locale-repo/tools/`，下文所述的 `translate` 任务
> 在各个语言仓库（`repo_zh_hans`、`repo_zh_hant`）内运行，因此本文件中所有
> `tools/translate/...` 路径均指语言仓库中该目录树的副本。本文件作为历史 CI
> 说明保留；枢纽自身的校验清单由 `package.json` 和 `pages.yml` 定义。

在多仓库模型中，只有三个工作流，且职责互不重叠：

| Repository | Workflow | Trigger | Purpose |
| --- | --- | --- | --- |
| hub `mikrotik_manual_i18n` | `sync.yml` | daily 03:00 UTC / manual | ETag probe of the official site → `sync --update` only when it changed → commit and push → dispatch `pages.yml` (see "Scheduled sync" below) |
| hub `mikrotik_manual_i18n` | `pages.yml` | push to `main` / manual / dispatch from `sync.yml` | `build` builds the English site; `deploy` publishes after the deployment gate; `publish-content` pushes the ten content roots in `CONTENT_ROOTS` plus `locales.json` to each language repository |
| language repository (e.g. `mikrotik_manual_zh_hans`) | `pages.yml` | push to `main` / manual | `translate` (reads the pushed English prose + this repository's `i18n/` overlays) → `build` → gate → `deploy` |

枢纽**不构建**任何其他语言，语言仓库也**不构建**英文站点；两个站点的语言下拉列表和 hreflang 标签通过 `locales.json` 中的绝对地址相互指向（请参阅
[ARCHITECTURE-MULTISITE.md](ARCHITECTURE-MULTISITE.md)）。

## Hub：构建 + 发布 {#hub-build--publish}

`pages.yml` 包含三个任务：

| Job | Depends on | Condition | Description |
| --- | --- | --- | --- |
| `build` | — | manual run other than `publish_only` | `npm ci` → `npm run build` (`SITE_LOCALE=en`, `ASSET_HOST=true`) → `npm run verify:deploy` → upload the Pages artifact |
| `deploy` | `build` | `build` succeeded | `actions/deploy-pages` |
| `publish-content` | `build` (`always()`) | push to `main`, or manual with `publish_only` checked | `locales:check` → check `CROSS_REPO_TOKEN` → `node tools/content/publish.mjs` |

`publish-content` 与本仓库的构建**解耦**：推送到 `main` 时，即使 `build` 失败，该任务也会运行
（英文站点部署失败不应阻止各语言站点接收修正后的内容）。要仅重新推送内容，请使用带
`publish_only` 的手动运行，它会跳过 `build`/`deploy`，节省 13–14
分钟的构建时间。语言仓库自身的 `build` 是第二道关卡：如果内容有误，就不会部署。

对每个非默认语言区域：克隆 → 用 Hub 的内容根（目录）整体替换目标目录树 / 覆盖文件（`sidebars.ts`、
`sidebars-hardware.ts`、`versions.json`）→ 写入 `locales.json` → 断言
`.gitignore` 未忽略任何根（否则在提交**之前**失败并打印具体规则）→ 仅当 `git status --porcelain`
非空时提交 → 推送。推送会触发语言仓库的 `pages.yml`。内容根列表（`CONTENT_ROOTS`）：`docs/`、`versioned_docs/`、`hardware/`、`blog/`、
`changelog/`、`data/`、`sidebars.ts`、`sidebars-hardware.ts`、
`versioned_sidebars/`、`versions.json`；不包含 `static/`（资源由英文站点提供）。令牌是细粒度的 PAT，存储在
**Hub 仓库**的 `CROSS_REPO_TOKEN` Actions 密钥中；它不受本仓库
`permissions: contents: read` 的限制。如果缺失，任务会明确失败并给出设置说明——绝不会静默跳过。

## 定时同步（`sync.yml`） {#scheduled-sync-syncyml}

每天 03:00 UTC（北京时间 11:00），hub 仓库会检查官方网站本身，并**仅在内容发生变化时执行 Fetch**：

| 步骤 | 作用 | 说明 |
| --- | --- | --- |
| probe | `node tools/sync/index.mjs --probe` | 从 `/llms.txt` 读取官方当前版本，然后向 `/llms-full.txt` 发送一次带 `If-None-Match` 的条件 GET 请求（ETag 作为 `corpus_etag` 存储在 `upstream/<version>/manifest.json` 中） |
| hit | 退出码 `0` | 官方语料与 manifest 一致：不发起页面请求，不写入文件，不提交；整个运行耗时 1–2 分钟（主要是 `npm ci`） |
| miss | `--update` | 版本或 ETag 发生变化：运行完整流水线（fetch → snapshot → install → crawl → materialise → assets → sidebars → prune → verify） |
| commit | `sync: upstream update <yyyy-mm-dd>` | 仅在 `git status --porcelain` 非空时提交；`reports/` 中的版本路由差异会随该提交一并提交，作为同步证据 |
| build | 派发 `pages.yml` | 参见下方的递归规则 |

`--probe` 的退出码约定：`0` = 未变化，`10` = 需要同步，`2` = 探测失败。**探测失败并不意味着官方网站未发生变化**：工作流将其视为“需要同步”（fail-open），以便完整流水线自身的预检和阶段门禁报告真实的错误。

### 官方网站新增或删除页面 {#official-site-adds-or-deletes-a-page}

一次刷新可能同时新增和删除页面（7.26 新增了 `wireless/wifi/configuring-meshpoint` 和 `firewall-and-quality-of-service/firewall/raw`，并移除了 `tg-lr-setup-guide`）。两者都必须由流水线自身处理，否则每天的运行都会卡在同一处：

- **新增页面**：`fetch-upstream` 会将 `<route>.md` 分配到一个本地尚不存在的官方路由（而不是以“no local path mapping”硬失败）；在 `docs/` 尚未包含该文件时，`cache-structure` 会将上游 Markdown 用作本地文本——`materialize` 会在后续阶段写入该文件。
- **删除页面**：官方网站不再返回的页面（其 `source` 返回 404/410）**不再**被视为“镜像自有页面”并收集到清单中；它会从清单中缺失，随后 `prune-orphans` 会删除 `docs/` 中的副本。由本仓库编写的页面通过 `corrections/local-pages/<docs_dir>/<route>.md` 保留——这是“该页面属于镜像”的唯一信号，因此切勿手动删除这些文件。

### 为什么采用 dispatch 而不是等待推送触发 {#why-dispatch-instead-of-waiting-for-a-push-trigger}

A push made with the default `GITHUB_TOKEN` **does not** trigger other workflows
(GitHub's recursion rule; `workflow_dispatch` / `repository_dispatch` are the
exceptions). After the sync job pushes its commit it explicitly calls
`createWorkflowDispatch('pages.yml')` against the branch's latest commit —
equivalent to a push trigger, but the build runs only once. If you later switch
checkout/push to a PAT with hub write permission, **remove** that dispatch step or
`pages.yml` will run twice (the second run queued by the `pages` concurrency
group, wasting 14 minutes).

### Manual trigger and troubleshooting

1. Actions → **Sync upstream documentation** → *Run workflow*;
2. check `force` to re-fetch regardless of the ETag (skips the probe and goes
   straight to `--update`);
3. local equivalents:

```bash
node tools/sync/index.mjs --probe     # 0=unchanged 10=sync needed 2=probe failed
node tools/sync/index.mjs --check     # read-only; the existing 3,511 drifts are a known state
node tools/sync/index.mjs --update    # requires a clean work tree (--allow-dirty skips that guard)
git status --porcelain                # non-empty = this sync actually changed something
```

4. on failure the workflow opens an issue titled `sync failed: <run url>` whose
   body links the failed run and includes the last 40 lines of `sync.log`; the
   mirror is never half-updated — a failed run **commits nothing** and the site
   stays on the previous version. Re-run the same workflow after fixing the
   cause; the next cron run also retries automatically.

### Permissions and concurrency

- `permissions`: `contents: write` (commits), `issues: write` (open an issue on
  failure), `actions: write` (dispatch `pages.yml`). `CROSS_REPO_TOKEN` is not
  needed here: the language repositories are handled by `pages.yml`'s
  `publish-content`.
- `concurrency: sync-upstream` (`cancel-in-progress: false`): two syncs never
  overlap, otherwise both would write the same tree and the later push would be
  rejected before rebasing.
- `timeout-minutes: 120`: the first sync fetches the whole corpus (~1.5k pages +
  rendered pages + assets); an ETag hit needs only two HTTP requests.

### Known risks

- **Official site redesign**: the version line in `/llms.txt` and the ETag of
  `/llms-full.txt` are hard dependencies. Failing to read the former makes
  `--probe` exit 2 (fail-open → the full pipeline fails once more and opens an
  issue); if the latter disappears, `--update` falls back to fetching page by
  page — slower, not wrong.
- **The first run is not a 304**: until `upstream/<version>/manifest.json` has a
  `corpus_etag`, a full fetch is inevitable and the ETag is written afterwards;
  only from the second run on do you get the "finishes in seconds" behaviour.
- **Over 120 minutes**: the pipeline aborts on first failure, so a timeout is a
  failure — no commit, issue opened. A rerun repeats the same work, so if things
  are genuinely slow, first run manually with `force` to persist the ETag.
- **Official site inlines images as `data:` URIs — now auto-recovered**: 7.26's
  `getting-started/installation-and-upgrade/packages.md` referenced
  `img/packages1.png`…`packages4.png`, which the official site no longer serves
  at those paths (rendered pages inline them as `data:image/webp;base64,…`).
  `fetch-assets` now fetches a rendered page once, aligns the `.md` image
  references with `<img>` elements in order (by alt text when it is unique),
  decodes and validates the `data:` URI, and writes it back **under the original
  file name from the `.md`** into that page's `img/`; the log
  `recovered N image(s) from rendered data URIs` lists the names. Thumbnail link
  hrefs (`[![](../../../hub-docs/img/a.png)](img/a.png)`) are downloaded too, so `address-images`
  no longer says `refusing to change anything` because of a dangling href.
  Limits: recovery works **only when the rendered page actually provides a
  `data:` URI**; only webp/png/jpeg/gif/svg MIME types with a valid file header
  are accepted (empty bytes or a signature mismatch fail); alignment relies on
  "same image count" or "unique alt", and if neither holds it falls back to
  downloading by URL (still 404 → the usual error, never a silent skip). Unit
  test: `npm run test:sync-assets`.
- **Playwright is required (rendered stages are in the pipeline)**:
  `fetch-blog.mjs` and `fetch-changelog.mjs` use `playwright-core` to render
  articles (shared `tools/sync/lib/render-page.mjs`), while `fetch-hardware.mjs`
  uses plain HTTP + cheerio. `sync.yml` must therefore prepare a browser:
  `CHROME_PATH` pointing at
  `vendor/browsers/chrome-linux64/chrome`, or
  `npx playwright install --with-deps chromium`; otherwise those two stages fail
  at `chromium.launch()`. The three rendered stages run after `fetch-upstream`
  and before `install-version`; a failure aborts the whole sync round.

## Structural gates: lock integrity and cold-start contract

Two hub-only assertions, neither using the network nor writing files, are wired
at the very start of `pages.yml` (`build` job) and `sync.yml` (`sync` job); their
exit codes also feed into the failed/ok calculation of `npm run verify`.

| Command | Assertion | Position |
| --- | --- | --- |
| `npm run lock:check` | lockfileVersion=3; the dependencies / devDependencies of `packages[""]` match `package.json` exactly; every `optionalDependencies` declaration has a corresponding `node_modules/<name>` entry; the number of pagefind platform packages equals its declaration (currently 7) | **before** `npm ci` |
| `npm run verify:cold-start` | `buildStages({firstInstall:true})` yields `19 + archivedVersions().length` stages (currently 21), every archived version has `fetch-archive-<v>` (argv `--version=<v>`), no report-routes / snapshot-version, install-version is kept, materialize argv is `['--all','--write']`; `skippedReleases()` is null-safe; `paths.mjs` uses `currentVersionOrNull()` and does not call the throwing `currentVersion()` at top level; probe fails open with exit 10; archived materialisation artifacts are SKIP until produced, then become hard assertions | before the probe in `sync.yml`; alongside the tooling-drift gate in `pages.yml` |

`lock:check` only reports missing keys — it does **not** repair the lock: fixing
the lock is an explicit operation (`npm install`, then review the diff). The
gate's job is to make "`npm ci` succeeded but a platform package entry is
missing" fail before dependencies are installed.

**Cold-start convention**: when `data/manifests/current-version.json` is absent,
`sync --update` automatically enters `mode=first-install` — first fetch the
target version, then insert one `fetch-archive-<v>` stage for every archived
version in `versions.json` (argv `--version=<v>`, official archive routes),
continue installing the target version (`install-version` kept,
`report-routes` and `snapshot-version` skipped), and finally
`materialize --all --write` materialises 7.26/7.25/7.24 in full. `--probe`
prints `reason=first-install` and **exits 10** (fail-open: the workflow goes to
`--update` instead of mistakenly deciding "the repository is up to date" and
skipping sync). In this state `currentVersionOrNull()` returns `null` while
`currentVersion()` keeps its throwing semantics for callers that really need an
installed tree. If the manifest exists by the time the assertion runs (for
example a full sync is writing it), the null assertion prints SKIP and carries
on, without deleting or changing any artifact.

`pages.yml` itself only builds/publishes and never calls sync: that is why
`verify:cold-start` is there as a cheap structural gate alongside
`check:tools-template` (blocking regressions on every push); the gate that
actually precedes a sync call lives in `sync.yml`.

**Favicon gate**: the `fetch-favicon` stage runs immediately after
`fetch-changelog` (in all three modes: cold-start / bump / refresh), fetches the
real SVG from the official homepage's `<link rel=icon>`, and writes
`static/img/favicon.svg` and `data/manifests/favicon.json`. `npm run verify:favicon`
is a hub-only offline assertion (local sha256/bytes match the manifest; SKIP if
the manifest is missing), wired after `verify:build-inputs` and before `build` in
`pages.yml`, and included in `npm run verify`; run
`node tools/verify/favicon.mjs --online` when you need to compare against the
official bytes. The `check:tools-template` whitelist contains two exact paths:
`tools/sync/fetch-favicon.mjs` (mirrored in the template) and
`tools/verify/favicon.mjs` (hub-only).

## Enabling automatic updates (GitHub settings)

1. **Secret** (hub repository Settings → Secrets and variables → Actions → Secrets)
   - `CROSS_REPO_TOKEN`: fine-grained PAT whose Repository access includes only
     the language repositories and whose Permissions grant only **Contents: Read
     and write**. See
     [ARCHITECTURE-MULTISITE.md](ARCHITECTURE-MULTISITE.md#7-security-model) for
     how to obtain it, least privilege and rotation.
2. **Variables** (optional): `SITE_URL` / `BASE_URL` are already written in the
   workflow env of `pages.yml`, and `locales.json` carries the same defaults;
   change them only for a fork or a different preview domain.
3. **Language repository**: content arrives via git push, so every content root
   must be git-tracked (`.gitignore` must not ignore `docs/`, `versioned_docs/`,
   `hardware/`, `blog/`, `changelog/`, `data/`, `sidebars*.ts`,
   `versioned_sidebars/`, `versions.json`, `locales.json`); its own `pages.yml`
   handles translate + build + deploy. Migration steps:
   [ARCHITECTURE-MULTISITE.md](ARCHITECTURE-MULTISITE.md#9-adopting-an-existing-language-repository).

## Suggested order for the first enablement

1. Run **Build and deploy site** once in the hub and confirm the English build
   and deploy pass;
2. run it again with `publish_only` checked, confirm `publish-content` succeeded,
   that a `content: sync from hub <sha>` commit appeared in the language
   repository and that its workflow started;
3. watch the language repository's translate / build / deploy jobs;
4. reproduce locally with `npm run content:publish:dry` (no network) and
   `node tools/content/publish.mjs --only=<tag>`.

## Local equivalent commands

```bash
npm run locales:check                            # validate locales.json (no network)
npm run content:publish:dry                      # print the publish plan (no clone, no push)
CROSS_REPO_TOKEN=… npm run content:publish        # real push (needs a local PAT)
SITE_LOCALE=en ASSET_HOST=true BUILD_HEAP_MB=6144 npm run build
npm run verify:deploy                            # deploy gate: slim → four assertions
```

`verify:assets` (`tools/verify/asset-refs.mjs`) **must run after `build:slim`**:
`slim` deletes `build/<locale>/{img,assets/images,assets/files}` and rewrites the
URLs back to the root copies; without slimming first it only reports "locale
prefixes remain in the artifact". `npm run verify:deploy` fixes that order; when
running an assertion on its own, do not swap the two steps.

## Deployment prerequisite: site addresses

Site addresses have three layers, highest priority first: workflow `env`
(explicit `SITE_URL`/`BASE_URL`/`LOCALE_*` in `pages.yml`) → that locale's
`site`/`baseUrl` in `locales.json` → code defaults. Both `docusaurus.config.ts`
and `tools/lib/site-config.mjs` resolve them through `tools/content/locales.js`,
so the build, `llms.txt`, the slim script and the deploy assertions all see the
same addresses.

The current `pages.yml` fixes the English site address in the workflow env, so
there is no need to create Variables in GitHub; for a fork or a domain change,
edit the workflow env (or the repository Variables). **Do not** change only
`locales.json` and forget the language repositories' `ASSET_ORIGIN`: that would
make every image, PDF and video on the language sites 404. The `build` job sets
`timeout-minutes: 45` (default 360) and uses `concurrency` with
`cancel-in-progress: false` so a new push does not cancel an in-flight deploy.

## Deploy gate (`pages.yml`)

`pages.yml` runs `npm run verify:deploy` after `npm run build` and before
`upload-pages-artifact` (first `slim`, then four assertions); any non-zero exit
stops at the build stage, produces no Pages artifact, and the last successful
deployment keeps serving:

| Step | What it asserts |
| --- | --- |
| `npm run verify:assets` | No locale-prefixed asset references, no double-hash PDF names, and no references to nonexistent files in the artifact or source Markdown |
| `npm run verify:base-url` | Every resource-type root-absolute reference (`img`/`video`/`link`/`og:image`, etc.) is under `baseUrl` |
| `npm run verify:orphan-assets` | Every on-site `/img/<file>` reference has a corresponding file |
| `npm run verify:llms` | Every on-site link in each `llms.txt` in the artifact (site root, each version's `docs/<version>/`) points at an existing artifact file; `llms-full.txt` is checked as a normal target too and fails if `build:slim` removed it |

`verify:llms` (`tools/verify/llms-links.mjs`) covers a kind of broken link the
other assertions cannot see: `llms.txt` contains absolute URL strings rather
than routes, which neither `onBrokenLinks` nor the browser check looks at, so
they must be compared one by one against the post-slim artifact (also requiring
it to run after `build:slim`).

`verify:deploy` already includes `slim` and the four assertions in order — do not
split it into two separate runs: `slim` must come first (see above). The gate
shares the same `SITE_URL`/`BASE_URL` as `build`, otherwise `base-url-refs` would
validate one artifact with the default prefix from `locales.json`; `slim` also
rewrites absolute URLs according to `BASE_URL`, so config-file defaults are not
enough.

## Shared assets (`ASSET_ORIGIN`)

The English site is the **asset host**. A localized site no longer keeps
`static/`: images, PDFs, videos, captured pages and the CLI data stay in the
English repository, and the localized build rewrites its resource references to
that origin.

| `ASSET_ORIGIN` | Behaviour |
| --- | --- |
| unset (English site) | every root-absolute reference gets the local `baseUrl` — unchanged behaviour |
| set (localized sites) | `/img/`, `/assets/`, `/videos/`, `/official/`, `/cli/` become `${ASSET_ORIGIN}/…`; page routes (`/docs/`, `/hardware/`, `/blog/`, `/changelog/`) stay local |

The value is the English **site base address**, not a bare origin: include the
base path and omit the trailing slash
(`https://newwlfz.github.io/mikrotik_manual_i18n`). It is set in the Chinese
repository's `pages.yml`; the English build does not set it.

Where the rewrite happens (the code is byte-identical in both repositories):

- `tools/build/remark-prefix-root-refs.mjs` — raw HTML/JSX attributes *and*
  Markdown image/link destinations. It is also registered in
  `beforeDefaultRemarkPlugins`, otherwise `transformImage` would `require()`
  `![](/img/…)` as a local file and a localized build without `static/` would
  fail.
- `customFields.assetBaseUrl = ASSET_ORIGIN || baseUrl` — `<Img>`, the navbar
  logo, the favicon and `og:image`.
- `tools/build/llms.mjs` — `llms-full.txt` and the generated per-page `.md`
  copies.
- `staticDirectories: []` — a leftover `static/` is **ignored** (the build
  prints a warning), never published.
- `tools/cli/build-all.mjs` — the generated CLI data (~7 MiB) is written to
  `work/cli/` instead of `static/cli/`, so a localized build never recreates
  the tree. `cli-compare.json` is still published at the local site root: it is
  read with `fetch()`, which needs CORS, and the asset host sends no
  `Access-Control-Allow-Origin`.
- `tools/verify/asset-refs.mjs` counts external references and skips local
  existence checks for them; `tools/verify/orphan-assets.mjs` skips the orphan
  scan when `static/img` is absent; `tools/build/slim.mjs` prints
  `external assets: N refs` instead of pruning.

Still deployed locally: the pagefind index (`customFields.localAssetBaseUrl`),
Webpack chunks/fonts and the per-page `docs/**/img` images.

### The hub must keep its full `/img` tree (`ASSET_HOST`)

The English site is not only a reader-facing site, it is also the **host of the
localized sites' assets**, so its deploy shape has one extra requirement:
`ASSET_HOST=true` (set in this repository's `pages.yml`) makes `slim` keep the
complete `build/img` tree (~99 MiB). Without it, `slim` prunes every `/img/<name>`
that no *English* page requests — and English Markdown images are served from
`assets/images`, so almost all of `/img` would be pruned while localized pages
load exactly those `/img/<name>` URLs (404).

The extra ~88 MiB is the price of sharing; the Pages site stays under the 1 GB
budget today. A dedicated asset CDN later would keep the full `static/` tree and
drop this constraint.

**Failure risk.** `ASSET_ORIGIN` couples every localized site to the English
site's URL. Renaming the repository, moving to another domain or changing its
base path breaks images, PDFs and videos on *all* localized sites at once. Any
such move must update `ASSET_ORIGIN` in every localized repository's `pages.yml`
in the same change. A dedicated CDN later needs no code change: point
`ASSET_ORIGIN` at it and copy the `static/` tree there.

Local verification (build the English site once, then verify a localized build
against the hub's public asset origin; the working root's shared server,
`node work/serve-multi-i18n.mjs`, mounts both `build/` trees on port 3030 and
accepts a `PORT` override):

```bash
# English repository: its build/ is served under /mikrotik_manual_i18n/
# Localized repository: build against the hub origin, then run the deploy gate
ASSET_ORIGIN=https://newwlfz.github.io/mikrotik_manual_i18n \
SITE_URL=https://newwlfz.github.io BASE_URL=/mikrotik_manual_zh_hans/ \
SITE_LOCALE=zh-Hans npm run build
ASSET_ORIGIN=https://newwlfz.github.io/mikrotik_manual_i18n npm run verify:deploy
```

`verify:deploy` must exit 0 with external references: they are counted, not
checked against `build/`.

## Deployment rehearsal (local, no push)

`pages.yml` only runs after a push, but each of its steps can be reproduced
exactly locally. `tools/build/rehearse-pages.mjs` runs build → slim → the four
gates in `pages.yml` order, then packages the artifact the way
`actions/upload-pages-artifact@v3` does (`tar --dereference
--hard-dereference`), finally starts a static server under `baseUrl` to spot-check
URLs, and writes all the numbers to `work/pages-rehearsal.json` (`work/` is
ignored by `.gitignore`, so it is not committed).

```bash
# full flow: build + slim + gates + packaging + URL spot checks + browser-check
SITE_URL=https://newwlfz.github.io BASE_URL=/mikrotik_manual_i18n/ \
  node tools/build/rehearse-pages.mjs

# reuse the existing build: only re-run tar/gzip, URL spot checks and the browser check
node tools/build/rehearse-pages.mjs --skip-build

# skip the last step when Chrome is unavailable (vendor/browsers)
node tools/build/rehearse-pages.mjs --skip-browser
```

A successful rehearsal should show the following (measured on commit
`11cf24f1d`, 2026-11-14):

| Item | Expectation |
| --- | --- |
| `build:lowmem` | exit 0, about 13–14 minutes (6 GiB heap) |
| `build:slim` | exit 0, about 10 seconds |
| the four gates | all exit 0 (about 18 seconds in total) |
| `du -sb build` | ≈ 1.15 GB (1.07 GiB) |
| tar (artifact measure) | ≈ 1.19 GB (1.11 GiB), well below 10 GB |
| `gzip -9` size | ≈ 364 MB (347 MiB), upload reference only |
| files / directories | ≈ 47,900 files / 12,400 directories / 0 symlinks |
| spot-checked URLs | all 13 return 200, with `content-length` matching the on-disk files |
| `node tools/verify/browser-check.mjs` | 29/29 |

tar is about 42,000,000 bytes larger than `du -sb` because of tar's 512-byte
block padding and directory entry overhead, not because the artifact grew.

### A local rehearsal cannot replace a real deployment

- Locally `build:lowmem` is used (6 GiB heap); `pages.yml` uses `npm run build`
  with `BUILD_HEAP_MB` in workflow env (currently 6144), which
  `tools/build/index.mjs` turns into `NODE_OPTIONS=--max-old-space-size=6144`
  — follow `pages.yml` for the current value. The artifacts are the same, but
  **build times are not directly comparable** (this machine has 15 GiB RAM and a
  larger heap would OOM).
- `npm ci` is not run: the existing workspace `node_modules` is reused. Only real
  CI can confirm the dependency tree is exactly `package-lock.json`.
- The static server only simulates path resolution under `baseUrl` (`/`,
  `index.html`, `.html` fallback, 404), not CDN behaviour, compression, HTTP/2
  or Pages' 404 fallback details.
- **Whether the "published site" 1 GB limit is a hard rejection cannot be proven
  locally.** GitHub documents it as a limit for published sites
  ([GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)),
  but the upload side is only limited by the 10 GB artifact cap; whether
  exceeding it rejects a deploy, causes partial 404s, or only warns can only be
  settled by a real deployment.
- Whether repository Variables (`SITE_URL` / `BASE_URL`) are set cannot be seen
  locally. When both are absent the build falls back to
  `https://mirror.invalid` in `docusaurus.config.ts`, while all four gates still
  pass — they check internal consistency, not whether the domain is real.

If a real deployment is rejected for size, the fallback order (numbers from the
rehearsal) is:

1. drop one archived version (7.24 ≈ 226 MiB → ≈ 872 MiB remaining);
2. keep only current 7.26 (drop 7.24 + 7.25 → ≈ 642 MiB);
3. split Chinese and English into two Pages sites (English ≈ 640 MiB, Chinese ≈ 457 MiB).

A failed Pages publish keeps the last successful deployment, so the site does not
go down immediately; but new content does not go live either, so size must be
resolved before merging rather than discovered at deploy time.

PDF attachment links are always written as raw HTML anchors
(`<a href="/assets/files/<name>.pdf" target="_blank" rel="noopener">…</a>`):
Markdown links get rewritten into `require()` by `mdx-loader`'s `transformLinks`,
and the `otherAssets` loader then adds **another hash** to a file name that
already has a content hash
(`<stem>-<sha>-<sha>.pdf`), doubling the artifact (≈ 60 MB). Anchors bypass
`transformLinks`; the `baseUrl` in `href` is added by
`tools/build/remark-prefix-root-refs.mjs`. The conversion is performed by
`tools/sync/sync-pdfs.mjs` in this repository and
`tools/translate/fix-asset-links.mjs` in the language repository, both calling
`tools/translate/lib/pdf-links.mjs`; both are idempotent (`pdf-links.mjs` is the
shared library kept here, `fix-asset-links.mjs` only exists in the language
repository).

## `script_warning` in a language repo's job summary

The language repositories check every translation against the target locale's
writing system before it is written (their own
`tools/translate/lib/script-check.mjs`, from `templates/locale-repo/tools/`):
`zh-Hant` must not contain Simplified-only characters or mainland terms,
`zh-Hans` is checked in the opposite direction. A hit gets one feedback retry
with the offending forms quoted back; an answer that still fails is kept and
recorded as `script_warning`.

The warning never gates the build — the page is written, committed and deployed
as usual — but it is not silent either:

- the `--json` batch summary carries `script_warning` (count) and
  `script_warnings` (per item `file` / `kind` / `forms` / `sample`);
- `work/translate/run.json` keeps the same records, so the next batch can see
  what the previous one left behind;
- the language repository's `tools/ci/read-translate-summary.mjs` writes
  `script_warning=<count>` as a step output and lists one row per warning under
  the batch table in the job summary.
