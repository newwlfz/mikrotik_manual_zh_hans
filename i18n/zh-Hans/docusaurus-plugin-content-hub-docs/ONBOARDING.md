---

translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# 添加新语言：维护者操作手册 {#adding-a-new-language-maintainer-runbook}

上线新语言站点的人工检查清单：点击哪些按钮、改动哪些文件、按什么顺序操作。本文不会代为写入凭据。目标是避开两个典型错误：远程仓库非空，以及骨架只完成部分替换。

## 1. 概述 {#1-overview}

中心仓库（`newwlfz/mikrotik_manual_i18n`）保存英文源树，并通过 GitHub Release 发布语言骨架。每种语言都位于各自的仓库中，并使用独立的 Pages 部署。分为三个阶段：

1. **手动准备**——创建空仓库，为中心仓库的 PAT 授予访问权限，设置 LLM 相关值和 Pages 源，并在 `locales.json` 中注册该语言区域。
2. **骨架引导**——一条命令会下载并校验 Release 骨架，展开 11 个占位符，并打印首批 commit/push 命令。
3. **自动翻译和发布**——中心仓库内容进入新仓库；其 `pages.yml` 按可恢复的分批方式翻译，并且仅在各项门禁检查均通过后才发布。

有关推理过程，请参阅 `guides/ARCHITECTURE-MULTISITE.md` 和 `guides/CI.md`。

## 2. 手动准备（全部必需） {#2-manual-prep-all-required}

### 2.1 创建仓库——完全为空 {#21-create-the-repository--completely-empty}

在 GitHub 中打开 *New repository*，使用将要写入 `locales.json` 的 `owner/name`，并将仓库设为公开。**不要**勾选 *Add a README file*、*Add a .gitignore* 或 *Add a license*。勾选上述任一选项都会在 `main` 上创建初始提交，因此首次推送会变成两个互不相关的历史之间的非快进推送。空仓库可以直接接受骨架推送。

### 2.2 为 hub 的 PAT 授予访问权限 {#22-give-the-hubs-pat-access}

`CROSS_REPO_TOKEN` 是细粒度 PAT，作为 Actions secret 存储在 **hub** 中，作用域限定为各语言仓库。将新仓库添加到其仓库列表，并授予 `Contents: read and write`（发布时推送内容）和 `Actions: read and write`（触发工作流调度）。其值绝不会出现在此处的任何文件、指南或命令行中。

### 2.3 配置新仓库的 Actions 设置 {#23-configure-the-new-repositorys-actions-settings}

在**新**仓库中：**Settings → Secrets and variables → Actions**。在 *Variables* 选项卡上设置 `LLM_BASE_URL` 和 `LLM_MODEL`；如果模板的 `pages.yml` 读取 `LLM_TIMEOUT_MS`，也一并设置（可选；工具的默认值为 120000 ms）。在 *Secrets* 选项卡上设置 `LLM_API_KEY`。仅填写名称——切勿将任何值粘贴到指南、issue 或提交中。`guides/LLM.md` 说明了每个名称；translate job 会以 `vars.*` / `secrets.*` 的形式映射它们，若缺失则在 preflight 阶段失败。

### 2.4 启用 Pages {#24-turn-pages-on}

**Settings → Pages → Build and deployment → Source: GitHub Actions.** 如果源保持为“Deploy from a branch”，部署作业将没有 Pages 环境，并且新站点在构建成功（显示绿色）后仍会返回 404。

### 2.5 在 hub 中注册区域设置 {#25-register-the-locale-in-the-hub}

在 hub 根目录的 `locales.json` 中的 `locales` 下添加一个条目，以 BCP 47 代码作为键：`label`、`repo`、`baseUrl`（开头/结尾的 `/`）、`site`（绝对地址，以 `baseUrl` 结尾）、`siteTitle`、`tagline`、`available: true`。将 `default` 保留为 `en`。提交前检查：

```bash
npm run locales:check
npm run content:publish:dry
```

检查 diff 并亲自推送 hub 变更。该文件是仓库级事件：每个站点的下拉菜单、hreflang 和重定向元数据均来自它。如果在远程仓库存在之前就注册，请先以 `available: false` 提交该条目，然后在第二个经过审查的提交中将其翻转为 `true`——翻转会重建所有站点。

## 3. 骨架引导（一条命令） {#3-skeleton-bootstrap-one-command}

§2 中的前提条件已完成：远程仓库为空，PAT/LLM/Pages 设置已存在，且 locale 已注册。仅需在本地传入四个值——locale、label、repo 和 slug。其余所有内容（`baseUrl`、`site`、`site_origin`、`HUB_REPO`、`HUB_BASE_URL`、`ASSET_ORIGIN`）均来自 Release 的 `manifest.hub`；不要在命令行中重复这些值。请在新建的空仓库内运行此命令（或传入 `--dir <empty dir>`）：

```bash
node <你的 hub checkout 路径>/templates/locale-repo/tools/bootstrap/from-release.mjs \
  --locale zh-Hant --label 繁體中文 --repo newwlfz/mikrotik_manual_zh_hant --slug zh_hant
# 改用模板检出：
npm run bootstrap:from-release -- --locale zh-Hant --label 繁體中文 \
  --repo newwlfz/mikrotik_manual_zh_hant --slug zh_hant --dir <你的真实空目录>
```

`<你的 hub checkout 路径>` / `<你的真实空目录>` are placeholders: replace them with
real absolute paths on your machine. Real example on this host (illustration only,
not for copying): hub `/home/evan/mikrotik_manual_i18n/mikrotik_manual_i18n`,
empty target `/home/evan/tmp/empty-zh-hant`.

`--dry-run` 会下载、校验并打印计划，但不写入目标位置。如有需要，`--version` / `--hub` 可指向不同的 Release 标签或主机仓库。

该命令采用 fail-closed 机制：从 hub Release 下载 `<tag>.manifest.json` 和 `<tag>.tar.gz`，校验 `archive.sha256` 以及每个解压文件与 `files[].sha256` 的匹配，拒绝非空目标目录，展开内容**和**路径中的全部 11 个占位符，并再次验证不残留任何占位符、关键值（locale、label、repo、baseUrl、site、asset origin、env prefix）已进入 README/workflow，且未混入任何构建或 VCS 产物。JSX/JS 形似写法、`${{ ... }}` Actions 表达式以及 `tools/translate/readme.mjs` 中记载的字面量示例均逐字节保留；未知或残留的占位符会中止运行。失败时删除临时目录树；成功时将已校验的目录树移动到目标位置，并打印下方的 git 命令。不会提交、推送或写入 GitHub。

该工具随骨架一同发布，因此每个 locale 仓库都保留自己的副本。仅为共享的英文 `README.md` 搭建骨架；过时 Release 的 `README.<tag>.md` 覆盖文件会被报告并跳过。locale 自身的 `translate:readme` workflow 会基于英文 `hub-docs/` 源本地化根 README——切勿向模板添加手写的本地化 README。

### 3.1 手动回退（仅用于故障排查） {#31-manual-fallback-troubleshooting-only}

如果网络或 Node 不可用：手动下载 Release tarball 和 manifest，对照 `archive.sha256` 校验 `sha256sum <tag>.tar.gz`（以及每个文件哈希与 `files[].sha256` 的匹配），解压到干净目录，然后对内容**和**路径中的 11 个名称使用 `tools/content/add-locale.mjs` 的严格 `substitute()` / `substitutePath()` 语义；`i18n/{{LOCALE}}/.gitkeep` 必须变为 `i18n/<locale>/.gitkeep`。残留的 `{{NAME}}` 属于硬错误：

```bash
grep -R -n -E '\{\{(LOCALE|LOCALE_LABEL|SLUG|REPO|BASE_URL|SITE|SITE_ORIGIN|HUB_REPO|HUB_BASE_URL|ASSET_ORIGIN|LOCALE_ENV)\}\}' . --exclude-dir=.git && echo "STOP: placeholders left"
```

有六个文件将字面量 `{{` 用作 JSX/JS 表达式（计入 `manifest.checks.placeholders.jsx_lookalike_files`），必须保持原样不动。

### 3.2 首次提交并推送（由命令输出） {#32-first-commit-and-push-printed-by-the-command}

```bash
git add -A
git commit -m "init: locale skeleton"
git remote add origin https://github.com/<owner>/<repo>.git
git push -u origin main
```

保留骨架中的 `.gitignore`、`.gitattributes`、`.env.local.example` 和工作流文件。真实的 `.env.local` 永远不会包含在归档中。

## 4. 推送后的发布链 {#4-the-publish-chain-after-your-push}

1. 向 hub 的 `main` 推送会运行 `pages.yml`；即使英文构建失败，其 `publish-content` 作业也会运行。该作业先校验 `locales.json`，再检查 `CROSS_REPO_TOKEN`，然后运行 `tools/content/publish.mjs`。
2. 对每个 locale，它会克隆仓库并覆盖十个内容根目录——`docs/`、`versioned_docs/`、`hardware/`、`blog/`、`changelog/`、`data/`、`sidebars.ts`、`sidebars-hardware.ts`、`versioned_sidebars/`、`versions.json`——以及 `locales.json`，仅在发生变更时提交并推送。`static/` 不会随内容发布；资源通过 `ASSET_ORIGIN` 从 hub 提供。
3. 该推送、每 2 小时一次的定时任务或手动触发会启动新仓库的 `pages.yml`：preflight → 一个批次（优先复用 TM，其余使用 LLM）→ 提交 `i18n/`、`work/translate/`、`state/` 并附带 `[skip ci]`，以免进度提交再次触发一轮。批次会从 `work/translate/checkpoint.json` 恢复。
4. 各轮会持续进行，直到 `pending == 0`。只有到那时，在 `translate:verify`、`verify:deploy` 和发布门禁均通过（`release=pass`）后，才会运行 `build` 并由 `deploy` 发布。批次失败时，上一次部署仍保持在线。
5. 模型逐字保留的单元——标识符、技术记号、专有名词——会写入 `work/translate/keep-english.json`，规划器随后停止将它们排入队列。这样，少数顽固的块就不会再阻碍收敛，同时不会发布任意英文正文；`config/force-translate.yml` 可覆盖锁定。

本地演练：在 hub 中运行 `npm run content:publish:dry`。完整约定：`guides/CONTRACT.md`。

## 5. 日常维护 {#5-day-to-day-maintenance}

措辞位于语言仓库中：`i18n/<code>/` 为生成内容，`config/` 为审核内容。切勿手动编辑内容根目录——下一次 hub 发布将覆盖它。

语言配置档案（`config/locale-profiles/<code>.md`）和术语表（`config/glossary/<code>.yml`）由该语言维护者通过各自仓库中的 PR 维护。变更仅指导**新**的翻译输出；现有覆盖内容会保持已提交状态，直到运行刷新（`--refresh-changed`）。

Hub 的 `README.md` / `guides/*.md` 以 `hub-docs/` 目录树的形式提供，并被翻译到文档覆盖层（`docusaurus-plugin-content-hub-docs`）中：它们是仓库文档，没有站点路由，因此永远不会作为站点页面出现。工具链更改始于 `templates/locale-repo/`，通过 `npm run sync:tools` 发布，并由 `npm run check:tools-template` 检查。

## 6. 故障排查 {#6-troubleshooting}

- **首次推送被拒绝（non-fast-forward）：** 远程仓库并非空仓库。请将其重新创建为真正的空仓库，或迁移该游离文件；不要对可能已被他人克隆的仓库强制推送。
- **残留 `{{...}}`：** 已解包但未展开全部 11 个名称（包括路径段）。请重新运行引导命令（或对手动解包执行 §3.1 检查）；仅忽略清单中列出的相似项。
- **Hub 发布时无法克隆或认证失败：** 仓库未列入 `CROSS_REPO_TOKEN` 白名单，或 PAT 缺少 `Contents: read and write` / `Actions: read and write` 权限。请修复 PAT 并重新运行 `publish-content`。
- **构建成功但站点返回 404：** Pages 来源不是 *GitHub Actions*。请在 Settings → Pages 中修正，并重新运行部署。
- **`pending` 始终无法归零：** 先检查预检结果——401/402/403/429 属于密钥或配额问题，并且 `LLM_API_KEY`、`LLM_BASE_URL`、`LLM_MODEL` 位于新仓库而非 hub 中。保持 2 小时计划任务或 `workflow_dispatch` 运行；不要用 `skip_translate` 伪造成功状态。对于某个反复出现的块，请检查 `keep-english.json` 和术语表。`npm run translate:verify` 和 `node tools/ci/release-gate.mjs --json` 会显示仍待处理的内容。
