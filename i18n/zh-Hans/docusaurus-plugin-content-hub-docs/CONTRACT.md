---

translated_at: "2026-12-20T04:20:40.253Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# 项目流程契约（CONTRACT） {#project-process-contract-contract}

> 本文档把前四层中已经落地的机制写成一份**可执行的书面契约**：每一项都给出事实来源、命令、断言以及失败时的处理方式。本文档中凡是出现“当前状态”的地方，都是 2026-11-22 在工作区中实际读取文件或运行只读命令得到的结果；“契约要求”则是一项必须满足的义务，在尚未接入时必须如实报告。本文档属于**文档**，不修改代码、配置或断言，不推送，也从不读取 `.env.local`。
>
> 路径约定：路径相对于包含各检出目录的工作根目录；hub 为 `mikrotik_manual_i18n/`，两个语言仓库是与它同级的 `../mikrotik_manual_zh_hans` 和 `../mikrotik_manual_zh_hant`。除非另有说明，下面的命令均在对应仓库根目录下运行。所有接口都由源代码定义；参考文档为 [FANOUT.md](FANOUT.md)、[ARCHITECTURE-MULTISITE.md](ARCHITECTURE-MULTISITE.md)、[CI.md](CI.md)、[PIPELINE.md](PIPELINE.md)。

---

## 1. 架构与事实来源 {#1-architecture-and-sources-of-truth}

### 1.1 拆分仓库模型（唯一事实来源 = hub） {#11-split-repository-model-only-source-of-truth--hub}

| 角色 | 仓库 | 负责内容 |
| --- | --- | --- |
| hub（`en`） | `newwlfz/mikrotik_manual_i18n` | 修正后的英文源、生成的数据、导航和版本清单、**语言注册表 `locales.json`**、共享的 `docusaurus.config.ts`、发布器；仅构建英文站点 |
| 语言仓库 | `newwlfz/mikrotik_manual_zh_hans`、`newwlfz/mikrotik_manual_zh_hant` | 各自的 `i18n/<tag>/` 翻译覆盖层、`config/`、`work/`、`tools/`、`src/`、`.github/workflows/pages.yml`；各自构建并部署一种语言 |
| GitHub Pages | 每个仓库一个项目站点 | 各自部署的站点；`ASSET_ORIGIN` 指向英文站点，以共享 `/img`、`/assets`、`/videos` |

三个使用方的地址和在线语言列表仅从 hub 的 `locales.json` 读取，并且始终通过 `tools/content/locales.js` 读取（CommonJS，由 `docusaurus.config.ts` 通过 `require()` 引用，并被 `tools/` 下的 ESM 工具默认导入）：

- `docusaurus.config.ts` → `i18n.locales` / `localeConfigs` / 语言下拉框 /
  hreflang / 首次访问重定向 / `<meta name="docusaurus-available-locales">`；
- `tools/lib/site-config.mjs` → 用于构建、llms.txt、
  slim 和部署断言的 `siteUrl` / `baseUrl`；
- `tools/content/publish.mjs` → 决定哪些语言仓库接收内容。

`tools/content/locales.js` 的文件头注释明确指出，`docusaurus.config.ts` 和这些工具**不得保留第二份列表**；`guides/FANOUT.md` §1 同样要求语言仓库列表及其地址仅从 hub 的 `locales.json` 读取（`repo` 字段）。

### 1.2 `locales.json` 约定 {#12-the-localesjson-contract}

当前信息（`locales.json`，3 条记录，`default: "en"`）：

| 字段 | 含义 / 规则 |
| --- | --- |
| `default` | 必须为 `en`（中心仓库本身） |
| `<tag>.label` | 非空显示名称；`repo` 为 `owner/name`，且每个语言区域唯一；`baseUrl` 以 `/` 开头并以 `/` 结尾；`site` 是以 `baseUrl` 结尾的绝对 http(s) URL（`siteTitle` / `tagline` 用于生成标题和 llms.txt） |
| `<tag>.available` | **全局在线快照**：可选布尔值；未提供时，`available !== false` 表示在线。在线集合 = `availableLocales(registry)`，它决定每个站点的 `i18n.locales`、下拉菜单、hreflang、重定向和构建元数据。带有 `available:false` 的语言区域仍保持注册，但不会出现在任何站点上。验证要求至少有一个 `available !== false`，且 `default` 可用 |
| 共享关键字段 | `locales.json` 从中心仓库发布到每个语言仓库，但只有关键字段（`default` 以及每个语言区域的 `repo`、`baseUrl`、`site`、`available`）必须一致；`tagline`、`label` 和 `siteTitle` 按站点本地化，且**不**进行逐字节断言。任何 `available` 切换仍是一个**全局事件**，必须触发跨所有仓库的扇出和重建 |

验证命令（只读、离线）：

```bash
npm run locales:check          # tools/content/check-locales.mjs; validates default/baseUrl/repo/site/label
node tools/content/fanout-check.mjs --check   # key fields of locales.json + byte identity of sidebars-hardware.ts/hub-docs + build meta catching up
```

Measured today: `locales:check` exits 0 (3 locales, available =
`["en","zh-Hans","zh-Hant"]`), and the `locales.json` **key-fields signature**
`a02a1a8da428f354…` is equal in all three repositories; the whole-file sha256
differs (`ca2c55ea95d489a6…` hub vs `e9d65d0eb6f90df7…` language repos)
because the taglines are localized. `hub-docs` is still missing in the two
language repositories (待 publish), so `identity=2 presence=2`; see
`work/fix-fanout-docs/04-real-check-after-fix.txt`.

### 1.3 hub-owned / language-repository-owned

契约常量位于 `tools/content/sync-contract.mjs`（**唯一副本**；发布器 `publish.mjs` 与断言脚本 `fanout-check.mjs` 均从该文件导入——禁止编写第二份副本）：

- `CONTENT_ROOTS`（11 项，目录整体替换／单文件覆盖）：
  `docs/`、`hub-docs/`、`versioned_docs/`、`hardware/`、`blog/`、`changelog/`、`data/`、`sidebars.ts`、`sidebars-hardware.ts`、`versioned_sidebars/`、`versions.json`。`hub-docs/` 是英文 README 和共享指南源，语言仓库会将其翻译到 `i18n/<locale>/docusaurus-plugin-content-hub-docs/`。
- `REGISTRY_FILE = 'locales.json'`；`EXPECTED_SYNC_LIST = CONTENT_ROOTS + REGISTRY_FILE`（12 项）。
- `BYTE_IDENTICAL_ENTRIES = [sidebars-hardware.ts, hub-docs]`：这两项在全部三个仓库中必须逐字节一致。`locales.json` 仅对其关键字段（`default`、`repo`、`baseUrl`、`site`、`available`）进行校验，因为 `tagline`、`label`、`siteTitle` 已本地化。其他内容根在到达后由各语言的翻译阶段原地重写，因此仅对其“存在性”进行校验。
- `BUILD_META_FILE = 'build/index.html'`、`BUILD_META_TAG = 'docusaurus-available-locales'`。

hub **不发布** `static/`（它是资源主机；语言站点通过 `ASSET_ORIGIN` 引用它），发布器**绝不触碰**目标仓库的 `i18n/`、`config/`、`work/`、`tools/`、`src/`、`.github/`（请参阅 `publish.mjs` 的文件头和 `ARCHITECTURE-MULTISITE.md` §2）。语言仓库自身的 `i18n/` 覆盖层、`config/`、TM 和检查点归其所有；hub 不得覆盖它们。

The authoritative copy of the shared toolchain is
`templates/locale-repo/tools/`: `npm run sync:tools -- --to
../repo_<slug> --dry-run` / `--all` (conflicts are not overwritten by default;
`--force` is required), and `npm run check:tools-template` uses the `WHITELIST`
in `tools/verify/tools-template.mjs` to record every permitted difference (each
with a reason); unexpected diffs must be empty.

---

## 2. Hub-change fan-out contract

### 2.1 何时必须派发 `content-fanout` {#21-when-content-fanout-must-be-dispatched}

根据 `guides/FANOUT.md` §2 中的触发矩阵：

| 枢纽（hub）变更 | 必须推送的内容 | 必须重建的内容 | 原因 |
| --- | --- | --- | --- |
| `locales.json` 中任何 `available` 变化，或地址 / 标签变更 | 每个非默认仓库中的 `locales.json`（以及内容根目录） | **所有仓库**（包括枢纽） | 每个站点都从自己的注册表派生 `i18n.locales`、下拉菜单、hreflang 和首次访问重定向 |
| 对 `sidebars-hardware.ts` / `sidebars.ts` / `versions.json` / `versioned_sidebars/` 的结构性变更 | 每个语言仓库中对应的文件 | **全部** | 每个站点构建各自的导航；遗漏一个就会导致 12/13 个类别出现偏差 |
| 内容根目录变更，例如 `docs/` | 目标语言仓库中对应的根目录 | 被推送的语言仓库（枢纽由自身的推送触发） | 只有该站点的内容受到影响 |
| 注册表/结构与内容同时变更 | 全部内容 | **全部**（并集） | 再构建一次更为可取 |

`tools/content/publish.mjs` uses `changedEntries` (a `sha256Entry` comparison of
each sync item before and after the copy) to decide `globalChange`: when
`changedEntries` contains `locales.json` or `sidebars-hardware.ts`, the printed
`需重建` list covers **all** locales; otherwise only the targets named by
`--only`. That list and `fanout-check`'s `collectFanout()` come from the same
contract, so they cannot contradict each other.

### 2.2 为何仅靠推送自触发还不够，必须显式派发 {#22-why-push-self-triggering-is-not-enough-and-an-explicit-dispatch-is-required}

- **GitHub 递归规则**：使用 `GITHUB_TOKEN` 进行的推送不会触发其他工作流（记录在 `.github/workflows/sync.yml` 的文件头与 FANOUT.md §2 中）；`workflow_dispatch` / `repository_dispatch` 是例外。`publish.mjs` 使用 `CROSS_REPO_TOKEN` 进行跨仓库提交，因此同样需要显式触发目标仓库的 `pages.yml`。
- **翻译进度提交带有 `[skip ci]`**：各语言仓库的 `pages.yml` 使用 `git commit -m "translate: batch (pending …) [skip ci]"`，UI 字符串和补丁提交也带有 `[skip ci]`，因此它们自身的推送**不会**启动另一轮翻译；后续轮次只能由定时计划、`workflow_dispatch` 或新的 hub 内容驱动。

### 2.3 事件名称与负载（接口遵循 FANOUT.md §3） {#23-event-name-and-payload-the-interface-follows-fanoutmd-3}

事件名称固定为 `content-fanout`，`client_payload` 仅携带数据，绝不携带凭据：

```json
{
  "repo": "newwlfz/mikrotik_manual_zh_hans",
  "slug": "zh-Hans",
  "reason": "locale registry available flip: zh-Hant=true",
  "hub_sha": "<hub HEAD sha>",
  "trigger": "content:publish",
  "changed": ["locales.json", "sidebars-hardware.ts"],
  "locales": ["en", "zh-Hans", "zh-Hant"],
  "fanout_sha": "<hub commit sha pushed to the target repo>"
}
```

字段含义：`repo` 与 hub 注册表中的 `repo` 逐字节相同；`slug` 是语言区域键；`reason` 说明哪个语言区域的 `available` 更改为何值，或哪个结构文件发生了变化；`hub_sha` / `fanout_sha` 可追溯到具体提交；`changed` 只能列出 `EXPECTED_SYNC_LIST` 内的实际变更；`locales` 涵盖本次重建中的每个语言区域（全局变更时为全部，否则为已推送的语言区域）。等效 REST 调用：

```bash
curl -X POST \
  -H "Authorization: Bearer $CROSS_REPO_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/newwlfz/mikrotik_manual_zh_hans/dispatches \
  -d '{"event_type":"content-fanout","client_payload":{"repo":"newwlfz/mikrotik_manual_zh_hans","slug":"zh-Hans","reason":"locale registry available flip: zh-Hant=true","hub_sha":"<sha>","changed":["locales.json"],"locales":["en","zh-Hans","zh-Hant"]}}'
```

Credential: the hub Actions secret `CROSS_REPO_TOKEN` (fine-grained PAT with
`Contents: read and write` on the target repositories and write access to
Actions for dispatching; the value is never printed). The target repository's
`pages.yml` declares `on.repository_dispatch`. **Wiring status (verified on
disk)**: the hub's `publish-content` job validates the registry, checks the
token, runs `node tools/content/publish.mjs` and then dispatches
`content-fanout` to all three repositories; both language `pages.yml` files
declare `repository_dispatch: types: [content-fanout]`. `publish.mjs` itself
still only prints the `需重建` list — the dispatch is the workflow's job, not
the script's. The remaining gap is elsewhere: `fanout-check` runs in the hub's
local `npm run verify` but in **no** `.github/workflows/*` job, so CI is not
fail-closed on fan-out drift.

### 2.4 本地发布器接口（`publish.mjs`） {#24-local-publisher-interface-publishmjs}

```bash
node tools/content/publish.mjs --dry-run                  # read-only plan; no token needed
node tools/content/publish.mjs --only=zh-Hans             # no token -> local copy simulation
node tools/content/publish.mjs --only=zh-Hans --local     # explicitly force the simulation
node tools/content/publish.mjs --message='content: sync from hub {sha}'
```

`--dry-run` prints the plan without network / clone / commit / push; `--only`
can be repeated; without a token it automatically switches to the local
simulation (copy the 12 items to a temporary directory and delete it, print
`需重建` with the same `collectFanout()`, exit 0); a real run clones each
repository → overwrites the 11 roots + `locales.json` → commits/pushes only when
`git status` shows a difference (idempotent); failures are isolated per
repository and any failure makes the overall exit 1. npm aliases:
`npm run content:publish`, `npm run content:publish:dry`.

### 2.5 语言仓库在收到时执行的操作／定时兜底 {#25-what-the-language-repository-does-on-receipt--schedule-backstop}

语言仓库的 `pages.yml` 重建链：`translate`（预检查 → 一个翻译批次 → 提交进度）→ `build`（pending==0 / 门禁通过 → 内容根目录断言 → `translate:verify` → 构建 → `verify:deploy`）→ `deploy`。重建完成后，重新运行 `fanout-check`，使 `build/index.html` 中的 `docusaurus-available-locales` 元数据与注册表保持同步（这是断言要求，并非可选的清理工作）。

**约定要求**：调度是主要路径；必须存在周期性兜底机制，以便最终推动被遗漏的调度和未完成的多轮翻译，且残余偏差由 `npm run verify` 中的 `fanout-check` 检测。**当前连接方式**（通过阅读工作流核实）：

| Repository | schedule | Purpose |
| --- | --- | --- |
| hub `sync.yml` | `cron: '0 3 * * *'` | daily 03:00 UTC probe of the official site and dispatch of this repository's `pages.yml` |
| `zh-Hant/pages.yml` | `cron: '17 */2 * * *'` | drives one translation round every 2 hours at UTC :17 (90-minute budget + margin; `[skip ci]` prevents self-triggering) |
| `zh-Hans/pages.yml` | `cron: '17 */2 * * *'` | same cadence as zh-Hant |
| fan-out rebuild | wired | hub `pages.yml` `publish-content` dispatches `content-fanout`; both language `pages.yml` declare `on.repository_dispatch.types: [content-fanout]` |
| fan-out drift detection | local only | `fanout-check` is in the hub's `npm run verify` step list; **no CI workflow invokes it yet**, so do not call CI fail-closed |

### 2.6 Assertion-layer interface

`tools/content/sync-contract.mjs` 导出：`CONTENT_ROOTS`、`REGISTRY_FILE`、`EXPECTED_SYNC_LIST`、`BYTE_IDENTICAL_ENTRIES`、`BUILD_META_FILE`、`BUILD_META_TAG`、`sha256File(file)`、`sha256Entry(entryPath)`（文件自身的 sha；对于目录，则对排序后的 `<relative>\t<sha>` 列表计算哈希）、`resolveRepositories(registry, reposRoot)`、`availableFrom(registry)`、`readBuildMeta(repoPath)`、`collectFanout({hubPath, reposRoot = path.dirname(hubPath)})`。最后一个函数会生成 `identity/presence/buildMeta/rebuild/ok/counts`，供断言和本地模拟共享使用。

```bash
node tools/content/fanout-check.mjs            # default --check, human-readable report
node tools/content/fanout-check.mjs --json     # machine-readable; exit-code semantics unchanged
node tools/content/fanout-check.mjs --repos-root=<你的工作根目录>   # 真实例子：/home/evan/mikrotik_manual_i18n
```

任何失败都会以 1 退出：① `locales.json` 的**关键字段**（`default`、`repo`、`baseUrl`、`site`、`available`）在三个仓库中一致——`tagline`、`label` 和 `siteTitle` 属于本地化内容，予以忽略；② `sidebars-hardware.ts` 和 `hub-docs` 的 sha256 在三个仓库中相同；③ 每个仓库的构建元数据按**顺序**等于由其自身注册表派生的 `availableLocales`；④ 全部 12 个 `EXPECTED_SYNC_LIST` 项在每个仓库中都存在；⑤ 注册表有效，且至少有一个区域设置的 `available !== false`。它仅读取本地文件，不读取 `.env.local`，也不使用网络。它已接入 hub 的 `tools/pipeline/verify.mjs` 步骤列表（位于 `hardware-fidelity` 之后），因此 `npm run verify` 会将跨仓库一致性作为**本地**发布门槛；目前尚无 `.github/workflows/*` 任务调用它。区域设置仓库和模板的 verify 未包含此步骤（它们没有三仓库视图），并且 hub 位于 `check:tools-template` 白名单所覆盖的 `tools/content/` 目录内。

---

## 3. 翻译与发布约定 {#3-translation-and-publishing-contract}

### 3.1 批量翻译（预算 / 检查点 / 进度提交 / TM 保留） {#31-batched-translation-budget--checkpoints--progress-commits--tm-retention}

语言仓库的 `pages.yml` `translate` 任务（两者相同）：

1. **Precheck**: `npm run --silent verify:llm -- --quick` (`max_tokens=8`) to
   surface 401/402/403/429 before spending money on a batch; the precheck step
   itself always exits 0, and `gate` decides whether to proceed.
2. **One batch**: `npm run translate:batch -- --apply --budget-minutes=<90> [--max-blocks=N]
   --json`; output `translated/pending/stopped` (`done|budget|signal|error`). At
   the budget deadline it stops gracefully and persists; the job's
   `timeout-minutes: 120` is only a backstop.
3. **Progress commits**: `i18n/`, `work/translate/` and `state/` are committed
   back to `main` with the message
   `translate: batch (pending N) [skip ci]`; each run checks out the branch's
   latest commit and resumes from `work/translate/checkpoint.json` + the
   committed overlays / TM shards, with the planner recomputing each time.
4. **TM retention in git**: `work/translate/README.md` defines the baseline
   committed to the repository
   (`translation-memory.json`, `model-memory.json`, `keep-english.json`,
   `comment-memory.json`, `state/translation-state.json`) and the only carrier
   for new translations after the baseline: `work/translate/shards/*.json`; a
   batch does **not rewrite** the large baseline, avoiding a 26 MB diff per
   batch. Derived artifacts (`tm-global.*`, `table-memory.json`, `usage.jsonl`)
   are not committed.
5. **Checkpoint assertion**: `tools/verify/checkpoint.mjs` (present in the
   template and all three checkouts) validates schema/limit/stopped,
   `deadline - elapsed >= 0`, the existence of
   `run.json` / state / shards, non-decreasing TM entries, and
   `llm_translated + tm_reused == translated`. Without a checkpoint it is SKIP.

### 3.2 多轮计划与手动例外 {#32-multi-round-schedules-and-manual-exceptions}

- Rounds are driven by `schedule` (`17 */2 * * *` UTC in both zh-Hans and
  zh-Hant) or `workflow_dispatch`, each resuming from the checkpoint until
  `pending == 0`. `content-fanout` also starts a round (see §2.5).
- `skip_translate` (default false): skips the `translate` job but **not
  verification** — build still runs the content-root assertions and `npm run
  translate:verify` (`build.if` checks
  `needs.translate.result == 'skipped'`); used to fix secrets or re-push content.
- `publish_on_llm_error` (default false): applies only to 401/402/403/429. By
  default no pass → the translate job fails, build is skipped and the live site
  keeps the old version; when checked, `tools/ci/gate-translate.mjs` outputs
  `gate=pass`, build publishes with the already committed overlays, **untranslated
  content goes live in English**, and the job summary records
  `⚠️ 本次为放行发布` plus `llm_error`/`pending` and a `::warning`. Other LLM
  failures (timeouts, 5xx, missing configuration) never pass.
- `gate-translate.mjs` always outputs three items `llm_error` /
  `publish_allowed` / `gate=pass|fail`; the workflow fails when
  `steps.gate.outputs.gate != 'pass'` (fail-closed, so a crashed gate is not
  treated as a pass). The build's `if` also requires
  `needs.translate.result != 'failure'`; deploy only accepts
  `needs.build.result == 'success'`.

### 3.3 唯一的发布标准（回答“构建成功 == 可交付？”） {#33-the-only-release-criterion-answer-to-build-success--deliverable}

**No.** `npm run build` exiting 0 only proves Docusaurus rendered the current
tree; it does not prove translation is complete or content gates passed. Release
is decided uniformly by `tools/ci/release-gate.mjs` (identical sha256
`9761c25e4d1550d4266b7a246a3d5a1ebacfa56eab2dac5294a12481a1779e10` in hub /
zh-Hans / zh-Hant / template):

```
release=pass  ⟺  pending == 0
               && translate:verify exit == 0
               && verify:deploy exit == 0
               && every --gate=NAME:EXIT has exit == 0
               && checkpoint.stopped ∈ {done, budget, signal} (or not_applicable)
               && the checkpoint assertion exited 0
```

A check that is unknown (for example no result supplied with `--no-run`) counts
as a failure; an English-source repository without `translate:pending` /
`translate:verify` (`hasTranslateChain=false`) is N/A (satisfied), and no
checkpoint is SKIP. Failure output gives exact outstanding numbers:
`untranslatedBlocks`, `untranslatedHeadings`, `untranslatedAdmonitions`,
`descriptionEnglish`, `overlayInflation`, `anchorMismatch`, `mdxErrors`,
`structural`.

`untranslatedBlocks` **is part of the verify failure condition**:
`tools/translate/lib/verify.mjs` counts untranslated prose blocks per section in
`report.totals.untranslatedBlocks` (whole-page exclusions are subtracted via
`config/translation-exclusions.yml` / `isTranslationExcluded`);
`printVerifyReport()` in `tools/translate/index.mjs` decides exit 1 from
`untranslatedBlocks + untranslatedHeadings + descriptionEnglish + overlayInflation +
anchorMismatch` together with structural / mdxErrors ("clean headings + lots of
English prose" no longer counts as complete translation). Verified with a
two-way fixture: one remaining untranslated prose block → exit 1; translated
into Chinese → exit 0.

### 3.4 release-gate interface

```bash
# local rehearsal (the script runs all checks itself; do not substitute a bare npm run build)
node tools/ci/release-gate.mjs --json

# CI reuses already collected results (any non-zero content gate exits 1)
node tools/ci/release-gate.mjs \
  --pending-json="$RUNNER_TEMP/pending.json" \
  --translate-verify-exit="$VERIFY_EXIT" --verify-log="$RUNNER_TEMP/translate-verify.log" \
  --verify-deploy-exit="$DEPLOY_EXIT" \
  --checkpoint-stopped="$CHECKPOINT_STOPPED" --checkpoint-exit="$CHECKPOINT_EXIT" \
  --gate="verify:cli:$CLI_EXIT" --gate="verify:images:$IMAGES_EXIT" --json
```

Other arguments: `--repo=DIR`, `--no-run` (only judge supplied values, leaving
the rest unknown), `--pending=N`, `--checkpoint-json=PATH`, `--help`. The script
has no npm alias — call it with `node`. A read-only `--no-run --json` demo
(measured today): the hub gets `release=fail` because
`verify:deploy exit=unknown (must be 0)`, exit 1 — unknown means failure; no
threshold is relaxed.

---

## 4. Unified verification method (the only deliverable criterion)

**Contract clause**: a build is deliverable only if (a) it went through the CI
gates (all assertion steps in the hub `pages.yml` / language repository
`pages.yml` are green), or (b) it explicitly passed locally via
`node tools/ci/release-gate.mjs` (`release=pass`, exit 0).
**Forbidden**: running a local rehearsal with a bare `npm run build` and treating
the `build/` artifact as deliverable; build success is not translation
completeness, nor content/asset gate success, nor cross-repository consistency.

Local acceptance command sequence (in order; stop on any non-zero exit and fix
the cause — do not change assertions or thresholds):

```bash
# ── hub (English source + cross-repository consistency) ────────────────────────────────────────
cd mikrotik_manual_i18n                       # hub checkout, from the working root
npm run locales:check                       # registry validity
npm run lock:check                          # package-lock integrity (before npm ci)
node tools/content/fanout-check.mjs --check # registry/structure/build-meta consistency in all three repositories
npm run verify                              # pipeline/verify.mjs: includes fanout-check, hardware fidelity, etc.
node tools/ci/release-gate.mjs --json       # unified release decision (runs verify:deploy etc. itself)

# ── language repository (zh-Hans shown; zh-Hant identical) ──────────────────────────────
cd ../mikrotik_manual_zh_hans                 # language checkout, sibling of the hub
node tools/translate/index.mjs pending --json   # pending must be 0
npm run translate:verify                        # outstanding items such as untranslatedBlocks must be 0
npm run verify                                  # pipeline/verify.mjs (includes translate:verify)
npm run build
npm run verify:deploy                           # slim + asset/base-url/orphan/llms
node tools/ci/release-gate.mjs --json           # only release=pass counts as deliverable
```

`verify` is the ledger for "is the mechanism landed":
`tools/pipeline/verify.mjs` aggregates the exit codes of all assertions, exits 1
if any is non-zero, and the hub's last step is
`node tools/content/fanout-check.mjs --check`. `npm run verify` fails while the
build meta has not been rebuilt — fail-closed **locally** by design; the fix is
to dispatch a rebuild, not to change an assertion or threshold. The same gate is
not yet wired into a CI workflow, so an Actions run does not currently fail on
fan-out drift.

---

## 5. The trio specification: data/config + pipeline stage + assertion

**Rule**: a mechanism counts as "landed" only when it has all three: ①
data/configuration (reviewable bytes), ② a pipeline stage (which command runs at
which moment), ③ an assertion (non-zero on failure, naming the exact
difference). Missing any one means unfinished. Fixing a problem may only change
data or the pipeline, never an assertion threshold.

| Mechanism | Data / configuration | Pipeline stage | Assertion (command) |
| --- | --- | --- | --- |
| **lock** | `package.json` + `package-lock.json` (including pagefind's 7 platform optionalDependencies) | `npm run lock:check` **before** `npm ci` in hub / language `pages.yml` | `tools/verify/lock-integrity.mjs`: A root deps agree; B every optional dep has a `node_modules/<name>` entry; C the pagefind platform package count is 7. Read-only |
| **anchors** | `tools/translate/lib/anchors.mjs` writes English heading ids into Chinese headings `## 配置示例 {#config-example}`; `upstream/<v>/structure/pages/*.md.json` table caches | translation batch `--apply` persists them; hub `materialize` / table-structure restoration | language repository's `npm run verify:anchors`; hub's `npm run verify:anchor-fidelity` (reports lostAnchor); `translate:verify`'s `anchorMismatch` counts as language debt |
| **fanout** | `tools/content/sync-contract.mjs` (11 roots + 12 items + 2 byte-identical + `locales.json` key-fields identity + build meta tag), `locales.json` | `publish.mjs` (clone→overwrite→commit→push→print rebuild list) → hub `pages.yml` dispatches `content-fanout` → each repository's `pages.yml` rebuild | `node tools/content/fanout-check.mjs --check` (in the hub's local `npm run verify`, **not in CI yet**); `npm run check:tools-template` keeps the toolchain from drifting |
| **pdf-notice** | the notice sentence after the front matter of each `hardware/**.md` + the `pdf_notice` field in `data/manifests/hardware.json` | hub `tools/sync/fetch-hardware.mjs` injects it from `p.pdf-download` in the official rendered HTML (sharing the fetch concurrency pool; skipped when already present) | `node tools/verify/pdf-notice.mjs --check` (offline lower bound of 36 pages, position/manifest audit), `--online --limit=N`, `--self-test`; **not wired yet** into an npm script / `pipeline/verify.mjs` — run it directly |
| **gate** | `tools/ci/gate-translate.mjs`, `tools/ci/release-gate.mjs` (same sha in four repositories), `skip_translate` / `publish_on_llm_error` inputs, `work/translate/checkpoint.json` | translation job's `gate` step → build `if` → `deploy` only on build success; locally via `release-gate.mjs --json` | `gate=pass` and `release=pass`; outstanding items such as `translate:verify`'s `untranslatedBlocks` must be 0; checkpoint assertion exits 0; unknown always fails |
| **toolchain sync** (cross-cutting) | `templates/locale-repo/tools/` is the authoritative copy | `npm run sync:tools -- --to ../repo_<slug>` (conflicts not overwritten; `--force` required to write) | `npm run check:tools-template` (WHITELIST with reasons, unexpected must be 0) |

---

## 6. New-locale checklist (from scaffold to deploy)

Using `ru-RU` as the example; all commands run locally, **push / creating the
remote repository requires a human**.

| # | Step | Command / action | Verification command |
| --- | --- | --- | --- |
| 1 | scaffold + registration | `npm run locale:add -- --code ru-RU --label Русский --site-title … --tagline … --dry-run`, then drop `--dry-run` once confirmed; the script copies `templates/locale-repo/`, replaces placeholders, runs `git init -b main`, writes `locales.json` and runs `locales:check` (rolling the registry back on failure) | `npm run locales:check` |
| 2 | manual production-side work | follow the checklist printed by the script: create the GitHub repository; add `repo` to the `CROSS_REPO_TOKEN` PAT's repository list (`Contents: read/write`); set the `LLM_*` variables/secret in the language repository; `git remote add origin …` and push for the first time; sync the toolchain from the template | `npm run sync:tools -- --to ../repo_ru_ru --dry-run`; `npm run check:tools-template` |
| 3 | `available` flip | edit hub `locales.json`: `ru-RU.available: false → true` (keep `false` until published; an absent field is equivalent to `true`, so "planned" must be written explicitly as `false`). A flip is a global event | `npm run locales:check`; `npm run content:publish:dry` |
| 4 | fan-out (push content + registry) | with a token: `node tools/content/publish.mjs --only=ru-RU` (for a global change, omit `--only` and push all); rehearsal without a token: `node tools/content/publish.mjs --only=ru-RU --local`. Dispatch `content-fanout` to **all** repositories (including the hub) per FANOUT.md §3, with `locales.json` in `changed` | `node tools/content/fanout-check.mjs --check` (identity/presence should clear; FAIL on build meta before rebuild is expected) |
| 5 | push hub changes | manually `git push` the hub's registry/structure/content commits; confirm the `publish-content` job completed; the schedule (`sync.yml`, 03:00 UTC) is the backstop | Actions log + the `需重建` list from `node tools/content/fanout-check.mjs --json` |
| 6 | translation rounds | repeatedly run the new repository's `pages.yml` `schedule` (model it on zh-Hant's `17 */2 * * *`) or `workflow_dispatch` (`budget-minutes=90`, `max-blocks` for debugging); each batch commits `i18n/`, `work/translate/`, `state/` with `[skip ci]` | `node tools/translate/index.mjs pending --json` → `pending=0`; `npm run translate:verify` → exit 0; `node tools/verify/checkpoint.mjs` (when present) → exit 0 |
| 7 | release gate | after translation, do local acceptance or wait for the CI gates | `node tools/ci/release-gate.mjs --json` → `release=pass` / exit 0; `untranslatedBlocks=0` |
| 8 | build + deploy | `npm run build` → `npm run verify:deploy` → `deploy` job (deploys only on build success); after the rebuild, the registry-derived `availableLocales` goes into the build meta | `node tools/content/fanout-check.mjs --check` (all green, `需重建 (0)`); live sites' dropdown/hreflang include the new locale |

> Note: step-4 dispatch and step-6 `17 */2 * * *` schedules are wired (see
> §2.3 / §2.5). What is **not** wired is `fanout-check` in a CI workflow: it
> only runs in the hub's local `npm run verify`. Do not report CI fail-closed
> on fan-out drift until a workflow actually calls it.

---

## 7. Common drifts and troubleshooting

Unified order of investigation:

```bash
node tools/content/fanout-check.mjs --json      # inspect the four groups: identity / presence / buildMeta / rebuild
npm run verify                                  # see which assertion failed (do not change a threshold)
```

### 7.1 Drift 1: registry (`locales.json`)

- **Symptom**: `locales.json [key fields only] FAIL` in `fanout-check`'s
  `identity`, listing a language repository's key-fields signature different
  from the hub's; or a build meta deriving `["en","zh-Hans"]` while the hub is
  already at three locales. Different `tagline` / `label` / `siteTitle` alone is
  **not** a symptom — those are localized on purpose.
- **Cause**: after `locale:add` / manually flipping `zh-Hant.available` to
  `true`, only the new repository was pushed; another repository's `locales.json`
  key fields (`repo` / `baseUrl` / `site` / `available` / `default`) drifted
  (problem 1 in FANOUT.md §1).
- **Fix**: re-publish `locales.json` from the hub
  (`node tools/content/publish.mjs --only=<locale>` or all repositories) so the
  key fields agree again — **never hand-edit a registry in a language
  repository**; then dispatch all repositories to rebuild. Fixture evidence:
  differing taglines/labels → `PASS identity=0`; a `baseUrl` drift →
  `FAIL identity=1 rebuild=1` (`work/fix-fanout-docs/01-*` / `02-*`).

### 7.2 Drift 2: structure (`sidebars-hardware.ts`)

- **Symptom**: `sidebars-hardware.ts FAIL` in `byte identity`;
  `node tools/verify/hardware-fidelity.mjs` reports
  `sidebar has 13 categories` failing (still 12), or
  `npm run verify:anchor-fidelity` reports lost table anchors.
- **Cause**: the hub's 13-category Quick Guides fix landed after the last
  Simplified Chinese push, leaving that repository's `sidebars-hardware.ts` at
  the old 12 categories (problem 2 in FANOUT.md §1).
- **Fix**: re-publish the hub's `sidebars-hardware.ts`,
  `hardware/quick-guides/`, `sidebars.ts`, `versions.json` and
  `versioned_sidebars/` to every language repository (directories replaced
  wholesale), remove old Quick Guide pages duplicated by the new slugs (g1
  deleted 13 duplicate pages to avoid duplicate Docusaurus routes), then
  dispatch all repositories to rebuild. Live sha (g1):
  zh-Hans `b018e0c6592feb6b… → 74e43c7680ebb1fe…`.

### 7.3 Drift 3: build artifacts (build meta)

- **Symptom**: `build meta` section `FAIL` in `fanout-check`, e.g.
  `expected=["en","zh-Hans","zh-Hant"] actual=["en","zh-Hans"]`, with the
  corresponding repositories listed under `需重建`.
- **Cause**: the registry flipped but the site has not been rebuilt; the
  `docusaurus-available-locales` meta in `build/index.html` still holds the old
  value. This is a **real failure**, not noise.
- **Fix**: dispatch the target repositories' `pages.yml` to rebuild per §2.3
  (use `workflow_dispatch` if needed) and re-run `fanout-check` afterwards.
  **Do not** hand-edit `build/index.html` or change the assertion threshold.
  Measured today (recorded in `work/g5-contract/fanout-check.txt`):
  `identity=0 presence=0 buildMeta=2 rebuild=2`, with FAIL on `en` and `zh-Hans`
  and PASS on `zh-Hant`.

### 7.4 Other known gaps (report honestly, do not disguise them as done)

- `fanout-check` is in the hub's local `npm run verify` but in **no** CI
  workflow; Actions does not fail on fan-out drift yet. This is the remaining
  part of problem (1) and is outside the documentation/script edit scope.
- `hub-docs` is missing in both language checkouts (`identity=2 presence=2`),
  i.e. awaiting the next publish; do not change the assertion to make it pass.
- `tools/verify/checkpoint.mjs` and the `17 */2 * * *` schedules are present in
  all three checkouts; keep the toolchain aligned with
  `npm run check:tools-template` (unexpected diffs must be 0).
- the `pdf-notice` assertion currently needs a direct
  `node tools/verify/pdf-notice.mjs --check` and is not wired into
  `pipeline/verify.mjs`; until it is, do not claim it is part of the overall
  gate.

---

## Appendix: today's read-only verification record

Evidence files (written only into the permitted log directory):
`work/fix-fanout-docs/` (under the working root, a sibling of the hub checkout):

- `04-real-check-after-fix.txt` / `.json`: `node tools/content/fanout-check.mjs
  --check` (exit 1): `identity=2 presence=2 buildMeta=0 rebuild=2`; only the
  two missing `hub-docs` entries remain.
- `01-fixture-tagline-pass.txt`: fixture with localized taglines/labels →
  `PASS identity=0 presence=0 buildMeta=0 rebuild=0` (exit 0).
- `02-fixture-keydrift-fail.txt`, `03-fixture-availdrift-fail.txt`: key-field
  drift (`baseUrl`, `available`) → `FAIL identity=1` (exit 1); the threshold
  for key fields is unchanged.

This document changed no source file / configuration / assertion, never read
`.env.local`, and executed no git commit/push.
