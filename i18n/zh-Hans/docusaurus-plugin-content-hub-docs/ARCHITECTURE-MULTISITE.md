---

translated_at: "2026-12-20T04:20:40.253Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# 多站点架构：一个中心，每种语言一个仓库 {#multi-site-architecture-one-hub-one-repository-per-language}

本文档说明英文中心如何向各语言站点发布内容、每个站点如何构建和部署、哪些部分会独立失败，以及该模式与旧版单仓库双语设置有何不同。

相关文档：

- [`README.md`](../README.md) —— 精简版和日常命令。
- [`guides/CI.md`](CI.md) —— 工作流、部署门禁和共享资源。
- [`guides/DECISIONS.md`](DECISIONS.md) —— 该设计所依据的决策。

## 1. Roles

| 组件 | 仓库 / 位置 | 负责 |
| --- | --- | --- |
| **中心仓库** | `newwlfz/mikrotik_manual_i18n` | 修正后的英文源（`docs/`、`versioned_docs/`、`hardware/`、`blog/`、`changelog/`）、生成的数据（`data/`）、导航和版本清单（`sidebars.ts`、`sidebars-hardware.ts`、`versioned_sidebars/`、`versions.json`）、共享资源（`static/`）、语言区域注册表（`locales.json`）、共享的 `docusaurus.config.ts`，以及发布作业 |
| **语言站点** | 例如 `newwlfz/mikrotik_manual_zh_hans` | 翻译叠加层（`i18n/<tag>/`）、站点特定配置（`config/`）、本地缓存（`work/`）、工具（`tools/`、`src/`）、其自身的构建/部署工作流 |
| **GitHub Pages** | 每个仓库一个项目站点 | 已部署的站点；每个仓库仅部署其自身的语言区域 |
| **Fine-grained PAT** | 中心仓库中的 `CROSS_REPO_TOKEN` 密钥 | 对语言仓库具有 `Contents: Read and write` 权限；仅由发布作业使用 |

中心仓库仅构建英文。语言仓库仅构建一个语言区域（`SITE_LOCALE=<tag>`），且从不构建英文页面。

```text
                    locales.json (single source of truth)
                            │
        ┌───────────────────┴────────────────────┐
        │                                        │
  docusaurus.config.ts                     tools/lib/site-config.mjs
  i18n.locales / localeConfigs             baseUrl / siteUrl for build tools
  (dropdown, hreflang, alternate)          and deploy assertions
        │                                        │
        └──────────────► one build per repo ◄───┘
                            │
                 tools/content/publish.mjs
                            │  every CONTENT_ROOTS root + locales.json
                            ▼
                 language repository (git commit + push)
                            │
                 its pages.yml: translate → build → deploy
```

## 2. 仓库布局 {#2-repository-layout}

```text
hub (newwlfz/mikrotik_manual_i18n)
├── locales.json                    # the language registry (this design's core)
├── docusaurus.config.ts            # shared, byte-identical with every language repo
├── docs/                           # corrected English documentation        (published)
├── versioned_docs/                 # archived documentation versions        (published)
├── hardware/  blog/  changelog/    # hardware guides, news, docs changes    (published)
├── data/                           # CLI model, manifests, version routing  (published)
├── sidebars.ts  sidebars-hardware.ts
├── versioned_sidebars/  versions.json   # navigation + version manifests     (published)
├── static/                         # shared assets: /img, /assets, /videos, /official (never published)
├── tools/content/
│   ├── locales.js                  # read / validate / resolve the registry
│   ├── check-locales.mjs           # npm run locales:check
│   └── publish.mjs                 # cross-repository content publisher
└── .github/workflows/pages.yml     # build + deploy + publish-content

language site (newwlfz/mikrotik_manual_zh_hans)
├── locales.json                    # synced from the hub
├── docusaurus.config.ts            # same file (tooling is updated deliberately)
├── docs/  versioned_docs/  hardware/  blog/  changelog/  data/
├── sidebars.ts  sidebars-hardware.ts  versioned_sidebars/  versions.json
│                                   # every content root above is synced and git-tracked
├── i18n/zh-Hans/                   # translation overlays — owned here, never published
├── config/                         # per-site configuration — owned here
├── work/                           # local caches — owned here
├── tools/  src/                    # site tooling — owned here, never published
└── .github/workflows/pages.yml     # translate + build + deploy
```

`i18n/`、`config/`、`work/`、`tools/`、`src/` 和 `.github/` 是语言仓库自身的状态。发布程序会整体替换内容目录，覆盖内容文件并写入 `locales.json`；它不会删除或重写其他任何内容。

## 3. 区域设置注册表（`locales.json`） {#3-the-locale-registry-localesjson}

```json
{
  "default": "en",
  "locales": {
    "en": {
      "label": "English",
      "repo": "newwlfz/mikrotik_manual_i18n",
      "baseUrl": "/mikrotik_manual_i18n/",
      "site": "https://newwlfz.github.io/mikrotik_manual_i18n/"
    },
    "zh-Hans": {
      "label": "简体中文",
      "repo": "newwlfz/mikrotik_manual_zh_hans",
      "baseUrl": "/mikrotik_manual_zh_hans/",
      "site": "https://newwlfz.github.io/mikrotik_manual_zh_hans/"
    }
  }
}
```

| 字段 | 含义 | 规则 |
| --- | --- | --- |
| `default` | 中心站点构建的区域设置 | 必须为 `en`；中心站点是英文站点 |
| `locales.<tag>.label` | 导航栏语言下拉菜单标签 | 非空字符串 |
| `locales.<tag>.repo` | 构建该区域设置的仓库 | `owner/name`；每个区域设置唯一 |
| `locales.<tag>.baseUrl` | GitHub Pages 路径前缀 | 必须以 `/` 开头和结尾 |
| `locales.<tag>.site` | 站点绝对地址 | 绝对 http(s) URL；必须以 `baseUrl` 结尾 |
| `locales.<tag>.direction` | 可选的 `ltr` / `rtl` | 默认为 `ltr` |
| `locales.<tag>.htmlLang` | 可选的 `<html lang>` 覆盖项 | 默认为区域设置键 |

`npm run locales:check` 强制检查上述所有要求，并在出现任何问题时以非零状态退出。它从不访问网络。

该注册表由三个使用方读取，且始终通过 `tools/content/locales.js`：

1. `docusaurus.config.ts`：生成 `i18n.locales`、`i18n.localeConfigs`、head 脚本重定向目标以及 `docusaurus-zh-home` / `docusaurus-en-home` meta 标签。
2. `tools/lib/site-config.mjs`：为构建封装程序、`llms.txt`、`slim` 以及每项部署断言解析 `siteUrl`/`baseUrl`。
3. `tools/content/publish.mjs`：决定推送到哪些仓库。

环境变量覆盖仍然优先，因此本地预览和派生仓库无需编辑注册表：

| Variable | Overrides |
| --- | --- |
| `SITE_LOCALE` | Which locale this build produces (default: `default`) |
| `SITE_URL` / `BASE_URL` | The build's own origin / path prefix |
| `LOCALE_<PRIMARY_SUBTAG>_URL` / `_BASE_URL` | That locale's origin / path prefix (`zh-Hans` → `ZH`) |

## 4. 构建时数据流 {#4-build-time-data-flow}

1. `tools/build/index.mjs` 读取 `SITE_LOCALE` 并运行 `docusaurus build --locale <tag> --out-dir build`。不存在 `build/<locale>/` 这一层：生成的语言环境即站点根目录。
2. `docusaurus.config.ts` 通过 `resolveSites()` 解析每个语言环境。当前构建自身的语言环境获得 `SITE_URL`/`BASE_URL` 和 `translate: true`；其他每个语言环境获得其声明的 `site`/`baseUrl` 和 `translate: false`。因此，Docusaurus 会为不在此处构建的站点生成语言下拉菜单、每页的 `hreflang` 和 `og:locale:alternate`，同时从不读取其他仓库的 `i18n/` 覆盖内容。
3. 资源引用：hub 发布 `static/`；语言站点将 `ASSET_ORIGIN` 设置为 hub 的站点基地址，并且不随附 `static/`。重写发生在 `tools/build/remark-prefix-root-refs.mjs`（原始 HTML/JSX 和 Markdown 目标地址）、`customFields.assetBaseUrl`、`llms.mjs` 以及 CLI 数据路径中。参见 [`guides/CI.md`](CI.md#shared-assets-asset_origin)。
4. hub 在其构建作业中设置 `ASSET_HOST=true`，以便 `slim` 保留完整的 `build/img` 目录树（约 99 MiB）。语言站点从 hub 上的 `/img/<hash>` 加载 Markdown 图片；如果裁剪该目录树，所有翻译后的图片都会返回 404。
5. `npm run verify:deploy` 是部署门禁：`slim` → `asset-refs` → `base-url-refs` → `orphan-assets` → `llms-links`。语言站点在上传其 Pages 产物之前运行同一门禁。

## 5. 发布时的数据流 {#5-publish-time-data-flow}

hub 的 `pages.yml` 中的 `publish-content` 在 `main` 分支上于 `build` 之后运行，也可以通过 **Actions → Build and deploy site → Run workflow → publish_only** 单独启动。`publish_only` 路径会跳过 13–14 分钟的构建。

```
for each locale in locales.json, except default:
  git clone --depth=1 https://x-access-token:$CROSS_REPO_TOKEN@github.com/<repo>.git <tmp>
  replace <tmp>/<dir> for every directory root:
      docs/ versioned_docs/ hardware/ blog/ changelog/ data/ versioned_sidebars/
      (destination-only files are deleted)
  overwrite <tmp>/<file> for every file root:
      sidebars.ts sidebars-hardware.ts versions.json
  write  <tmp>/locales.json
  assert git ignores none of those roots (`git check-ignore -v`, every rule reported)
  git add -A
  if `git status --porcelain` is empty: skip this locale (idempotent)
  git -c user.name=… -c user.email=… commit -m "content: sync from hub <hub-sha>"
  git push origin HEAD:<destination branch>
  remove <tmp>
```

- The commit identity defaults to `mikrotik-manual-hub
  <hub@users.noreply.github.com>` (`PUBLISH_GIT_NAME` / `PUBLISH_GIT_EMAIL`
  override it).
- `--message` replaces the commit subject; `{sha}`, `{locale}` and `<hub-sha>`
  expand.
- The push triggers the language repository's `pages.yml` because it listens
  for `push` on its default branch.
- An unchanged locale produces no commit and no push — a nightly run with no
  content change is silent.
- `node tools/content/publish.mjs --dry-run` prints the plan without cloning,
  committing, pushing or using the network. It lists each target repository and,
  for each of the ten content roots, whether it replaces a directory tree or
  overwrites a file, with the file count and byte size; the last line totals
  them.
- The `.gitignore` assertion runs after the copies and **before** staging. Every
  ignored root is reported with the matching rule (`git check-ignore -v`), so a
  partially ignored destination fails instead of committing a silently partial
  sync.
- Exit codes: `0` all selected locales published or already up to date; `1`
  registry/argument/token errors or at least one locale failed.

**发布的内容：** `CONTENT_ROOTS` 中的十项条目——目录 `docs/`、`versioned_docs/`、`hardware/`、`blog/`、`changelog/`、`data/`、`versioned_sidebars/`，以及文件 `sidebars.ts`、`sidebars-hardware.ts`、`versions.json`——再加上 `locales.json`。增加或删除根目录属于对 `tools/content/publish.mjs` 中 `CONTENT_ROOTS` 的刻意修改，并且只有在目标站点的构建能够容忍被替换的目录树之后才能进行。两个仓库都必须跟踪每个根目录：如果目标 `.gitignore` 覆盖了其中某一项，发布程序会在提交前失败；语言站点的 `pages.yml` 会在翻译前和构建前断言同一列表。

## 6. 故障隔离 {#6-failure-isolation}

| 故障 | 构建 / 部署 | 发布 | 读者影响 |
| --- | --- | --- | --- |
| Hub 构建失败 | 跳过英文部署（保留上次成功部署） | **仍会运行** — 内容发布独立于英文产物 | Hub 提供上一次构建；语言站点在内容有效时接收新内容 |
| 注册表无效 | 立即失败（`docusaurus.config.ts` 抛出异常，`locales:check` 失败） | 在克隆前失败 | 无任何变更 |
| 缺少 `CROSS_REPO_TOKEN` | — | 作业失败，并给出明确的 `::error::` 注解和设置步骤；绝不会静默跳过 | 无任何变更；错误在 Actions 中可见 |
| 令牌过期 / 权限不足 | — | 克隆或推送失败；输出已脱敏；其他语言环境仍会运行；作业以非零状态退出 | 该语言环境保留上一次的内容 |
| 某个语言环境失败 | 其他语言环境仍会发布（按语言环境 `try/catch`） | 摘要列出 `N published, M unchanged, K failed` | 只有失败的站点内容陈旧 |
| 目标位置忽略了内容根目录 | — | 在提交**之前**失败，并列出每个被忽略的根目录及对应的 `.gitignore` 规则 | 防止在内容陈旧或缺失时出现虚假的“成功” |
| 目标分支保护拒绝推送 | — | 推送失败，作业以非零状态退出 | 该语言环境保留上一次的内容 |
| 同步后语言站点构建失败 | 跳过其部署；GitHub Pages 保留上次成功部署 | Hub 作业已成功 | 语言站点在向前修复前（或回滚同步提交前）提供上一次构建 |
| 并发运行 | `concurrency.group: pages`、`cancel-in-progress: false` 使工作流串行执行 | 同一组 | 无交叉部署 |

回滚错误的同步是语言仓库中的普通 git 操作（`git revert <sync commit>` + push），或在修复 Hub 内容后重新运行 Hub 的发布作业；绝不是强制推送。

## 7. 安全模型 {#7-security-model}

- `CROSS_REPO_TOKEN` 是**细粒度** PAT：仓库访问权限仅限于
  各语言仓库，仅具有 `Contents: Read and write` 权限。它
  无法修改中心仓库、工作流或设置。
- 它仅作为 Actions 密钥存储在**中心仓库**中。`publish-content`
  作业声明 `permissions: contents: read`；PAT 不受中心仓库工作流的
  `GITHUB_TOKEN` 权限限制。
- 令牌仅通过提供给 `git` 的克隆 URL 传递，脚本
  会在打印前从所有捕获的 git 输出中隐去确切令牌以及每个
  `https://…@github.com` userinfo 模式。`--dry-run` 从不读取它。
- `GIT_TERMINAL_PROMPT=0` 和 `GIT_ASKPASS=echo` 可防止凭据提示
  挂起 runner。
- 轮换时，创建新 PAT，更新密钥，然后删除旧
  令牌。无需更改仓库。
- fork 无法发布：它没有密钥，而缺少密钥是硬性错误。

## 8. 与旧版单仓库双语模型的差异 {#8-differences-from-the-old-single-repository-bilingual-model}

| 方面 | 旧：一个仓库，两个语言区域 | 新：中心仓库 + 每个语言区域一个仓库 |
| --- | --- | --- |
| 语言区域列表 | 在 `docusaurus.config.ts` 中手工维护 | `locales.json`，由 `locales:check` 验证 |
| 构建输出 | `build/` + `build/<locale>/`；静态资源在每个语言区域中重复 | 每个仓库一个语言区域，位于站点根目录；无语言区域子目录 |
| 语言切换 | 单站点内的相对路径 | 指向另一个 Pages 站点的绝对 URL（`localeConfigs.url`） |
| 翻译 | 英文源文件旁的 `i18n/<locale>/` | 语言仓库拥有其覆盖文件；中心仓库从不查看它们 |
| 内容同步 | 手动复制 / 发布 tarball | `publish-content` 推送每个内容根目录 + `locales.json`，并触发语言工作流 |
| 资源 | 复制到每个语言区域目录树 | 中心仓库是资源主机（`ASSET_HOST`）；站点使用 `ASSET_ORIGIN` |
| 部署 | 两种语言共用一个产物 | 每个站点一个产物；故障仅限于单个站点 |
| 密钥 | 无需 | 中心仓库中的 `CROSS_REPO_TOKEN`（细粒度 PAT） |
| 耦合 | 共享配置和构建 | 共享配置、工具和注册表；**工具变更必须有意地同时应用到两个仓库**（发布作业仅传输内容） |

## 9. 采用现有语言仓库 {#9-adopting-an-existing-language-repository}

已发布的内容只有在语言仓库跟踪它之后才会生效。
首次成功同步之前：

1. Remove every ignore rule that covers a content root from the language
   repository's `.gitignore`: `/docs/`, `/versioned_docs/`, `/hardware/`,
   `/blog/`, `/changelog/`, `/data/`, `/versioned_sidebars/`, `/sidebars.ts`,
   `/sidebars-hardware.ts`, `/versions.json`, `/locales.json`. Keep `/work/`,
   `/static/`, `/build/`, `/node_modules/` and the local caches ignored. Both
   the publisher and the site's `pages.yml` assert this list; `git
   check-ignore -v <root>` names the rule to delete.
2. Remove the old "Fetch content release" step from its `pages.yml` (and its
   `CONTENT_URL`), so the build uses the committed content roots. If the release
   is kept for other sections, stop it from overwriting any published root.
3. Apply the same `docusaurus.config.ts`, `tools/lib/site-config.mjs`,
   `tools/content/locales.js` and package scripts in one coordinated change, so
   the site reads the registry and resolves the same addresses as the hub.
4. Run the hub's publish job (`publish_only`), confirm the commit lands and the
   language repository's `pages.yml` starts, then confirm its deployment.
5. From then on, content changes flow from the hub only; edit overlays in the
   language repository and English content in the hub.

在步骤 1 完成之前，`node tools/content/publish.mjs` 会在提交前失败，并报告有问题的 `.gitignore` 规则，而不会报告一次未暂存任何内容的成功同步。

## 10. 运维手册 {#10-operations-runbook}

```bash
# Validate the registry (no network)
npm run locales:check

# Scaffold a language repository + registry entry (dry run first)
npm run locale:add -- --code ru-RU --label Русский --dry-run

# Show what a publish would do (no network, token not needed)
npm run content:publish:dry

# Publish every non-default locale (local; needs CROSS_REPO_TOKEN)
CROSS_REPO_TOKEN=… npm run content:publish

# Publish one locale with a custom subject
CROSS_REPO_TOKEN=… npm run content:publish -- --only=zh-Hans \
  --message="content: sync RouterOS 7.26 corrections"
```

- **添加语言**：使用一条命令完成脚手架创建和注册 —— `npm run locale:add -- --code <tag> --label <label>`（先添加 `--dry-run`：它会打印文件数量和 `locales.json` 变更，不写入任何内容）。该命令会复制 [`templates/locale-repo/`](../templates/locale-repo)，填入该语言区域的地址，在新目录中运行 `git init -b main`（**不提交、不推送**），并追加注册表条目；`npm run locales:check` 会校验该条目，如果校验失败，则恢复之前的 `locales.json`。它有意不创建 GitHub 仓库，也不设置密钥——五个手动步骤会在末尾打印，并在 [`README.md`](../README.md#adding-a-locale) 中重复说明。之后发布一次（`--only=<tag>`）；首次发布需要仓库跟踪每个内容根目录和 `locales.json`（见 §9）。
- **更改站点地址**：更新该语言区域的 `baseUrl`/`site`，然后更新受影响仓库中的部署变量（`SITE_URL`、`BASE_URL`，以及所有指向已迁移资源主机的 `ASSET_ORIGIN`）。
- **移动资源主机**：更改中心仓库的名称/域名/路径，然后在同一变更中更新每个语言仓库中的 `ASSET_ORIGIN`。
- **轮换令牌**：新建 PAT → 更新中心仓库的密钥 → 删除旧 PAT。
- **紧急内容回滚**：还原语言仓库中的同步提交（或修复中心仓库并重新运行 `publish_only`）；不要强制推送。
- **在不推送的情况下验证发布**：使用 `--dry-run` 查看文件计划，并将语言仓库自身的 `verify:deploy` 作为最终校验。
