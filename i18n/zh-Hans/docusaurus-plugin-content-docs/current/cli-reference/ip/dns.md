---
sidebar_key: "cli-reference/ip/dns"
title: "dns"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dns
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/dns
**类型：** 设置目录

DNS 解析器和缓存的设置。路由器使用它们进行自身查询，并在启用 `allow-remote-requests=yes` 时响应客户端的 DNS 查询。该菜单的更改立即生效；此时到达的查询可能无响应，客户端将重新发送。缓存得以保留。概述和示例请参阅 [DNS](./dns.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="servers" typ="multi { servers: address (flags=46v)
 }">上游 DNS 服务器，IPv4 或 IPv6 地址，可选使用 `@<vrf>` 访问位于其他 VRF 中的服务器。路由器按所列顺序先尝试这些服务器，然后才使用 `dynamic-servers`。路由器等待 `query-server-timeout` 时间获取应答，随后尝试下一个服务器。当某个服务器应答后，路由器会在后续查询中继续使用该服务器。</ArgTableRow>
<ArgTableRow arg="use-doh-server" typ="string">DNS over HTTPS (DoH) 服务器的 URL，例如 `https://cloudflare-dns.com/dns-query`。设置后，路由器通过一条复用的 HTTPS 连接（TCP 端口 443）向该服务器发送所有查询，而 `servers` 和 `dynamic-servers` 仅用于解析 DoH 服务器的主机名（通过 UDP 端口 53 进行 A 和 AAAA 查询）；该主机名的静态条目同样有效。路由器不会回退到普通 DNS：当 DoH 服务器不应答时，客户端在 `query-total-timeout` 之后收到 SERVFAIL，日志中会显示 `dns,error DoH server connection error: ...`，例如 `Connection refused` 或 `timeout connecting`。静态 `FWD` 条目仍通过普通 DNS 使用各自指定的服务器。只能设置一个 DoH 服务器。ARM64 和 x86 设备（包括 CHR）使用 HTTP/2；其他架构使用 HTTP/1.1，因此要求 HTTP/2 的 DoH 服务（例如 Quad9）只能在 ARM64 和 x86 上使用。默认值：空。</ArgTableRow>
<ArgTableRow arg="verify-doh-cert" typ="bool">路由器是否根据 `/certificate` 和内置信任存储验证 DoH 服务器的证书。默认值：否。</ArgTableRow>
<ArgTableRow arg="doh-max-server-connections" typ="num">到 DoH 服务器的 HTTPS 连接的最大数量。默认值：5。</ArgTableRow>
<ArgTableRow arg="doh-max-concurrent-queries" typ="num">同时进行的 DoH 查询的最大数量。默认：50。</ArgTableRow>
<ArgTableRow arg="doh-timeout" typ="time">路由器等待 DoH 服务器响应的时间。默认：5s。</ArgTableRow>
<ArgTableRow arg="allow-remote-requests" typ="bool">路由器是否在其地址的 UDP 和 TCP 端口 53 上应答来自其他设备的 DNS 查询。设为 `no` 时，仅路由器自身使用解析器。默认防火墙会丢弃来自 WAN 侧的连接；请仅允许来自自有网络的端口 53 连接，以免路由器应答来自互联网的查询。默认：no。</ArgTableRow>
<ArgTableRow arg="max-udp-packet-size" typ="num">通过 UDP 传输的 DNS 消息的最大大小，单位为字节。默认：4096。</ArgTableRow>
<ArgTableRow arg="query-server-timeout" typ="time">路由器等待单个上游服务器响应的时长，超时后尝试下一个服务器。默认值：2s。</ArgTableRow>
<ArgTableRow arg="query-total-timeout" typ="time">路由器解析查询的总时长。若在此时间内没有服务器响应，客户端将收到 SERVFAIL 响应。请结合 `query-server-timeout` 与服务器数量进行设置。默认值：10s。</ArgTableRow>
<ArgTableRow arg="max-concurrent-queries" typ="num">可同时等待上游响应的最大查询数量。达到该限制时，路由器会丢弃新查询（包括可从缓存中回答的查询），直到某个等待中的查询完成。默认值：100。</ArgTableRow>
<ArgTableRow arg="max-concurrent-tcp-sessions" typ="num">来自客户端的最大同时 TCP 连接数。默认值：20。</ArgTableRow>
<ArgTableRow arg="cache-size" typ="num">DNS 缓存的大小，单位为 KiB。Adlist 条目也保存在缓存中。默认值：2048。</ArgTableRow>
<ArgTableRow arg="cache-max-ttl" typ="time">路由器在上游应答于缓存中保留的最长时间。上游服务器提供的更长 TTL 会被缩短为该值，客户端获得剩余时间。静态条目保留其自身的 `ttl`。默认值：1w。</ArgTableRow>
<ArgTableRow arg="address-list-extra-time" typ="time">在路由器删除由带有 `address-list` 的静态条目创建的动态地址列表条目之前，添加到应答 TTL 的时间。默认值：0s。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">当 `allow-remote-requests=yes` 时，解析器应答客户端所在的 VRF。其他 VRF 中的客户端不会获得应答；路由器自身的查询继续正常工作。不带 VRF 后缀的上游服务器通过主路由表访问；要访问其他 VRF 中的服务器，请在 `servers` 中将其写为 `address@vrf`，例如 `servers=10.0.0.1@vrf1,1.1.1.1`。默认值：main。</ArgTableRow>
<ArgTableRow arg="mdns-repeat-ifaces" typ="multi { iface_enum
 }">路由器在其间重复转发组播 DNS（mDNS）的接口。路由器在每个列出的接口上接收 IPv4 mDNS 数据包（UDP 端口 5353 发往 224.0.0.251），并从其自身地址通过其他列出的接口再次发送这些数据包，以便不同网络中的设备能够相互发现。IPv6 mDNS（ff02::fb）不会重复转发。路由器自行处理这些数据包，因此它们会经过防火墙的 input 链：input 规则不得在这些接口上丢弃 UDP 端口 5353（默认防火墙在 `LAN` 接口上接受该流量）。使用支持组播的接口，例如 Ethernet、VLAN、网桥或 EoIP 接口；WireGuard 等三层隧道不承载组播。默认：空（不重复转发）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="dynamic-servers" typ="multi { dynamic-servers: address (flags=46v)
 }">从其他服务获取的 DNS 服务器，例如通过 `use-peer-dns=yes` 从 DHCP Client 获取的服务器。路由器会在 `servers` 之后尝试使用这些服务器。</ArgTableRow>
<ArgTableRow arg="cache-used" typ="num">`cache-size` 中已使用的部分，单位为 KiB。</ArgTableRow>
</ArgTable>
