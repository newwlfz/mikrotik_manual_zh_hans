---
sidebar_key: "cli-reference/ip/proxy"
title: "proxy"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/proxy 
**类型：** Settings Directory

Web Proxy 设置。该代理转发其客户端的 HTTP、HTTPS（`CONNECT`）和 FTP 请求，以及通过 destination NAT 重定向至该代理的连接请求，并缓存 HTTP 响应。修改此菜单中的任何设置都会清除缓存。概要和示例请参阅 [Web Proxy](/docs/network-management/proxy/web-proxy)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Web Proxy 是否运行。默认：no。</ArgTableRow>
<ArgTableRow arg="src-address" typ="object { address: alt { address: ipAddr
, address6: ip6Addr
 }
 }">代理向服务器发起的连接所使用的源地址。该地址必须是路由器的地址；否则，以及在未设置该地址时，路由器使用由路由选择的源地址。默认：`::`（未设置）。</ArgTableRow>
<ArgTableRow arg="port" typ="multi { port: num [1 .. 65535]
 }">代理监听的 TCP 端口，或以逗号分隔的多个端口列表，例如 `8080,3128`。代理监听路由器的所有 IPv4 和 IPv6 地址，因此应使用防火墙规则保护该端口。要在规则中区分这些端口，请在 access、cache 和 direct 列表中使用 `local-port`。默认：8080。</ArgTableRow>
<ArgTableRow arg="anonymous" typ="bool">
代理是否将客户端信息告知服务器。
- `no`（默认） - 将 `Via: 1.1 <router address> (Mikrotik HttpProxy)`、`X-Forwarded-For: <client address>` 和 `X-Proxy-ID` 添加到发往服务器的请求中。当请求到达时已设置 `Via` 和 `X-Forwarded-For`（例如来自另一个代理），代理会将其条目添加到这些标头中。
- `yes` - 不发送上述任何标头。
</ArgTableRow>
<ArgTableRow arg="parent-proxy" typ="alt { host: ipAddr
, host6: ip6Addr
 }">另一个代理的 IPv4 或 IPv6 地址，该代理接收请求（包括 HTTPS（`CONNECT`）请求），但 [`/ip/proxy/direct`](/docs/cli-reference/ip/proxy/direct) 直接发送到服务器的请求除外。仅当 `parent-proxy-port` 不为 0 时使用父代理。无法访问父代理时，客户端会收到错误页面；路由器不会回退到直接连接。默认值：`::`（无）。</ArgTableRow>
<ArgTableRow arg="parent-proxy-port" typ="num">父代理的 TCP 端口。设置为 0 时，即使已设置 `parent-proxy`，也不使用父代理。默认值：0。</ArgTableRow>
<ArgTableRow arg="cache-administrator" typ="string">代理错误页面上显示为 `mailto:` 链接的名称或电子邮件地址，即错误页面模板的 `$(admin)` 变量（请参阅 [`reset-html`](/docs/cli-reference/ip/proxy/reset-html)）。默认值：webmaster。</ArgTableRow>
<ArgTableRow arg="max-cache-size" typ="alt { special: enum (none | unlimited) { none:0, unlimited:0xffffffff }
, value: num
 }">
缓存的最大总大小，单位为 KiB。
- `unlimited`（默认）- 无限制。RAM 缓存随后可使用路由器的大部分可用内存，因此在运行其他服务的路由器上应设置限制。
- `none` - 不缓存。
- 数字 - 以 KiB 为单位的限制。
</ArgTableRow>
<ArgTableRow arg="max-cache-object-size" typ="num">代理在缓存中存储的响应最大大小，单位为 KiB。更大的响应会直接送达客户端而不会被存储。默认值：2048KiB。</ArgTableRow>
<ArgTableRow arg="cache-on-disk" typ="bool">
代理存放缓存的位置。
- `no`（默认）- 存放在 RAM 中。
- `yes` - 存放在路由器的存储上，位于由 `cache-path` 指定的存储中，`/file` 会以类型 `web-proxy store` 显示该存储。
</ArgTableRow>
<ArgTableRow arg="max-client-connections" typ="num">代理同时服务的客户端连接最大数量。后续请求会等待，直到有连接空闲。默认值：600。</ArgTableRow>
<ArgTableRow arg="max-server-connections" typ="num">Default: 600.</ArgTableRow>
<ArgTableRow arg="max-fresh-time" typ="time">Default: 3d.</ArgTableRow>
<ArgTableRow arg="serialize-connections" typ="bool">默认：no。</ArgTableRow>
<ArgTableRow arg="always-from-cache" typ="bool">默认：no。</ArgTableRow>
<ArgTableRow arg="cache-hit-dscp" typ="num">DSCP 值，范围为 0 到 63，路由器为它从缓存中提供的响应数据包设置该值。用于在队列和防火墙规则中识别缓存命中。默认：4。</ArgTableRow>
<ArgTableRow arg="cache-path" typ="string">缓存目录的名称。设置 `cache-on-disk=yes` 后，路由器会在其存储上创建该目录，作为 `web-proxy store`。路径（例如磁盘上的 `usb1/web-proxy`）必须指向已存在的目录，否则路由器会以 `bad cache path` 拒绝该路径。该值不能为空。默认：web-proxy。</ArgTableRow>
</ArgTable>
