---

translated_at: "2026-12-20T04:20:40.253Z"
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

使用默认 `GITHUB_TOKEN` 进行的推送**不会**触发其他工作流（这是 GitHub 的递归规则；`workflow_dispatch` / `repository_dispatch` 是例外）。同步作业推送其提交后，会针对该分支的最新提交显式调用 `createWorkflowDispatch('pages.yml')`——这相当于推送触发，但构建只运行一次。如果之后将 checkout/push 切换为具有 hub 写权限的 PAT，请**移除**该 dispatch 步骤，否则 `pages.yml` 将运行两次（第二次运行会按 `pages` 并发组排队，浪费 14 分钟）。

### 手动触发与故障排除 {#manual-trigger-and-troubleshooting}

1. 依次选择 Actions → **Sync upstream documentation** → *Run workflow*；
2. 勾选 `force` 以忽略 ETag 重新获取（跳过探测，直接执行 `--update`）；
3. 本地等效操作：

```bash
node tools/sync/index.mjs --probe     # 0=unchanged 10=sync needed 2=probe failed
node tools/sync/index.mjs --check     # read-only; the existing 3,511 drifts are a known state
node tools/sync/index.mjs --update    # requires a clean work tree (--allow-dirty skips that guard)
git status --porcelain                # non-empty = this sync actually changed something
```

4. 失败时，工作流会创建一个标题为 `sync failed: <run url>` 的 issue，其正文链接到失败的运行，并包含 `sync.log` 的最后 40 行；镜像绝不会处于半更新状态——失败的运行**不提交任何内容**，站点保持上一版本。修复原因后重新运行同一工作流；下一次 cron 运行也会自动重试。

### 权限与并发 {#permissions-and-concurrency}

- `permissions`：`contents: write`（提交）、`issues: write`（失败时创建 issue）、`actions: write`（触发 `pages.yml`）。此处不需要 `CROSS_REPO_TOKEN`：各语言仓库由 `pages.yml` 的 `publish-content` 处理。
- `concurrency: sync-upstream`（`cancel-in-progress: false`）：两次同步永不重叠，否则两者会写入同一棵目录树，后一次推送会在变基前被拒绝。
- `timeout-minutes: 120`：首次同步会抓取整个语料库（约 1.5k 个页面 + 渲染页面 + 资源）；命中 ETag 只需两次 HTTP 请求。

### 已知风险 {#known-risks}

- **官方网站改版**：`/llms.txt` 中的版本行和 `/llms-full.txt` 的 ETag 是硬依赖。无法读取前者会使 `--probe` 以退出码 2 结束（fail-open → 完整流水线再失败一次并创建一个 issue）；若后者消失，`--update` 会退化为逐页抓取——更慢，但不会出错。
- **首次运行不是 304**：在 `upstream/<version>/manifest.json` 拥有 `corpus_etag` 之前，完整抓取不可避免，且 ETag 在之后才写入；只有从第二次运行起才会出现“几秒内完成”的行为。
- **超过 120 分钟**：流水线在首次失败时即中止，因此超时也算失败——不提交，创建 issue。重新运行会重复同样的工作，所以如果确实很慢，请先手动以 `force` 运行以持久化 ETag。
- **官方网站将图片内联为 `data:` URI——现已自动恢复**：7.26 的 `getting-started/installation-and-upgrade/packages.md` 引用了 `img/packages1.png`…`packages4.png`，而官方网站已不再在这些路径提供这些文件（渲染页面将其内联为 `data:image/webp;base64,…`）。`fetch-assets` 现在会抓取一次渲染页面，按顺序将 `.md` 的图片引用与 `<img>` 元素对齐（当 alt 文本唯一时按其对齐），解码并校验 `data:` URI，然后将其以 **`.md` 中的原始文件名**写回该页面的 `img/`；日志 `recovered N image(s) from rendered data URIs` 会列出这些名称。缩略图链接 href（`[![](../../../hub-docs/img/a.png)](img/a.png)`）也会被下载，因此 `address-images` 不再因悬空 href 而提示 `refusing to change anything`。限制：仅当渲染页面实际提供 `data:` URI 时才能恢复；仅接受具有有效文件头的 webp/png/jpeg/gif/svg MIME 类型（空字节或签名不匹配会失败）；对齐依赖于“图片数量相同”或“alt 唯一”，两者均不满足时回退为按 URL 下载（仍为 404 → 常规错误，绝不静默跳过）。单元测试：`npm run test:sync-assets`。
- **需要 Playwright（流水线中包含渲染阶段）**：`fetch-blog.mjs` 和 `fetch-changelog.mjs` 使用 `playwright-core` 渲染文章（共用 `tools/sync/lib/render-page.mjs`），而 `fetch-hardware.mjs` 使用普通 HTTP + cheerio。因此 `sync.yml` 必须准备浏览器：将 `CHROME_PATH` 指向 `vendor/browsers/chrome-linux64/chrome`，或执行 `npx playwright install --with-deps chromium`；否则这两个阶段会在 `chromium.launch()` 处失败。三个渲染阶段在 `fetch-upstream` 之后、`install-version` 之前运行；任一失败都会中止整个同步轮次。

## 结构性门禁：锁文件完整性与冷启动约定 {#structural-gates-lock-integrity-and-cold-start-contract}

两个仅在 hub 侧运行的断言（既不使用网络，也不写入文件）已接入 `pages.yml`（`build` 作业）和 `sync.yml`（`sync` 作业）的最开头；它们的退出码也会参与 `npm run verify` 的 failed/ok 判定。

| Command | Assertion | Position |
| --- | --- | --- |
| `npm run lock:check` | lockfileVersion=3; the dependencies / devDependencies of `packages[""]` match `package.json` exactly; every `optionalDependencies` declaration has a corresponding `node_modules/<name>` entry; the number of pagefind platform packages equals its declaration (currently 7) | **before** `npm ci` |
| `npm run verify:cold-start` | `buildStages({firstInstall:true})` yields `19 + archivedVersions().length` stages (currently 21), every archived version has `fetch-archive-<v>` (argv `--version=<v>`), no report-routes / snapshot-version, install-version is kept, materialize argv is `['--all','--write']`; `skippedReleases()` is null-safe; `paths.mjs` uses `currentVersionOrNull()` and does not call the throwing `currentVersion()` at top level; probe fails open with exit 10; archived materialisation artifacts are SKIP until produced, then become hard assertions | before the probe in `sync.yml`; alongside the tooling-drift gate in `pages.yml` |

`lock:check` 仅报告缺失的键，并**不**修复锁文件：修复锁文件属于显式操作（先运行 `npm install`，再审查 diff）。该门禁的作用是让“`npm ci` 成功但缺少某个平台软件包条目”这类情况在安装依赖之前就失败。

**冷启动约定**：当 `data/manifests/current-version.json` 不存在时，`sync --update` 会自动进入 `mode=first-install` —— 先获取目标版本，然后为 `versions.json` 中每个已归档版本插入一个 `fetch-archive-<v>` 阶段（argv `--version=<v>`，使用官方归档路由），继续安装目标版本（保留 `install-version`，跳过 `report-routes` 和 `snapshot-version`），最后由 `materialize --all --write` 完整生成 7.26/7.25/7.24。`--probe` 会打印 `reason=first-install` 并**以退出码 10 退出**（fail-open：工作流会转为执行 `--update`，而不会误判“仓库已是最新”并跳过同步）。在此状态下，`currentVersionOrNull()` 返回 `null`，而 `currentVersion()` 对确实需要已安装目录树的调用方仍保持抛出异常的语义。如果断言运行时清单已存在（例如完整同步正在写入清单），空值断言会打印 SKIP 并继续执行，不会删除或更改任何产物。

`pages.yml` 本身只负责构建和发布，从不调用同步：这正是 `verify:cold-start` 与 `check:tools-template`（在每次 push 时拦截回归）一并作为低成本结构校验关卡存在的原因；真正位于同步调用之前的关卡在 `sync.yml` 中。

**Favicon 关卡**：`fetch-favicon` 阶段紧接在 `fetch-changelog` 之后运行（三种模式均如此：cold-start / bump / refresh），从官方首页的 `<link rel=icon>` 获取真实 SVG，并写入 `static/img/favicon.svg` 和 `data/manifests/favicon.json`。`npm run verify:favicon` 是仅限 hub 的离线断言（本地 sha256/字节数与清单一致；清单缺失时 SKIP），在 `pages.yml` 中接在 `verify:build-inputs` 之后、`build` 之前，并包含在 `npm run verify` 中；需要与官方字节比对时，运行 `node tools/verify/favicon.mjs --online`。`check:tools-template` 白名单包含两个精确路径：`tools/sync/fetch-favicon.mjs`（在模板中镜像）和 `tools/verify/favicon.mjs`（仅限 hub）。

## Enabling automatic updates (GitHub settings)

1. **Secret**（hub 仓库 Settings → Secrets and variables → Actions → Secrets）
   - `CROSS_REPO_TOKEN`：细粒度 PAT，其 Repository access 仅包含各语言仓库，Permissions 仅授予 **Contents: Read and write**。获取方式、最小权限和轮换请参阅 [ARCHITECTURE-MULTISITE.md](ARCHITECTURE-MULTISITE.md#7-security-model)。
2. **Variables**（可选）：`SITE_URL` / `BASE_URL` 已写入 `pages.yml` 的工作流环境变量中，`locales.json` 也带有相同的默认值；仅在 fork 或使用其他预览域名时才需修改。
3. **语言仓库**：内容通过 git push 到达，因此每个内容根目录都必须由 git 跟踪（`.gitignore` 不得忽略 `docs/`、`versioned_docs/`、`hardware/`、`blog/`、`changelog/`、`data/`、`sidebars*.ts`、`versioned_sidebars/`、`versions.json`、`locales.json`）；其自身的 `pages.yml` 负责翻译 + 构建 + 部署。迁移步骤见 [ARCHITECTURE-MULTISITE.md](ARCHITECTURE-MULTISITE.md#9-adopting-an-existing-language-repository)。

## 首次启用时的建议顺序 {#suggested-order-for-the-first-enablement}

1. 在 hub 中运行一次 **Build and deploy site**，确认英文构建和部署通过；
2. 勾选 `publish_only` 后再次运行，确认 `publish-content` 成功、语言仓库中出现 `content: sync from hub <sha>` 提交，并且其工作流已启动；
3. 查看语言仓库的翻译 / 构建 / 部署作业；
4. 使用 `npm run content:publish:dry`（无网络）和 `node tools/content/publish.mjs --only=<tag>` 在本地复现。

## 本地等效命令 {#local-equivalent-commands}

```bash
npm run locales:check                            # validate locales.json (no network)
npm run content:publish:dry                      # print the publish plan (no clone, no push)
CROSS_REPO_TOKEN=… npm run content:publish        # real push (needs a local PAT)
SITE_LOCALE=en ASSET_HOST=true BUILD_HEAP_MB=6144 npm run build
npm run verify:deploy                            # deploy gate: slim → four assertions
```

`verify:assets`（`tools/verify/asset-refs.mjs`）**必须在 `build:slim` 之后运行**：`slim` 会删除 `build/<locale>/{img,assets/images,assets/files}`，并将 URL 改回根副本；如果未先执行 slim，则只会报告“locale prefixes remain in the artifact”。`npm run verify:deploy` 可确保该顺序；单独运行断言时，不要交换这两个步骤。

## 部署前提：站点地址 {#deployment-prerequisite-site-addresses}

站点地址分为三层，优先级从高到低依次为：工作流 `env`（`pages.yml` 中显式设置的 `SITE_URL`/`BASE_URL`/`LOCALE_*`）→ `locales.json` 中对应语言的 `site`/`baseUrl` → 代码默认值。`docusaurus.config.ts` 和 `tools/lib/site-config.mjs` 都通过 `tools/content/locales.js` 解析这些地址，因此构建、`llms.txt`、slim 脚本以及部署断言看到的都是同一组地址。

当前 `pages.yml` 在工作流 env 中固定了英文站点地址，因此无需在 GitHub 中创建 Variables；如需 fork 或更改域名，请编辑工作流 env（或仓库 Variables）。**不要**只修改 `locales.json` 而忘记各语言仓库的 `ASSET_ORIGIN`：否则各语言站点上的所有图片、PDF 和视频都会返回 404。`build` 任务设置了 `timeout-minutes: 45`（默认 360），并使用 `concurrency` 与 `cancel-in-progress: false`，使新的推送不会取消正在进行的部署。

## 部署检查（`pages.yml`） {#deploy-gate-pagesyml}

`pages.yml` 在 `npm run build` 之后、`upload-pages-artifact` 之前运行 `npm run verify:deploy`（先运行 `slim`，再执行四项断言）；任何非零退出码都会让流程在构建阶段停止，不会生成 Pages 产物，而最近一次成功部署会继续提供服务：

| 步骤 | 断言内容 |
| --- | --- |
| `npm run verify:assets` | 不包含带语言区域前缀的资源引用，不包含双哈希 PDF 名称，且不引用构建产物或源 Markdown 中不存在的文件 |
| `npm run verify:base-url` | 每种资源类型的根绝对引用（`img`/`video`/`link`/`og:image` 等）都位于 `baseUrl` 下 |
| `npm run verify:orphan-assets` | 每个站内 `/img/<file>` 引用都有对应的文件 |
| `npm run verify:llms` | 构建产物中每个 `llms.txt`（站点根目录、各版本的 `docs/<version>/`）内的每个站内链接都指向现有的构建产物文件；`llms-full.txt` 也作为普通目标接受检查，如果 `build:slim` 已将其移除，则检查失败 |

`verify:llms`（`tools/verify/llms-links.mjs`）涵盖其他断言无法发现的一类失效链接：`llms.txt` 包含的是绝对 URL 字符串而非路由，`onBrokenLinks` 和浏览器检查都不会检查这些字符串，因此必须逐一将它们与 slim 后的构建产物比对（还要求它在 `build:slim` 之后运行）。

`verify:deploy` 已按顺序包含 `slim` 和这四项断言——不要将其拆分为两次独立运行：`slim` 必须最先执行（见上文）。该检查项与 `build` 共用相同的 `SITE_URL`/`BASE_URL`，否则 `base-url-refs` 会使用 `locales.json` 中的默认前缀验证某个构建产物；`slim` 还会根据 `BASE_URL` 重写绝对 URL，因此仅依赖配置文件中的默认值不够。

## 共享资源（`ASSET_ORIGIN`） {#shared-assets-asset_origin}

英语站点是**资源主机**。本地化站点不再保留 `static/`：图片、PDF、视频、抓取页面和 CLI 数据都留在英语仓库中，本地化构建会把其资源引用重写到该源。

| `ASSET_ORIGIN` | Behaviour |
| --- | --- |
| unset (English site) | every root-absolute reference gets the local `baseUrl` — unchanged behaviour |
| set (localized sites) | `/img/`, `/assets/`, `/videos/`, `/official/`, `/cli/` become `${ASSET_ORIGIN}/…`; page routes (`/docs/`, `/hardware/`, `/blog/`, `/changelog/`) stay local |

该值是英语**站点基址**，而不是裸源：需要包含基础路径，并省略末尾斜杠（`https://newwlfz.github.io/mikrotik_manual_i18n`）。它在中文仓库的 `pages.yml` 中设置；英语构建不设置该值。

重写发生的位置（两个仓库中的代码逐字节相同）：

- `tools/build/remark-prefix-root-refs.mjs` — 原始 HTML/JSX 属性*以及* Markdown 图片/链接目标。它还注册在 `beforeDefaultRemarkPlugins` 中，否则 `transformImage` 会把 `![](/img/…)` 当作本地文件执行 `require()`，而没有 `static/` 的本地化构建就会失败。
- `customFields.assetBaseUrl = ASSET_ORIGIN || baseUrl` — `<Img>`、导航栏徽标、favicon 和 `og:image`。
- `tools/build/llms.mjs` — `llms-full.txt` 以及生成的每页 `.md` 副本。
- `staticDirectories: []` — 残留的 `static/` 会被**忽略**（构建会打印警告），绝不会被发布。
- `tools/cli/build-all.mjs` — 生成的 CLI 数据（约 7 MiB）写入 `work/cli/` 而不是 `static/cli/`，因此本地化构建绝不会重新创建该目录树。`cli-compare.json` 仍发布在本地站点根目录：它通过 `fetch()` 读取，需要 CORS，而资源主机不发送 `Access-Control-Allow-Origin`。
- `tools/verify/asset-refs.mjs` 统计外部引用，并对这些引用跳过本地存在性检查；`tools/verify/orphan-assets.mjs` 在缺少 `static/img` 时跳过孤立资源扫描；`tools/build/slim.mjs` 打印 `external assets: N refs` 而不是执行裁剪。

仍在本地部署：pagefind 索引（`customFields.localAssetBaseUrl`）、Webpack 分块/字体以及每页的 `docs/**/img` 图片。

### 中心站点必须保留完整的 `/img` 目录树（`ASSET_HOST`） {#the-hub-must-keep-its-full-img-tree-asset_host}

英文站点不仅是面向读者的站点，还是**本地化站点资源的托管方**，因此其部署形态有一项额外要求：`ASSET_HOST=true`（在本仓库的 `pages.yml` 中设置）会使 `slim` 保留完整的 `build/img` 目录树（约 99 MiB）。若不设置该项，`slim` 会裁剪掉所有*英文*页面未请求的 `/img/<name>`——而英文 Markdown 图片由 `assets/images` 提供，因此几乎整个 `/img` 都会被裁剪，而本地化页面加载的恰恰是这些 `/img/<name>` URL（404）。

额外约 88 MiB 是共享的代价；目前 Pages 站点仍低于 1 GB 的额度。以后若使用专用资源 CDN，则可保留完整的 `static/` 目录树并解除这一限制。

**失败风险。** `ASSET_ORIGIN` 会将每个本地化站点与英文站点的 URL 耦合在一起。重命名仓库、迁移到其他域名或更改其基础路径，会同时破坏*所有*本地化站点上的图片、PDF 和视频。任何此类迁移都必须在同一次变更中更新每个本地化仓库的 `pages.yml` 中的 `ASSET_ORIGIN`。后续使用专用 CDN 无需更改代码：将 `ASSET_ORIGIN` 指向该 CDN，并将 `static/` 目录树复制到那里。

本地验证（构建一次英文站点，然后对照中心的公共资源源站验证本地化构建；工作根目录的共享服务器 `node work/serve-multi-i18n.mjs` 会在端口 3030 上挂载两个 `build/` 目录树，并接受 `PORT` 覆盖）：

```bash
# English repository: its build/ is served under /mikrotik_manual_i18n/
# Localized repository: build against the hub origin, then run the deploy gate
ASSET_ORIGIN=https://newwlfz.github.io/mikrotik_manual_i18n \
SITE_URL=https://newwlfz.github.io BASE_URL=/mikrotik_manual_zh_hans/ \
SITE_LOCALE=zh-Hans npm run build
ASSET_ORIGIN=https://newwlfz.github.io/mikrotik_manual_i18n npm run verify:deploy
```

当存在外部引用时，`verify:deploy` 必须返回退出码 0：这些引用只计数，不会对照 `build/` 检查。

## 部署演练（本地，不推送） {#deployment-rehearsal-local-no-push}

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
