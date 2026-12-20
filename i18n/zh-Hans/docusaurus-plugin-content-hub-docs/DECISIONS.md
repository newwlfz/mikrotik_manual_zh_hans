---

translated_at: "2026-12-20T03:52:29.405Z"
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

**Decision.** The English hub is the asset host. `static/` (images, PDFs,
videos, captured pages, CLI data) lives only there; language sites set
`ASSET_ORIGIN` and publish no static tree.

**Context.** Duplicating ~99 MiB of `/img` plus PDFs into every language
artifact was the main driver of artifact size and deploy time, and the copies
were byte-identical.

**Consequences.**

- The hub's build must set `ASSET_HOST=true`, otherwise `slim` prunes `/img`
  that only translated pages request.
- Moving, renaming or re-pathing the hub breaks assets on every language site
  at once: `ASSET_ORIGIN` must be updated in all language repositories in the
  same change. A future CDN only changes `ASSET_ORIGIN`.
- A language site's `verify:deploy` counts external references instead of
  checking them locally; it cannot prove the hub serves them.

## D4. Translation memory is repository state

**Decision.** The translation memory (TM) and the comment memory are versioned
artifacts, committed in the language repository that owns the translations.

**Context.** Rebuilding from scratch on every run is slow, non-deterministic and
loses reviewed decisions. A cache that disappears with the runner makes
translation quality depend on CI luck.

**Consequences.**

- A run can resume from the committed memory and only translate new or changed
  segments; reviewers can audit what was reused.
- The TM must be updated and committed with the translation output in the same
  change, or the next run loses the reuse.
- Current state: the language repository still ignores `work/translate/` and
  describes the memory as prototype scaffolding. Moving it to a tracked path
  (and committing it with overlay updates) is the required implementation of
  this decision; until then the decision is only partially met.

## D5. Runs are resumable

**Decision.** Long pipeline runs record their progress and resume from the
first incomplete stage; they do not restart from zero after a failure.

**Context.** Sync, translation and build take tens of minutes; a transient
network or LLM failure in a late stage used to throw away the whole run.

**Consequences.**

- `state/update-run.json` is the journal: stage names, inputs and the last
  failed stage. A rerun continues after the last completed stage.
- Every stage stays idempotent and independently runnable, so resuming and
  re-running a single stage are the same operation.
- A journal that no longer matches the checkout (different version target,
  edited inputs) is invalidated rather than trusted.

## D6. Partial output is never published

**Decision.** A run that produced incomplete or unverified output does not
deploy. Deployment is gated on the full verification suite, not on "the build
exited 0".

**Context.** Docusaurus happily builds a site with missing pages, broken
assets or half-written overlays. Publishing that silently replaces a good site
with a worse one.

**Consequences.**

- `pages.yml` runs `verify:deploy` (slim → asset-refs → base-url-refs →
  orphan-assets → llms-links) before uploading the Pages artifact. A failure
  stops the deploy and the previous deployment stays live.
- Translation pipelines preserve the previous overlay for any page that fails
  to rebuild, and report it; they never write an empty page.
- A failed content publish leaves the language repository on its last commit,
  and a failed language build leaves its last successful Pages deployment
  live. "Nothing changed" is the safe outcome.

## D7. Adding a locale is a local, reviewed change

**Decision.** Adding a locale (repository, registry entry, overlays,
deployment) is done on a developer machine and reviewed like code. It is not
an automated CI side effect. A `locale:add` helper, when used, runs locally and
its output is committed.

**Context.** A CI job that creates repositories, writes `locales.json`, adds
secrets or scaffolds overlays has production side effects that are hard to
review, hard to undo and impossible to test in a fork.

**Consequences.**

- The supported path is: create the repository → add one `locales.json` entry →
  `npm run locales:check` → `npm run content:publish:dry` →
  `npm run content:publish -- --only=<tag>` (or let the next push to `main`
  publish).
- `npm run locales:check` is the only automated gate; it validates, it does not
  mutate.
- CI may publish **existing** locales (content sync) but never invent a locale
  or a deployment address. A stale `locales.json` fails loudly instead.

## D8. The registry is the single source of truth

**Decision.** `locales.json` is the only locale list and the only place a
locale's repository, `baseUrl` and absolute site address are declared.
`docusaurus.config.ts`, `tools/lib/site-config.mjs` and the publisher derive
everything from it.

**Context.** The locale list used to live in `docusaurus.config.ts` while
deployment variables lived in each workflow; they drifted, and scripts parsed
the config with regular expressions.

**Consequences.**

- Adding or moving a locale is a one-file change plus the site's own
  deployment variables.
- `default` must be `en`; a fork with another hub language changes this
  assertion deliberately.
- Environment variables still override addresses for previews and forks; they
  are overrides, not a second source of truth.

## D9. One shared English README in the template; locale READMEs are translated

**Decision.** `templates/locale-repo/` contains a single, common `README.md` in
English with the 11 placeholders. `npm run locale:add` always expands that file
into the new repository's root `README.md`; it never selects a README by BCP 47
tag, and the template carries no language-specific README files. A language
repository's own root README is localized by that repository's `translate`
workflow from the English `hub-docs/` source published by this hub (`README.md`
is part of that tree). Locale-specific wording is therefore a translation
product, not template content. This hub's README stays in English and documents
no private addresses or loopback host.

**Context.** An earlier attempt kept per-tag localized README files in the
template and had `add-locale.mjs` pick one by exact tag. That made the
shared template carry language-specific prose and made a scaffold's language
depend on a tag list, contrary to the rule that the template holds only the
common part and every language feature is produced by the locale workflow. The
translation pipeline already ships the hub's English `README.md` /
`guides/*.md` as `hub-docs/` and translates them into the locale overlay
`i18n/<locale>/docusaurus-plugin-content-hub-docs/`; a localized root README is
generated from that source, so it needs no per-tag template file.

**Consequences.**

- `add-locale.mjs` substitutes the 11 placeholders in every text file,
  including path segments, and always writes the same English README skeleton
  as `README.md`. It prints no "readme source" or "overrides" line.
- `release-skeleton.mjs` requires 18 scaffold items (not 20): the two override
  assertions are gone, and the manifest has no `readme` section. The skeleton
  simply ships the one English `README.md`.
- The localized READMEs already present in the Simplified and Traditional
  repositories are those locales' own products; this decision does not touch
  them. Each repository regenerates its root README through its translate
  workflow from the hub-docs English source.
- To change the scaffold's English README, edit `templates/locale-repo/README.md`.
  To change a localized README, change the English hub source or the locale's
  translation inputs — not a per-tag file in the template.
- Hub documentation uses public addresses (`https://newwlfz.github.io/...`)
  and the shared preview server (`node work/serve-multi-i18n.mjs`, port 3030,
  `PORT` override); no loopback address or personal working path is documented.
