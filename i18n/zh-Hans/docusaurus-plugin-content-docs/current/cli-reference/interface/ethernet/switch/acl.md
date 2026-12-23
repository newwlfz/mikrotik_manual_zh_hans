---
sidebar_key: "cli-reference/interface/ethernet/switch/acl"
title: "acl"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/acl
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/acl 
**系统能力：** musicswitch
**类型：** Directory

访问控制列表由入向策略和出向策略引擎组成，最多可配置 128 条策略规则（受 RouterOS 限制）。它是一种高级工具，可基于 Layer2、Layer3 和 Layer4 协议头部字段条件，以线速完成数据包过滤、转发、整形和修改。

:::note
受硬件限制，无法在特定端口上匹配广播/多播流量。请使用端口隔离、在入站端口丢弃流量，或使用 VLAN 过滤，以防止转发某些广播/多播流量。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="table" typ="enum (ingress | egress) { ingress:0, egress:1 }">选择用于入方向或出方向数据包的策略表。</ArgTableRow>
<ArgTableRow arg="invert-match" typ="bool">反转整个 ACL 规则的匹配结果。</ArgTableRow>
<ArgTableRow arg="src-ports" typ="multi { array-id }">匹配物理源端口或 trunk。</ArgTableRow>
<ArgTableRow arg="dst-ports" typ="multi { array-id }">匹配物理目的端口或 trunk。由于硬件限制，无法在出端口上匹配广播/组播流量。</ArgTableRow>
<ArgTableRow arg="service-vid" typ="super { !
, service-vid: range [ .. 4095]
 }">匹配服务 VLAN ID。</ArgTableRow>
<ArgTableRow arg="service-pcp" typ="num">匹配服务 PCP。</ArgTableRow>
<ArgTableRow arg="service-dei" typ="num">匹配服务 DEI。</ArgTableRow>
<ArgTableRow arg="customer-vid" typ="super { !
, customer-vid: range [ .. 4095]
 }">匹配客户 VLAN ID。</ArgTableRow>
<ArgTableRow arg="customer-pcp" typ="num">匹配客户 PCP。</ArgTableRow>
<ArgTableRow arg="customer-dei" typ="num">匹配客户 DEI。</ArgTableRow>
<ArgTableRow arg="src-l3-port" typ="super { !
, src-l3-port: range [ .. 65535]
 }">匹配 Layer3 源端口。</ArgTableRow>
<ArgTableRow arg="dst-l3-port" typ="super { !
, dst-l3-port: range [ .. 65535]
 }">匹配 Layer3 目的端口。</ArgTableRow>
<ArgTableRow arg="custom-fields" typ="object { custom-field: super { !
, custom-field: super { base: enum (start-of-frame | end-of-l2-header | end-of-l3-header) { start-of-frame:0, end-of-l2-header:1, end-of-l3-header:2 }
, [offset] :num [ .. 127]
, [range] :range [ .. 65535]
, [mask] [ /num [ .. 65535]]
 }
 }
 }"></ArgTableRow>
<ArgTableRow arg="priority" typ="num">匹配内部优先级。仅在 egress 表中有效。</ArgTableRow>
<ArgTableRow arg="drop-precedence" typ="enum (green | yellow | red | drop)">匹配内部丢弃优先级。仅在 egress 表中有效。</ArgTableRow>
<ArgTableRow arg="dst-addr-registered" typ="bool">定义是否匹配具有注册状态的数据包——即目的 MAC 地址位于 UFDB/MFDB/RFDB 中的数据包。仅在 egress 表中有效。</ArgTableRow>
<ArgTableRow arg="service-tag" typ="enum (untagged | priority-tagged | tagged | tagged-or-priority-tagged) { untagged:0, priority-tagged:1, tagged:2, tagged-or-priority-tagged:3 }">服务标签的格式。</ArgTableRow>
<ArgTableRow arg="customer-tag" typ="enum (untagged | priority-tagged | tagged | tagged-or-priority-tagged) { untagged:0, priority-tagged:1, tagged:2, tagged-or-priority-tagged:3 }">客户标签的格式。</ArgTableRow>
<ArgTableRow arg="mac-src-address" typ="super { address: macAddr
, [mask] [ /macAddr]
 }">源 MAC 地址和掩码。</ArgTableRow>
<ArgTableRow arg="mac-dst-address" typ="super { address: macAddr
, [mask] [ /macAddr]
 }">目标 MAC 地址和掩码。</ArgTableRow>
<ArgTableRow arg="mac-protocol" typ="alt { protocol-name: enum (ip-or-ipv6 | non-ip) { ip-or-ipv6:0x10000, non-ip:0x10001 }
, protocol-number: num [ .. 65535]
 }">
以太网负载类型（MAC 层协议）。
- `802.2` - 802.2 帧 (0x0004)
- `arp` - 地址解析协议 (0x0806)
- `capsman` - CAPsMAN 到 CAP 的 MAC 层连接 (0x88BB)
- `dot1x` - EAPoL IEEE 802.1X (0x888E)
- `homeplug-av` - HomePlug AV MME (0x88E1)
- `ip` - 互联网协议第 4 版 (0x0800)
- `ip-or-ipv6` - IPv4 或 IPv6 (0x0800 或 0x86DD)
- `ipv6` - 互联网协议第 6 版 (0x86DD)
- `ipx` - 网间数据包交换 (0x8137)
- `lacp` - 链路聚合控制协议 (0x8809)
- `lldp` - 链路层发现协议 (0x88CC)
- `loop-protect` - Loop Protect 协议 (0x9003)
- `macsec` - MAC 安全 IEEE 802.1AE (0x88E5)
- `mpls-multicast` - MPLS 组播 (0x8848)
- `mpls-unicast` - MPLS 单播 (0x8847)
- `mvrp` - 多 VLAN 注册协议 (0x88F5)
- `non-ip` - 非互联网协议第 4 版（非 0x0800）
- `packing-compr` - 带压缩 [IP packing](/docs/cli-reference/ip/packing) 的封装数据包 (0x9001)
- `packing-simple` - 带简单 [IP packing](/docs/cli-reference/ip/packing) 的封装数据包 (0x9000)
- `pppoe` - PPPoE 会话阶段 (0x8864)
- `pppoe-discovery` - PPPoE 发现阶段 (0x8863)
- `rarp` - 反向地址解析协议 (0x8035)
- `romon` - Router Management Overlay Network [RoMON](/docs/cli-reference/tool/romon) (0x88BF)
- `service-vlan` - 运营商桥接 IEEE 802.1ad 和最短路径桥接 IEEE 802.1aq (0x88A8)
- `vlan` - VLAN 标记帧 IEEE 802.1Q 和具有 NNI 兼容性的最短路径桥接 IEEE 802.1aq (0x8100)
</ArgTableRow>
<ArgTableRow arg="lookup-vid" typ="num">用于查找的 VLAN ID。可在到达出口表前更改。</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="enum (tcp | udp | udp-lite | other) { tcp:0, udp:1, udp-lite:2, other:3 }">IP 协议类型。</ArgTableRow>
<ArgTableRow arg="fragmented" typ="bool">是否匹配分片数据包。</ArgTableRow>
<ArgTableRow arg="first-fragment" typ="bool">YES 匹配未分片的数据包和首个分片，NO 匹配其他分片。</ArgTableRow>
<ArgTableRow arg="ttl" typ="enum (0 | 1 | max | other) { 0:0, 1:1, max:2, other:3 }">匹配数据包的 TTL 字段。</ArgTableRow>
<ArgTableRow arg="ip-dst" typ="composite { address: ipAddr
, netmask: [ num [ .. 32]]
 }">匹配目标 IPv4 地址。</ArgTableRow>
<ArgTableRow arg="ip-src" typ="composite { address: ipAddr
, netmask: [ num [ .. 32]]
 }">匹配源 IPv4 地址。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">匹配数据包的 DSCP 字段。</ArgTableRow>
<ArgTableRow arg="ecn" typ="num">匹配数据包的 ECN 字段。</ArgTableRow>
<ArgTableRow arg="ipv6-dst" typ="ip6Prefix">匹配目标 IPv6 地址。</ArgTableRow>
<ArgTableRow arg="ipv6-src" typ="ip6Prefix">匹配源 IPv6 地址。</ArgTableRow>
<ArgTableRow arg="mac-isolation-profile" typ="enum (promiscuous | isolated | community1 | community2) { promiscuous:0, isolated:1, community1:2, community2:3 }">根据 UFDB 匹配隔离配置文件。仅在出站策略表中有效。</ArgTableRow>
<ArgTableRow arg="src-mac-addr-state" typ="enum (sa-found | sa-not-found | dynamic-station-move | static-station-move) { sa-found:0, sa-not-found:1, dynamic-station-move:2, static-station-move:3 }">定义是否匹配处于已注册状态的数据包，即目的 MAC 地址位于 UFDB/MFDB/RFDB 的数据包。仅适用于出方向策略表。</ArgTableRow>
<ArgTableRow arg="flow-id" typ="num"></ArgTableRow>
<ArgTableRow arg="action" typ="enum (forward | redirect-to-cpu | copy-to-cpu | send-to-new-dst-ports | drop) { forward:0, redirect-to-cpu:1, copy-to-cpu:2, send-to-new-dst-ports:3, drop:7 }">
对匹配 ACL 的数据包执行的操作。
- `copy-to-cpu` - 将数据包复制到 CPU。
- `drop` - 丢弃数据包。
- `forward` - 转发数据包。
- `redirect-to-cpu` - 将数据包重定向到 CPU。
- `send-to-new-dst-ports` - 将数据包发送到新的目的端口。
</ArgTableRow>
<ArgTableRow arg="new-dst-ports" typ="multi { array-id }">如果操作为 `send-to-new-dst-ports`，则此属性用于设置将哪些端口/中继作为新目的地。</ArgTableRow>
<ArgTableRow arg="new-flow-id" typ="num"></ArgTableRow>
<ArgTableRow arg="attack-filter-bypass" typ="bool"></ArgTableRow>
<ArgTableRow arg="ingress-vlan-filter-bypass" typ="bool">允许对匹配的数据包绕过 VLAN 表中的入方向 VLAN 过滤。仅适用于入方向策略表。</ArgTableRow>
<ArgTableRow arg="egress-vlan-filter-bypass" typ="bool">允许对匹配的数据包绕过 VLAN 表中的出方向 VLAN 过滤。仅适用于入方向策略表。</ArgTableRow>
<ArgTableRow arg="isolation-filter-bypass" typ="bool">允许对匹配的数据包绕过 Isolation 表。仅适用于入方向策略表。</ArgTableRow>
<ArgTableRow arg="new-registered-state" typ="bool">是否修改数据包状态。YES 将数据包状态设置为已注册，NO 为未注册。仅在入方向策略表中有效。</ArgTableRow>
<ArgTableRow arg="src-mac-learn" typ="bool">是否学习匹配 ACL 数据包的源 MAC。仅在入方向策略表中有效。</ArgTableRow>
<ArgTableRow arg="mirror-to" typ="enum (mirror0 | mirror1) { mirror0:0, mirror1:1 }">ACL 数据包的镜像目标。</ArgTableRow>
<ArgTableRow arg="new-service-vid" typ="num">ACL 数据包的新服务 VLAN ID。</ArgTableRow>
<ArgTableRow arg="new-customer-vid" typ="num">ACL 数据包的新客户 VLAN ID。如果设置为 4095，则丢弃流量。</ArgTableRow>
<ArgTableRow arg="egress-vlan-translate-bypass" typ="bool">允许匹配的数据包绕过出方向 VLAN 转换表。</ArgTableRow>
<ArgTableRow arg="new-service-pcp" typ="num">用于 ACL 数据包的新服务 PCP。</ArgTableRow>
<ArgTableRow arg="new-service-dei" typ="num">用于 ACL 数据包的新服务 DEI。</ArgTableRow>
<ArgTableRow arg="new-customer-pcp" typ="num">用于 ACL 数据包的新客户 PCP。</ArgTableRow>
<ArgTableRow arg="new-customer-dei" typ="num">用于 ACL 数据包的新客户 DEI。</ArgTableRow>
<ArgTableRow arg="new-dscp" typ="num">为 ACL 数据包设置新的 DSCP。</ArgTableRow>
<ArgTableRow arg="new-priority" typ="num">为 ACL 数据包设置新的内部优先级。</ArgTableRow>
<ArgTableRow arg="new-drop-precedence" typ="enum (green | yellow | red | drop)">为 ACL 数据包设置新的内部丢弃优先级。</ArgTableRow>
<ArgTableRow arg="policer" typ="enum">对 ACL 数据包应用 ACL Policer。</ArgTableRow>
</ArgTable>
