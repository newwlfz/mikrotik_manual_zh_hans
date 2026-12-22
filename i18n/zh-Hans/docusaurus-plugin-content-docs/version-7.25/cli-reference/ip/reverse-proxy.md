---
title: "reverse-proxy"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/reverse-proxy
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/reverse-proxy 
**条件：** !smips
**类型：** 目录

每条规则将单个主机名的 HTTPS 请求转发到 HTTP 服务器。反向代理在 [`/ip/service`](./service.md) 的 `reverse-proxy` 服务端口上接受 HTTPS 连接，选择 `sni` 与客户端发送的服务器名称相匹配的规则，使用该规则的证书终止 TLS，并将请求以 HTTP 形式转发到 `ip-address` 和 `port`。仅当存在至少一条已启用的规则时，该服务端口才打开。概览和示例请参阅 [反向代理](../../network-management/proxy/reverse-proxy.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该规则处于禁用状态。新建规则默认启用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该规则由 RouterOS 为启用了 `use-https=yes` 且带有 Web 界面的 Container 应用创建（参见 [`/app`](../app.md)）。其 `sni` 为该应用 URL 的主机名，证书为 `/app/settings` 中设置的证书。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="sni" typ="string" mandatory="1">规则所服务的主机名。该名称会与客户端在 TLS 握手中发送的服务器名称（SNI）进行比较，必须完全匹配；诸如 `*.example.com` 的通配符不会匹配任何内容。如果服务器名称与任何规则都不匹配，路由器将关闭连接，`rproxy` 日志中会显示 `no matching rule for <name>`。</ArgTableRow>
<ArgTableRow arg="ip-address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }" mandatory="1">请求所转发到的服务器的 IPv4 或 IPv6 地址。路由器从自身地址发起连接，并将每个请求以 HTTP/1.1 转发。它会保留 `Host` 头，并添加包含客户端地址的 `X-Forwarded-For` 和 `X-Real-Ip`、`X-Forwarded-Proto: https`、`X-Forwarded-Host` 以及 `Forwarded`。</ArgTableRow>
<ArgTableRow arg="port" typ="num" mandatory="1">服务器的 TCP 端口。路由器始终以纯 HTTP 连接，端口为 443 时也是如此，因此服务器必须在此端口上接受 HTTP。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)">路由器向本规则的客户端出示的证书，例如为 `sni` 主机名签发的证书。当此项为 `none` 时，使用 [`/ip/service`](./service.md) 中 `reverse-proxy` 服务的证书。当该项也为 `none` 时，TLS 握手失败，`rproxy` 日志中显示 `certificate missing for rule <sni>`。默认值：none。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum"></ArgTableRow>
</ArgTable>
