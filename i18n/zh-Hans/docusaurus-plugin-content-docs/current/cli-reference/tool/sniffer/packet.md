---
sidebar_key: "cli-reference/tool/sniffer/packet"
sidebar_position: 3
title: "packet"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/packet
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## tool/sniffer/packet 
**类型：** 目录

上次运行 [`start`](./start.md) 捕获的数据包，保存在内存中，在嗅探器停止后保留 10 分钟，或保留至下次启动。`time` 以秒为单位计数，从捕获开始计时，显示精确到微秒。参阅 [数据包嗅探器](../../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="time" typ="num">数据包相对于捕获开始的时间偏移，单位为秒，精度为微秒。</ArgTableRow>
<ArgTableRow arg="num" typ="num">数据包序号，第一个捕获的数据包从 0 开始编号。</ArgTableRow>
<ArgTableRow arg="direction" typ="enum (rx | tx) { rx:0, tx:1 }">数据包相对于路由器的方向，`rx` 表示接收，`tx` 表示发送。</ArgTableRow>
<ArgTableRow arg="src-mac" typ="macAddr">帧的源 MAC 地址，仅对具有 MAC 地址的接口显示，例如 Ethernet、WiFi、EoIP、VXLAN 或 VLAN。</ArgTableRow>
<ArgTableRow arg="dst-mac" typ="macAddr">帧的目标 MAC 地址，仅对具有 MAC 地址的接口显示，例如 Ethernet、WiFi、EoIP、VXLAN 或 VLAN。</ArgTableRow>
<ArgTableRow arg="vlan" typ="object { vlan: composite { id: num
, prio: [ num]
 }
 }">帧的 VLAN 标签，显示为 `id:priority`。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">捕获该数据包的接口。</ArgTableRow>
<ArgTableRow arg="src-address" typ="composite { address: alt { ip: ipAddr
, ipv6: ip6Addr
 }
, port: enum ()
 }">数据包的源 IP 地址和源端口，显示为 `address:port`。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="composite { address: alt { ip: ipAddr
, ipv6: ip6Addr
 }
, port: enum ()
 }">数据包的目的 IP 地址和目的端口，显示为 `address:port`。</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum ()">帧的 MAC（L2）协议，例如 `ip`、`arp` 或 `ipv6`。</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="enum (ip) { ip:0 }">数据包的 IP 协议，例如 `icmp`、`tcp` 或 `udp`。</ArgTableRow>
<ArgTableRow arg="size" typ="num">帧总大小（以字节为单位），包括 L2 头。</ArgTableRow>
<ArgTableRow arg="cpu" typ="num">处理该数据包的 CPU 核心。</ArgTableRow>
<ArgTableRow arg="ip-packet-size" typ="num">IP 数据包的字节大小。</ArgTableRow>
<ArgTableRow arg="ip-header-size" typ="num">IP 报头的字节大小。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">IP 报头的 DSCP（差分服务代码点，Differentiated Services Code Point）字段。</ArgTableRow>
<ArgTableRow arg="ecn" typ="num">IP 报头的 ECN（显式拥塞通知，Explicit Congestion Notification）字段。</ArgTableRow>
<ArgTableRow arg="identification" typ="num">IP 报头的标识字段。</ArgTableRow>
<ArgTableRow arg="fragment-offset" typ="num">IP 报头的分片偏移字段。</ArgTableRow>
<ArgTableRow arg="ttl" typ="num">IP 报头的生存时间字段。</ArgTableRow>
<ArgTableRow arg="tcp-flags" typ="multi { array-id, flag: enum (fin | syn | rst | psh | ack | urg | ece | cwr) { fin:0, syn:1, rst:2, psh:3, ack:4, urg:5, ece:6, cwr:7 }
 }">数据包的 TCP 标志：`fin`、`syn`、`rst`、`psh`、`ack`、`urg`、`ece` 或 `cwr`。</ArgTableRow>
<ArgTableRow arg="data" typ="string">以十六进制格式表示的捕获数据包内容。</ArgTableRow>
</ArgTable>
