# MikroTik RouterOS 手册——简体中文（zh-Hans）

本仓库构建**一个站点：位于 <https://newwlfz.github.io/mikrotik_manual_zh_hans/> 的 `zh-Hans` 站点**。

本仓库不包含英文内容。中心仓库 [`newwlfz/mikrotik_manual_i18n`](https://github.com/newwlfz/mikrotik_manual_i18n) 镜像 <https://manual.mikrotik.com/>，对其进行校正，发布到这里，并维护语言注册表。本仓库将该内容转换为 `简体中文`，并基于转换结果构建站点。

仓库 <https://github.com/newwlfz/mikrotik_manual_zh_hans> · 站点 <https://newwlfz.github.io/mikrotik_manual_zh_hans/> · 中心仓库 <https://github.com/newwlfz/mikrotik_manual_i18n>。

## 本仓库负责的内容

| 所有者 | 内容 | 位置 |
| --- | --- | --- |
| **本仓库** | 译文本身——`简体中文` 措辞的唯一副本 | `i18n/zh-Hans/**`（已提交，由翻译链生成） |
| **本仓库** | 翻译策略：风格配置、术语表、审校补丁、保持英文的块列表 | `config/locale-profiles/zh-Hans.md`、`config/glossary/`、`config/translation-patches/`、`config/english-only-blocks.yml` |
| **本仓库** | 翻译进度：批次日志、块索引和翻译记忆 | `work/translate/*.json`、`state/translation-state.json` |
| **本仓库** | 站点外壳：页面、组件、样式和 Docusaurus 配置 | `src/`、`tools/`、`docusaurus.config.ts` |
| **本仓库** | 本 README 和 `TRANSLATION.md` | `README.md`、`TRANSLATION.md` |
| 中心仓库 `newwlfz/mikrotik_manual_i18n` | 英文源内容及基于它构建的导航：`docs/`、`versioned_docs/`、`hardware/`、`blog/`、`changelog/`、`sidebars*.ts`、`versioned_sidebars/`、`versions.json` | **由中心仓库推送至此**——在本仓库中为只读 |
| 中心仓库 `newwlfz/mikrotik_manual_i18n` | `locales.json`，每个站点都会读取的语言注册表 | **由中心仓库推送至此**——请勿编辑 |
| 中心仓库 `newwlfz/mikrotik_manual_i18n` | 图片、PDF 和视频（`static/`） | **不在此处存储**；构建时从中心仓库引用 |

中心仓库每次发布都会整体替换已发布的目录树，因此对其中的手动编辑会在无警告的情况下丢失。`README.md` 和 `TRANSLATION.md` 有意排除在该同步之外：它们是本仓库自己的文档。

## 如何修改措辞

| 要修改的内容 | 编辑 | 效果 |
| --- | --- | --- |
| 已翻译的句子或标题 | 在拉取请求中直接编辑 `i18n/zh-Hans/**` | 会保留到英文块发生变化；随后翻译链会重新翻译该块 |
| 整个手册中使用的术语 | `config/glossary/zh-Hans.yml` | 仅适用于*新*翻译输出 |
| 写作风格（语域、标点、首选术语） | `config/locale-profiles/zh-Hans.md` | 仅适用于*新*翻译输出 |
| 模型反复出错的句子 | `config/translation-patches/` | 每次重新构建后重新应用 |
| 必须保持英文的内容（产品名、CLI 名称） | `config/english-only-blocks.yml` | 从翻译和未翻译标题检查中排除 |

编辑 `i18n/` 不会触及英文源，也不会更改其他仓库。现有措辞会保持已提交的状态，直到你编辑它，或它来源的英文块发生变化。

## 翻译如何运行

一切都在 GitHub Actions 中运行。翻译本站点不需要本地检出、模型密钥或构建。

`.github/workflows/pages.yml` 会在每次推送、每个 `content-fanout` 事件，或带时间预算的手动触发时运行一个批次。批次会向已配置的 OpenAI 兼容端点请求仍待处理的块，写入覆盖层，将进度提交到 `main`，并以递增的退避自行串联下一批次。每日运行的 `kick.yml` 会在没有链运行时启动一条链。

站点**仅当没有待处理内容且发布门禁通过时**才会构建和部署。失败或被限流的批次会提交已翻译的内容，并让上一次部署保持在线；下一批次会从停止处继续。被限流的链在两轮没有进展后停止，并打印下一次尝试的时间。

`README.md` 以相同方式本地化：第一个成功批次会翻译本文档一次，将源哈希记录到 `state/readme-translate.json`，并在英文文本变化前跳过它。

## 必需配置

在 *Settings → Secrets and variables → Actions* 中设置以下内容；它们永远不会被提交，也永远不会出现在 `locales.json` 中：

| 类型 | 名称 | 用途 |
| --- | --- | --- |
| Actions 变量 | `LLM_BASE_URL` | OpenAI 兼容端点 |
| Actions 变量 | `LLM_MODEL` | 模型名称 |
| Actions 密钥 | `LLM_API_KEY` | API 密钥 |

缺少这些配置时，translate 任务会在预检请求中失败，且不会发布任何内容——站点会保留上一次成功部署。

站点自身的地址来自 `pages.yml`；配置中没有任何硬编码：

| 变量 | 值 | 含义 |
| --- | --- | --- |
| `SITE_LOCALE` | `zh-Hans` | 本次构建生成的唯一语言区域 |
| `SITE_URL` | `https://newwlfz.github.io` | 本站点的源，用于 `canonical` 和 `hreflang` |
| `BASE_URL` | `/mikrotik_manual_zh_hans/` | 本站点的路径前缀 |
| `ASSET_ORIGIN` | `https://newwlfz.github.io/mikrotik_manual_i18n` | 共享资源来源（中心仓库的基础地址，末尾不带斜杠） |

其他语言区域的地址位于 `locales.json` 中；请勿将它们复制到本仓库。`LOCALE_ZH_URL` / `_BASE_URL` 仅用于本地预览。

## 在本地预览站点（可选）

翻译不需要此项。预览构建则需要，并且需要 Node `>= 20` 以及中心仓库发布的内容：

```bash
npm ci
npm run start          # dev server on the site's BASE_URL
npm run build          # production build (CLI model, Docusaurus, Pagefind)
npm run verify:deploy  # what pages.yml runs before uploading
```

覆盖层目录树 `i18n/zh-Hans/` 已提交，因此本地构建显示的内容与最后一批次生成的完全一致。

## 报告错误翻译

请在本仓库提交 issue，并附上页面 URL、原句以及应有表述。如果问题是系统性的（术语、语域、标点规则），请说明——这类问题应归入术语表或风格配置，并会针对所有后续输出修复，而不仅是该页面。

内容错误（错误的命令、缺失的段落、英文文本中的失效链接）属于中心仓库，而非本仓库：本仓库只负责翻译。

## 故障排除

| 现象 | 原因 | 处理方法 |
| --- | --- | --- |
| `translate` 任务在预检阶段停止 | 缺少 `LLM_*` 配置或被拒绝，或端点被限流 | 检查 *Settings → Secrets and variables → Actions*；等待提供方的配额窗口，然后触发工作流 |
| `Translate one batch` 被跳过 | 由 `content-fanout` 或手动触发启动的链仍在运行 | 无需操作；正在运行的链会继续 |
| `Verify content roots` 失败 | 中心仓库尚未发布到本仓库 | 请中心仓库维护者运行发布任务；站点保持不变 |
| `translate:verify` 失败 | 覆盖层与其英文源不匹配（代码围栏、标题、链接、图片或 MDX 结构） | 查看报告的文件；损坏的覆盖层是模型的输出，通常通过 `config/translation-patches/` 修复 |
| 构建成功但页面仍为英文 | 该块位于待处理队列中 | 它会在后续批次中翻译；`npm run translate:pending` 会报告剩余数量 |
| `state/readme-translate.json` 与 `README.md` 不同 | 有人在 README 翻译后编辑了它 | 下一批次会重新翻译它，或删除状态文件以强制重新运行 |

每次运行都会写入任务摘要，包含批次计数器（已翻译、待处理、限流状态）。工作流日志位于 *Actions → Translate, build and deploy* 下。

## 延伸阅读

- [`TRANSLATION.md`](TRANSLATION.md) ——本仓库的翻译流水线、块模型和审校工作流。
- [`tools/README.md`](tools/README.md) ——`tools/` 下每个脚本的作用。
- 中心仓库 `newwlfz/mikrotik_manual_i18n` ——英文源、同步任务和语言注册表。
- <https://newwlfz.github.io/mikrotik_manual_zh_hans/> ——已部署的站点。

## 许可与署名

手册文本是 MikroTik 的文档，镜像自 <https://manual.mikrotik.com/>；RouterOS、MikroTik、WinBox、WebFig 和 CAPsMAN 是 MikroTik SIA 的商标。本仓库是非官方镜像：`简体中文` 措辞是由贡献者审校的机器翻译，英文页面仍为权威版本。
