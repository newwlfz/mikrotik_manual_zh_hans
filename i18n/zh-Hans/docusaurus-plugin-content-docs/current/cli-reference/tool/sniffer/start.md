---
sidebar_key: "cli-reference/tool/sniffer/start"
sidebar_position: 7
title: "start"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/start
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/sniffer/start 
**类型：** Command

使用 [`/tool/sniffer`](/docs/cli-reference/tool/sniffer/docs/cli-reference/tool/sniffer) 中的设置启动嗅探器。过滤器参数使用去掉 `filter-` 前缀的 `filter-*` 设置（`interface`、`ip-address`、`port`、`ip-protocol`），`vlan-id` 对应 `filter-vlan`。传入过滤器参数时，本次运行仅使用给定的过滤器；已保存的过滤器不适用，也不会更改。嗅探器运行期间，路由器会关闭 IPv4 快速路径，FastTrack 也随之关闭。执行 [`stop`](/docs/cli-reference/tool/sniffer/stop) 后，捕获的数据包供 [`packet`](/docs/cli-reference/tool/sniffer/packet)、[`protocol`](/docs/cli-reference/tool/sniffer/protocol)、[`host`](/docs/cli-reference/tool/sniffer/host) 和 [`connection`](/docs/cli-reference/tool/sniffer/connection) 使用，在内存中保留 10 分钟或直至下次启动。详情请参阅[数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="object { interface: iface_enum
 }">本次运行中要嗅探的接口。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="object { mac-address-element: super { !
, mac-address-with-mask: composite { mac: macAddr
, mask: [ macAddr]
 }
 }
 }">最多 16 个 MAC 地址，或带掩码的 MAC 地址；当帧的源 MAC 地址或目标 MAC 地址匹配时即匹配。在条目前面加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="src-mac-address" typ="object { mac-address-element: super { !
, mac-address-with-mask: composite { mac: macAddr
, mask: [ macAddr]
 }
 }
 }">最多 16 个源 MAC 地址，或带掩码的 MAC 地址。在条目前面加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="dst-mac-address" typ="object { mac-address-element: super { !
, mac-address-with-mask: composite { mac: macAddr
, mask: [ macAddr]
 }
 }
 }">最多 16 个目标 MAC 地址，或带掩码的 MAC 地址。在条目前面加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="mac-protocol" typ="object { mac-protocol-element: super { !
, protocol: alt { mac-protocol: enum ()
, protocol-number: num [ .. 65535]
 }
 }
 }">最多 16 个 MAC（L2）协议，可用名称或编号（0..65535）指定，例如 `ip`、`arp`、`ipv6` 或 `802.2`。在条目开头添加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="object { ip-protocol-element: super { !
, ip-protocol: enum ()
 }
 }">最多 16 个 IP 或 IPv6 协议，可用名称或编号指定，例如 `icmp`、`tcp` 或 `udp`。在条目开头添加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="ip-address" typ="object { ip-address-element: super { !
, ip-address-with-mask: composite { ip: ipAddr
, mask: [ num [ .. 32]]
 }
 }
 }">最多 16 个 IPv4 地址或前缀；数据包的源地址或目的地址匹配时即命中。在条目开头添加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="src-ip-address" typ="object { ip-address-element: super { !
, ip-address-with-mask: composite { ip: ipAddr
, mask: [ num [ .. 32]]
 }
 }
 }">最多 16 个源 IPv4 地址或前缀。在条目开头添加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="dst-ip-address" typ="object { ip-address-element: super { !
, ip-address-with-mask: composite { ip: ipAddr
, mask: [ num [ .. 32]]
 }
 }
 }">最多 16 个目标 IPv4 地址或前缀。在条目前加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="ipv6-address" typ="object { ipv6-address-element: super { !
, ipv6-prefix: ip6Prefix
 }
 }">最多 16 个 IPv6 前缀；数据包的源地址或目标地址匹配时即匹配。在条目前加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="src-ipv6-address" typ="object { ipv6-address-element: super { !
, ipv6-prefix: ip6Prefix
 }
 }">最多 16 个源 IPv6 前缀。在条目前加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="dst-ipv6-address" typ="object { ipv6-address-element: super { !
, ipv6-prefix: ip6Prefix
 }
 }">最多 16 个目标 IPv6 前缀。在条目前加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="port" typ="object { port-element: super { !
, port: enum ()
 }
 }">最多 16 个端口，可按编号或名称（如 `ssh` 或 `telnet`）指定；当数据包的源端口或目的端口匹配时即匹配。在条目前加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="src-port" typ="object { port-element: super { !
, port: enum ()
 }
 }">最多 16 个源端口，可按编号或名称指定。在条目前加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="object { port-element: super { !
, port: enum ()
 }
 }">最多 16 个目的端口，可按编号或名称指定。在条目前加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="object { vlan-element: super { !
, vlan: num [ .. 4095]
 }
 }">最多 16 个 VLAN ID（0..4095）。在条目前加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="direction" typ="enum (any | tx | rx) { any:0, tx:1, rx:2 }">
本次捕获的方向。
- `any`（默认）- 接收和发送的数据包。
- `rx` - 接收的数据包。它们在防火墙之前捕获，因此被防火墙规则丢弃的数据包仍会被捕获。
- `tx` - 发送的数据包，在防火墙之后捕获。
</ArgTableRow>
<ArgTableRow arg="operator-between-entries" typ="enum (or | and) { or:0, and:1 }">
本次运行中一个过滤器的各条目如何组合。
- `or`（默认）- 数据包匹配过滤器的任一条目时，即与该过滤器匹配。
- `and` - 数据包仅在匹配过滤器的所有条目时，才与该过滤器匹配。
</ArgTableRow>
<ArgTableRow arg="cpu" typ="object { cpu-element: super { !
, cpu: num
 }
 }">处理数据包的 CPU 核心。在条目前加 `!` 表示取反。</ArgTableRow>
<ArgTableRow arg="size" typ="object { size-element: super { !
, size-range: range [0 .. 65535]
 }
 }">数据包大小或大小范围（单位字节，0..65535），例如 `1000-1500`。在条目前加 `!` 表示取反。</ArgTableRow>
</ArgTable>
