---
sidebar_key: "cli-reference/ip/reverse-proxy"
sidebar_position: 18
title: "reverse-proxy"
source: https://manual.mikrotik.com/docs/cli-reference/ip/reverse-proxy
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/reverse-proxy 
**条件：** !smips
**类型：** 目录

每条规则将单个主机名的 HTTPS 请求转发到 HTTP 服务器。反向代理在 [`/ip/service`](./service.md) 的 `reverse-proxy` 服务端口上接受 HTTPS 连接，选择 `sni` 与客户端发送的服务器名称相匹配的规则，使用该规则的证书终止 TLS，并将请求以 HTTP 形式转发到 `ip-address` 和 `port`。仅当存在至少一条已启用的规则时，该服务端口才打开。概览和示例请参阅 [反向代理](./reverse-proxy.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该规则处于禁用状态。新创建的规则默认启用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该规则由 RouterOS 为带有 `use-https=yes` 和 Web 界面的 Container 应用创建（请参阅 [`/app`](../app.md)）。其 `sni` 是应用 URL 的主机名，证书则是 `/app/settings` 中设置的证书。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="sni" typ="string" mandatory="1">该规则提供服务的主机名。该名称与客户端在 TLS 握手中发送的服务器名称（SNI）进行比较，必须完全匹配；诸如 `*.example.com` 的通配符不匹配任何内容。如果服务器名称不匹配任何规则，路由器将关闭连接，并在 `rproxy` 日志中显示 `no matching rule for <name>`。</ArgTableRow>
<ArgTableRow arg="ip-address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }" mandatory="1">请求转发到的服务器的 IPv4 或 IPv6 地址。路由器从其自身地址发起连接，并以 HTTP/1.1 转发每个请求。它保留 `Host` 头，并添加包含客户端地址的 `X-Forwarded-For` 和 `X-Real-Ip`、`X-Forwarded-Proto: https`、`X-Forwarded-Host` 以及 `Forwarded`。</ArgTableRow>
<ArgTableRow arg="port" typ="num" mandatory="1">服务器的 TCP 端口。即使端口为 443，路由器也始终使用明文 HTTP 连接，因此服务器必须在该端口上接受 HTTP。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)">路由器向此规则的客户端出示的证书，例如为 `sni` 主机名签发的证书。设置为 `none` 时，使用 [`/ip/service`](./service.md) 中 `reverse-proxy` 服务的证书。如果该项也为 `none`，则 TLS 握手失败，`rproxy` 日志会显示 `certificate missing for rule <sni>`。默认：none。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">路由器用于连接服务器的 VRF。规则的 `ip-address` 必须在该 VRF 中可达；否则客户端会收到 `502 Bad Gateway` 响应。反向代理接受客户端连接所用的 VRF 需单独设置，即通过 [`/ip/service`](./service.md) 中 `reverse-proxy` 服务的 `vrf` 进行设置。默认：main。</ArgTableRow>
</ArgTable>
