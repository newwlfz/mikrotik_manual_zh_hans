---
sidebar_key: "cli-reference/tool/ping"
sidebar_position: 16
title: "ping"
source: https://manual.mikrotik.com/docs/cli-reference/tool/ping
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/ping 
**类型：** Command

向主机发送 ICMP 回显请求（IPv4）或 ICMPv6 回显请求（IPv6），并显示每次回复的往返时间、TTL 和状态，然后显示摘要。`/ping` 是 `/tool/ping` 的简写形式。使用 `arp-ping` 或 `nd-ping` 时，路由器改为发送 ARP 请求或 IPv6 邻居请求；将 MAC 地址指定为 `address` 时，发送 MAC Ping。在脚本中，该命令返回回复数量。完整文档请参阅 [Ping](/docs/cli-reference/tool/docs/diagnostics-monitoring-and-troubleshooting/ping)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="address (flags=46v%Dm)">要 Ping 的主机：IPv4 或 IPv6 地址、DNS 名称，或用于 MAC Ping 的 MAC 地址。路由器使用自身的 DNS 设置解析名称。IPv6 链路本地地址和 MAC 地址以接口作为后缀，例如 `fe80::1%ether1` 或 `00:11:22:33:44:55%ether1`；不带后缀的 MAC Ping 会从所有接口发出。详情请参阅[地址标志](/docs/cli-reference#address-flags)。</ArgTableRow>
<ArgTableRow arg="interval" typ="time">两次请求之间的时间，`00:00:00.010..00:00:05`（10 ms 至 5 s）。晚于该间隔到达的应答视为超时。默认值：1s。</ArgTableRow>
<ArgTableRow arg="size" typ="num">每个请求的大小（以字节为单位），按包含 IP 头的整个 IP 数据包计算，IPv4 为 `28..65535`，IPv6 为 `48..65535`。`size=1500` 是 Ethernet 链路上的全尺寸数据包。大于出接口 MTU 的请求会被分片，除非设置了 `do-not-fragment`。默认值：56。</ArgTableRow>
<ArgTableRow arg="ttl" typ="num">IPv4 请求的 TTL 和 IPv6 请求的跳数限制，`1..255`。默认值：IPv4 为 255，IPv6 为 64。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">在请求的 IPv4 报头中设置的 Differentiated Services Code Point，取值范围为 `0..63`；对 IPv6 请求无效。例如，`dscp=46`（Expedited Forwarding）会得到 ToS 字节 `0xb8`。默认值：0。</ArgTableRow>
<ArgTableRow arg="do-not-fragment" typ="switch">设置请求中的 Don't Fragment 标志，使其不分片。大于路径 MTU 的请求会失败：路径上链路 MTU 较小的路由器会以状态 `fragmentation needed and DF set` 应答；大于出接口 MTU 或路由器已学习到的路径 MTU 的请求，会以 `packet too large and cannot be fragmented` 失败。与 `size` 一起使用可查找路径 MTU。</ArgTableRow>
<ArgTableRow arg="src-address" typ="alt { ip-src-address: ipAddr
, ip6-src-address: ip6Addr
 }">请求的源地址。当测试需要特定地址时使用，例如用于测试 IPsec 站点到站点隧道的 LAN 地址。默认：路由的 `pref-src`，否则为出接口的地址。</ArgTableRow>
<ArgTableRow arg="arp-ping" typ="bool">发送 ARP 请求而不是 ICMP 回显请求，以到达直接连接的 IPv4 子网上丢弃 ICMP 的主机。需要 `interface`；如果没有，命令会失败并显示 `interface needs to be specified for arp ping`。`host` 显示应答主机的 MAC 地址。默认：否。</ArgTableRow>
<ArgTableRow arg="count" typ="num">要发送的请求数。未指定时，ping 会持续运行，直到使用 Ctrl-C 将其停止。在脚本中，该命令返回回复数。默认：无限制。</ArgTableRow>
<ArgTableRow arg="nd-ping" typ="bool">使用 IPv6 Neighbor Discovery 代替 ICMPv6 echo：路由器发送 Neighbor Solicitations（NS），并将 Neighbor Advertisement（NA）计为一次回复。仅适用于链路上的 IPv6 地址；全局地址还需要 `interface`。默认：否。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">请求发出的接口。当经由该接口的路由不覆盖目标地址时，路由器会将该目标视为直接连接在该接口上，并为其发送 ARP 请求。`arp-ping`、发往全局地址的 `nd-ping` 以及 IPv6 链路本地地址需要此项（也可以将接口作为地址后缀给出）。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">ping 运行所在的 VRF。仅接受 VRF；为策略路由而存在的路由表会被拒绝，并提示 `input does not match any value of vrf`。默认：main。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="seq" typ="num">该行所回应的请求编号。对多播请求的回复共享同一个编号。</ArgTableRow>
<ArgTableRow arg="host" typ="alt { ipv6-address: ip6Addr
, mac-address: macAddr
, ip-address: ipAddr
 }">回复的来源地址：主机，或路径上发送 ICMP 错误的路由器（参见 `status`）。对于 ARP ping 和 MAC ping，为作出应答的主机的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="size" typ="num">接收到的数据包大小，单位为字节。对于来自路由器的 ICMP 错误，为该消息的大小。</ArgTableRow>
<ArgTableRow arg="ttl" typ="num">接收到的数据包的 TTL（IPv4）或跳数限制（IPv6）。与发送方所用值的差值大致反映该回复经过了多少个路由器。</ArgTableRow>
<ArgTableRow arg="time" typ="time">往返时间：发送请求与收到回复之间的时间。</ArgTableRow>
<ArgTableRow arg="status" typ="string">
对于 IPv4 回复为空，否则表示请求发生了什么：
- `timeout` - 在 `interval` 内未收到回复。
- `net unreachable` - `host` 中的路由器没有到达目标网络的路由，或者该处的防火墙规则使用默认 `reject` 操作拒绝该数据包。
- `host unreachable` - `host` 中的路由器报告无法到达主机，或者该处的防火墙规则使用 `icmp-host-unreachable` 拒绝该数据包。
- `admin prohibited` - `host` 中的路由器上的防火墙规则拒绝该数据包。
- `TTL exceeded` - TTL 在 `host` 中的路由器上耗尽，通常是由路由环路导致的。
- `fragmentation needed and DF set` - `host` 中的路由器有一条 MTU 较小的链路，并且设置了 `do-not-fragment`。
- `packet too large and cannot be fragmented` - 请求大于出接口的 MTU 或学习到的路径 MTU，并且设置了 `do-not-fragment`。
- `no route to host` - 路由器没有到达该地址的路由；对于 `nd-ping`，该地址不位于直连子网上。
- `echo reply` - IPv6 echo reply。
</ArgTableRow>
<ArgTableRow arg="sent" typ="num">已发送的请求数。</ArgTableRow>
<ArgTableRow arg="received" typ="num">已接收的回复数。</ArgTableRow>
<ArgTableRow arg="packet-loss" typ="num">未收到回复的请求占比，以百分比表示。</ArgTableRow>
<ArgTableRow arg="min-rtt" typ="time">本次运行的最短往返时间。</ArgTableRow>
<ArgTableRow arg="avg-rtt" typ="time">本次运行的平均往返时间。</ArgTableRow>
<ArgTableRow arg="max-rtt" typ="time">本次运行的最长往返时间。</ArgTableRow>
</ArgTable>
