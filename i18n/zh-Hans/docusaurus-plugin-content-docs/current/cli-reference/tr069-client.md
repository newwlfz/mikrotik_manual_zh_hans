---
sidebar_key: "cli-reference/tr069-client"
sidebar_position: 39
title: "tr069-client"
source: https://manual.mikrotik.com/docs/cli-reference/tr069-client
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tr069-client 
**软件包：** tr069-client
**类型：** Settings Directory

TR-069（CWMP）客户端设置，用于将路由器连接到自动配置服务器（ACS）。仅当安装了 `tr069-client` 软件包时，此菜单才可用。有关配置方法以及路由器支持的 RPC，请参阅 [TR-069](/docs/management-tools/tr-069)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="enum (yes | no)">启用 CWMP 客户端。与 `acs-url` 一起启用后，客户端会与 ACS 启动会话。默认：`no`。</ArgTableRow>
<ArgTableRow arg="acs-url" typ="string">ACS 的 URL，使用 `http://` 或 `https://`，例如 `https://acs.example.com:7547/`。在 `check-certificate=yes` 的 HTTPS 场景下，证书存储中必须包含为 ACS 证书签名的 CA 证书。更改 URL 会使下一次 Inform 携带 `0 BOOTSTRAP` 事件，因此新的 ACS 会将路由器视为新设备。映射到 `Device.ManagementServer.URL`。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum"></ArgTableRow>
<ArgTableRow arg="username" typ="string">路由器发送给 ACS 用于 HTTP 身份验证的用户名。通过 HTTP 时，路由器在 ACS 请求凭据（HTTP 401）后发送凭据；通过 HTTPS 时，路由器在首次请求中发送凭据。</ArgTableRow>
<ArgTableRow arg="password" typ="string">路由器发送给 ACS 用于 HTTP 身份验证的密码。该值为敏感值：除非指定 `show-sensitive`，否则 `/export` 不会将其导出。更改密码不会启动会话；下一次计划会话或重试会话会使用新密码。</ArgTableRow>
<ArgTableRow arg="periodic-inform-enabled" typ="bool">每隔 `periodic-inform-interval` 与 ACS 启动一次会话。此类会话的 Inform 携带 `2 PERIODIC` 事件。映射到 `Device.ManagementServer.PeriodicInformEnable`。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="periodic-inform-interval" typ="time">周期性会话之间的间隔，从上次成功会话结束时开始计算。ACS 可通过 `Device.ManagementServer.PeriodicInformInterval` 修改该值（单位为秒）。最小值 `1s`。默认值：`1d`。</ArgTableRow>
<ArgTableRow arg="connection-request-username" typ="string">ACS 用于 Connection Request 的用户名，Connection Request 是 ACS 要求路由器启动会话的 HTTP 请求。路由器仅接受 HTTP Digest 认证。设置用户名和密码：两者均为空时，路由器接受使用空凭据的 Digest 请求。</ArgTableRow>
<ArgTableRow arg="connection-request-password" typ="string">ACS 用于 Connection Request 的密码（HTTP Digest 认证）。</ArgTableRow>
<ArgTableRow arg="connection-request-port" typ="num">路由器监听连接请求的 TCP 端口。路由器在每次 Inform 中向 ACS 报告完整 URL `http://<address>:<port>/<random path>`，作为 `Device.ManagementServer.ConnectionRequestURL`。防火墙必须接受来自 ACS 到该端口的连接；客户端不会添加防火墙规则。默认：`7547`。</ArgTableRow>
<ArgTableRow arg="provisioning-code" typ="string">路由器在每次 Inform 中向 ACS 发送的自由格式代码，作为 `Device.DeviceInfo.ProvisioningCode`。ACS 可使用它来对设备分组，例如按服务套餐或区域。</ArgTableRow>
<ArgTableRow arg="client-certificate" typ="enum (none)">当 ACS 请求客户端证书时，路由器在 TLS 握手中出示的证书存储中的证书（含其私钥）。默认：`none`。</ArgTableRow>
<ArgTableRow arg="check-certificate" typ="enum (yes | no)">验证 ACS 的 HTTPS 证书：该证书必须由证书存储中的 CA 签名，且其名称必须与 `acs-url` 中的主机匹配。设为 `no` 时，路由器会连接到该 URL 上的任意 HTTPS 服务器，并向其发送 `username` 和 `password`。默认：`yes`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="enum (disabled | initializing | error | waiting-url | running)">
客户端状态：
- `disabled` - `enabled=no`。
- `waiting-url` - 已启用，但 `acs-url` 为空。
- `running` - 已启用并配置了 ACS URL。会话失败时状态仍保持为 `running`；请检查 `last-session-error` 和 `retry-count`。
- `initializing`、`error` - 客户端报告的其他状态。
</ArgTableRow>
<ArgTableRow arg="last-session-error" typ="string">上次会话失败的原因，例如 `Connection refused`、`resolving error`、`Network unreachable`、`HTTP error code: 500`、`HTTP authentication error. Wrong username/password.` 或 `SSL:` 证书错误。会话成功后为空。</ArgTableRow>
<ArgTableRow arg="retry-count" typ="num">连续失败的会话数。客户端会以逐渐延长的延迟重试（最初以秒计，之后以分钟计），并在 Inform 的 `RetryCount` 中将该计数发送给 ACS。在会话成功、客户端被禁用以及重启后，重置为 0。</ArgTableRow>
</ArgTable>
