---

translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# 仓库 README {#repository-readme}

本文件**不是** hub 自身的 README，也**不是**某个语言仓库 README 的来源。

- hub 的 README 位于仓库根目录，是 [`README.md`](../README.md)。
- 每个语言仓库会本地化**它自己的**根目录 `README.md`；这个根 `README.md` 由脚手架根据 `templates/locale-repo/README.md` 渲染生成，其中包含语言标识、该仓库负责维护的内容、翻译的运行方式。`tools/translate/readme.mjs` 会就地翻译该文件；它不会从 `hub-docs/` 读取任何内容。

保留本文件，只是为了让已发布的 `hub-docs/` 目录结构能够自我说明；站点中不会链接它，它也没有自身内容。
