---
sidebar_key: "cli-reference/tool/sniffer"
title: "sniffer"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/sniffer 
**类型：** Settings Directory

数据包嗅探器设置：捕获的数据包（`filter-*` 设置）、保存位置（内存和文件），以及是否流式传输到 TZSP 接收器。[`start`](/docs/cli-reference/tool/sniffer/start) 和 [`quick`](/docs/cli-reference/tool/sniffer/quick) 未指定过滤参数时，使用已保存的过滤条件。指定过滤参数时，仅使用本次运行指定的过滤条件；已保存的过滤条件不适用，且不会更改。详情请参阅 [数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="only-headers" typ="bool">仅保存数据包头部，不保存载荷。数据包列表仍会显示原始数据包大小。默认：no。</ArgTableRow>
<ArgTableRow arg="memory-limit" typ="num">用于捕获数据包的内存，单位为 KiB（10..4294967295）。超出部分按 `memory-scroll` 的设置处理。默认：100KiB。</ArgTableRow>
<ArgTableRow arg="memory-scroll" typ="bool">达到 `memory-limit` 时的处理方式：`yes` 用新数据包替换最旧的数据包，因此内存中保留的是最新的数据包；`no` 保留最先捕获的数据包，不再保存后续数据包。默认：yes。</ArgTableRow>
<ArgTableRow arg="file-name" typ="file">sniffer 运行期间将捕获的数据包写入的文件，格式为 pcapng。每次启动都会覆盖该文件。如果路径位于其他磁盘上（例如 `usb1/capture.pcap`），文件会写入该磁盘。留空（默认）时，数据包仅保存在内存中；之后可使用 [`save`](/docs/cli-reference/tool/sniffer/save) 将其写入文件。</ArgTableRow>
<ArgTableRow arg="file-limit" typ="num">`file-name` 的大小限制，单位为 KiB（10..4294967295）。当文件达到该限制时，嗅探器停止向该文件写入，但仍继续运行。默认值：1000KiB。</ArgTableRow>
<ArgTableRow arg="streaming-enabled" typ="bool">将每个捕获的数据包以 TZSP（版本 1、以太网封装、完整帧）通过 UDP 发送到 `streaming-server`，例如发送到 Wireshark。默认值：否。</ArgTableRow>
<ArgTableRow arg="streaming-server" typ="composite { ip: ipAddr
, port: [ enum ()]
 }">TZSP 流的接收方：一个地址，或 `address:port`。未指定端口时使用 37008。默认值：0.0.0.0:37008。</ArgTableRow>
<ArgTableRow arg="max-packet-size" typ="num">最大数据包大小，单位为字节（2048..65536）。默认值：2048。</ArgTableRow>
<ArgTableRow arg="filter-stream" typ="bool">使用 `yes` 时，嗅探器不会捕获其流式传输到 `streaming-server` 的数据包，也不会捕获发往 `streaming-server` 地址或从该地址发出的 ICMP 数据包，即使流式传输已关闭也是如此。当要嗅探朝向流接收器的接口时，请设为 `yes`：设为 `no` 时，流数据包会被捕获并再次流式传输，形成循环。默认：no。</ArgTableRow>
<ArgTableRow arg="filter-interface" typ="object { interface: iface_enum
 }">要嗅探的接口。留空（默认）时嗅探所有接口；通过网桥发往路由器或从路由器发出的数据包会先在网桥上显示一次，再在网桥端口上显示一次。</ArgTableRow>
<ArgTableRow arg="filter-mac-address" typ="object { mac-address-element: super { !
, mac-address-with-mask: composite { mac: macAddr
, mask: [ macAddr]
 }
 }
 }">最多 16 个 MAC 地址，或带掩码的 MAC 地址；当帧的源 MAC 地址或目的 MAC 地址匹配时即匹配。在条目前加 `!` 可将其取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-src-mac-address" typ="object { mac-address-element: super { !
, mac-address-with-mask: composite { mac: macAddr
, mask: [ macAddr]
 }
 }
 }">最多 16 个源 MAC 地址，或带掩码的 MAC 地址。在条目前加 `!` 可将其取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-dst-mac-address" typ="object { mac-address-element: super { !
, mac-address-with-mask: composite { mac: macAddr
, mask: [ macAddr]
 }
 }
 }">最多 16 个目标 MAC 地址，或带掩码的 MAC 地址。在条目开头加上 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-mac-protocol" typ="object { mac-protocol-element: super { !
, protocol: alt { mac-protocol: enum ()
, protocol-number: num [ .. 65535]
 }
 }
 }">最多 16 个 MAC（L2）协议，可按 EtherType 编号（0..65535）或名称指定：`802.2`（0x0004）、`arp`（0x0806）、`capsman`（0x88BB）、`dot1x`（0x888E）、`homeplug-av`（0x88E1）、`ip`（0x0800）、`ipv6`（0x86DD）、`ipx`（0x8137）、`lacp`（0x8809）、`lldp`（0x88CC）、`loop-protect`（0x9003）、`macsec`（0x88E5）、`mpls-multicast`（0x8848）、`mpls-unicast`（0x8847）、`mvrp`（0x88F5）、`packing-compr`、`packing-simple`、`pppoe`（0x8864）、`pppoe-discovery`（0x8863）、`rarp`（0x8035）、`romon`（0x88BF）、`service-vlan`（0x88A8）、`vlan`（0x8100）。带 VLAN 标签的帧匹配的是标签内部的协议，而不是 `vlan`；使用 `filter-vlan` 选择 VLAN。在条目开头加上 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-ip-address" typ="object { ip-address-element: super { !
, ip-address-with-mask: composite { ip: ipAddr
, mask: [ num [ .. 32]]
 }
 }
 }">最多 16 个 IPv4 地址或前缀；数据包的源地址或目标地址匹配时，该数据包即匹配。在条目开头加上 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-src-ip-address" typ="object { ip-address-element: super { !
, ip-address-with-mask: composite { ip: ipAddr
, mask: [ num [ .. 32]]
 }
 }
 }">最多 16 个 IPv4 源地址或前缀。在条目开头加上 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-dst-ip-address" typ="object { ip-address-element: super { !
, ip-address-with-mask: composite { ip: ipAddr
, mask: [ num [ .. 32]]
 }
 }
 }">最多 16 个目标 IPv4 地址或前缀。在条目之前加 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-ipv6-address" typ="object { ipv6-address-element: super { !
, ipv6-prefix: ip6Prefix
 }
 }">最多 16 个 IPv6 前缀；当数据包的源地址或目标地址与之匹配时即匹配。在条目之前加 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-src-ipv6-address" typ="object { ipv6-address-element: super { !
, ipv6-prefix: ip6Prefix
 }
 }">最多 16 个源 IPv6 前缀。在条目之前加 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-dst-ipv6-address" typ="object { ipv6-address-element: super { !
, ipv6-prefix: ip6Prefix
 }
 }">最多 16 个目标 IPv6 前缀。在条目之前加 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-ip-protocol" typ="object { ip-protocol-element: super { !
, ip-protocol: enum ()
 }
 }">最多 16 个 IP 或 IPv6 协议，可按编号或名称指定：`dccp`、`ddp`、`egp`、`encap`、`etherip`、`ggp`、`gre`、`hmp`、`icmp`、`icmpv6`、`idpr-cmtp`、`igmp`、`ipencap`、`ipip`、`ipsec-ah`、`ipsec-esp`、`ipv6-encap`、`ipv6-frag`、`ipv6-nonxt`、`ipv6-opts`、`ipv6-route`、`iso-tp4`、`l2tp`、`ospf`、`pim`、`pup`、`rdp`、`rspf`、`rsvp`、`sctp`、`st`、`tcp`、`udp`、`udp-lite`、`vmtp`、`vrrp`、`xns-idp`、`xtp`。在条目前加上 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-port" typ="object { port-element: super { !
, port: enum ()
 }
 }">最多 16 个端口，可按编号或名称指定，例如 `ssh`、`dns`、`bootps`（67）或 `bootpc`（68）；只要数据包的源端口或目的端口与其中任意一项匹配，该数据包即匹配。在条目前加上 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-src-port" typ="object { port-element: super { !
, port: enum ()
 }
 }">最多 16 个源端口，可按编号或名称指定。在条目前加上 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-dst-port" typ="object { port-element: super { !
, port: enum ()
 }
 }">最多 16 个目的端口，可按编号或名称指定。在条目前加上 `!` 表示取反。留空（默认）表示不进行过滤。</ArgTableRow>
<ArgTableRow arg="filter-vlan" typ="object { cpu-element: super { !
, vlan: num [ .. 4095]
 }
 }">最多 16 个 VLAN ID（0..4095）。它匹配携带这些标记的接口（例如 trunk 端口）上的带标记帧；IP 和 MAC 过滤器匹配标记内部的数据包。在 VLAN 接口本身上，数据包不带标记，因此不会匹配。在条目前面加 `!` 表示取反。留空（默认）表示不过滤。</ArgTableRow>
<ArgTableRow arg="filter-cpu" typ="object { cpu-element: super { !
, cpu: num
 }
 }">处理该数据包的 CPU 核心。在条目前面加 `!` 表示取反。留空（默认）表示不过滤。</ArgTableRow>
<ArgTableRow arg="filter-size" typ="object { size-element: super { !
, size-range: range [0 .. 65535]
 }
 }">数据包大小或大小范围，单位为字节（0..65535），例如 `1000-1500`。在条目前面加 `!` 表示取反。留空（默认）表示不过滤。</ArgTableRow>
<ArgTableRow arg="filter-direction" typ="enum (any | tx | rx) { any:0, tx:1, rx:2 }">
捕获方向。
- `any`（默认）- 接收和发送的数据包。
- `rx` - 接收的数据包。这些数据包在防火墙之前被捕获，因此即使被防火墙规则丢弃，也仍会被捕获。
- `tx` - 发送的数据包，在防火墙之后捕获。
</ArgTableRow>
<ArgTableRow arg="filter-operator-between-entries" typ="enum (or | and) { or:0, and:1 }">
一个过滤器的各条目如何组合。不同过滤器始终组合：数据包必须匹配所有已设置的过滤器。
- `or`（默认）：当数据包匹配过滤器的任意条目时，即匹配该过滤器。
- `and`：仅当数据包匹配过滤器的所有条目时，才匹配该过滤器，例如同时匹配 `filter-ip-address=192.168.88.10/32,192.168.88.1/32` 的两个地址。
</ArgTableRow>
<ArgTableRow arg="quick-rows" typ="num">未指定 `rows` 参数时，[`quick`](/docs/cli-reference/tool/sniffer/quick) 显示的数据包数量。默认：20。</ArgTableRow>
<ArgTableRow arg="quick-show-frame" typ="bool">未指定 `show-frame` 参数时，[`quick`](/docs/cli-reference/tool/sniffer/quick) 是否显示帧内容。默认：no。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="running" typ="bool">嗅探器运行期间为 `yes`。</ArgTableRow>
</ArgTable>
