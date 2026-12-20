---

translated_at: "2026-12-20T04:20:40.253Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# Hub → 语言仓库扇出与跨仓库一致性断言 {#hub--language-repository-fan-out-and-cross-repository-consistency-assertions}

> 本文档是**规范**（本层不更改任何工作流）。实际的 `pages.yml` 分发接线由负责工作流工作的变更交付；本文件定义其必须实现的行为、载荷与断言，以便任何 hub 变更都能可靠地传播到每个语言仓库，并可由机器验证。

## 1. 根因与约定 {#1-root-cause-and-contract}

hub（`newwlfz/mikrotik_manual_i18n`）是唯一的可信源。两次事故均源于同一个缺口：

- 在 `locale:add` 将 `zh-Hant.available` 置为 `true` 后，只推送了新仓库；`en` / `zh-Hans` 中的 `locales.json` 未重新构建，导致三个注册表出现偏差（语言下拉列表 / hreflang / 首次访问重定向不一致）；
- 针对 13 类 Quick Guides 结构的 hub 端修复在最后一次简体中文推送之后才合入，导致其中的 `sidebars-hardware.ts` 仍停留在旧的 12 类。

单一数据源约定位于 `tools/content/sync-contract.mjs`（**唯一副本**；发布器和断言均从该文件导入，因此二者不会产生偏差）：

| Item | Content | Semantics |
| --- | --- | --- |
| `CONTENT_ROOTS` (11) | `docs/`, `hub-docs/`, `versioned_docs/`, `hardware/`, `blog/`, `changelog/`, `data/`, `sidebars.ts`, `sidebars-hardware.ts`, `versioned_sidebars/`, `versions.json` | Directories are replaced wholesale and single files are overwritten; a language repository's `i18n/` overlays, translations and configuration are never overwritten |
| `REGISTRY_FILE` | `locales.json` | Published from the hub; only `default` / `repo` / `baseUrl` / `site` / `available` must agree — `tagline` / `label` / `siteTitle` are localized. An `available` flip is a global event |
| `EXPECTED_SYNC_LIST` (12) | the 11 items above + `locales.json` | The "expected sync list" shared by the publisher and the assertion |
| `BYTE_IDENTICAL_ENTRIES` (2) | `sidebars-hardware.ts`, `hub-docs/` | Must be byte-identical in all three repositories; `locales.json` is asserted on key fields only; the other roots are rewritten in place by each language's translation stage, so only "presence" is asserted for them |

语言仓库列表和仓库地址**仅**从 hub 的 `locales.json`（`repo` 字段）读取；工作流、脚本或本文档中不存在第二份副本。

## 2. 触发矩阵：何时必须执行扇出 {#2-trigger-matrix-when-fan-out-is-mandatory}

| Hub 变更 | 必须推送的内容 | 必须重新构建的仓库 | 原因 |
| --- | --- | --- | --- |
| `locales.json` 中任何 `available` 状态变化，或地址／标签变更 | 每个非默认语言仓库中的 `locales.json`（外加内容根目录） | **全部**（hub + 每个语言仓库，`pages.yml`） | 每个站点都从自身的注册表派生 `i18n.locales`、语言下拉列表、hreflang 和首次访问重定向 |
| 对 `sidebars-hardware.ts` / `sidebars.ts` / `versions.json` / `versioned_sidebars/` 的结构性变更 | 每个语言仓库中对应的文件 | **全部** | 每个站点构建自己的导航；漏掉一个会导致 12/13 个分类的偏移 |
| 内容根目录变更，例如 `docs/` | 目标语言仓库中对应的根目录 | 被推送的语言仓库（hub 本身已由其自身的推送触发） | 仅影响该站点的内容 |
| 注册表／结构与内容同时变更 | 全部 | **全部** | 取并集；多构建一次更稳妥 |

**切勿用“等待语言仓库推送自行触发”代替 dispatch**：当 `publish.mjs` 使用 `CROSS_REPO_TOKEN` 提交时，GitHub 的 `GITHUB_TOKEN` 递归规则意味着该推送不会触发其他工作流（`sync.yml` 同样适用该规则）。推送完成后，必须为每个受影响的仓库显式 dispatch `pages.yml`。

## 3. CI-layer specification: repository_dispatch

### 3.1 由谁发送以及发送给谁 {#31-who-sends-it-and-to-whom}

- 发送方：hub 的 `pages.yml` → `publish-content` 作业（或 hub 构建完成后的 `sync.yml`）；凭据是 hub 仓库的 Actions 密钥 `CROSS_REPO_TOKEN`（细粒度 PAT，在目标仓库上具有 `Contents: read and write`，并具有 `Actions` 写权限以便 dispatch 工作流；令牌值绝不会被打印）。
- 目标：每个需要重新构建的仓库中的 `pages.yml`。
- 时机：在 clone → 覆盖内容根目录和 `locales.json` → 提交 → 推送**完成之后**；推送失败的仓库不会被 dispatch，并会在作业摘要中列为失败项。
- 目标仓库的 `pages.yml` 必须声明 `on.repository_dispatch`（工作流变更由负责该工作流的变更一并交付）。`client_payload` 仅携带数据，绝不携带凭据。

### 3.2 事件名称和数据载荷 {#32-event-name-and-payload}

事件名称固定为 `content-fanout`（在每个仓库中均相同，以便于过滤和故障排查）。建议的数据载荷如下：

```json
{
  "repo": "newwlfz/mikrotik_manual_i18n",
  "slug": "en",
  "reason": "locale registry available flip: zh-Hant=true",
  "hub_sha": "<hub HEAD sha>",
  "trigger": "content:publish",
  "changed": ["locales.json", "sidebars-hardware.ts"],
  "locales": ["en", "zh-Hans", "zh-Hant"],
  "fanout_sha": "<hub commit sha that was pushed>"
}
```

- `repo`：`owner/name`，与 hub 的 `locales.json` 中的 `repo` 字段逐字节一致；
- `slug`：该仓库在注册表中的区域设置键（`en` / `zh-Hans` / `zh-Hant`）；
- `reason`：便于人工阅读的原因——对于注册表变更，说明哪个区域设置的 `available` 发生了更改以及更改后的值；对于结构性变更，指明相关文件；
- `hub_sha` / `fanout_sha`：可追溯到特定提交，以便将重新构建结果与其比较；
- `changed`：本次分发中实际发生更改的同步项（来自 `publish.mjs` 的 `changedEntries`）；仅列出 `EXPECTED_SYNC_LIST` 中的项；
- `locales`：本次重新构建所覆盖的所有区域设置（对于注册表或结构性变更，覆盖全部区域设置；否则仅列出已推送的区域设置）。

### 3.3 参考实现（github-script，仅作示例；本层中不写入工作流） {#33-reference-implementation-github-script-illustrative-not-written-into-a-workflow-in-this-layer}

```js
const targets = ['newwlfz/mikrotik_manual_i18n',
                 'newwlfz/mikrotik_manual_zh_hans',
                 'newwlfz/mikrotik_manual_zh_hant'];
const payload = {
  repo: '', slug: '', reason: 'locale registry / structure fan-out',
  hub_sha: process.env.GITHUB_SHA,
  changed: ['locales.json'], locales: targets.map(r => r.split('/')[1])
};
for (const repo of targets) {
  const [owner, name] = repo.split('/');
  const slug = name.replace(/^mikrotik_manual_/, '') || 'en';
  await github.rest.repos.createDispatchEvent({
    owner, repo: name, event_type: 'content-fanout',
    client_payload: {...payload, repo, slug}
  });
  core.summary.addRaw(`- ${repo}: repository_dispatch content-fanout\n`);
}
```

等效的 REST 调用：

```bash
curl -X POST \
  -H "Authorization: Bearer $CROSS_REPO_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/newwlfz/mikrotik_manual_zh_hans/dispatches \
  -d '{"event_type":"content-fanout","client_payload":{"repo":"newwlfz/mikrotik_manual_zh_hans","slug":"zh-Hans","reason":"locale registry available flip: zh-Hant=true","hub_sha":"<sha>","changed":["locales.json"],"locales":["en","zh-Hans","zh-Hant"]}}'
```

> 门控条件：当 `changed` 仅包含内容根目录，且既不含 `locales.json`
> 也不含 `sidebars-hardware.ts` 时，仅分发实际已推送的语言仓库。注册表或结构变更必须分发 **所有**
> 仓库，包括中心仓库本身（中心仓库的 `build/index.html` 也
> 包含 `available-locales` 元数据）。

## 4. 本地层：`content:publish -- --only=<locale>` {#4-local-layer-contentpublish------only}

```bash
npm run content:publish -- --only=zh-Hans            # no local token -> local copy simulation
npm run content:publish -- --only=zh-Hans --local    # explicitly force the simulation (no push even with a token)
npm run content:publish -- --dry-run                 # read-only plan + current "rebuild" list
```

模拟语义（不执行 clone / commit / push，也不进行网络操作）：

1. copy the 11 `EXPECTED_SYNC_LIST` items from the hub into a temporary directory
   (simulating the payload a target repository receives), printing the item,
   file and byte counts;
2. read the current state of all three repositories with the same `collectFanout()`
   used by `fanout-check`, finding `locales.json` / `sidebars-hardware.ts` drift
   and stale build meta;
3. print the `需重建 (N)` list: for registry / structural drift, list **all three
   repositories** with reasons; for a content-only change, list only the target
   named by `--only`;
4. delete the temporary directory and exit 0 (a simulation is not a failure).

A real run (with a token) prints the same `需重建` list after each repository's
commit/push; `changedEntries` comes from comparing the sha256 of every sync item
before and after the copy, so the dispatch `client_payload.changed` and this list
are the same fact.

## 5. Assertion layer: `fanout-check.mjs`

```bash
node tools/content/fanout-check.mjs             # default --check, human-readable report
node tools/content/fanout-check.mjs --check     # same (explicit)
node tools/content/fanout-check.mjs --json      # machine-readable; exit-code semantics unchanged
```

Assertions (any failure exits 1):

1. the sha256 of `locales.json` is equal in all three repositories;
2. the sha256 of `sidebars-hardware.ts` is equal in all three repositories;
3. in each repository, the `docusaurus-available-locales` meta in
   `build/index.html` equals, in order, `availableLocales` derived from that
   repository's `locales.json` (missing or not rebuilt fails);
4. all 11 `EXPECTED_SYNC_LIST` items exist in every repository;
5. `locales.json` is valid and at least one locale has `available !== false`.

Failure output includes the locale, repository, sha256 (first 16 digits), the
expected/actual available lists for each difference, and per-repository rebuild
reasons. It reads only local files, never reads `.env.local`, and never uses the
network.

**Wiring**: this check has been added to the step list of the hub's
`tools/pipeline/verify.mjs` (after `hardware-fidelity`). `npm run verify` therefore
uses cross-repository consistency as a release gate; a build artifact that has not
been rebuilt yet fails this step — fail-closed by design. The fix is to dispatch a
rebuild as described in section 3, not to change the assertion or its thresholds.
The locale repositories' and the template's `tools/pipeline/verify.mjs` do not
carry this assertion (they have no three-repository view); the hub's verify is
already in the `check:tools-template` whitelist, so the template check still
returns 0.

## 6. Layer boundaries

- This layer (layer 1): the shared contract, publisher simulation and rebuild
  hints, `fanout-check`, verify wiring, the CI dispatch **specification**, and
  live-data repairs.
- Next layer (the workflow subagent): land section 3 in each repository's
  `pages.yml` (`on.repository_dispatch` + dispatch step), and re-run
  `fanout-check` after the rebuild so the build meta catches up with the registry.
