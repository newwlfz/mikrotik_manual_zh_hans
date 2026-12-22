---
title: "socks"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/socks
captured_at: '2026-12-12T06:33:11.813Z'
---

-----------

## ip/socks
**类型：** 设置目录

SOCKS 代理服务器在其 TCP 端口接受 SOCKS 客户端连接，并将其转发至所请求的目标，同时应用 [`access`](/docs/7.25/cli-reference/ip/access) 规则和可选的 [`users`](/docs/7.25/cli-reference/ip/users) 身份验证。有关详细信息，请参阅 [SOCKS](../../network-management/socks.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Whether the SOCKS proxy server runs. Default: `no`.</ArgTableRow>
<ArgTableRow arg="port" typ="num">TCP port the proxy listens on. Default: `1080`.</ArgTableRow>
<ArgTableRow arg="connection-idle-timeout" typ="time">Time after which an idle proxied connection is terminated. Default: `2m`.</ArgTableRow>
<ArgTableRow arg="max-connections" typ="num">Maximum number of simultaneous proxied connections, `1` to `500`. Default: `200`.</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">VRF the proxy listens in. With a VRF other than `main`, the port is reachable only inside that VRF. Default: `main`.</ArgTableRow>
<ArgTableRow arg="version" typ="enum (4 | 5)">
SOCKS protocol version the server accepts.
- `4` (default) - Accept only SOCKS4 clients.
- `5` - Accept only SOCKS5 clients. Required for password authentication and for the [`socksify`](./socksify.md) service, which always speaks SOCKS5.
</ArgTableRow>
<ArgTableRow arg="auth-method" typ="enum (none | password)">
Authentication the server requires from clients.
- `none` (default) - No authentication.
- `password` - Clients must authenticate with a username and password from [`users`](/docs/7.25/cli-reference/ip/users). If no users exist, every connection is rejected.
</ArgTableRow>
</ArgTable>
