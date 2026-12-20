---

translated_at: "2026-12-20T04:52:19.223Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# 交接文档（HANDOFF） {#handover-document-handoff}

> **状态：翻译工具链已迁移至语言区域仓库。** 本枢纽仓库（`repo_en`）仅发布英文内容：`translate:*`、`verify:llm` 和 `pipeline:translate` 已从 `package.json` 中移除，枢纽仓库中也已不再使用 `harvest` / `derive` / `apply-known-translations`。该工具链的权威副本位于 `templates/locale-repo/tools/`，并在语言区域仓库（`repo_zh_hans`、`repo_zh_hant`）中运行。本文件作为历史交接快照保留：若下文的某条命令已不在 `package.json` 中，请在语言区域仓库中运行它，并将 `package.json` 视为当前命令集合的权威依据。

> **本仓库已于 2026-11-14 拆分为英文站点仓库。** 下文是在基线仍为单一双语（中文/英文）仓库时冻结的交接快照，仅作历史参考保留——其中的 `i18n/`、`build/zh-Hans/`、双语构建耗时、`state/translation-state.json` 等均不属于本仓库。当前参考文档为 [`README.md`](../README.md)：本仓库仅构建 `en`（`SITE_LOCALE=en`），中文站点是独立仓库，且本仓库仅提供跨站语言入口（`LOCALE_ZH_URL` / `LOCALE_ZH_BASE_URL`）。若数字或命令与 `README.md` 冲突，以 `README.md` 为准。

> 这是为“下一次接手的会话”准备的状态说明。下文所有数字均于 2026-11-12 在本地测得，验证命令见 §2 和 §6；若数字不符，请先查明原因再修改本文件。

## 1. 一句话概括 {#1-in-one-sentence}

一个 `manual.mikrotik.com`（MikroTik RouterOS 官方手册）的中英文镜像站点：基于 Docusaurus 3.10.1 的静态站点，包含当前版本 **7.26** 以及归档的 **7.25 / 7.24** 版本树，英文为抓取的原始正文，`i18n/zh-Hans/` 为完整的中文覆盖层；`docs/`、`versioned_docs/`、`i18n/`、`sidebars.ts` 和 `versioned_sidebars/` 均为流水线输出，绝不手动编辑。**当前状态：本地调试已完成，断言和构建全部通过；所有更改均在本地 `main` 中，领先 `origin/main` 21 个提交（本文档首版提交后为 20 个），尚未推送。**

## 2. 当前数据 {#2-current-numbers}

| 项目 | 值 | 验证命令（在 `repo/` 中运行） |
| --- | --- | --- |
| 当前版本 | `7.26` | `cat data/manifests/current-version.json` |
| 归档版本 | `7.25`, `7.24` | `cat versions.json` |
| `docs/` 中的页面数 | 1484 | `find docs -name '*.md' \| wc -l` |
| `versioned_docs/version-7.25` 中的页面数 | 1427 | `find versioned_docs/version-7.25 -name '*.md' \| wc -l` |
| `versioned_docs/version-7.24` 中的页面数 | 1420 | 同上，仅修改版本号 |
| `hardware/` / `blog/` / `changelog/` 中的页面数 | 旧 HEAD 快照 250 / 6 / 108；现为抓取输出——如需实测数量，请使用 `data/manifests/{hardware,blog,changelog}.json` 中的 `pages.length`（官方索引：hardware 256，changelog 截至 2026-11-17） | `node -e "for (const s of ['hardware','blog','changelog']) console.log(s, require('./data/manifests/'+s+'.json').pages.length)"` |
| 语言区域 | `en`（默认）+ `zh-Hans`，共 2 个 | `node -e "import('./tools/lib/site-config.mjs').then(m=>console.log(m.resolveLocales()))"` |
| `i18n/` 已翻译页面数 | 4695 = docs 4331 + hardware 250 + blog 6 + changelog 108 | `find i18n -name '*.md' \| wc -l` |
| `static/img` | 1695 个文件，95.18 MiB（99,801,808 字节） | `ls static/img \| wc -l`, `du -sb static/img` |
| `.git` | 约 172 MiB（pack 159.11 MiB + 约 13.1 MiB 松散对象；松散对象随提交数量变化） | `git count-objects -vH` |
| 构建（6 GiB 堆） | 645 秒（10 分 45 秒），生成 12,168 个 HTML 文件；构建后 `build/` 为 1.6G（一份 zh-Hans 副本 768M；精简后 1.2G） | `time npm run build:lowmem` |
| `build:slim` | 11 秒：重写了 6,085 个文件中的 40,268 个 URL，删除了 1,504 个未引用的 blob（89,423,327 B）和 6 份 `llms-full.txt`（31,022,711 B）；结果为 47,901 个文件 / 1,110,747,914 字节（约 1.03 GiB，`du -sh` 为 1.2G） | `npm run build:slim` JSON 输出，`find build -type f \| wc -l` |
| 领先远程 | 21 个提交（`main` → `origin/main`；本文档首版后为 20 个） | `git rev-list --count origin/main..HEAD` |
| 工作树 | 提交后干净（本次提交仅更改了本文档；上一次提交 = 本文档首版 + `reports/SESSION-PROMPT.md` 中的替换横幅） | `git status --short` |

645 秒是在 4 核 / 15 GiB / 无交换空间的机器上运行 `npm run build:lowmem`（6 GiB 堆）的实际耗时，涵盖 `cli:build` → Docusaurus（两个语言环境、三个版本）→ Pagefind → `llms.mjs`；`build:slim` 还会再增加 11 秒，五个 `verify:deploy` 步骤合计约 25 秒（`llms` 链接扫描 0.4 秒；本次重跑为 23 秒）。不同机器上的数值差异很大——计时仅可作为数量级参考。

## 3. 目录和事实来源 {#3-directories-and-sources-of-truth}

| 路径 | 内容 | 由谁写入 / 是否可手动编辑？ |
| --- | --- | --- |
| `upstream/<version>/` | 官方快照：`manifest.json`（页面列表 / 哈希 / 标题 / 标签）、`structure/pages/*.json`（渲染后的表格结构，包括 `<colgroup>` 槽位） | 由 `fetch-upstream`、`cache-structure` 写入；**只读**，切勿手动编辑 |
| `corrections/` | 人工修正层：`global.yml`（链接策略、表格恢复、注释风格）+ `pages/<section>/<version>/<page>.yml`（每个文件都必须声明 `source_sha256`）+ `local-pages/`（镜像自有页面） | 由人工编写，由 `materialize` 读取并应用；是唯一可放置手写内容的位置 |
| `docs/`、`versioned_docs/` | 英文正文、物化输出 | 由 `materialize` 写入；切勿手动编辑 |
| `i18n/zh-Hans/` | 中文覆盖层，按插件/章节划分槽位（docs 包含 `current`、`version-7.25`、`version-7.24`） | 由 `translate` 写入；切勿手动编辑 |
| `sidebars.ts`、`versioned_sidebars/` | 侧边栏输出（当前版本 + 每个归档版本一个 JSON） | 由 `sync-sidebars` 写入（内部调用 `build-sidebars`）；切勿手动编辑 |
| `sidebars-hardware.ts` | 硬件侧边栏；其文件头声明由 `pipeline/gen_hardware_sidebar.py` 生成，该脚本不在 `tools/` 中，且**没有现有阶段会重写它** | 硬件分类结构变化时必须手动同步，否则 `verify:sidebar` 只检查文档侧 |
| `static/img/` | 站点图片的唯一来源；文件名是内容哈希（§5.2） | 由 `address-images` 写入 |
| `static/assets/` | 官方附件（PDF、rsc、ovpn……）以及抓取的独立 HTML 页面 | 由 `sync-pdfs` 等写入 |
| `data/manifests/` | 官方清单：`docs-<v>-{sidebar,nav,metadata,categories,mermaid,inline-colors}.json`、`cli-links*.json`、`current-version.json` | 由 fetch/metadata 阶段写入；`current-version.json` 是版本信息的唯一事实来源 |
| `versions.json` | 归档版本列表（Docusaurus 原生） | 由 `snapshot-version` / `install-version` 写入 |
| `state/` | 已提交的哈希状态：`sync_state.json`（源页面哈希）、`translation-state.json`（每页模式与命中计数）；`update-run.json` 被 `.gitignore` 忽略 | 由各阶段写入 |
| `work/translate/` | 翻译记忆：`model-memory.json`（块记忆）、`tm-global.zh-Hans.json`、`table-memory.json`、`comment-memory.json`、`legacy-index.json` | 由 `harvest` / `translate` 写入；位于**仓库之外**（`../work/translate/`），未提交——删除它会丢失翻译 |
| `work/`（仓库内） | 本地临时日志和 `--json` 转储，被 `.gitignore` 忽略 | 可自由写入 |
| `config/` | 人工编写的开关和词表；顶层键见下表 | 由人工写入 |
| `reports/` | 历史报告和证据；一次性报告位于 `reports/archive/` | 由人工写入 |

`config/` 文件的顶层键（2026-11-12）：

| File | Top-level keys |
| --- | --- |
| `config/mirror.yml` | `schema`, `source`, `sync`, `assets`, `site`, `translation` |
| `config/upstream.yml` | `schema`, `root`, `report_dir`, `fetch`, `structure`, `sections` |
| `config/translation.yml` | `schema`, `provider`, `model`, `glossary`, `temperature`, `segmentation`, `link_text_similarity`, `preserve`, `frontmatter_keys`, `translatable_frontmatter`, `preserve_overlays` (connection settings come from `LLM_*`, see `guides/LLM.md`) |
| `config/translation-rules.yml` | `schema`, `rules` |
| `config/known-translations.yml` | `schema`, `zh-Hans` |
| `config/cli-labels.yml` | `schema`, `headers`, `compare_versions` |
| `config/code-fence-languages.yml` | `aliases`, `prism_languages`, `path_rules`, `auto_detect` |
| `config/english-only-blocks.yml` | `prefixes` |
| `config/sidebar-labels.yml` | `schema`, `hardware` |
| `config/glossary/zh-Hans.yml` | `terms` |
| `config/translation-patches/<locale>/<section>/<page>.yml` | `replace` / `title` (page-level exceptions) |

两条“唯一事实来源”约定——不要添加第二份副本：

- **版本**：`data/manifests/current-version.json`（当前）+ `versions.json`（归档）。`config/mirror.yml` 不再列出各版本。
- **语言区域**：`docusaurus.config.ts` 中的 `i18n.locales` / `i18n.defaultLocale`，由 `tools/lib/site-config.mjs#resolveLocales()` 解析。`config/mirror.yml` 曾有一个 `locales:` 列表，但没有任何脚本读取它；该列表已被删除——不要把它加回来。

## 4. Pipeline

入口点（`guides/PIPELINE.md` 包含完整约定；`translate` 已移至各语言区域仓库，因此本仓库只有前四个入口点外加部署门禁）：

| Command | Purpose |
| --- | --- |
| `node tools/pipeline/sync.mjs --update` | Follow the official site: fetch → archive/install → crawl navigation → metadata → CLI cross-links → structure cache → mermaid/colours → materialize → assets → PDF → prune → sidebars → verify |
| ~~`node tools/pipeline/translate.mjs …`~~ | **No such entry point in this repository**: commands to rebuild a locale's overlay and the finishing passes exist only in the locale repository (`npm run pipeline:translate`, stage list from `templates/locale-repo/tools/pipeline/`) |
| `node tools/pipeline/build.mjs` | `cli:build` → Docusaurus → Pagefind → `llms.mjs`, with its own heap setting |
| `node tools/pipeline/verify.mjs [--browser]` | All assertions; `--browser` adds browser checks (requires `build/` + a local Chrome) |
| `node tools/pipeline/report.mjs` | Generate diffs and coverage reports under `reports/` |
| `npm run verify:deploy` | Deploy gate in a fixed order: `build:slim` → `verify:assets` → `verify:base-url` → `verify:orphan-assets` → `verify:llms` |

**阶段模型**：每个阶段为 `{id, title, run: [script, argv]}`（同步侧：`tools/sync/lib/update.mjs`；翻译侧的 translate-stages.mjs 只存在于语言区域仓库中，不在本仓库）。在语言区域仓库中，三个 `translate` 入口点是同一个 `PASSES` 的三种选取：

- `--mode=apply` → **13** 个阶段（`canonical-apply` + 12 个收尾处理，其中包括仅 apply 模式才有的 `backfill-captured-at`）；
- `--mode=derive` → **12** 个阶段（`canonical-derive` + 11 个收尾处理）；
- 默认 `--mode=both` → **31** 个阶段（`harvest` + apply 链 + derive 链 + 5 个仅在整个流水线中运行的尾部处理：`normalize-hardware-titles`、`sync-pdfs`、`address-images`、`verify-labels`、`verify-cli`）。两条链都会运行，因此同名处理会出现两次；`--from` 取**第一次**出现的位置——如需精确恢复，请使用 `--mode=derive --from=<id>`。

`--plan` 仅打印 `=== <id>: <title>` 和 `$ node …`，不写入任何内容；`--dry-run` 执行每个阶段声明的只读形式，对没有只读形式的阶段（如 `generate-ui`）则跳过并注明。日志文件为 `.work/translate-run.json`（不提交）。

**两个严格的顺序约束**：

1. 在 `materialize` 之后，必须运行 `node tools/sync/address-images.mjs --write`。物化会将图片写为相对于页面的 `./img/x.webp`，而寻址会将其折叠为 `/img/<hash>`（§5.2）。**两条链均已接入**：在 `update.mjs` 中的顺序为 `materialize` → `assets` → `pdf-links` → `pdfs` → `prune-orphans` → `address-images` → `sidebars`（`tools/sync/lib/update.mjs:119`）；语言仓库的 `translate` `both` 链在 `sync-pdfs` 之后运行同一步骤（那里是 `tools/pipeline/translate-stages.mjs:98`，此处没有该文件）；`sync.yml` 在 `prune-orphans` 步骤之后也有一行。该脚本是幂等的——对当前输出重复运行时结果为 `moved=0 deleted=0 changed=0 refs=9304`。
2. 语言仓库中 `translate` 之后的收尾处理顺序在 `PASSES` 中固定——不要手动调整（此处没有该链）：`generate-ui` → `normalize-links` → `fix-back-to-home` → `fix-asset-links` → `fix-fence-language` → `apply-known-translations`。在 `both` 模式下还需追加 `normalize-hardware-titles` → `sync-pdfs` → `address-images` → `verify-labels` → `verify-cli`。

## 5. 三项机制（本轮最大的改动） {#5-three-mechanisms-the-biggest-changes-this-round}

### 5.1 baseUrl 对称性：本地构建与在线部署使用相同前缀 {#51-baseurl-symmetry-local-builds-and-online-deploys-use-the-same-prefix}

站点部署在子路径（`baseUrl = /mikrotik_manual_i18n/`）下，而官方站点位于根路径，因此抓取到的内容中充满根绝对引用，例如 `/videos/x.mp4` 和 `/img/x.webp`。做法是让**本地构建也使用相同前缀**，从而“本地可用”和“线上可用”成为同一组产物断言：

- **单一解析入口**：`tools/lib/site-config.mjs`。它读取 `docusaurus.config.ts` 中 `const siteUrl = …` / `const baseUrl = …` 的**内联字面量**（用正则表达式解析），其中 `SITE_URL` / `BASE_URL` 优先；`remark-prefix-root-refs`、`llms.mjs`、`asset-refs`、`base-url-refs`、`orphan-assets` 和 `browser-check` 都从这里获取值，而不是各自保留回退值。**将这两个赋值提取为常量会破坏解析**——不要重构。
- 回退值为 `/mikrotik_manual_i18n/`（`docusaurus.config.ts:7`），并且 `resolveBaseUrl()` 现在返回 `{value:'/mikrotik_manual_i18n/', source:'docusaurus.config.ts'}`。
- **原始 HTML 也加上前缀**：Docusaurus 只会为 `useBaseUrl()` 和 `transformImage` 控制的内容加前缀；Markdown 中的原始 `<video src="/…">` 会按原样输出。`tools/build/remark-prefix-root-refs.mjs` 会修补 mdast：`mdxJsxFlowElement` / `mdxJsxTextElement` 的 `src`/`href`/`srcset`/`poster`、`<meta>` 的 `content`（og:image），以及 CommonMark `html` 节点；仅处理以单个斜杠开头的绝对路径——`//`、`data:` 和已位于前缀下的路径保持不变。大写组件（`<Img>`）会被跳过，因为它们自己使用 `useBaseUrl`。
- **设备根路径使用按文件白名单**：`static/assets/295239801_index2.html` 是一个捕获的 WebFig 登录页面，其 `/favicon.png` 和 `/assets/style.css` 是**路由器**上的路径，而不是镜像上的路径。此类文件通过 `tools/verify/base-url-refs.mjs` 中的 `DEFAULT_ALLOW_FILES` 按文件豁免（实测：2 个文件中允许 8 处引用），而不是按目录或按扩展名豁免。
- 断言：`npm run verify:base-url`（产物中每种资源类型的根绝对引用——`img`/`video`/`link`/`og:image` 等——都必须位于 baseUrl 下；实测 0 处越界）。

### 5.2 资源内容寻址：每张图像仅保留一份副本 {#52-asset-content-addressing-only-one-copy-of-each-image}

过去，同一张 WinBox 截图在 `docs/`、两棵 `versioned_docs/` 树以及 `i18n/` 中会有数十份字节完全相同的副本，且上游各页面的文件名各不相同。现在：

- 物理文件只有一个来源：`static/img/<sha256(bytes)[:16]>.<ext>`；引用始终使用站内绝对路径 `/img/<hash>`。文件名由内容派生，因此相同的字节在不同版本和语言间会合并为一份，Webpack 的 `assets/images/[name]-[contenthash]` 也只会生成一份。
- `node tools/sync/address-images.mjs --write` 负责合并：它会重写 Markdown 图像、指向本地图像的 Markdown 链接（`[![](../../../hub-docs/img/a.png)](img/a.png)` 缩略图），以及原始 HTML/JSX 的 `src`/`srcset`/`poster`；在删除页面本地副本之前，先将字节复制到 `static/img/`（若中途崩溃，只会多出一份副本，绝不会缺少副本）。**幂等**：再次执行 `--write` 会得到 `moved=0 rewritten=0 deleted=0`。不带 `--write` 时仅输出报告。
- `npm run build:slim` 按引用情况清理 `build/img`：Markdown 图像由 MDX 加载器 `require()`，实际从 `build/assets/images` 提供，因此 `/img/<hash>` 副本是浏览器从不加载的重复项；只有 `<Img src>`/`<img src>`（硬件页面）以及配置中的 logo/favicon 才真正请求 `/img/<name>`。因此 slim 会删除未被引用的 blob，删除 `build/<locale>/{img,assets/images,assets/files}` 中字节完全相同的各语言副本，并将 URL 重写回根路径。同样幂等；`logo.svg` 和 `favicon.svg` 受保护。
- 校验：`npm run verify:orphan-assets` 断言每个被引用的 `/img/<file>` 均存在，并报告孤立文件（仅 `--strict` 会在存在孤立文件时失败）。实测：1695 个文件 / 95.18 MiB，1695 个被引用，0 个缺失，0 个孤立。

### 5.3 翻译记忆与防护措施：覆盖层是唯一的草稿 {#53-translation-memory-and-guardrails-overlays-are-the-only-draft}

旧语料库（早期中文 `content/` 项目）**已从当前工作区中删除**；`i18n/zh-Hans/` 中当前的覆盖层是唯一的中文草稿。因此：

- 语言区域仓库的 `npm run translate:harvest`（此处没有该脚本）会在 `apply` 前按结构指纹对齐“英文块 → 覆盖层中文块”，并将这些中文块回收到该仓库的 `work/translate/model-memory.json`（不覆盖现有键；冲突单独计数）。它会输出 `harvest coverage: hardware pendingBlocks before=… after=…`，覆盖率只增不减；下降即为错误。**Harvest 必须先于 apply 执行**，否则没有记忆的页面会被重新构建为英文。
- `translate:legacy`（`import-legacy`）是历史命令（仅语言区域仓库可用）：语料库目录不存在时，`buildLegacy()` **直接抛出异常**，拒绝用空文件覆盖 `translation-memory.json`；`apply` 读取现有记忆，不使用该命令。
- **中文保留保护机制**：`apply` 重写页面后，如果中文字符数低于原文的 95%（`tools/translate/lib/cjk.mjs` 中的 `CJK_REGRESSION_RATIO = 0.95`），则视为回归：保留原覆盖层，并计入 `preserved` / `preservedCjk`，除非显式传入 `--allow-cjk-loss`。这样可以避免“改写一句话”被误报为翻译丢失。
- `--locale=<tag>` 已参数化到所有 translate 命令中（默认值为语言区域仓库 `paths.mjs` 中的 `DEFAULT_TARGET_LOCALE`）；资源路径仅由语言区域仓库的 `tools/translate/lib/paths.mjs` 解析（覆盖层根目录、术语表、页面补丁、TM 文件）。`--locale=en` 会立即报错（它是源语言区域）；格式正确但尚未配置的标签仅允许 `--dry-run`/`--check`。
- **添加语言区域的五个步骤**（`guides/PIPELINE.md#locales`）：① 在 `docusaurus.config.ts` 中配置 `i18n.locales` + `localeConfigs`；② `config/glossary/<locale>.yml`；③ 如需要，配置 `config/translation-patches/<locale>/`；④ 按顺序执行 `harvest` → `index.mjs apply --adopt --locale=<tag>` → `index.mjs translate --locale=<tag>` →（如需要）`derive-all.mjs --apply --locale=<tag>` → `index.mjs verify --locale=<tag>`（或语言区域仓库的 `npm run translate:verify:all`）；⑤ 自行提供 UI 文案（`generate-ui.mjs` 中的 `MANUAL` 表、`llms.mjs` 中的 `INDEX_TEXT`）。`derive` 链和 `verify` 都接受 `--locale`：链顺序来自 `derivedFrom`，覆盖层路径来自 `sectionsFor(locale)`。

## 6. 断言基线（实测于 2026-11-12，全部退出码为 0） {#6-assertion-baseline-measured-2026-11-12-all-exit-0}

| 命令 | 通过标准 | 本次实测 |
| --- | --- | --- |
| 语言区域仓库的 `npm run translate:verify`（此处没有该脚本） | 六棵目录树均为 0 | docs 1484/1484、7.25 1427/1427、7.24 1420/1420、hardware 250、blog 6、changelog 108；`fenceDiff`/`commentDiff`/`commentUntranslated`/`imageDiff`/`frontMatterDiff`/`emptyOverlays`/`untranslatedBlocks`=0；`mdxErrors=0 fences=9668`；`intentionalEnglish=10`（三棵 docs 树中每棵均为 10） |
| 语言区域仓库的 `npm run translate:verify:all` | 仅语言区域有资源者，全部通过 | 当前仅有 `zh-Hans`：`=== locale zh-Hans` + 与上述相同的零值；`all-locales: checked 1 (zh-Hans); failed=0`；无资源的 `ru-RU` 不会出现 |
| `npm run verify:tables` | `headers=0` | docs `rows=7201 english=995 prose=14 headers=0 pages=7`；7.25 `7382/1022/21/0/7`；7.24 `9243/1015/17/0/7` |
| `npm run verify:cli` | `english=0 attrMismatch=0` | rows 12285 / 11801 / 11748，`unpaired=0/0`，`compareVersions=1` |
| `npm run verify:labels` | `missing=0` | docs `checked=1470 missing=0`；hardware `categories=12 untranslated=0 overlays=250`；`pdfs missing=0`；`english files=4331 cjk=0` |
| `npm run verify:sidebar` | 全部 `ok` | 7.26 离线 1483 docs / 352 个分类（在线 1484 个页面）；7.25 1426（1427）；7.24 1417（1418） |
| `npm run verify:images` | `untranslated=0` | hardware `pages=250 images=408 mismatched=0` |
| `npm run verify:orphan-assets` | `missing=0`，`orphans=0` | 1695 个文件 / 95.18 MiB，1695 个已引用，0 个缺失，0 个孤立项 |
| `npm run verify:anchors` | `missing=0` | `TOTAL {anchors:2447, missing:0, upstreamMissing:31, unresolved:36}` |
| `npm run verify:links` | `defects=0` | `TOTAL {defects:0, upstreamDead:4, absoluteHtml:29, toleratedTitle:3559}` |
| `npm run test:locale` | 全部 9 项通过 | `# pass 9 / # fail 0` |
| `npm run verify:base-url` | 0 个越界项 | 12,178 个 HTML/XML，216,178 个引用，`outside baseUrl = 0`，2 个文件各允许 8 个引用 |
| `npm run verify:assets` | 三项均为 0 | `locale-prefixed=0`，`double-hash pdf=0`，`missing asset files=0` |
| `npm run verify:llms` | `missing=0`，`outsideBase=0` | 6 份 `llms.txt`（两个语言区域 ×（当前 + 7.25 + 7.24）），8,668 个站内链接全部指向现有产物，0 个越界 |
| `npm run verify:deploy` | 五个步骤全部通过 | 先执行 slim，再执行上述四项断言；没有精简后的产物时，本地使用这一个命令；`pages.yml` 在 `build:slim` 后运行同样的四项检查 |

`browser-check` (`npm run verify:ui`) needs `build/` and a local Chrome
(`../vendor/browsers/chrome-linux64/chrome`); CI does not run it — locally use
`node tools/pipeline/verify.mjs --browser`.

## 7. Known issues / unfinished items

1. **Pages 1 GB interpretation not verified**: after slim, `build/` is
   1,110,747,914 bytes (1.11 GB / ≈1.03 GiB, 47,901 files, `du -sh` shows 1.2G),
   which literally exceeds GitHub Pages' stated "1 GB published site" limit
   (both GB and GiB readings). But how Pages actually measures it (compressed?,
   counting assets twice?, HTML only?) has not been tested, so this is a risk
   note, not a conclusion.
2. **`cmr_wifi_network.webp` is a commented-out placeholder**: in
   `docs/management-tools/cmr.md` and the corresponding overlay it is wrapped in
   `{/* … */}`; the upstream snapshot
   `upstream/7.26/docs/management-tools/cmr.md` has the same comment and no real
   file. The mirror keeps the comment as-is — do not "fix" it.
3. **Upstream's own defects, not fixed locally**: 4 dead links
   (`docs/cli-reference/cmr/client.md` → `/docs/cli-reference/cmr/pair`,
   `cmr/device.md` → `/docs/cli-reference/upgrade`,
   `wired-connections/ethernet.md` → `…/arp`, etc.) and 31 missing upstream
   anchors (`#notes`, `#advertise_`, `#mlag-id`…), treated as tolerated with exit
   0 (`verify:links`'s `upstreamDead=4`, `verify:anchors`'s `upstreamMissing=31`).
   `reports/upstream-issues.md` records content-type upstream defects (its §10 is
   the `cmr_wifi_network.webp` 404), not those two counter groups.
4. **`STRICT_LINKS` only takes effect in the Docusaurus config**: there is no
   reader under `tools/` (`grep -rn STRICT_LINKS tools/` is empty), but
   `docusaurus.config.ts:132/138/141` connects it to `onBrokenLinks` /
   `onBrokenMarkdownLinks` / `onBrokenMarkdownImages` (`warn` → `throw` when
   `true`). The claim in `README.md` / `ARCHITECTURE.md` that
   "`STRICT_LINKS=true npm run build` passes" was not re-run this round and is
   treated as unverified.
5. **`address-images` is wired into stages/CI** (see §4): in
   `tools/sync/lib/update.mjs` after `prune-orphans` and before `sidebars`; the
   `POST` section of `tools/pipeline/translate-stages.mjs` in the locale
   repository after `sync-pdfs`; and `.github/workflows/sync.yml` after the
   `prune-orphans` step. For a manual extra run use
   `node tools/sync/address-images.mjs --write`.
6. **2932 page-relative image references do not resolve**: 2929 are in
   `upstream/` snapshots (materialisation inputs, not part of the static/img
   decision), 2 are the `cmr` commented-out placeholders (one in `docs/`, one in
   `i18n/`), and 1 is a device-side relative path in
   `static/assets/295239801_index2.html` (that file is only in `verify:base-url`'s
   whitelist and unrelated to `static/img`). `verify:orphan-assets` only reports
   them.
8. **Historical reports in `reports/`**: completed one-off reports are in
   `reports/archive/` (archiving criteria in `reports/archive/README.md`); most
   top-level files are script output paths that get rewritten — do not read them
   as historical snapshots. The bodies of `reports/SESSION-PROMPT.md` (marked as
   superseded by this document) and `reports/NEXT-SESSION.md` (marked
   "outdated") are old forensic material, not a description of the current
   state.

## 8. Environment pitfalls

- **Heap**: this machine has 15 GiB RAM / 4 cores / **no swap**.
  `npm run build` has `--max-old-space-size=10240` injected by
  `tools/build/index.mjs` (`BUILD_HEAP_MB` can override it); a 10 GiB heap leaves
  too little margin for the system and Webpack (in this workspace it gets OOM
  killed); **always use `npm run build:lowmem` locally** (`BUILD_HEAP_MB=6144`,
  measured 645 seconds — see §2). The four CI workflows still use 10240 because
  their machines have more memory.
- **Background jobs get reclaimed**: a build takes over 10 minutes, so do not
  leave the whole command in the foreground; use a background job + a log file
  (e.g. `work/build-timed.log`) and read the log when it finishes.
- **Each bash call has its own `/tmp`**: commands run inside `bwrap --tmpfs
  /tmp`; files shared across commands must live in the workspace (`work/`),
  because files written to `/tmp` are gone on the next call.
- **Host processes are invisible**: the sandbox uses `--unshare-pid`, so `ps` /
  `dmesg` only show the current command; use job status to decide whether a
  build is still running, not `ps | grep docusaurus`.
- **Leftover `.git/*.lock`**: an abnormal exit leaves `index.lock` and `git
  status` fails immediately; make sure no git process is running before
  deleting it, and do not `git reset`.
- **`build:slim` is idempotent**: repeat runs only give
  `rewrittenOccurrences=0 prunedImgFiles=0`; but the **order is fixed** — `slim`
  must precede `verify:assets`, otherwise the (real but fixable) "locale prefixes
  remain in the artifact" error appears.
- **Only one build at a time**: two builds delete each other's `build/`;
  `build/` not existing during compilation is normal (Docusaurus writes it last).
- **`node_modules` is about 9.4 GB after `npm ci`**: check here first when disk
  space is tight.

## 9. Common commands (one per line)

```bash
npm ci                                                  # dependencies (~9.4 GB)
npm run build:lowmem                                    # local build: CLI → Docusaurus → Pagefind → llms (6 GiB heap)
npm run build                                           # same with the default 10 GiB heap (CI; OOM locally, see §8)
npm run serve                                           # local static server (after a build)
npm run verify:deploy                                   # deploy gate: slim → assets → base-url → orphan-assets → llms (recommended)
# translation commands have moved out of this repository: translate:verify / translate:verify:all / translate:harvest /
# translate:plan / translate:apply / translate:derive / pipeline:translate /
# translate:selftest all run in the locale repositories (repo_zh_hans, repo_zh_hant); the authoritative copy
# is templates/locale-repo/tools/; see the locale repo's package.json and templates/README.md for the command list.
npm run verify:tables                                   # tables: no leftover headers, English prose within budget
npm run verify:cli                                      # CLI tables: 0 English rows, no arg/typ drift
npm run verify:labels                                   # labels: Chinese pages do not reuse English sidebars, PDFs exist locally
npm run verify:sidebar                                  # sidebars agree with the navigation manifest (offline + online)
npm run verify:images                                   # hardware component images align
npm run verify:anchors                                  # anchors: on-site missing=0
npm run verify:links                                    # links: defects=0 (upstream dead links are only reported)
npm run verify:orphan-assets                            # static/img references complete + orphan report
npm run test:locale                                     # locale path logic unit test (9 items)
npm run verify:base-url                                 # all resource-type root-absolute references are under baseUrl
npm run sync -- --check                                 # only check whether the official site changed
npm run sync -- --update                                # follow the official site (stage list in tools/sync/lib/update.mjs)
npm run sync -- --update --dry-run                      # rehearse the whole flow
node tools/sync/address-images.mjs --write               # collapse images to static/img/<hash> (wired into stages; use this for a manual extra run)
npm run build:slim                                      # only slim (deploy shape), idempotent
node tools/pipeline/verify.mjs --browser                # all assertions + browser checks (requires build/ and a local Chrome)
npm run version:sidebars:all                            # rebuild all sidebars
node tools/sync/sync-pdfs.mjs --apply                   # rewrite overlay PDF links and cache attachments
```

## 10. Related documents

- `guides/PIPELINE.md` — the pipeline contract (entry points, stage list, locales,
  data contract, deliberate deviations from the official site; the `translate`
  entry point has moved to the locale repositories); read this first.
- `guides/CI.md` — the workflows, deploy gate, and the two steps for enabling
  automatic updates.
- `ARCHITECTURE.md` — site structure, plugin routes, build and artifacts.
- `TRANSLATION.md` — translation phases, rule ledger, and which layer a fix
  belongs to.
- `tools/README.md` — directory-level notes and the "acceptance baseline".
- `reports/` — historical evidence; `reports/SESSION-PROMPT.md` has been
  superseded by this document.
