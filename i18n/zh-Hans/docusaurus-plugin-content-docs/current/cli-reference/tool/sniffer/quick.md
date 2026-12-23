---
sidebar_key: "cli-reference/tool/sniffer/quick"
sidebar_position: 5
title: "quick"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/quick
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/sniffer/quick 
**类型：** Command

实时显示匹配的数据包，直到使用 <kbd>Q</kbd> 停止或达到 `duration` 指定的时长。过滤参数为 [`/tool/sniffer`](/docs/cli-reference/tool/sniffer/docs/cli-reference/tool/sniffer) 的 `filter-*` 设置（不带 `filter-` 前缀），`vlan-id` 对应 `filter-vlan`。未指定过滤参数时，应用已保存的过滤条件；指定过滤参数时，仅应用指定的过滤条件，已保存的设置不变。嗅探器正在运行时，`quick` 无法运行（`already running`）。`proplist` 用于选择列，例如 `proplist=interface,time,dir,src-address,dst-address,protocol,size`。详情请参阅 [数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="rows" typ="num">输出中显示的最大数据包数量。默认值：`quick-rows` 设置（20）。</ArgTableRow>
<ArgTableRow arg="show-frame" typ="bool">是否在输出中显示原始帧内容。默认值：`quick-show-frame` 设置（no）。</ArgTableRow>
<ArgTableRow arg="interface" typ="object { interface: iface_enum
 }">用于捕获流量的接口或接口列表。当同时包含网桥和网桥端口时，经过网桥的数据包会在网桥上显示一次，并在网桥端口上显示一次。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="object { mac-address-element: super { !
, mac-address-with-mask: composite { mac: macAddr
, mask: [ macAddr]
 }
 }
 }">过滤器：仅捕获与 MAC 地址或带掩码的 MAC 地址匹配的帧。</ArgTableRow>
<ArgTableRow arg="src-mac-address" typ="object { mac-address-element: super { !
, mac-address-with-mask: composite { mac: macAddr
, mask: [ macAddr]
 }
 }
 }">筛选：仅捕获源 MAC 地址匹配或 MAC 地址与掩码匹配的帧。</ArgTableRow>
<ArgTableRow arg="dst-mac-address" typ="object { mac-address-element: super { !
, mac-address-with-mask: composite { mac: macAddr
, mask: [ macAddr]
 }
 }
 }">筛选：仅捕获目标 MAC 地址匹配或 MAC 地址与掩码匹配的帧。</ArgTableRow>
<ArgTableRow arg="mac-protocol" typ="object { mac-protocol-element: super { !
, protocol: alt { mac-protocol: enum ()
, protocol-number: num [ .. 65535]
 }
 }
 }">筛选：仅捕获 MAC（L2）协议匹配的帧。</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="object { ip-protocol-element: super { !
, ip-protocol: enum ()
 }
 }">筛选：仅捕获 IP 协议匹配的数据包。</ArgTableRow>
<ArgTableRow arg="ip-address" typ="object { ip-address-element: super { !
, ip-address-with-mask: composite { ip: ipAddr
, mask: [ num [ .. 32]]
 }
 }
 }">筛选：仅捕获 IP 地址或子网匹配的数据包。</ArgTableRow>
<ArgTableRow arg="src-ip-address" typ="object { ip-address-element: super { !
, ip-address-with-mask: composite { ip: ipAddr
, mask: [ num [ .. 32]]
 }
 }
 }">筛选：仅捕获源 IP 地址或子网匹配的数据包。</ArgTableRow>
<ArgTableRow arg="dst-ip-address" typ="object { ip-address-element: super { !
, ip-address-with-mask: composite { ip: ipAddr
, mask: [ num [ .. 32]]
 }
 }
 }">筛选：仅捕获目标 IP 地址或子网匹配的数据包。</ArgTableRow>
<ArgTableRow arg="ipv6-address" typ="object { ipv6-address-element: super { !
, ipv6-prefix: ip6Prefix
 }
 }">筛选：仅捕获 IPv6 地址或前缀匹配的数据包。</ArgTableRow>
<ArgTableRow arg="src-ipv6-address" typ="object { ipv6-address-element: super { !
, ipv6-prefix: ip6Prefix
 }
 }">过滤器：仅捕获源 IPv6 地址或前缀匹配的数据包。</ArgTableRow>
<ArgTableRow arg="dst-ipv6-address" typ="object { ipv6-address-element: super { !
, ipv6-prefix: ip6Prefix
 }
 }">过滤器：仅捕获目标 IPv6 地址或前缀匹配的数据包。</ArgTableRow>
<ArgTableRow arg="port" typ="object { port-element: super { !
, port: enum ()
 }
 }">过滤器：仅捕获源端口或目标端口匹配的数据包。</ArgTableRow>
<ArgTableRow arg="src-port" typ="object { port-element: super { !
, port: enum ()
 }
 }">过滤器：仅捕获源端口匹配的数据包。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="object { port-element: super { !
, port: enum ()
 }
 }">过滤器：仅捕获目的端口匹配的数据包。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="object { vlan-element: super { !
, vlan: num [ .. 4095]
 }
 }">过滤器：仅捕获 VLAN ID 匹配的帧。</ArgTableRow>
<ArgTableRow arg="direction" typ="enum (any | tx | rx) { any:0, tx:1, rx:2 }">
过滤器：捕获方向。
- `any`（默认）- 接收和发送的数据包。
- `rx` - 接收的数据包。这些数据包在防火墙之前捕获，因此被防火墙规则丢弃的数据包仍会被捕获。
- `tx` - 发送的数据包，在防火墙之后捕获。
</ArgTableRow>
<ArgTableRow arg="operator-between-entries" typ="enum (or | and) { or:0, and:1 }">
过滤器的条目组合方式。
- `or`（默认）- 当数据包匹配该过滤器中的任意条目时，即匹配该过滤器。
- `and` - 当数据包匹配该过滤器中的所有条目时，才匹配该过滤器。
</ArgTableRow>
<ArgTableRow arg="cpu" typ="object { cpu-element: super { !
, cpu: num
 }
 }">筛选：仅捕获由指定 CPU 核心处理的数据包。</ArgTableRow>
<ArgTableRow arg="size" typ="object { size-element: super { !
, size-range: range [0 .. 65535]
 }
 }">筛选：仅捕获大小或字节大小范围匹配的数据包。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">捕获该数据包的接口。</ArgTableRow>
<ArgTableRow arg="time" typ="num">数据包相对于捕获开始的时间偏移，单位为秒，精度为微秒。</ArgTableRow>
<ArgTableRow arg="num" typ="num">数据包序号，第一个捕获的数据包从 0 开始编号。</ArgTableRow>
<ArgTableRow arg="dir" typ="enum (<- | ->) { <-:0, ->:1 }">数据包方向，`<-` 表示接收，`->` 表示发送。</ArgTableRow>
<ArgTableRow arg="src-mac" typ="macAddr">帧的源 MAC 地址，仅对具有 MAC 地址的接口显示，例如 Ethernet、WiFi、EoIP、VXLAN 或 VLAN。</ArgTableRow>
<ArgTableRow arg="dst-mac" typ="macAddr">帧的目标 MAC 地址，仅对具有 MAC 地址的接口显示，例如 Ethernet、WiFi、EoIP、VXLAN 或 VLAN。</ArgTableRow>
<ArgTableRow arg="vlan" typ="composite { id: num [ .. 4095]
, priority: num [ .. 7]
 }">帧的 VLAN 标签，显示为 `id:priority`。</ArgTableRow>
<ArgTableRow arg="src-address" typ="composite { address: alt { ip: ipAddr
, ipv6: ip6Addr
, descr: string
 }
, port: enum ()
 }">数据包的源 IP 地址和源端口，显示为 `address:port`。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="composite { address: alt { ip: ipAddr
, ipv6: ip6Addr
 }
, port: enum ()
 }">数据包的目的 IP 地址和目的端口，显示为 `address:port`。</ArgTableRow>
<ArgTableRow arg="protocol" typ="composite { mac-protocol: enum ()
, ip-protocol: enum (ip) { ip:0 }
 }">帧的 MAC（L2）协议及其 IP 协议，例如 `ip:icmp`。</ArgTableRow>
<ArgTableRow arg="size" typ="num">帧总大小（以字节为单位），包括 L2 头。</ArgTableRow>
<ArgTableRow arg="cpu" typ="num">处理该数据包的 CPU 核心。</ArgTableRow>
<ArgTableRow arg="fp" typ="bool">数据包是否在快速路径中处理。</ArgTableRow>
<ArgTableRow arg="raw" typ="string">十六进制格式的原始帧内容，在启用 `show-frame` 参数时显示。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">IP 报头的 DSCP（差分服务代码点，Differentiated Services Code Point）字段。</ArgTableRow>
<ArgTableRow arg="ecn" typ="num">IP 报头的 ECN（显式拥塞通知，Explicit Congestion Notification）字段。</ArgTableRow>
<ArgTableRow arg="fragment-offset" typ="num">IP 报头的分片偏移字段。</ArgTableRow>
<ArgTableRow arg="identification" typ="num">IP 报头的标识字段。</ArgTableRow>
<ArgTableRow arg="ip-header-size" typ="num">IP 报头的字节大小。</ArgTableRow>
<ArgTableRow arg="ip-packet-size" typ="num">IP 数据包的字节大小。</ArgTableRow>
<ArgTableRow arg="tcp-flags" typ="super { tcp-flags: multi { array-id, flag: enum (fin | syn | rst | psh | ack | urg | ece | cwr) { fin:0, syn:1, rst:2, psh:3, ack:4, urg:5, ece:6, cwr:7 }
 }
 }">数据包的 TCP 标志：`fin`、`syn`、`rst`、`psh`、`ack`、`urg`、`ece` 或 `cwr`。</ArgTableRow>
<ArgTableRow arg="ttl" typ="num">IP 报头的生存时间字段。</ArgTableRow>
</ArgTable>
