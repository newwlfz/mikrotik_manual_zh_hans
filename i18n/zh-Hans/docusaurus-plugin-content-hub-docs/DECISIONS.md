---

translated_at: "2026-12-20T04:20:40.253Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# 决策 {#decisions}

多站点镜像的已采纳决策，包含每项决策的推理依据及其带来的后果。“已采纳”表示本仓库中的实现遵循该决策；更改其中任何一项都属于有意的架构变更，而非微调。

范围：英文主站（`newwlfz/mikrotik_manual_i18n`）、各语言站点（目前为 `newwlfz/mikrotik_manual_zh_hans`），以及为其提供内容的内容与翻译流水线。相关机制请参阅 [`ARCHITECTURE-MULTISITE.md`](ARCHITECTURE-MULTISITE.md)，工作流请参阅 [`CI.md`](CI.md)。

## D1. 保留每一个文档版本 {#d1-keep-every-documentation-version}

**决策。** 镜像在各自站点中保留所有已归档的 RouterOS 文档版本（目前为 7.24、7.25 和当前发行版本）。存储空间压力通过消除重复和共享资源来解决，绝不以删除版本的方式处理。

**背景。** 官方站点提供带版本号的文档；静默丢弃版本的镜像不能算作镜像。Pages 产物较大（含共享资源约为 1.1 GiB），但未超过 10 GiB 的产物上限。

**Consequences.**

- 如果某次部署确实触及已发布站点的硬性限制，回退顺序为：共享资源（已完成）→ 将各语言拆分为独立站点（已完成）→ 只有在此之后才重新考虑版本取舍，并将其作为产品决策记录于此。
- 版本路由由数据驱动（`data/manifests/current-version.json`、`versions.json`），因此新增版本只需运行一次流水线，而无需修改代码。
- 每个语言仓库提供相同的版本集合；翻译按版本叠加。

## D2. 每种语言一个仓库 {#d2-one-repository-per-language}

**决策。** 每个语言区域都有各自的仓库，并有各自的构建和部署（`locales.json` → `repo`）。英文 hub 是默认语言区域的仓库。

**背景。** 单仓库双语构建会将静态资源重复复制到 `build/<locale>/`，为所有语言生成单个部署产物，并将英文源与属于不同维护者、不同发布节奏的翻译覆盖层混在一起。此外，一个损坏的语言区域还会阻塞另一个语言区域的部署。

**Consequences.**

- `build/<locale>/` 不再存在；每次构建只在其站点根目录生成一个语言区域。
- 语言切换是跨站点的：`localeConfigs.url`/`baseUrl` 是由注册表生成的绝对地址。下拉菜单和 `hreflang` 从不会假定存在同级目录。
- 某个语言站点故障不会导致 hub（或其他语言）不可用；hub 构建失败也不会阻塞内容发布。
- 共享的 `docusaurus.config.ts` 和 `tools/` 有意在每个仓库中各复制一份：构建时不依赖其他仓库的检出。它们有意一起更新——发布任务只发布内容。

## D3. 从 hub 共享资源 {#d3-share-assets-from-the-hub}

**决策。** 英文中心站点是资源主机。`static/`（图像、PDF、视频、捕获页面、CLI 数据）仅存放于此；语言站点设置 `ASSET_ORIGIN`，不发布静态目录树。

**背景。** 将约 99 MiB 的 `/img` 以及 PDF 复制到每个语言构建产物中，是构建产物大小和部署时间的主要驱动因素，而且这些副本字节完全相同。

**Consequences.**

- 中心站点的构建必须设置 `ASSET_HOST=true`，否则 `slim` 会剔除仅由翻译页面请求的 `/img`。
- 移动、重命名或更改中心站点的路径会同时破坏所有语言站点上的资源：必须在所有语言仓库的同一次变更中更新 `ASSET_ORIGIN`。未来的 CDN 只需更改 `ASSET_ORIGIN`。
- 语言站点的 `verify:deploy` 统计外部引用，而不在本地检查它们；它无法证明中心站点会提供这些资源。

## D4. 翻译记忆库是仓库状态 {#d4-translation-memory-is-repository-state}

**决定。** 翻译记忆（TM）和评论记忆是版本化产物，提交在拥有这些翻译的语言仓库中。

**背景。** 每次运行都从头重建速度慢、不确定，并且会丢失已审核的决定。随运行器一起消失的缓存会让翻译质量取决于 CI 的运气。

**Consequences.**

- 一次运行可以从已提交的记忆恢复，只翻译新增或变更的片段；审核者可以审计哪些内容被复用。
- TM 必须与翻译输出在同一次变更中更新并提交，否则下一次运行会丢失复用结果。
- 当前状态：语言仓库仍然忽略 `work/translate/`，并将该记忆描述为原型脚手架。将其移至受跟踪路径（并在 overlay 更新时一并提交）是此决定的必需实现；在此之前，该决定仅得到部分满足。

## D5. 运行可恢复 {#d5-runs-are-resumable}

**决策。** 长时间运行的流水线会记录进度，并从第一个未完成的阶段恢复；失败后不会从零重新开始。

**背景。** 同步、翻译和构建需要数十分钟；过去，后期阶段出现短暂的网络或 LLM 故障就会丢弃整个运行。

**Consequences.**

- `state/update-run.json` 是运行记录：包含阶段名称、输入以及最后失败的阶段。重新运行时会从最后一个已完成阶段之后继续。
- 每个阶段保持幂等且可独立运行，因此恢复与重新运行单个阶段是同一操作。
- 与检出内容不再匹配的运行记录（版本目标不同、输入已修改）会被作废，而不是被信任。

## D6. 部分输出绝不发布 {#d6-partial-output-is-never-published}

**决策。** 运行若产生不完整或未经验证的输出，则不会部署。部署由完整验证套件把关，而不是“构建退出码为 0”。

**背景。** Docusaurus 即使遇到页面缺失、资源损坏或覆盖层只写了一半的情况，也会照常构建站点。发布这样的站点会在无提示的情况下用更差的站点替换原本正常的站点。

**Consequences.**

- `pages.yml` 会在上传 Pages 制品之前运行 `verify:deploy`（slim → asset-refs → base-url-refs → orphan-assets → llms-links）。一旦失败，部署就会停止，上一次部署保持在线。
- 翻译流水线会为任何重建失败的页面保留上一版覆盖层，并报告该问题；绝不会写入空页面。
- 内容发布失败时，语言仓库会停留在上一次提交；语言构建失败时，上一次成功的 Pages 部署会保持在线。“没有任何变更”是安全结果。

## D7. 添加语言区域是本地且需经审查的变更 {#d7-adding-a-locale-is-a-local-reviewed-change}

**决策。** 添加语言区域（仓库、注册表条目、overlays、部署）需在开发机上完成，并像代码一样接受评审。它不是 CI 自动执行产生的副作用。`locale:add` 辅助工具（如使用）在本地运行，其输出需提交。

**背景。** 创建仓库、写入 `locales.json`、添加密钥或为 overlays 搭建脚手架的 CI 任务会产生生产环境副作用，这些副作用难以评审、难以撤销，且无法在 fork 中测试。

**Consequences.**

- 受支持的流程是：创建仓库 → 添加一个 `locales.json` 条目 → `npm run locales:check` → `npm run content:publish:dry` → `npm run content:publish -- --only=<tag>`（或让下一次推送到 `main` 时发布）。
- `npm run locales:check` 是唯一的自动化关卡；它只做校验，不会修改任何内容。
- CI 可以发布**现有的**语言区域（内容同步），但绝不可凭空创建语言区域或部署地址。过期的 `locales.json` 会直接导致明显失败。

## D8. 注册表是唯一的事实来源 {#d8-the-registry-is-the-single-source-of-truth}

**决策。** `locales.json` 是唯一的语言区域列表，也是唯一声明语言区域仓库、`baseUrl` 和绝对站点地址的位置。`docusaurus.config.ts`、`tools/lib/site-config.mjs` 和发布器均从该文件派生所有内容。

**背景。** 语言区域列表过去位于 `docusaurus.config.ts`，而部署变量位于各个工作流中；两者逐渐出现偏差，脚本还使用正则表达式解析配置。

**Consequences.**

- 添加或移动语言区域只需更改一个文件，并修改站点自身的部署变量。
- `default` 必须为 `en`；使用其他中心语言的派生仓库会有意更改此断言。
- 环境变量仍会为预览和派生仓库覆盖地址；它们属于覆盖项，并非第二个可信来源。

## D9. 模板中共用一个英文 README；语言区域 README 需翻译 {#d9-one-shared-english-readme-in-the-template-locale-readmes-are-translated}

**决定。** `templates/locale-repo/` 包含一个单一的通用英文 `README.md`，其中有 11 个占位符。`npm run locale:add` 始终将该文件展开到新仓库根目录的 `README.md`；它从不按 BCP 47 标签选择 README，模板也不包含任何特定语言的 README 文件。语言仓库自身的根 README 由该仓库的 `translate` 工作流根据本中心发布的英文 `hub-docs/` 源进行本地化（`README.md` 是该目录树的一部分）。因此，特定语言的措辞是翻译产物，而非模板内容。本中心的 README 保持英文，且不记录任何私有地址或回环主机。

**背景。** 早先的尝试在模板中保留了按标签区分的本地化 README 文件，并让 `add-locale.mjs` 按精确标签选择一个。这使共享模板携带特定语言的文案，并使脚手架的语言依赖于标签列表，违背了模板仅包含通用部分、所有语言功能均由 locale 工作流生成的规则。翻译流水线已经将本中心的英文 `README.md` / `guides/*.md` 作为 `hub-docs/` 提供，并将其翻译到 locale 覆盖层 `i18n/<locale>/docusaurus-plugin-content-hub-docs/`；本地化的根 README 由该源生成，因此不需要按标签的模板文件。

**Consequences.**

- `add-locale.mjs` 在每个文本文件中替换 11 个占位符（包括路径段），并始终将相同的英文 README 骨架写入 `README.md`。它不会打印“readme source”或“overrides”行。
- `release-skeleton.mjs` 要求 18 个脚手架项（而非 20 个）：两个覆盖断言已移除，且清单中没有 `readme` 部分。骨架仅提供这一个英文 `README.md`。
- 简体与繁体仓库中已有的本地化 README 是这些 locale 自身的产物；本决定不会改动它们。每个仓库都通过其 translate 工作流从 hub-docs 英文源重新生成根 README。
- 要更改脚手架的英文 README，请编辑 `templates/locale-repo/README.md`。要更改本地化 README，请更改英文中心源或该 locale 的翻译输入——而不是模板中按标签区分的文件。
- 中心文档使用公共地址（`https://newwlfz.github.io/...`）和共享预览服务器（`node work/serve-multi-i18n.mjs`，端口 3030，`PORT` 覆盖）；未记录任何回环地址或个人工作路径。
