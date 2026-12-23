---
sidebar_key: "cli-reference/ip/socks"
title: "socks"
source: https://manual.mikrotik.com/docs/cli-reference/ip/socks
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/socks 
**类型：** Settings Directory

SOCKS 代理服务器在其 TCP 端口接受 SOCKS 客户端连接，并将其转发至所请求的目标，同时应用 [`access`](/docs/cli-reference/ip/socks/access) 规则和可选的 [`users`](/docs/cli-reference/ip/socks/users) 身份验证。有关详细信息，请参阅 [SOCKS](/docs/cli-reference/ip/socks)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">是否运行 SOCKS 代理服务器。默认：`no`。</ArgTableRow>
<ArgTableRow arg="port" typ="num">代理监听的 TCP 端口。默认：`1080`。</ArgTableRow>
<ArgTableRow arg="connection-idle-timeout" typ="time">空闲的代理连接被终止前的时间。默认：`2m`。</ArgTableRow>
<ArgTableRow arg="max-connections" typ="num">同时进行的代理连接最大数量，取值范围为 `1` 到 `500`。默认：`200`。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">代理监听所在的 VRF。如果 VRF 不是 `main`，则该端口只能在该 VRF 内部访问。默认值：`main`。</ArgTableRow>
<ArgTableRow arg="version" typ="enum (4 | 5)">
服务器接受的 SOCKS 协议版本。
- `4`（默认）- 仅接受 SOCKS4 客户端。
- `5` - 仅接受 SOCKS5 客户端。密码认证和 [`socksify`](/docs/cli-reference/ip/socksify) 服务需要此项，该服务始终使用 SOCKS5。
</ArgTableRow>
<ArgTableRow arg="auth-method" typ="enum (none | password)">
服务器要求客户端提供的认证方式。
- `none`（默认）- 不进行认证。
- `password` - 客户端必须使用 [`users`](/docs/cli-reference/ip/socks/users) 中的用户名和密码进行认证。如果没有任何用户，则所有连接都会被拒绝。
</ArgTableRow>
</ArgTable>
