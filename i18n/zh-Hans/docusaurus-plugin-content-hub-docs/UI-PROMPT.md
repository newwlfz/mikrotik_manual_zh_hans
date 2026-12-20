---

translated_at: "2026-12-20T04:52:19.223Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# 新会话提示：三项 UI 工作 {#new-session-prompt-the-three-part-ui-work}

> 复制下方整个“提示词正文”部分，并提交到新会话。

---

## 提示词正文 {#prompt-body}

你现在接手 MikroTik 手册镜像的**站点体验三项工作**。
先阅读本说明，再阅读 `guides/PIPELINE.md`，然后开始工作。

### 0. 仓库与当前状态 {#0-repository-and-current-state}

- 仓库：hub 检出目录 `newwlfz/mikrotik_manual_i18n`，分支 `main`，远程已同步至 `ed3d19c`（工作树应保持干净）
- Docusaurus 3.10.1，两个语言区域：`en`（默认）、`zh-Hans`；三个文档版本：7.26（`docs/`）、7.25、7.24
- 使用 `npm run build` 构建（`tools/build/index.mjs` 注入 10 GiB 堆内存，约需 25 分钟，**同一时间只能执行一个构建**）
- 现有校验：`node tools/pipeline/verify.mjs`（结构/表格/CLI/标签/侧边栏），加上 `--browser` 可额外执行 22 项浏览器断言
- 基本规则：绝不手工编辑 `docs/`、`versioned_docs/`、`i18n/`、`sidebars.ts`；绝不推送；报告和提交信息使用中文；每条规则都必须以“数据 + 阶段 + 断言”的形式落地

### 1. 三项功能 {#1-the-three-features}

#### A. 根据浏览器语言自动切换（无语言区域匹配时回退至英文） {#a-automatic-switch-by-browser-language-fall-back-to-english-when-there-is-no-locale-match}

- 创建 `src/clientModules/locale-detect.js`，并将其添加到 `docusaurus.config.ts` 的 `clientModules` 中
- 规则：在**首次访问**时（没有 `docusaurus_locale` cookie），读取 `navigator.languages`：
  - 如果首选语言以 `zh` 开头 → 重定向到同一路径的 `/zh-Hans` 版本；
  - 否则保持英文（不重定向）。
- 重定向后写入 cookie（有效期一年）；之后尊重用户的手动切换（Docusaurus 自身会写入 `docusaurus_locale`）。
- 必须对 SSR 安全（模块顶层不访问 `window`）、不得创建重定向循环，并且不得丢弃哈希或查询字符串。
- 已知路径形式：英文 `/docs/...`、`/hardware/...`、`/blog/...`；中文 `/zh-Hans/docs/...` 等。

#### B. 一次性首次访问同意弹窗 {#b-one-time-first-visit-consent-modal}

- create `src/theme/Root.tsx` (Docusaurus' official global wrapper point) rendering `<ConsentGate>`; put the component in `src/components/ConsentGate/index.tsx`
- three sections, with language following the current locale (use `useDocusaurusContext().i18n.currentLocale` plus i18n resources available to `src/theme/Root`, or a constant table in `src/i18n/consent.ts`):
  1. **Purpose of the site**: help non-native-English MikroTik users read the official documentation;
  2. **Scope of translation**: only natural language is translated; RouterOS UI, commands, parameters and enumerated values follow the official English;
  3. **Copyright**: documentation and trademarks belong to MikroTik; this mirror is for study purposes only and links back to the official originals.
- two buttons: **「我已了解，继续访问」** (write localStorage + cookie, dismiss) and **「前往官方文档」** (`location.href` to the official URL corresponding to the current page; fall back to `https://manual.mikrotik.com/` if it cannot be derived).
- show only once (per browser, not per language); ESC / clicking the backdrop does not dismiss it (a choice is mandatory); lock scrolling while open and focus the primary button.
- accessibility: `role="dialog"` `aria-modal="true"`, title via `aria-labelledby`, keyboard-operable buttons.

#### C. 每页底部的来源信息 {#c-source-information-at-the-bottom-of-each-page}

- swizzle `DocItem/Footer`（`src/theme/DocItem/Footer/index.tsx`；如果该名称的目录已存在，则在其内部扩展）；docs / archived versions / hardware 均为 docs 插件实例，共用该 swizzle
- blog / changelog 为 blog 插件实例，因此还需添加 `BlogPostItem/Footer` swizzle；两者共用组件 `src/components/SourceFooter/index.tsx`，因此四个页面类别使用相同的字段 / 文案 / testid
- 英文页面显示：**官方原始 URL**（front matter `source`）+ **抓取时间**（`captured_at`）
- 翻译页面额外显示：**翻译时间**、**提供商 + 模型名称**
- 数据来自 front matter，绝不通过运行时探测获取。必须向流水线添加三个字段：
  - `translated_at`：由 apply/derive 写入当前时间（带时区的 ISO 8601）
  - `translation_provider` / `translation_model`：提供商取自 `config/translation.yml` 的 `provider`；模型优先取 `LLM_MODEL`，离线且未配置时回退到 `config/translation.yml` 的 `model`
  - 编辑位置：`tools/translate/lib/apply.mjs` 和 `tools/translate/derive.mjs` 中的 front matter 组装；
  - 注意：`translate verify` 的 `frontMatterDiff` 仅比较源文件中已存在的键，因此新键不会造成误报 — 但仍请自行运行确认。
- 呈现方式：小号等宽字体、`rel="noopener"`、本地化日期（`Intl.DateTimeFormat`），在深色模式下清晰可读。

### 2. 断言（必须添加） {#2-assertions-must-be-added}

将以下断言追加到 `tools/verify/browser-check.mjs`：

1. `locale auto-switch`：在全新上下文（无 cookie）中，设置 `navigator.language='zh-CN'` 并打开 `/docs/`；最终 URL 必须以 `/zh-Hans/` 开头；语言为 `en-US` 时不得重定向；
2. `consent gate`：首次打开时出现模态框；点击“继续”后消失，刷新后不再出现；文案随区域设置变化（`/zh-Hans/` 下为中文）；
3. `source footer`：对于 docs、versioned_docs、blog、changelog 和 hardware 中的五个固定页面，**官方 URL**（`[data-testid="source-footer-source"]`）和 `<time data-testid="source-footer-captured" datetime>` 均会出现，其中 `datetime` 等于对应采集清单顶层的 `generated_at`（docs/archives 使用 `upstream/<v>/manifest.json`，三个分区使用 `data/manifests/{blog,changelog,hardware}.json`）；`/zh-Hans/` 页面还会显示翻译时间和“提供方 · 模型”。

### 3. 约束与注意事项 {#3-constraints-and-pitfalls}

- do **not** use `[...document.querySelectorAll()]` in `clientModules` (it compiles to `[].concat` and crashes the whole client); use `Array.from(...)`.
- never read `localStorage` during SSR; use the mounted pattern with `useEffect` + `useState` to avoid hydration mismatches.
- redirect with `location.replace` (do not `push` into history) and only once, on "first visit with a language mismatch".
- the modal's `z-index` must be higher than the medium-zoom overlay (`--ifm-z-index-overlay`).
- do not break the existing `DocItem/Footer` previous/next and feedback components.
- artifact check: `build/zh-Hans/.../index.html` should contain markers such as `官方原文` and `翻译时间`; check with `grep -c`.

### 4. 交付与报告 {#4-delivery-and-report}

1. 在本地提交（不要推送），运行 `git log --oneline -3`；
2. `npm run build` 的退出码和 Pagefind 页面数量；
3. `node tools/pipeline/verify.mjs --browser` 的输出（应为 25 项，即原有 22 项 + 新增 3 项）；
4. 三张截图：中文模态框、英文页脚、中文页脚；
5. 分别用一句话说明：自动切换的判定规则、cookie 名称，以及如何避免循环。

### 5. 已完成（请勿重复） {#5-already-done-do-not-redo}

- hardware model headings backfilled in English (`series` → `系列`), PDFs cached to `static/assets/files`;
- CLI reference tables localised, `verify:cli` green;
- sidebar/pagination labels backfilled, `verify:labels` green.
