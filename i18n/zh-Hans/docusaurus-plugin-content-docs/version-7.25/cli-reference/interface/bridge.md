---
title: "bridge"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/bridge
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/bridge 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="Y" typ="managed">managed</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="R" typ="running">running</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="mtu" typ="num"></ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }"></ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }"></ArgTableRow>
<ArgTableRow arg="protocol-mode" typ="enum (none | stp | rstp | mstp) { none:0, stp:1, rstp:2, mstp:3 }"></ArgTableRow>
<ArgTableRow arg="fast-forward" typ="bool"></ArgTableRow>
<ArgTableRow arg="igmp-snooping" typ="bool"></ArgTableRow>
<ArgTableRow arg="multicast-router" typ="enum (disabled | temporary-query | permanent) { disabled:0, temporary-query:1, permanent:2 }"></ArgTableRow>
<ArgTableRow arg="multicast-querier" typ="bool"></ArgTableRow>
<ArgTableRow arg="querier-uses-bridge-address" typ="bool"></ArgTableRow>
<ArgTableRow arg="startup-query-count" typ="num"></ArgTableRow>
<ArgTableRow arg="last-member-query-count" typ="num"></ArgTableRow>
<ArgTableRow arg="last-member-interval" typ="time" deprecated="1"></ArgTableRow>
<ArgTableRow arg="last-member-query-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="membership-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="querier-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="query-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="startup-query-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="igmp-version" typ="enum (2 | 3) { 2:2, 3:3 }"></ArgTableRow>
<ArgTableRow arg="mld-version" typ="enum (1 | 2) { 1:1, 2:2 }"></ArgTableRow>
<ArgTableRow arg="auto-mac" typ="bool"></ArgTableRow>
<ArgTableRow arg="admin-mac" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="ageing-time" typ="time"></ArgTableRow>
<ArgTableRow arg="priority" typ="alt { priority: enum (0x0000 | 0x1000 | 0x2000 | 0x3000 | 0x4000 | 0x5000 | 0x6000 | 0x7000 | 0x8000 | 0x9000 | 0xa000 | 0xb000 | 0xc000 | 0xd000 | 0xe000 | 0xf000) { 0x0000:0x0000, 0x1000:0x1000, 0x2000:0x2000, 0x3000:0x3000, 0x4000:0x4000, 0x5000:0x5000, 0x6000:0x6000, 0x7000:0x7000, 0x8000:0x8000, 0x9000:0x9000, 0xa000:0xa000, 0xb000:0xb000, 0xc000:0xc000, 0xd000:0xd000, 0xe000:0xe000, 0xf000:0xf000 }
, priority: num [0 .. 65535]
 }"></ArgTableRow>
<ArgTableRow arg="max-message-age" typ="time"></ArgTableRow>
<ArgTableRow arg="forward-delay" typ="time"></ArgTableRow>
<ArgTableRow arg="transmit-hold-count" typ="num"></ArgTableRow>
<ArgTableRow arg="region-name" typ="string"></ArgTableRow>
<ArgTableRow arg="region-revision" typ="num"></ArgTableRow>
<ArgTableRow arg="max-hops" typ="num"></ArgTableRow>
<ArgTableRow arg="vlan-filtering" typ="bool"></ArgTableRow>
<ArgTableRow arg="ether-type" typ="enum (0x8100 | 0x88a8 | 0x9100) { 0x8100:0x8100, 0x88a8:0x88a8, 0x9100:0x9100 }"></ArgTableRow>
<ArgTableRow arg="pvid" typ="num"></ArgTableRow>
<ArgTableRow arg="frame-types" typ="enum (admit-all | admit-only-vlan-tagged | admit-only-untagged-and-priority-tagged) { admit-all:0, admit-only-vlan-tagged:1, admit-only-untagged-and-priority-tagged:2 }"></ArgTableRow>
<ArgTableRow arg="ingress-filtering" typ="bool"></ArgTableRow>
<ArgTableRow arg="dhcp-snooping" typ="bool"></ArgTableRow>
<ArgTableRow arg="dhcp-agent-circuit-id" typ="string">指定要添加到通过网桥的 DHCP 消息的 option 82 中的中继代理 circuit-id 子选项值。字符串长度限制为 255 个字符，默认值为：$(INTERFACE):$(VID)。字符串值可以包含变量，变量名必须置于圆括号内，并在前面添加美元符号。示例：'some_arbitrary_text $(VID) another_piece_of_text $(INTERFACE)'。支持以下变量：HOSTNAME、INTERFACE、VID 和 BRIDGEMAC。为兼容 remote-id 值固定的旧版本，在未启用 VLAN 过滤时，默认值表达式中出现的分号不会包含在 remote-id 值中。</ArgTableRow>
<ArgTableRow arg="dhcp-agent-remote-id" typ="string">指定要添加到通过网桥的 DHCP 消息的 option 82 中的中继代理 remote-id 子选项值。字符串长度限制为 255 个字符，默认值为：$(BRIDGEMAC)。字符串值可以包含变量，变量名必须置于圆括号内，并在前面添加美元符号。示例：'some_arbitrary_text $(HOSTNAME) another_piece_of_text $(BRIDGEMAC)'。支持以下变量：HOSTNAME、INTERFACE、VID 和 BRIDGEMAC。</ArgTableRow>
<ArgTableRow arg="arp-inspection" typ="bool"></ArgTableRow>
<ArgTableRow arg="dhcpv6-snooping" typ="bool"></ArgTableRow>
<ArgTableRow arg="dhcpv6-agent-circuit-id" typ="string">指定要添加到通过网桥的 DHCPv6 消息中的 DHCPv6 option 18 值。字符串长度限制为 255 个字符，默认值为：$(INTERFACE):$(VID)。字符串值可以包含变量，变量名必须置于圆括号内，并在前面添加美元符号。示例：'some_arbitrary_text $(VID) another_piece_of_text $(INTERFACE)'。支持以下变量：HOSTNAME、INTERFACE、VID 和 BRIDGEMAC。</ArgTableRow>
<ArgTableRow arg="dhcpv6-agent-remote-id" typ="string">指定要添加到通过网桥的 DHCPv6 消息中的 DHCPv6 option 37 值。字符串长度限制为 255 个字符，默认值为：$(BRIDGEMAC)。字符串值可以包含变量，变量名必须置于圆括号内，并在前面添加美元符号。示例：'some_arbitrary_text $(VID) another_piece_of_text $(INTERFACE)'。支持以下变量：HOSTNAME、INTERFACE、VID 和 BRIDGEMAC。</ArgTableRow>
<ArgTableRow arg="ip-source-guard" typ="bool"></ArgTableRow>
<ArgTableRow arg="ra-guard" typ="bool"></ArgTableRow>
<ArgTableRow arg="port-cost-mode" typ="enum (short | long)"></ArgTableRow>
<ArgTableRow arg="mvrp" typ="bool"></ArgTableRow>
<ArgTableRow arg="forward-reserved-addresses" typ="bool"></ArgTableRow>
<ArgTableRow arg="max-learned-entries" typ="alt { max-learned-entries: enum (unlimited | auto)
, max-learned-entries: num
 }"></ArgTableRow>
<ArgTableRow arg="mlag-peer-port" typ="alt { interface: iface_enum { none }
, interface-bond: iface_enum
 }">将用作 peer port 的接口。两台 peer 设备通过这些 peer port 进行机箱间通信，以建立 MLAG 并更新主机表。
peer port 可配置为单个以太网接口或绑定接口。但建议使用绑定接口，因为这样可避免单个接口故障影响连通性，尤其是在两个 MLAG 节点仍正常运行的情况下。
建议将 peer port 使用的未标记 VLAN 与网络的其他部分隔离：可以分配专用的未标记 VLAN（使用 `pvid`），也可以将 peer port 设置为仅允许 VLAN 标记帧（使用 `frame-types=admit-only-vlan-tagged`）。
用于网桥从接口的所有 VLAN 也必须在 peer-port 上配置为标记 VLAN（在 `/interface/bridge/vlan` 表中），以便 peer-port 成为这些 VLAN 的成员并能转发数据。</ArgTableRow>
<ArgTableRow arg="mlag-priority" typ="num">该设置改变选择主 MLAG 节点的优先级。数值越小，优先级越高。如果两个 MLAG 节点的优先级相同，则网桥 MAC 地址较小的节点将成为主设备。</ArgTableRow>
<ArgTableRow arg="mlag-heartbeat" typ="alt { mlag-heartbeat: enum (none) { none:0 }
, mlag-heartbeat: time [1s .. 10s]
 }">该设置控制发送心跳消息以检查 peer 之间连接的频率。如果连续三个间隔未收到心跳消息，peer 会记录有关潜在通信问题的警告。如果设置为 `none`，则完全不发送心跳消息。</ArgTableRow>
<ArgTableRow arg="mlag-init-delay" typ="time">设备重启后，在指定时间内（或直到 MLAG peer 同步其系统 ID，以先发生者为准）将双连接（MLAG）绑定中的从接口排除在 LACP 绑定之外。将该延迟设置为长于设备启动并重新连接到 MLAG peer 所需的时间。这可防止绑定在 MLAG 系统 ID 同步之前使用本地生成的系统 ID 激活，否则会重置对端的 LACP 会话。
默认值：1 分钟。</ArgTableRow>
<ArgTableRow arg="mlag-lacp-fallback" typ="bool">指定当 MLAG 对等链路丢失时，双连接（MLAG）bond 的 LACP 系统 ID 会发生什么变化。设置为 `yes` 时，bond 恢复为使用其自身的 LACP 系统 ID。设置为 `no` 时，bond 保留 MLAG 系统 ID，从而防止在某个 MLAG 节点重启或其 MLAG 对等链路发生故障时，LACP 对等端重新协商该 bond。
默认值：yes。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num"></ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num"></ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr"></ArgTableRow>
</ArgTable>
