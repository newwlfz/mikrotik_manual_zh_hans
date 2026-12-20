---

translated_at: "2026-12-20T04:52:19.223Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# LLM 配置（翻译） {#llm-configuration-translation}

> **状态 — 翻译工具链已迁移至语言区域仓库。** 中心仓库（`repo_en`）仅发布英文内容，且不包含 LLM 客户端：`translate:*` 和 `verify:llm` 已从 `package.json` 中移除，此处的 `tools/translate/` 仅保留其自身的 `sync/`、`verify/` 和 `build/` 工具所导入的共享 Markdown 库。读取下列变量的提供程序在语言区域仓库（`repo_zh_hans`、`repo_zh_hant`）中运行，其规范工具链为 `templates/locale-repo/tools/`。本文件保留为历史配置参考：请在语言区域仓库中运行以下所有命令（在该仓库中运行 `npm run verify:llm`），切勿在中心仓库中运行。

语言区域仓库的 `tools/translate/` 会将仍为英文的块发送到兼容 OpenAI 的 chat-completions 端点。端点、模型和密钥属于连接设置，而非仓库内容：它们永远不会被提交，且 `config/translation.yml` 不再存储这些内容。

## Variables

| Name | Required | Default | Meaning |
| --- | --- | --- | --- |
| `LLM_BASE_URL` | yes | — | OpenAI-compatible API base URL, for example `https://opencode.ai/inference/go/v1`. A URL ending in `/v1` gets `/chat/completions` appended; a full `/chat/completions` URL is used as-is. A trailing slash is ignored; query strings and fragments are rejected. |
| `LLM_MODEL` | yes | — | Exact model id, for example `deepseek-v4.1-flash`. |
| `LLM_API_KEY` | yes | — | The provider key. This is the only accepted key variable. |
| `LLM_TIMEOUT_MS` | no | `120000` | Per-request timeout in milliseconds. |
| `LLM_MAX_RETRIES` | no | `3` | Retries after a retryable failure (`408`, `429`, `5xx`, timeout, network error). Set `0` to disable. |
| `LLM_EXTRA_HEADERS` | no | — | JSON object of additional request headers, for example `{"X-Org":"team"}`. It must not set `Authorization`. |
| `LLM_SESSION_ID` | no | per-process UUID | Value of `x-opencode-session` on the Go channel. Only read when the header is not set through `LLM_EXTRA_HEADERS`. |

`LLM_API_KEY` 在所有工具输出和日志行中仅显示其首尾各四个字符（`oc_s…DKIc`）。

`OPENCODE_API_KEY` 已**弃用（需重命名）**：请将其重命名为 `LLM_API_KEY`。仍存在旧名称时，工具会发出警告。

## 渠道：Go 和 zen {#channels-go-and-zen}

OpenCode 通过两个端点提供相同的模型，但规则不同：

| Channel | `LLM_BASE_URL` | Requirement |
| --- | --- | --- |
| **Go** | `https://opencode.ai/inference/go/v1` | Every request must carry `x-opencode-session`; without it the endpoint answers `400 MissingSessionID`. |
| **zen** | `https://opencode.ai/zen/v1` | Pay-as-you-go: no session header, but a zero account balance answers `402 payment_required`. |

当基础 URL 路径包含 `/inference/go` 时，提供商会自动添加会话标头：

1. `LLM_EXTRA_HEADERS` 中显式指定的 `x-opencode-session` 优先，无论使用哪个通道；
2. 否则使用 `LLM_SESSION_ID`；
3. 否则为进程生成一个随机 UUID，并供每个请求复用（一批请求共享同一个会话）。

非 Go 通道的端点（`zen`、普通提供商 URL）不会附加此类标头。语言仓库的 `verify:llm` 会将判定结果打印为 `session header : auto`（或配置值，或 `(not needed)`），以便将 `400 MissingSessionID` 与错误的密钥区分开。

## 值的来源 {#where-the-values-come-from}

解析顺序中，第一个非空值生效：

1. `process.env`（CI 通过此方式提供取值）；
2. `<repository>/.env.local`；
3. `<workspace>/.env.local`，即仓库的上级目录。

`process.env` 中已存在的取值不会被文件覆盖。解析器支持 `KEY=VALUE`、`export KEY=VALUE`、`#` 注释行、单引号和双引号包裹的取值，以及行尾空白。

## GitHub Actions

在运行翻译的仓库（`mikrotik_manual_zh_hans`）中配置这些取值：

1. **Settings → Secrets and variables → Actions**；
2. **Variables** 选项卡（非密钥，在日志中可见）：
   - `LLM_BASE_URL`
   - `LLM_MODEL`
   - 可选：`LLM_TIMEOUT_MS`、`LLM_MAX_RETRIES`、`LLM_EXTRA_HEADERS`、`LLM_SESSION_ID`
3. **Secrets** 选项卡（掩码显示）：
   - `LLM_API_KEY`

翻译工作流必须将它们映射到作业环境中，例如：

```yaml
env:
  LLM_BASE_URL: ${{ vars.LLM_BASE_URL }}
  LLM_MODEL: ${{ vars.LLM_MODEL }}
  LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
  LLM_TIMEOUT_MS: ${{ vars.LLM_TIMEOUT_MS }}
  LLM_MAX_RETRIES: ${{ vars.LLM_MAX_RETRIES }}
```

如果变量为空，工具不会回退到默认端点或模型：本地化仓库的 `verify:llm --dry-run` 和翻译运行都会因缺少该名称而失败。

## 本地使用 {#local-use}

```bash
# run inside a locale repository (repo_zh_hans / repo_zh_hant); the hub has no
# tools/translate/verify-llm.mjs
cp .env.local.example .env.local
# fill in LLM_BASE_URL, LLM_MODEL and LLM_API_KEY
node tools/translate/verify-llm.mjs --dry-run
node tools/translate/verify-llm.mjs
```

`.env.local` 在两个仓库中都会被 git 忽略。将其放在仓库根目录和工作区根目录下均可生效；仓库根目录优先，而 `process.env` 优先于两者。

## 检查连接 {#checking-the-connection}

在语言区域仓库中，`npm run verify:llm -- --dry-run` 会校验变量、URL 格式和数值限值，打印键值已遮蔽的配置，然后以 `0` 退出（若缺少名称，则以 `1` 退出，并列出缺失的名称和搜索过的文件）。hub 没有此类脚本。

The same command sends one minimal request (`把 hello 翻译成中文`,
`max_tokens: 256`), prints the masked base URL, the model, the session-header
decision, the HTTP status, the elapsed time and the returned text. The answer
must contain Chinese text such as `你好`.

`max_tokens: 256`（而不是 32）是有意为之：推理模型会在给出答案前先流式输出其推理令牌，若设为 32，全部预算都消耗在推理上，导致 `content` 为空。出现这种情况时，工具会明确说明，打印 `reasoning_content` 的前 120 个字符，并以 `1` 退出，而不是报告笼统的“no content”。

| 结果 | 含义与修复方法 |
| --- | --- |
| `200` + 中文文本 | 连接正常。 |
| `400` `MissingSessionID` | Go 通道未收到 `x-opencode-session`。当 `LLM_BASE_URL` 包含 `/inference/go` 时，工具会自动添加该请求头；请检查 URL 是否为 Go 通道的 URL，或设置 `LLM_SESSION_ID`。 |
| `401` | `LLM_API_KEY` 无效或已被吊销。请更新密钥。 |
| `402` | 密钥有效，但账户没有余额（`zen` 为按量付费）。请充值，或改用 Go 通道。 |
| `404` | 端点或模型错误：检查 `LLM_BASE_URL`（通常以 `/v1` 结尾）以及准确的 `LLM_MODEL` ID。 |
| `429` | 触发速率限制：请等待、使用更小的批次，或调高 `LLM_MAX_RETRIES`。 |
| timeout | 调高 `LLM_TIMEOUT_MS`，或检查到提供商的网络访问。 |
| `content` 为空且 `reasoning_content` 非空 | 推理消耗了输出预算：调高 `max_tokens`，或改用非推理模型。 |
| 缺少变量 | 在环境变量、`<repo>/.env.local` 或 `<workspace>/.env.local` 中设置错误所列出的名称。 |

## 无需 LLM 配置的仓库 {#repositories-that-need-no-llm-configuration}

只有运行翻译工具链的仓库才需要 `LLM_*`：即各个语言区域的仓库，而非 hub 仓库。hub/内容仓库和英文站点构建不会调用 LLM，因此无需配置变量或机密；密钥只需保留在语言区域仓库中。
