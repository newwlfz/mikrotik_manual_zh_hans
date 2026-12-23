---
sidebar_key: "cli-reference/ip/service"
title: "service"
source: https://manual.mikrotik.com/docs/cli-reference/ip/service
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/service 
**类型：** Directory

路由器的管理和服务监听器包括 WinBox、SSH、Telnet、FTP、Web 服务器（HTTP 使用 `www`，HTTPS 使用 `www-ssl`）、API（`api`、`api-ssl`）和反向代理。每个条目设置服务接受客户端连接的端口、地址和 VRF，以及 TLS 服务的证书。不能添加服务，只能更改和禁用现有服务。该列表还显示动态条目：包括其他功能和 Container 正在监听的端口，以及与该服务已建立的连接。Web 服务器的组成部分（WebFig、REST API 和图表）见 [`/ip/service/webserver`](/docs/cli-reference/ip/service/webserver)。概述和 RouterOS 使用的端口列表见 [服务](/docs/system-information-and-utilities/services)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">由 RouterOS 创建的动态条目：其他功能或 Container 正在监听的端口（例如 `btest`、`discover`、`resolver`、`dhcp`、`upnp`），或与 `c` 标志一同显示的、已建立的到服务的连接。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">服务已禁用，未监听其端口。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">服务无法按当前设置运行，例如因为另一个服务已占用该端口。原因以注释形式显示，例如 `cannot bind to port 80: Address in use (12)`。</ArgTableRow>
<ArgTableRow arg="c" typ="connection">该条目是已建立的到服务的连接。`local` 和 `remote` 显示连接的地址。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="port" typ="num">服务监听的 TCP 端口，`1..65535`。如果其他服务已在该端口上监听，该条目会变为无效（`I`）。默认值取决于服务：`ftp` 为 21，`ssh` 为 22，`telnet` 为 23，`www` 为 80，`www-ssl` 为 443，`winbox` 为 8291，`api` 为 8728，`api-ssl` 为 8729，`reverse-proxy` 为 443。</ArgTableRow>
<ArgTableRow arg="address" typ="object { address: alt { address: ipPrefix
, address: ip6Prefix
 }
 }" deprecated="1">`available-from` 的已弃用名称。使用 `address` 设置的值会写入 `available-from`。</ArgTableRow>
<ArgTableRow arg="available-from" typ="object { address: alt { address: ipPrefix
, address: ip6Prefix
 }
 }">允许使用该服务的客户端的 IPv4 和 IPv6 前缀。来自其他地址的客户端仍可建立 TCP 连接，但路由器随后会关闭连接而不为该客户端提供服务，因此端口仍可见。若要对不受信任的网络隐藏服务，还需在防火墙 input 链中丢弃相应流量。留空表示任意地址。默认值：空。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none) { none:0 }">服务向 TLS 客户端出示的证书。适用于 `www-ssl`、`api-ssl` 和 `reverse-proxy`。设为 `none` 时，`www-ssl` 和 `api-ssl` 仅接受匿名 Diffie-Hellman 密码套件：连接会被加密，但路由器不会证明其身份，浏览器和 cURL 等工具无法连接。请为 HTTPS 设置证书。对于 `reverse-proxy`，自身未配置证书的规则将使用该证书（参见 [`/ip/reverse-proxy`](/docs/cli-reference/ip/reverse-proxy)）。默认值：none。</ArgTableRow>
<ArgTableRow arg="tls-version" typ="enum (any | only-1.2 | only-1.3 | min-1.2 | min-1.3) { any:0, only-1.2:2, only-1.3:3, min-1.2:4, min-1.3:5 }">
服务接受的 TLS 版本。适用于 TLS 服务。
- `any`（默认）：TLS 1.0、1.1 和 1.2。
- `only-1.2`：仅 TLS 1.2。
</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">服务监听所在的 VRF。默认：main。</ArgTableRow>
<ArgTableRow arg="max-sessions" typ="num">服务的最大并发会话数，`1..1000`。默认：20。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="container" typ="enum () { :0 }">监听该端口的 Container 名称，用于 Container 创建的动态条目。</ArgTableRow>
<ArgTableRow arg="netns" typ="num">监听该端口的 Container 的网络命名空间编号，用于由 Container 创建的动态条目。</ArgTableRow>
<ArgTableRow arg="name" typ="string">服务名称。对于动态条目，指监听该端口或保持该连接的功能或程序。</ArgTableRow>
<ArgTableRow arg="proto" typ="enum ()">端口的传输协议：`tcp` 或 `udp`。</ArgTableRow>
<ArgTableRow arg="local" typ="ip6Addr">已建立连接的路由器地址（带有 `c` 标志的条目）。</ArgTableRow>
<ArgTableRow arg="remote" typ="composite { ip: ip6Addr
, port: num
 }">已建立连接的客户端地址和端口（带 `c` 标志的条目）。</ArgTableRow>
</ArgTable>
