---
title: "tr069-client"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tr069-client
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tr069-client
**软件包：** tr069-client
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="enum (yes | no)">启用或禁用 CWMP 协议。</ArgTableRow>
<ArgTableRow arg="acs-url" typ="string">自动配置服务器（ACS）的 URL。如果通过 HTTPS 访问 ACS，则必须在客户端证书存储中导入 Root CA，以验证 ACS 服务器证书。</ArgTableRow>
<ArgTableRow arg="username" typ="string">CPE 用于向 ACS 进行身份验证的 HTTP 认证用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">CPE 用于向 ACS 进行身份验证的 HTTP 认证密码。</ArgTableRow>
<ArgTableRow arg="periodic-inform-enabled" typ="bool">启用或禁用 CPE 周期性发起会话。计时器在每次会话成功后启动。当会话由周期时间间隔发起时，Inform RPC 中包含一个“2 PERIODIC”事件。映射到 `Device.ManagementServer.PeriodicInformEnable`。</ArgTableRow>
<ArgTableRow arg="periodic-inform-interval" typ="time">周期性 Inform 的计时器间隔。映射到 `Device.ManagementServer.PeriodicInformInterval`。</ArgTableRow>
<ArgTableRow arg="connection-request-username" typ="string">ACS 用于通过连接请求向 CPE 进行身份验证的用户名。</ArgTableRow>
<ArgTableRow arg="connection-request-password" typ="string">ACS 用于通过连接请求向 CPE 进行身份验证的密码。</ArgTableRow>
<ArgTableRow arg="connection-request-port" typ="num">CPE 监听来自 ACS 的 Connection Requests 的端口。</ArgTableRow>
<ArgTableRow arg="provisioning-code" typ="string">设备的预置代码。</ArgTableRow>
<ArgTableRow arg="client-certificate" typ="enum (none)">证书存储中的证书，可供 ACS 用于额外身份验证。</ArgTableRow>
<ArgTableRow arg="check-certificate" typ="enum (yes | no)">是否检查 ACS 服务器证书。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="enum (disabled | initializing | error | waiting-url | running)">CWMP 客户端的信息状态。Disabled 表示协议已禁用；waiting-url 表示协议已启用但未配置 ACS URL；running 表示 CWMP 配置正确，并将在发生事件时与 ACS 通信。</ArgTableRow>
<ArgTableRow arg="last-session-error" typ="string">用户友好的错误描述，用于说明上一次会话未能成功完成的原因。</ArgTableRow>
<ArgTableRow arg="retry-count" typ="num">连续未成功会话计数。如果大于 0，last-session-error 应指示错误。会话成功、协议禁用或重新启动时，该计数重置为 0。</ArgTableRow>
</ArgTable>
