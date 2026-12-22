---
title: "packet"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/sniffer/packet
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/sniffer/packet 
**类型：** 目录

上次运行 [`start`](./start.md) 捕获的数据包，保存在内存中，在嗅探器停止后保留 10 分钟，或保留至下次启动。`time` 以秒为单位计数，从捕获开始计时，显示精确到微秒。参阅 [数据包嗅探器](../../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="time" typ="num">数据包相对于抓包起始时间的时间偏移，以秒为单位，精确到微秒。</ArgTableRow>
<ArgTableRow arg="num" typ="num">数据包序号，从第一个捕获的数据包起为 0。</ArgTableRow>
<ArgTableRow arg="direction" typ="enum (rx | tx) { rx:0, tx:1 }">数据包相对于路由器的方向，`rx` 表示接收，`tx` 表示发送。</ArgTableRow>
<ArgTableRow arg="src-mac" typ="macAddr">帧的源 MAC 地址，仅对具有 MAC 地址的接口显示，例如 Ethernet、WiFi、EoIP、VXLAN 或 VLAN。</ArgTableRow>
<ArgTableRow arg="dst-mac" typ="macAddr">帧的目的 MAC 地址，仅对具有 MAC 地址的接口显示，例如 Ethernet、WiFi、EoIP、VXLAN 或 VLAN。</ArgTableRow>
<ArgTableRow arg="vlan" typ="object { vlan: composite { id: num
, prio: [ num]
 }
 }">帧的 VLAN 标签，显示为 `id:priority`。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">捕获数据包的接口。</ArgTableRow>
<ArgTableRow arg="src-address" typ="composite { address: alt { ip: ipAddr
, ipv6: ip6Addr
 }
, port: enum ()
 }">数据包的源 IP 地址和源端口，显示为 `address:port`。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="composite { address: alt { ip: ipAddr
, ipv6: ip6Addr
 }
, port: enum ()
 }">数据包的目标 IP 地址和目标端口，显示为 `address:port`。</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum ()">帧的 MAC（L2）协议，例如 `ip`、`arp` 或 `ipv6`。</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="enum (ip) { ip:0 }">数据包的 IP 协议，例如 `icmp`、`tcp` 或 `udp`。</ArgTableRow>
<ArgTableRow arg="size" typ="num">帧的总大小（以字节为单位），包括 L2 头。</ArgTableRow>
<ArgTableRow arg="cpu" typ="num">处理数据包所用的 CPU 核心。</ArgTableRow>
<ArgTableRow arg="ip-packet-size" typ="num">IP 数据包的大小，单位为字节。</ArgTableRow>
<ArgTableRow arg="ip-header-size" typ="num">IP 报头的大小，单位为字节。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">IP 报头中的 DSCP（Differentiated Services Code Point）字段。</ArgTableRow>
<ArgTableRow arg="ecn" typ="num">ECN（显式拥塞通知）字段，位于 IP 头部。</ArgTableRow>
<ArgTableRow arg="identification" typ="num">标识字段，位于 IP 头部。</ArgTableRow>
<ArgTableRow arg="fragment-offset" typ="num">分片偏移字段，位于 IP 头部。</ArgTableRow>
<ArgTableRow arg="ttl" typ="num">生存时间字段，位于 IP 头部。</ArgTableRow>
<ArgTableRow arg="tcp-flags" typ="multi { array-id, flag: enum (fin | syn | rst | psh | ack | urg | ece | cwr) { fin:0, syn:1, rst:2, psh:3, ack:4, urg:5, ece:6, cwr:7 }
 }">数据包的 TCP 标志：`fin`、`syn`、`rst`、`psh`、`ack`、`urg`、`ece` 或 `cwr`。</ArgTableRow>
<ArgTableRow arg="data" typ="string">以十六进制格式表示的捕获数据包内容。</ArgTableRow>
</ArgTable>
