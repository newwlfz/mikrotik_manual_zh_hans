---
sidebar_key: "cli-reference/ip/firewall/connection/tracking"
sidebar_position: 1
title: "tracking"
source: https://manual.mikrotik.com/docs/cli-reference/ip/firewall/connection/tracking
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/firewall/connection/tracking 
**类型：** Settings Directory

连接跟踪的设置和状态。请参阅 [Connection tracking](/docs/firewall-and-quality-of-service/connection-tracking)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="enum (auto | yes | no) { auto:0, yes:1, no:2 }">
连接跟踪是否生效。
- `auto`（默认）：在路由器启用 filter、Mangle 或 NAT 规则之前，连接跟踪处于关闭状态，IPv4 和 IPv6 分别判断。仅配置 RAW 规则不会启动连接跟踪。
- `yes`：即使没有防火墙规则，IPv4 和 IPv6 也都会启用连接跟踪。
- `no`：连接跟踪关闭。需要连接跟踪的防火墙规则（例如包含 `connection-state` 的规则和 masquerade 规则）会带有 `I` 标记，且不匹配任何数据包。
</ArgTableRow>
<ArgTableRow arg="tcp-syn-sent-timeout" typ="time">路由器已收到首个 SYN 数据包但尚未收到回复的 TCP 连接的超时时间。默认：5s。</ArgTableRow>
<ArgTableRow arg="tcp-syn-received-timeout" typ="time">收到首个 SYN 数据包的回复后、直至握手完成的 TCP 连接的超时时间。默认：5s。</ArgTableRow>
<ArgTableRow arg="tcp-established-timeout" typ="time">处于空闲状态的已建立 TCP 连接的超时时间。默认：1d。</ArgTableRow>
<ArgTableRow arg="tcp-fin-wait-timeout" typ="time">首个 FIN 数据包之后 TCP 连接的超时时间。默认值：10s。</ArgTableRow>
<ArgTableRow arg="tcp-close-wait-timeout" typ="time">TCP 连接处于 `close-wait` 状态且正在关闭时的超时时间。默认值：10s。</ArgTableRow>
<ArgTableRow arg="tcp-last-ack-timeout" typ="time">TCP 连接处于 `last-ack` 状态且正在关闭时的超时时间。默认值：10s。</ArgTableRow>
<ArgTableRow arg="tcp-time-wait-timeout" typ="time">TCP 连接在双方均已关闭后处于 `time-wait` 状态时的超时时间。默认值：10s。</ArgTableRow>
<ArgTableRow arg="tcp-close-timeout" typ="time">`close` 状态下 TCP 连接的超时时间。默认：10s。</ArgTableRow>
<ArgTableRow arg="tcp-max-retrans-timeout" typ="time">数据包被重传但未被确认的 TCP 连接的超时时间。默认：5m。</ArgTableRow>
<ArgTableRow arg="tcp-unacked-timeout" typ="time">已建立的 TCP 连接在已发送数据尚未被确认时的超时时间。默认：5m。</ArgTableRow>
<ArgTableRow arg="loose-tcp-tracking" typ="bool">
当来自 TCP 连接中部的数据包与连接列表中的任何条目都不匹配时，路由器的处理方式。
- `yes`（默认）- 路由器根据该数据包创建条目，连接继续。
- `no` - 该数据包无效。
</ArgTableRow>
<ArgTableRow arg="liberal-tcp-tracking" typ="bool">TCP 跟踪是否宽松（内核参数 `nf_conntrack_tcp_be_liberal`）。当设置为 `no` 时，超出其连接窗口的 TCP 段会使该数据包变为 `invalid`。当设置为 `yes` 时，路由器会接受超出窗口的 TCP 段。这可能会放行原本会被 `connection-state=invalid` 匹配器捕获的畸形数据包，并增加受某些规避技术影响的风险。仅在排查故障或绕过已知问题时启用。默认值：no。</ArgTableRow>
<ArgTableRow arg="udp-timeout" typ="time">非流式 UDP 连接的超时时间：该连接仅在单一方向看到过数据包，或仅有一次请求和应答。默认值：30s。</ArgTableRow>
<ArgTableRow arg="udp-stream-timeout" typ="time">双向均有数据包流动的 UDP 连接的超时时间。此类条目带有 `A`（assured）标志。默认值：3m。</ArgTableRow>
<ArgTableRow arg="icmp-timeout" typ="time">ICMP 连接（例如 ping）的超时时间。默认值：10s。</ArgTableRow>
<ArgTableRow arg="generic-timeout" typ="time">连接跟踪没有自带超时的协议（例如 IPIP）的连接超时。默认值：10m。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="active-ipv4" typ="bool">连接跟踪当前是否对 IPv4 生效。</ArgTableRow>
<ArgTableRow arg="active-ipv6" typ="bool">连接跟踪当前是否对 IPv6 生效。</ArgTableRow>
<ArgTableRow arg="max-entries" typ="num">连接列表可容纳的条目数。该值取决于 RAM 容量。路由器启动时不会创建最大大小的列表：列表会按需增长，只要有可用的空闲 RAM，最多可增长到 1048576 个条目。</ArgTableRow>
<ArgTableRow arg="total-entries" typ="num">列表中的连接总数，IPv4 和 IPv6 合计。</ArgTableRow>
<ArgTableRow arg="total-ip4-entries" typ="num">列表中 IPv4 连接的数量。</ArgTableRow>
<ArgTableRow arg="total-ip6-entries" typ="num">列表中 IPv6 连接的数量。</ArgTableRow>
</ArgTable>
