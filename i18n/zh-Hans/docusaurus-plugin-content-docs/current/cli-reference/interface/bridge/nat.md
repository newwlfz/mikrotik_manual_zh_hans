---
sidebar_key: "cli-reference/interface/bridge/nat"
title: "nat"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/nat
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/bridge/nat 
**类型：** Directory

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="all" typ="switch">显示所有规则条目。</ArgTableRow>
<ArgTableRow arg="static" typ="switch">仅显示静态配置的规则。</ArgTableRow>
<ArgTableRow arg="dynamic" typ="switch">仅显示动态创建的规则。</ArgTableRow>
<ArgTableRow arg="chain" typ="enum" mandatory="1">规则所在的网桥防火墙链。可以是内置链或用户定义的链。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (accept | passthrough | drop | jump | return | log | mark-packet | set-priority | src-nat | dst-nat | redirect | arp-reply) { accept:0, passthrough:1, drop:2, jump:3, return:4, log:5, mark-packet:6, set-priority:11, src-nat:7, dst-nat:8, redirect:9, arp-reply:10 }">
数据包匹配规则时要执行的操作：
- `accept` - 接受数据包。不执行任何操作，数据包被放行，并且不再处理该链中的后续规则。
- `passthrough` - 忽略此规则并继续处理下一条规则。行为与禁用规则相同，区别在于该数据包会被计数。
- `drop` - 静默丢弃数据包，不发送 ICMP 拒绝消息。
- `jump` - 跳转到由 `jump-target` 参数指定的链。
- `return` - 返回到执行跳转之前的链。
- `log` - 记录数据包日志。
- `mark-packet` - 标记数据包，以便稍后使用该标记。
- `set-priority` - 为通过可承载优先级的链路（例如 VLAN 或启用了 WMM 的无线接口）发出的数据包设置由 `new-priority` 指定的优先级。
- `src-nat` - 修改数据包的源 MAC 地址。仅在 srcnat 链中有效。
- `dst-nat` - 修改数据包的目的 MAC 地址。仅在 dstnat 链中有效。
- `redirect` - 将数据包重定向到网桥本身。仅在 dstnat 链中有效。
- `arp-reply` - 使用指定的 MAC 地址回复 ARP 请求。此规则会忽略其他所有数据包。仅在 dstnat 链中有效。
默认值：accept。
</ArgTableRow>
<ArgTableRow arg="jump-target" typ="enum ()">指定 `action=jump` 时用于处理数据包的用户自定义防火墙链。</ArgTableRow>
<ArgTableRow arg="new-packet-mark" typ="enum ()">要为匹配的数据包设置的 packet mark。</ArgTableRow>
<ArgTableRow arg="to-src-mac-address" typ="macAddr">当选择 `action=src-nat` 时，放入以太网帧中的源 MAC 地址。</ArgTableRow>
<ArgTableRow arg="to-dst-mac-address" typ="macAddr">选择 `action=dst-nat` 时要放入以太网帧中的目标 MAC 地址。</ArgTableRow>
<ArgTableRow arg="to-arp-reply-mac-address" typ="macAddr">选择 `action=arp-reply` 时要放入以太网帧和 ARP 载荷中的源 MAC 地址。</ArgTableRow>
<ArgTableRow arg="new-priority" typ="num">匹配数据包的新优先级。可以是 VLAN、WMM 或 MPLS EXP 优先级。也可以设置内部优先级，详情请参阅数据包流文章。</ArgTableRow>
<ArgTableRow arg="passthrough" typ="bool">如果数据包被该规则匹配，则增加计数器并转到下一条规则。适用于统计。</ArgTableRow>
<ArgTableRow arg="in-interface" typ="super { !
, interface: iface_enum
 }">数据包进入的物理接口（即网桥端口）。</ArgTableRow>
<ArgTableRow arg="in-bridge" typ="super { !
, interface: iface_enum
 }">数据包进入的网桥接口。</ArgTableRow>
<ArgTableRow arg="out-interface" typ="super { !
, interface: iface_enum
 }">数据包离开网桥时所经过的接口。</ArgTableRow>
<ArgTableRow arg="out-bridge" typ="super { !
, interface: iface_enum
 }">出站网桥接口。</ArgTableRow>
<ArgTableRow arg="in-interface-list" typ="super { !
, interface-list: enum
 }">接口列表中定义的接口集合。作用与 `in-interface` 相同。</ArgTableRow>
<ArgTableRow arg="out-interface-list" typ="super { !
, interface-list: enum
 }">在 [接口列表](/docs/cli-reference/interface/list) 中定义的接口集合。作用与 `out-interface` 相同。</ArgTableRow>
<ArgTableRow arg="in-bridge-list" typ="super { !
, interface-list: enum
 }">在接口列表中定义的网桥接口集合。作用与 `in-bridge` 相同。</ArgTableRow>
<ArgTableRow arg="out-bridge-list" typ="super { !
, interface-list: enum
 }">在接口列表中定义的网桥接口集合。作用与 `out-bridge` 相同。</ArgTableRow>
<ArgTableRow arg="src-mac-address" typ="super { !
, address: macAddr
, [mask] /macAddr
 }">源 MAC 地址。</ArgTableRow>
<ArgTableRow arg="dst-mac-address" typ="super { !
, address: macAddr
, [mask] /macAddr
 }">目标 MAC 地址。</ArgTableRow>
<ArgTableRow arg="mac-protocol" typ="super { !
, protocol: alt { protocol-name: enum (length) { length:1 }
, protocol-number: num [ .. 65535]
 }
 }">
以太网有效载荷类型（MAC 层协议）。要匹配 VLAN 封装帧的协议类型（0x8100 或 0x88a8），应使用 `vlan-encap` 属性。
- 802.2 - 802.2 帧（0x0004）
- arp - 地址解析协议（0x0806）
- homeplug-av - HomePlug AV MME（0x88E1）
- ip - Internet Protocol version 4（0x0800）
- ipv6 - Internet Protocol Version 6（0x86DD）
- ipx - Internetwork Packet Exchange（0x8137）
- length - 带长度字段的数据包（0x0000-0x05DC）
- lldp - 链路层发现协议（0x88CC）
- loop-protect - Loop Protect 协议（0x9003）
- mpls-multicast - MPLS 组播（0x8848）
- mpls-unicast - MPLS 单播（0x8847）
- mvrp - 多 VLAN 注册协议（0x88F5）
- packing-compr - 带压缩 IP packing 的封装数据包（0x9001）
- packing-simple - 带简单 IP packing 的封装数据包（0x9000）
- pppoe - PPPoE 会话阶段（0x8864）
- pppoe-discovery - PPPoE 发现阶段（0x8863）
- rarp - 反向地址解析协议（0x8035）
- service-vlan - 运营商网桥（IEEE 802.1ad）和最短路径桥接 IEEE 802.1aq（0x88A8）
- vlan - VLAN 标记帧（IEEE 802.1Q）和具有 NNI 兼容性的最短路径桥接 IEEE 802.1aq（0x8100）
</ArgTableRow>

<ArgTableRow arg="src-address" typ="super { !
, address: ipAddr
, [netmask] /num [ .. 32]
 }">源 IP 地址（仅当 MAC 协议设置为 IPv4 时）。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="super { !
, address: ipAddr
, [netmask] /num [ .. 32]
 }">目标 IP 地址（仅当 MAC 协议设置为 IP 时）。</ArgTableRow>
<ArgTableRow arg="src-address6" typ="super { !
, address: ip6Prefix
 }">源 IPv6 地址（仅当 MAC 协议设置为 IPv6 时）。</ArgTableRow>
<ArgTableRow arg="dst-address6" typ="super { !
, address: ip6Prefix
 }">目标 IPv6 地址（仅当 MAC 协议设置为 IPv6 时）。</ArgTableRow>
<ArgTableRow arg="src-port" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">源端口号或范围（仅用于 TCP 或 UDP 协议）。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">目标端口号或范围（仅用于 TCP 或 UDP 协议）。</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="super { !
, protocol: enum ()
 }">
IP 协议（仅当 MAC 协议设置为 IPv4 时）
- dccp - 数据报拥塞控制协议
- ddp - 数据报交付协议
- egp - 外部网关协议
- encap - 封装头
- etherip - 以太网承载于 IP 的封装
- ggp - 网关到网关协议
- gre - 通用路由封装
- hmp - 主机监控协议
- icmp - IPv4 互联网控制消息协议
- icmpv6 - IPv6 互联网控制消息协议
- idpr-cmtp - 域间策略路由控制消息传输协议
- igmp - 互联网组管理协议
- ipencap - IP 承载于 IP（封装）
- ipip - IP 承载于 IP 封装协议
- ipsec-ah - IPsec 认证头
- ipsec-esp - IPsec 封装安全载荷
- ipv6 - 互联网协议第 6 版
- ipv6-frag - IPv6 分片头
- ipv6-nonxt - IPv6 无下一个头
- ipv6-opts - IPv6 目标选项
- ipv6-route - IPv6 路由头
- iso-tp4 - ISO 传输协议第 4 类
- l2tp - 第二层隧道协议
- ospf - 开放最短路径优先
- pim - 协议无关组播
- pup - PARC 通用数据包
- rdp - 可靠数据协议
- rspf - 无线电最短路径优先
- rsvp - 资源预留协议
- sctp - 流控制传输协议
- st - 互联网流协议
- tcp - 传输控制协议
- udp - 用户数据报协议
- udp-lite - 轻量级用户数据报协议
- vmtp - 通用消息事务协议
- vrrp - 虚拟路由器冗余协议
- xns-idp - Xerox 网络系统互联网数据报协议
- xtp - Xpress 传输协议
</ArgTableRow>

<ArgTableRow arg="packet-mark" typ="super { !
, mark: enum
 }">匹配带有特定 packet-mark 的数据包。</ArgTableRow>
<ArgTableRow arg="packet-type" typ="super { !
, type: enum (host | broadcast | multicast | other-host) { host:0, broadcast:1, multicast:2, other-host:3 }
 }">
MAC 帧类型：
- broadcast - 广播 MAC 数据包
- host - 数据包的目的地为网桥自身
- multicast - 组播 MAC 数据包
- other-host - 数据包的目的地为其他单播地址，而非网桥自身
</ArgTableRow>

<ArgTableRow arg="limit" typ="super { count: num
, [time] [ /time]
, [burst] ,num
 }">
按受限速率匹配数据包。使用此匹配器的规则会持续匹配，直到达到该限制。
- count - 最大平均数据包速率，以每秒数据包数（pps）为单位，除非后面跟有 Time 选项
- time - 指定测量数据包速率的时间间隔
- burst - 一次突发中要匹配的数据包数量
</ArgTableRow>

<ArgTableRow arg="802.3-sap" typ="super { !
, sap: num [ .. 0xff]
 }">DSAP（Destination Service Access Point，目标服务访问点）和 SSAP（Source Service Access Point，源服务访问点）是两个单字节字段，用于标识使用链路层服务的网络协议实体。这两个字节始终相同。可在此处指定两位十六进制数字，以匹配某个 SAP 字节。</ArgTableRow>
<ArgTableRow arg="802.3-type" typ="super { !
, type: num [ .. 0xffff]
 }">以太网协议类型，位于 IEEE 802.2 帧头之后。仅当 802.3-sap 为 0xAA（SNAP，子网接入点帧头）时生效。例如，AppleTalk 可由 SAP 代码 0xAA 后跟 SNAP 类型代码 0x809B 来表示。</ArgTableRow>
<ArgTableRow arg="arp-opcode" typ="super { !
, opcode: alt { common-opcode: enum (request | reply | request-reverse | reply-reverse | drarp-request | drarp-reply | drarp-error | inarp-request | inarp-reply | arp-nak) { request:1, reply:2, request-reverse:3, reply-reverse:4, drarp-request:5, drarp-reply:6, drarp-error:7, inarp-request:8, inarp-reply:9, arp-nak:10 }
, opcode-number: num [ .. 65535]
 }
 }">
ARP 操作码（数据包类型）
- arp-nak - 否定 ARP 应答（很少使用，主要用于 ATM 网络）
- drarp-error - 动态 RARP 错误代码，表示无法为给定 MAC 地址分配 IP 地址
- drarp-reply - 动态 RARP 应答，为主机分配临时 IP 地址
- drarp-request - 动态 RARP 请求，用于为给定 MAC 地址分配临时 IP 地址
- inarp-reply - InverseARP 应答
- inarp-request - InverseARP 请求
- reply - 标准 ARP 应答，包含 MAC 地址
- reply-reverse - 反向 ARP（RARP）应答，包含已分配的 IP 地址
- request - 标准 ARP 请求，用于根据已知 IP 地址查找未知 MAC 地址
- request-reverse - 反向 ARP（RARP）请求，用于根据已知 MAC 地址查找未知 IP 地址（供主机查询自身 IP 地址，类似于 DHCP 服务）
</ArgTableRow>

<ArgTableRow arg="arp-hardware-type" typ="super { !
, type: num [ .. 0xffff]
 }">ARP 硬件类型。通常为 Ethernet（类型 1）。</ArgTableRow>
<ArgTableRow arg="arp-packet-type" typ="super { !
, type: num [ .. 0xffff]
 }">ARP 数据包类型。</ArgTableRow>
<ArgTableRow arg="arp-src-address" typ="super { !
, address: ipAddr
, [netmask] /num [ .. 32]
 }">ARP 源 IP 地址。</ArgTableRow>
<ArgTableRow arg="arp-dst-address" typ="super { !
, address: ipAddr
, [netmask] /num [ .. 32]
 }">ARP 目的 IP 地址。</ArgTableRow>
<ArgTableRow arg="arp-src-mac-address" typ="super { !
, address: macAddr
, [mask] /macAddr
 }">ARP 源 MAC 地址。</ArgTableRow>
<ArgTableRow arg="arp-dst-mac-address" typ="super { !
, address: macAddr
, [mask] /macAddr
 }">ARP 目标 MAC 地址。</ArgTableRow>
<ArgTableRow arg="arp-gratuitous" typ="super { gratuitous: bool
 }">匹配免费 ARP 数据包。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="super { !
, type: num [ .. 4095]
 }">匹配 VLAN 标识符字段。</ArgTableRow>
<ArgTableRow arg="vlan-priority" typ="super { !
, type: num [ .. 7]
 }">匹配 VLAN 优先级（优先级代码点）</ArgTableRow>
<ArgTableRow arg="vlan-encap" typ="super { !
, protocol: alt { protocol-name: enum (length) { length:1 }
, protocol-number: num [ .. 65535]
 }
 }">匹配 VLAN 帧中封装的 MAC 协议类型。</ArgTableRow>
<ArgTableRow arg="stp-type" typ="super { !
, type: alt { type-name: enum (config | tcn) { config:0, tcn:0x80 }
, type-number: num [ .. 255]
 }
 }">
BPDU 类型：
- config - 配置 BPDU
- tcn - 拓扑变更通知
</ArgTableRow>

<ArgTableRow arg="stp-flags" typ="super { !
, type: alt { type-name: enum (topology-change | topology-change-ack) { topology-change:1, topology-change-ack:0x80 }
, type-number: num [ .. 255]
 }
 }">
BPDU（Bridge Protocol Data Unit）标志。网桥会定期交换名为 BPDU 的配置消息，以防止环路
- topology-change - 当网桥检测到端口状态变化时，会设置拓扑变化标志，以强制所有其他网桥丢弃其主机表并重新计算网络拓扑
- topology-change-ack - 拓扑变化确认标志，在响应通知数据包时发送
</ArgTableRow>

<ArgTableRow arg="stp-root-priority" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">根网桥优先级。</ArgTableRow>
<ArgTableRow arg="stp-root-address" typ="super { !
, address: macAddr
, [mask] /macAddr
 }">根网桥 MAC 地址。</ArgTableRow>
<ArgTableRow arg="stp-root-cost" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">根网桥开销。</ArgTableRow>
<ArgTableRow arg="stp-sender-priority" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">STP 发送方优先级。</ArgTableRow>
<ArgTableRow arg="stp-sender-address" typ="super { !
, address: macAddr
, [mask] /macAddr
 }">STP 报文发送方 MAC 地址。</ArgTableRow>
<ArgTableRow arg="stp-port" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">STP 端口标识符。</ArgTableRow>
<ArgTableRow arg="stp-msg-age" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">STP 消息老化时间。</ArgTableRow>
<ArgTableRow arg="stp-max-age" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">最大 STP 消息老化时间。</ArgTableRow>
<ArgTableRow arg="stp-hello-time" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">STP hello 数据包时间间隔。</ArgTableRow>
<ArgTableRow arg="stp-forward-delay" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">转发延迟计时器。</ArgTableRow>
<ArgTableRow arg="ingress-priority" typ="super { !
, priority: num [0 .. 63]
 }">匹配入站数据包的优先级。优先级可源自 VLAN、WMM、DSCP 或 MPLS EXP 位。[阅读更多](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority)</ArgTableRow>
<ArgTableRow arg="tls-host" typ="super { !
, tls-host: string
 }">允许根据 TLS SNI 主机名匹配 HTTPS 流量。支持使用 [GLOB 语法](https://en.wikipedia.org/wiki/Glob_(programming))进行通配符匹配。注意，如果 TLS 握手帧被分片为多个 TCP 段（数据包），匹配器将无法匹配主机名。</ArgTableRow>
<ArgTableRow arg="log" typ="bool">向系统日志添加一条消息，包含 in-interface、out-interface、src-mac、dst-mac、eth-protocol、ip-protocol、src-ip:port 到 dst-ip:port 以及数据包长度。</ArgTableRow>
<ArgTableRow arg="log-prefix" typ="string">在日志信息之前打印的前缀。</ArgTableRow>
</ArgTable>
