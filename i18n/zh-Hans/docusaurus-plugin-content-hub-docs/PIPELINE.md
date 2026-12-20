---

translated_at: "2026-12-20T04:52:19.223Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# 流水线约定 {#pipeline-contract}

所有镜像内容均由流水线生成；任何修复都必须落在流水线中，而不是单个文件里。`docs/`、`versioned_docs/`、`i18n/`、`sidebars.ts` 和 `versioned_sidebars/` 都是输出产物。

**The three additional sections are pipeline outputs too**: `hardware/`, `blog/`
and `changelog/` are no longer treated as HEAD source data. The old 31-stage
pipeline had no stage fetching these three sections, so they stayed at a stale
snapshot for a long time. Now, after `fetch-upstream`, there are three stages —
`fetch-hardware` / `fetch-blog` / `fetch-changelog` (run in bump/refresh/cold-start
modes) — that fetch respectively from the Hardware Guides section of the official
`llms.txt` (256 direct `.md` links + `/hardware/` HTML categories), the Recent
posts of the rendered `/blog/` page, and the slugs discovered from `/changelog/`
and paginated HTML. They write `data/manifests/{hardware,blog,changelog}.json`
(`generated_at`, `source_url`/`sha256`/`bytes` per item) and a `source` plus a
run-level `captured_at` into every md file. When data is missing, **re-run those
three stages** rather than restoring a stale HEAD snapshot with `git checkout --
hardware blog changelog`. After `materialize`, `backfill-captured-at-<version>`
(7.26/7.25/7.24) backfills `captured_at` in the docs tree.

**仍属于 HEAD 源数据**：`static/img/`、`static/assets/`，与 `versions.json` / `sidebars.ts` 一样必须保留；如果被误删，用 `git checkout -- static/img static/assets` 从 HEAD 恢复（不要从演练目录或归档目录复制）。`npm run verify:build-inputs` 会在构建前以失败关闭的方式校验：对上述三个栏目，逐个 slug 核对与新清单的对齐情况，要求每个 md 文件的 `source` + `captured_at` 都等于本次运行的 `generated_at`，并要求最新的 changelog slug 不早于官方索引（当前为 `2026-11-17`）；`static/img/` ≥1700 和 `static/assets/` ≥60 个文件仍作为下限进行校验（`tools/build/index.mjs` 在启动时调用同一校验关口）。这两个 `static/` 子树存放图片和可下载附件：一旦被清空，产物中的 `/img/` 和 `/assets/` 引用将全面 404，`asset-refs` / `orphan-assets` / `base-url-refs` / `llms-links` 也会相继失败。

**favicon 同样是流水线的输出（也是上述 HEAD 还原规则的唯一例外）**：`docusaurus.config.ts` 故意不声明 `favicon:`；改由 `headTags[0]` 注入 `${sharedAssetBaseUrl}img/favicon.svg`，因此 `static/img/favicon.svg` 的字节内容就是全部约定——不要改回 `favicon:` 字段（locale 构建和 slim 构建仍会 404）。`fetch-upstream` 之后的 `fetch-favicon` 阶段从 `config/mirror.yml#source.base_url` 推导出官方首页，解析 `<link rel=icon href>` 并抓取真实的 SVG，写入 `static/img/favicon.svg` 和 `data/manifests/favicon.json`（`schema`/`generated_at`/`source_url`/`url`/`sha256`/`bytes`）；该阶段在全部三种模式下运行（cold-start / bump / refresh）。`fetch-favicon --check` 只比较本地文件与清单（发生漂移时退出码为 1）；默认写入模式在 HTTP 失败或响应不是 SVG 时按 fail-closed 处理。占位文件或写入不完整的文件会在构建前被 `npm run verify:favicon`（离线）和 `verify:build-inputs` 捕获；解决办法是重新运行 `node tools/sync/fetch-favicon.mjs`，而不是 `git checkout`。

> **状态——翻译工具链已迁移到 locale 仓库。** hub（`repo_en`）只发布英文，不再包含翻译命令：`translate:*`、`verify:llm` 和 `pipeline:translate` 已从 `package.json` 中移除，`harvest` / `derive` / `apply-known-translations` 也不再是 hub 入口点。该工具链的权威副本位于 `templates/locale-repo/tools/`，命令在 locale 仓库（`repo_zh_hans`、`repo_zh_hant`）中运行。本文件保留为历史流水线约定，而不是可运行的 hub 手册：下文中的命令如果在本仓库已不存在，请到 locale 仓库中运行，并以 `package.json` 为准获取当前命令集合（sync 流程：`templates/README.md`）。

## 六个入口点（其中 `translate` 已移出本仓库） {#six-entry-points-one-of-which-translate-has-moved-out-of-this-repository}

| 命令 | 用途 | 实现 |
| --- | --- | --- |
| `node tools/pipeline/sync.mjs --update` | 跟随官方站点；首次安装固定为 31 个阶段（21 + 5 × archivedVersions().length）：`fetch-upstream` → 对每个归档版本执行 `fetch-archive-<v>` / `cache-archive-<v>`（只读上游，在安装之前）→ `install-version` → `crawl-nav` / `metadata-extract` / `metadata-apply` / `navigation-labels` / `cli-links` / `cache-structure` / `capture-mermaid` / `capture-inline-colors` → `materialize --all` → `verify-addressing` → `assets` / `pdf-links` / `pdfs` / `prune-orphans` / `address-images` / `sidebars` / `verify-sidebar` / `structure-check` → 对每个归档版本执行 `restore-archive-<v>` / `capture-mermaid-archive-<v>` / `capture-inline-colors-archive-<v>`（依赖 `versioned_docs/version-<v>/`，因此必须位于 `materialize` 之后）→ `materialize-final`。`verify-addressing` 必须排在耗时 54 分钟的 `assets` 阶段之前：materialize 会把 HEAD 的 `/img/<hash>` 还原为 `./img/<name>`，此时缺失的页内副本属于正常的冷启动状态（由 assets 抓取、由 address-images 补上地址，仅计数，不判失败）；该断言只对仍然存在且没有对应 blob 的 `/img/<hash>` 引用按 fail-closed 处理失败，因此缺失的 blob 不会等到 54 分钟后才报告。归档的表格单元格结构、Mermaid 标签和枚举颜色会在最终 materialisation 之前写回 | `tools/sync/index.mjs` + `lib/update.mjs` 中的阶段列表 |
| ~~`node tools/pipeline/translate.mjs [--mode=apply\|derive\|both] [--plan] [--from=ID] [--only=ID,…] [--locale=NAME]`~~ | **本仓库中没有该入口点。** 重建某个 locale 的 overlay：`harvest`（将现有 overlay 回收进块内存）→ `apply`（规范级）→ `derive`（链式）→ 枚举值 / 标题 / CLI 后处理 → 硬件标题 / PDF / 图片寻址 / 断言。在 locale 仓库中运行 `npm run pipeline:translate`；权威副本为 `templates/locale-repo/tools/pipeline/translate.mjs` | locale 仓库中 `tools/pipeline/translate-stages.mjs` 内的唯一阶段列表 |
| `node tools/pipeline/build.mjs` | CLI model → Docusaurus → Pagefind（使用 10 GiB 堆） | `tools/build/index.mjs` |
| `node tools/pipeline/verify.mjs [--browser]` | 全部断言：结构、图片寻址前置条件、表格、CLI、标签、侧边栏、静态图片引用、浏览器 | 见脚本中的步骤 |
| `node tools/pipeline/report.mjs` | 在 `reports/` 下生成差异和覆盖率报告 | `materialize --check`, `table-coverage` |
| `npm run verify:deploy` | 部署前的门禁，按固定顺序执行：`build:slim` → `verify:assets` → `verify:base-url` → `verify:orphan-assets` → `verify:llms` | `tools/build/slim.mjs` + `tools/verify/{asset-refs,base-url-refs,orphan-assets,llms-links}.mjs` |
| `npm run verify:addressing-ready`（仅 hub） | 前置断言：遍历 `docs/` 和 `versioned_docs/`，只检查每个 `/img/<hash>` 在 `static/img/` 中是否有 blob（缺失时列出并以退出码 1 结束）；`./img/<name>` 和 `/assets/images/...` 仅做信息性计数——冷启动时页内副本由 `assets` 抓取、由 `address-images` 补上地址，因此不会判失败。在 sync 中紧接 `materialize` 之后、位于 `assets` 之前；在 `pages.yml` 中紧接构建之后。只读；不修改 md，也不放宽 address-images 的 fail-closed 行为 | `tools/verify/addressing-ready.mjs` |
| `npm run verify:build-image-prefix`（仅 hub） | `pages.yml` 中的定向断言，紧接构建之后、位于 `verify:deploy` 之前：扫描 `build/blog` 和 `build/hardware` 中的 `<img src>`，要求裸 `/img/…` 数量为零（`asset-refs` / `orphan-assets` 只检查文件是否存在，无法阻止部署后的 404） | `tools/verify/build-image-prefix.mjs` |

关于上表的四点说明：

- **构建入口**：实际工作由 `tools/build/index.mjs` 完成，它会依次运行 `cli:build` → `docusaurus build` → `pagefind --site build`，并自行设置 10 GiB 堆；`pipeline/build.mjs` 只是一个稳定的入口，负责转发参数并将 `--max-old-space-size` 合并到 `NODE_OPTIONS`（已有该标志时予以保留；`BUILD_HEAP_MB` 会覆盖堆大小）。
- **工具源码已提交**：`.gitignore` 中的 `build/` 会匹配任意层级，并会吞掉 `tools/build/`，因此显式添加了 `!tools/build/` 和 `!tools/build/**`；根目录的 `build/` 是不提交的输出，`tools/build/` 是源码。
- **断言接入**：添加断言时，同时更新 `tools/verify/` 和 `tools/pipeline/verify.mjs` 中的 `steps`（如果希望在 CI 中强制执行，还要将该命令接入 `.github/workflows/pages.yml` 的某个 job；不存在 `ci.yml`）；`verify:ui` 需要 `build/` 和 Chrome，仅通过 `--browser` 在本地运行，绝不在 CI 中运行。仅限 hub 的 `verify:build-image-prefix` 会扫描 `build/blog` 和 `build/hardware` 中的 `<img src>`；`pages.yml` 会在构建之后、`verify:deploy` 之前调用它，专门捕获裸 `/img/…` 前缀回归。
- **部署门禁顺序**：`verify:assets`（`tools/verify/asset-refs.mjs`）**必须在 `build:slim` 之后运行**。`slim` 会删除 `build/<locale>/{img,assets/images,assets/files}`，并将 URL 改写回根副本；如果未先执行 slim，`asset-refs` 会报告“构建产物中仍存在 locale 前缀”——这是一种真实但可修复的状态。只有在 slim 之后，它才会断言“部署形态中无前缀、无悬空引用、PDF 名称无双重哈希”。`npm run verify:deploy` 将这五个步骤（`slim` → `asset-refs` → `base-url-refs` → `orphan-assets` → `llms-links`）合并为一条命令；`pages.yml` 在 `build:slim` 之后直接调用同样的四个断言（不再执行 slim——参见 `guides/CI.md` 的“Deploy gate”小节）。双重哈希的 PDF 名称并非由 `sync-pdfs` 造成：`mdx-loader` 的 `transformLinks` 会将 Markdown 附件链接改写为 `require()`，而 `otherAssets` loader 会在已带哈希的名称上再添加一个哈希；因此 PDF 链接始终写为原始 `<a href="/assets/files/…" target="_blank" rel="noopener">`（转换：`tools/translate/lib/pdf-links.mjs`）。本地化仓库中 `--plan` 的 npm 别名为 `npm run translate:plan`（打印阶段列表，不写入任何内容）；本仓库没有 `translate:*` 脚本。
- **Harvest 优先**：旧语料库已删除，现有叠加层是唯一的中文草稿。本地化仓库的 `translate:harvest`（本仓库没有该脚本）会在 `apply` 之前按结构指纹对齐“英文块 → 叠加层中文块”，并将结果写入该仓库的 `work/translate/model-memory.json`（不覆盖已有键，冲突单独计数）；否则 `apply` 会在没有记忆的情况下将页面重建为英文。它会打印 `harvest coverage: hardware pendingBlocks before=… after=…`；请使用这些数字衡量覆盖率变化，不要使用硬编码阈值。本仓库没有 `translate:harvest` 脚本。

### 翻译链只有一个阶段列表 {#the-translation-chain-has-a-single-stage-list}

三个 `translate` 入口点（`translate:apply`、`translate:derive`、`pipeline:translate`）是**同一份定义的三种选择**，不再是各自独立的 pass 列表。三个入口点以及下面的阶段列表仅存在于本地化仓库（`templates/locale-repo/tools/pipeline/`）中；本仓库没有这些脚本：

- 定义于 `tools/pipeline/translate-stages.mjs`；`PASSES` 按执行顺序只写一次，`modes` 标记某个处理步骤属于哪条链（`backfill-captured-at` 仅存在于 apply 链中）。
- `--mode=apply` 与旧的 `translate:apply` 逐项匹配（13 个处理步骤），`--mode=derive` 与旧的 `translate:derive` 匹配（12 个处理步骤）；默认的 `both`（31 个处理步骤）= `harvest` + apply 链 + derive 链 + 仅在完整流水线中运行的尾部（硬件标题、PDF、图片地址处理、标签/CLI 断言）。由于两条链都会运行，同一处理步骤在 `both` 模式下会出现两次；`--from` 取**第一个**匹配项——要精确恢复，请使用 `--mode=derive --from=<id>`。
- `--plan` 仅打印 `=== <id>: <title>` 和 `$ node …` 命令，不向磁盘或运行记录写入任何内容；`--dry-run` 执行每个阶段声明的只读形式（`--check` / `--dry-run` / 移除 `--apply`），没有只读形式的阶段（如 `generate-ui`）会被跳过并给出提示。`--check` 风格的断言用退出码 1 表示“仍有工作要做”，因此试运行会继续执行剩余阶段，并在摘要中以非零退出码结束。
- `--from=<id>` 从该阶段开始（失败后，从运行记录的 `failed_stage` 恢复）；`--only=<id>[,<id>]` 仅运行列出的阶段。`--section=` / `--limit=` / `--locale=` 仅转发给声明了 `forwards` 的阶段；其他阶段会打印忽略提示。
- 运行记录为 `.work/translate-run.json`（不提交）：`{schema, started_at, git_head, mode, from, only, dry_run, stages:[{seq, id, title, command, status, exit_code, started_at, finished_at, duration_ms}], failed_stage?}`。
- 要添加处理步骤，请在 `PASSES` 中添加一个条目（`run: [script, argv]`，按需配置 `modes` / `forwards` / `dryRun`）：三个入口点会自动保持同步；不要再次修改 `package.json` 的 `&&` 链。

## 语言区域 {#locales}

**只有一个事实来源**：`docusaurus.config.ts` 中的 `i18n.locales` / `i18n.defaultLocale`，由 `tools/lib/site-config.mjs` 中的 `resolveLocales()` 解析为 `{locales, defaultLocale}`。`config/mirror.yml` 曾经有一个没有任何脚本读取的 `locales:` 列表；该列表已被删除——不要再添加第二个列表。

所有翻译命令（包括 `derive` 链和 `verify`）接受 `--locale=<tag>`，默认使用该仓库的 `DEFAULT_TARGET_LOCALE`（权威副本为 `templates/locale-repo/tools/translate/lib/paths.mjs`，每个语言区域仓库的值不同；本仓库没有这些命令）；章节和覆盖层路径始终来自 `sectionsFor(locale)`：

- `--locale=en` → 错误：它是源语言区域（`i18n.defaultLocale`），永远不能作为翻译目标；
- `--locale=<not configured and invalid format>` → 错误，并列出可用语言区域（`en, zh-Hans`）；
- 格式正确但尚未配置的标签（例如 `ru-RU`）→ 仅允许 `--dry-run` / `--check`：探测常规路径但不写入任何内容；必须先将其添加到 `docusaurus.config.ts`，之后才能写入任何内容，否则会抛出错误；
- 对于“四项资源均无”的语言区域，`apply` / `derive` 仅返回 `files=0`，而不会写入整个站点的英文镜像作为该语言区域的覆盖层；
- `verify` 本身是只读的，因此可以探测任何格式正确的标签；没有资源的语言区域会输出 0 个文件并以 0 退出，而不会以“该语言区域尚未开始”为由报告数千个缺失项。

**derive（旧版本 → 新版本覆盖层）**：`derive.mjs` 和 `derive-all.mjs` 均接受 `--locale`；链条顺序由 `versions.json` / `derivedFrom` 决定，而非由语言区域决定。`--dry-run` 是真正的只读形式（优先于 `--apply`，在输出中报告 `apply: false`，既不写入覆盖层，也不写入 `state/translation-state.json`）：

```bash
# run these in a locale repository; this repository has no tools/translate/derive-all.mjs
node tools/translate/derive-all.mjs --dry-run --locale=ru-RU   # read-only probe, 0 files written
node tools/translate/derive-all.mjs --apply --locale=ru-RU     # enable the locale before writing
node tools/translate/derive.mjs --from=docs-7.25 --to=docs --locale=ru-RU --dry-run
```

**verify（结构断言）**：不带参数时，`node tools/translate/index.mjs verify` 仍只检查该仓库的默认语言区域，且其输出与旧版本逐字节一致；`--locale=<tag>` 检查单个语言区域；`--all-locales` 遍历 `translatableLocales()` 中**有资源**的语言区域（没有资源的会被跳过），对每个语言区域运行相同的断言并汇总结果，任一失败则以 1 退出。`--no-compile` 跳过 MDX 编译（只读探测时更快）。以下所有命令均在语言区域仓库中运行（此仓库没有 `tools/translate/index.mjs`）：

```bash
node tools/translate/index.mjs verify                       # default locale, unchanged output
node tools/translate/index.mjs verify --locale=ru-RU        # one locale; 0 files, exit 0 when no resources
node tools/translate/index.mjs verify --all-locales         # the locale repo's npm run translate:verify:all
node tools/translate/index.mjs verify --all-locales --no-compile
```

**命名约定**（仅由 `tools/translate/lib/paths.mjs` 解析；其他脚本不再拼接字符串）：

| Resource | Path | Resolver |
| --- | --- | --- |
| overlay root | `i18n/<locale>/<plugin>[/current \| /version-<v>]` | `overlayRootFor(locale, section)`, `sectionsFor(locale)` |
| glossary | `config/glossary/<locale>.yml` | `glossaryFile(locale)` |
| page patches | `config/translation-patches/<locale>/<section>/<page>.yml` | `patchDir(locale)` |
| global TM | `work/translate/tm-global.<locale>.json` | `tmFile(locale)` / `tmFileFor(locale)` |
| known translations | top-level key `<locale>` in `config/known-translations.yml` | locale repository's `apply-known-translations.mjs --locale=<tag>` (no such script here) |
| llms.txt | `build/llms.txt` (source locale), `build/<locale>/…`; the full `llms-full.txt` is written by the plugin in the same directories per locale/version (`build/llms-full.txt`, `build/<locale>/llms-full.txt`, `build/docs/<v>/llms-full.txt`) | `tools/build/llms.mjs` walks `resolveLocales()`; full-text files are kept by `build:slim`, and only versioned copies not referenced by any `llms.txt` may be deleted (reported by default) |

Section-to-plugin mapping: `docs` / `docs-<version>` →
`docusaurus-plugin-content-docs` (with a `current` or `version-<v>` slot);
`hardware` → `docusaurus-plugin-content-docs-hardware` (with `current`);
`blog` / `changelog` → `docusaurus-plugin-content-blog` / `-blog-changelog` (no
slot; the blog plugin is not versioned).

**What adding a locale requires now**:

> This section describes operations inside the locale repository. This
> repository no longer hand-writes these configurations: for a new locale, use
> `npm run locale:add` to scaffold the entire locale repository from
> `templates/locale-repo/` (register `locales.json`, replace placeholders); see
> `templates/README.md`. The translate commands below all run in the locale
> repository; this repository's `package.json` has no corresponding scripts.

1. Add the tag to `i18n.locales` in `docusaurus.config.ts` and add label / htmlLang
   in `localeConfigs` — the only code location that must change;
2. create `config/glossary/<locale>.yml` (`terms: []` is enough at first): it
   marks "this locale has started" and keeps `apply` from being a no-op;
3. create `config/translation-patches/<locale>/` only if page-level exceptions
   are needed (not read when absent);
4. run in order (in the locale repository): `node tools/translate/harvest.mjs`
   (recycle the existing overlay; 0 for a new locale) →
   `node tools/translate/index.mjs apply --adopt --locale=<tag>` (generate the
   overlay from TM / model memory) →
   `node tools/translate/index.mjs translate --locale=<tag>` (the only step that
   calls the model);
5. for old → new version derivation:
   `node tools/translate/derive-all.mjs --apply --locale=<tag>` (confirm with
   `--dry-run` first; writing requires the locale to be enabled);
6. verify: `node tools/translate/index.mjs verify --locale=<tag>`, or the locale
   repository's `npm run translate:verify:all` to check every locale with
   resources in one run;
7. add UI copy: the `MANUAL` table in `generate-ui.mjs` and the navbar/footer
   strings are currently Chinese and need a version per new locale; likewise
   `INDEX_TEXT` in `tools/build/llms.mjs` (falls back to English, so a missing
   translation does not fail the build).

## Where the data comes from (files are the contract)

| File | Content | Written by | Read by |
| --- | --- | --- | --- |
| `upstream/<v>/manifest.json` | Page list, hashes, titles/labels/positions, `corpus_etag` (ETag of `llms-full.txt`, backfilled by the next full fetch when an older manifest lacks it) | `fetch-upstream`, `apply-doc-metadata`, `apply-navigation-labels` | materialize, translate |
| `upstream/<v>/structure/pages/*.json` | Rendered table structure (including `<colgroup>` slots) | `cache-structure` | materialize |
| `data/manifests/docs-<v>-{sidebar,nav,metadata}.json` | Official navigation, pagination, descriptions, labels | `crawl-nav`, `extract-doc-metadata` | sidebars, materialize |
| `data/manifests/docs-<v>-{mermaid,inline-colors}.json` | Diagram sources, enumerated value colours | `capture-mermaid`, `capture-inline-colors` | materialize, translate |
| `data/manifests/hardware-pdf.json` | Real PDF URLs (exports lose hashes) | `capture-pdf-links` | `sync-pdfs` |
| `work/translate/{model,comment,table}-memory.json` | Translation memory (blocks / comments / table rows / CLI rows) | `translate`, `harvest`, `tables`, `cli-tables` | `apply`, `derive` |
| `config/*.yml` | Glossary, preserve-English, label policies, CLI header dictionary | humans | each stage |

## Invariants (where the assertions are)

| Promise | Assertion |
| --- | --- |
| Translated structure matches English (fences/comments/images/front matter/empty overlays) | locale repository's `translate verify` (no such assertion here) |
| Suspicious RouterOS share in uncoloured fences ≤5% | `verify:fences` (`tools/verify/fence-coverage.mjs --strict`) |
| No English prose left in tables, no leftover headers, no `arg/typ` drift | `verify:tables`, `verify:cli` |
| Chinese pages do not reuse English sidebar labels; hardware categories in Chinese, model names in English; PDFs have local files | `verify:labels` |
| Sidebars agree with the navigation manifest | `verify:sidebar` |
| Every `/img/<hash>` has a blob after materialize (exit 1 and list files/references if missing); `./img/<name>` / `/assets/images/...` are counted only, not failed (cold-start copies are fetched by assets and addressed by address-images) | `verify:addressing-ready` (`tools/verify/addressing-ready.mjs`, hub-only), after `materialize` and before `assets` in sync; after build in `pages.yml`; chained into `npm run verify` |
| `static/img` does not accumulate unreferenced files; every referenced `/img/<name>` exists | `verify:orphan-assets` |
| No per-locale asset copies, no double-hash PDF names, every referenced asset exists in the artifact (requires `build/`, and **must run after `build:slim`**) | `verify:assets` (second stage of `npm run verify:deploy`) |
| Every resource-type root-absolute reference in the artifact is under baseUrl (`<Img>` never misses the prefix, requires `build/`) | `verify:base-url` |
| Every on-site absolute link in each `llms.txt` (two locales + version directories) points at an existing artifact file, including `llms-full.txt` (requires `build/`, and **must run after `build:slim`**) | `verify:llms` (`tools/verify/llms-links.mjs`) |
| Pages are actually correct in the browser (29 items, including persistence of a manually chosen locale) | `browser-check` |
| Lock matches `package.json`, and every `optionalDependencies` declaration has a lock entry (7 pagefind platform packages) | `lock:check` (`tools/verify/lock-integrity.mjs`), before `npm ci`; read-only, never repairs the lock |
| A cold repository can be imported and `sync --update` follows first-install (`21 + 5 × archivedVersions().length` stages, currently 31; each archived version has `fetch-archive-<v>` / `cache-archive-<v>` before install and `restore-archive-<v>` / `capture-mermaid-archive-<v>` / `capture-inline-colors-archive-<v>` after materialize, with `materialize-final` appended; `verify-addressing` between materialize and assets; no report-routes/snapshot-version, install-version kept, materialize argv `['--all','--write']`); probe fails open with exit 10 | `verify:cold-start` (`tools/verify/cold-start.mjs`), before any call to sync; the null assertion SKIPs when the manifest exists, and archived materialisation artifacts SKIP until re-run |
| Rendered-structure caches, table-cell `<ul>` and `pagination_prev: null` exist for every archived version (7.24/7.25 fidelity regression) | `verify:archive-fidelity` (`tools/verify/archive-fidelity.mjs`, hub-only), chained into `npm run verify` and after build in `pages.yml`; read-only, no network, prints counts per version, exit 1 on missing items |

Four of these are hub-only structural gates, also chained into `npm run verify`:
the image-addressing prerequisite prevents "materialize drops `/img/<hash>` and we
only find out 54 minutes later when assets run"; two others prevent "`npm ci`
succeeded but a platform package entry is missing" and "the cold-start stage list
silently regressed"; the last turns archive artifact fidelity into an executable
assertion instead of a comment. See
[CI.md](CI.md#structural-gates-lock-integrity-and-cold-start-contract).

## Steps for adding a rule

1. **Data**: if it can live in configuration, put it in `config/`; if it can live
   in a manifest, put it in `data/manifests/`;
2. **stage**: add it to the stage list in `lib/update.mjs` (sync side) or to
   `PASSES` in the locale repository's `pipeline/translate-stages.mjs`
   (translation side);
3. **assertion**: add one under `tools/verify/` and wire it into `pages.yml` /
   `sync.yml` and the `npm run verify` entry point;
4. if any of the three is missing, it is only a one-off script in `tools/` and
   the work is not complete.

## One-off scripts

Some historical scripts remain under `tools/` (`restore-table-structure`,
`apply-sidebar-order`, `backfill-*`). They do not participate in CI and are not
guaranteed to be repeatable; to reuse one, first move its logic into the stages
and assertions above.

- A provenance backfill script adds the three front matter keys `translated_at` /
  `translation_provider` / `translation_model` to existing overlays: body text
  and existing keys are untouched, `translated_at` is the file's last commit
  time (falling back to the 7.26 fetch time when there is no history), `--check`
  only reports by default and `--write` is required to persist. It is not in this
  repository (`tools/translate/` no longer has the file), only in the locale
  toolchain: `templates/locale-repo/tools/translate/backfill-provenance.mjs`.

## Deliberate deviations from the official site

These are the places where the mirror intentionally behaves differently from
`manual.mikrotik.com`. They are written down because they look like bugs and the
next person might "fix" them.

- **`/docs/` and `/zh-Hans/docs/` use a client-side redirect; the official site
  returns 403.** The official docs use an index page with `slug: /` for
  `/docs/`; after `90c8473a` deleted that page (merging its content into
  `introduction.md`), the docs plugin only generates `/docs/<slug>` and no
  longer has a route for `/docs/` itself. But automatic language switching sends
  Chinese visitors to `/zh-Hans/docs/`, and the homepage redirect, old links and
  search all point back to `/docs/`, so it cannot 404 here.
  `src/pages/docs/index.tsx` therefore adds a `Redirect`: `/docs/` →
  `/docs/introduction`, `/zh-Hans/docs/` → `/zh-Hans/docs/introduction` (the
  language prefix is taken from the current path, not hardcoded `/zh-Hans`).
  The official `/docs/` returns 403 while we return a redirect — an intentional
  deviation.
