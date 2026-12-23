---
sidebar_key: "cli-reference/tool/traceroute"
sidebar_position: 25
title: "traceroute"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traceroute
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/traceroute 
**类型：** Command

跟踪到目标主机的路径：发送 TTL 递增的探测数据包，并列出作出响应的路由器，提供每一跳的丢包和往返统计信息。该跟踪每秒重复一次，直至手动停止、`count` 轮次完成或 `duration` 结束。有关示例以及如何解读结果，请参阅 [Traceroute](/docs/cli-reference/tool/traceroute)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="address (flags=46viD)">目标的 IP 或 IPv6 地址，或 DNS 名称。名称由路由器的 DNS 解析器解析。请参阅 [address flags](/docs/cli-reference#address-flags)。</ArgTableRow>
<ArgTableRow arg="port" typ="num">使用 `protocol=udp` 的探测数据包的目标 UDP 端口。每个探测数据包都使用相同的端口。默认值：33434。</ArgTableRow>
<ArgTableRow arg="size" typ="num">每个探测数据包作为完整 IP 数据包的大小（以字节为单位），包括 IP 头部。默认值：28，即不带有效载荷的 IPv4 探测数据包。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">在探测数据包的 IP 头部中设置的 DSCP 值。</ArgTableRow>
<ArgTableRow arg="do-not-fragment" typ="switch">在探测数据包的 IP 头中设置 Don't Fragment 标志。当 `size` 较大时，路径上链路较小的路由器会响应 `fragmentation needed from <address>`。</ArgTableRow>
<ArgTableRow arg="use-dns" typ="bool">显示各跳的主机名而不是其地址。主机名通过路由器的 DNS 解析器使用反向 DNS 查询获取；没有反向 DNS 记录的跳保留其地址。默认：否。</ArgTableRow>
<ArgTableRow arg="count" typ="num">要运行的轮数。未指定 `count` 时，跟踪每秒重复一次，直到停止。默认：不限。</ArgTableRow>
<ArgTableRow arg="max-hops" typ="num">要尝试的最高 TTL：当目标不响应时，在尝试这么多跳后结束该轮。默认：30。</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum (icmp | udp)">
探测类型。
- `icmp`（默认）- ICMP 回显请求。目的端以回显应答进行回复。
- `udp` - 发送到 `port` 的 UDP 数据报。目的端以 ICMP 端口不可达消息进行应答。
</ArgTableRow>
<ArgTableRow arg="src-address" typ="alt { ipv6-address: ip6Addr
, ip-address: ipAddr
 }">探测的源地址。与源地址匹配的路由规则将应用于探测。默认：路由的 `pref-src`，否则为出接口的地址。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">每个探测在发送下一个探测之前等待其应答的时间。默认：1s。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">探测所用路由表所属的 VRF。仅接受 VRF；为策略路由创建的路由表会被拒绝。默认：main。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">用于发送探测的接口。当没有经过该接口的路由覆盖目标时，路由器会将目标视为直接连接在该接口上，并为其发送 ARP 请求。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="object { address: alt { name: string
, address: ip6Addr
 }
 }">应答该跳的路由器地址，或在使用 `use-dns=yes` 时为其主机名。若发往该跳的探测均无应答，则为空。</ArgTableRow>
<ArgTableRow arg="loss" typ="num">发往该跳的探测中未获得应答的比例。</ArgTableRow>
<ArgTableRow arg="sent" typ="num">发往该跳的探测数量。</ArgTableRow>
<ArgTableRow arg="last" typ="num">来自该跳的最后一个应答的往返时间。当最后一次探测未收到应答时，打印的表格显示 `timeout`。</ArgTableRow>
<ArgTableRow arg="avg" typ="num">来自该跳的应答的平均往返时间。</ArgTableRow>
<ArgTableRow arg="best" typ="num">来自该跳的应答的最短往返时间。</ArgTableRow>
<ArgTableRow arg="worst" typ="num">来自该跳的应答的最长往返时间。</ArgTableRow>
<ArgTableRow arg="std-dev" typ="num">该跳往返时间的标准差：即各轮之间往返时间的波动程度。</ArgTableRow>
<ArgTableRow arg="status" typ="string">该跳给出的错误答复（而非超时），例如 `network unreachable from 203.0.113.1`（无路由，或防火墙 `reject` 使用默认消息）、`host unreachable from 203.0.113.1`、`packet filtered from 203.0.113.1`（防火墙以管理性禁止方式拒绝探测）或 `fragmentation needed from 203.0.113.6`（使用 `do-not-fragment` 时探测数据包大于下一链路的 MTU）。本轮在该跳处结束。该跳正常答复时为空。</ArgTableRow>
<ArgTableRow arg="error" typ="string"></ArgTableRow>
</ArgTable>
