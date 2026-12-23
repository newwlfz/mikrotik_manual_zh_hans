---
sidebar_key: "cli-reference/interface/bridge"
title: "bridge"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/bridge 
**类型：** 目录

:::warning

更改某些属性会重启网桥生成树，因此非边缘端口可能会被阻塞一段时间，直到拓扑重新计算完成，在此期间数据包会被丢弃。在生产网络中请考虑这一点。此类属性包括 [`vlan-filtering`](./bridge.md#vlan-filtering)、[`protocol-mode`](./bridge.md#protocol-mode)、[`igmp-snooping`](./bridge.md#igmp-snooping)、[`fast-forward`](./bridge.md#fast-forward) 等。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="Y" typ="managed">managed</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="R" typ="running">running</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">网桥接口的名称。默认值：bridgeN。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">
最大传输单元。默认情况下，网桥使用所有关联网桥端口中的最低 MTU 值。没有任何网桥端口时，网桥的默认 MTU 值为 1500。该值可手动设置，但不得超过网桥的 L2MTU 或最低的网桥端口 L2MTU。如果添加的新网桥端口其 L2MTU 小于网桥的 `actual-mtu`（由 `mtu` 属性设置），则手动设置的值将被忽略，网桥将按 `mtu=auto` 已设置的方式运行。
在网桥上添加 VLAN 接口，且 VLAN 使用的 MTU 高于默认值 1500 时，请手动设置网桥的 MTU。默认值：auto。
</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">
地址解析协议设置。
- `disabled` - 接口不使用 ARP。
- `enabled` - 接口使用 ARP。
- `local-proxy-arp` - 路由器在接口上执行代理 ARP，并将响应发送到同一接口。
- `proxy-arp` - 路由器在接口上执行代理 ARP，并将响应发送到其他接口。
- `reply-only` - 接口仅响应源 IP 地址和 MAC 地址组合已在 IP ARP 表中作为静态条目输入的请求。IP ARP 表中不存储动态条目，因此通信成功前必须已存在有效的静态条目。
默认：enabled。
</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">没有从某个 IP 地址收到数据包后，ARP 记录在 ARP 表中保留的时长。`auto` 的值等于 `/ip/settings` 中 `arp-timeout` 的值，默认 30s。默认值：auto。</ArgTableRow>
<ArgTableRow arg="protocol-mode" typ="enum (none | stp | rstp | mstp) { none:0, stp:1, rstp:2, mstp:3 }">
Spanning Tree Protocol 模式。选择 `stp` 或 `rstp`，可为任意网桥局域网确保无环拓扑。拓扑变更后，RSTP 的生成树收敛速度更快。选择 `mstp`，可在多个 VLAN 之间确保无环拓扑。`mstp` 要求 `vlan-filtering=yes`：对于未启用 VLAN 过滤的网桥，RouterOS 会拒绝 `protocol-mode=mstp`。
`01:80:C2:00:00:0x` 范围内保留 MAC 地址的转发独立于 `protocol-mode=none`，由 `forward-reserved-addresses` 控制。默认值：rstp。
</ArgTableRow>
<ArgTableRow arg="fast-forward" typ="bool">Fast Path 的一种特殊且更快的场景，仅适用于具有两个接口的网桥。仅对新网桥默认启用。默认值：yes。</ArgTableRow>
<ArgTableRow arg="igmp-snooping" typ="bool">启用 IGMP 和 MLD 侦听：学习组播组和端口，防止组播流量泛洪到网桥中的所有接口。默认值：否。</ArgTableRow>
<ArgTableRow arg="multicast-router" typ="enum (disabled | temporary-query | permanent) { disabled:0, temporary-query:1, permanent:2 }">
组播路由器端口是连接了组播路由器或查询器的端口。在该端口上，会发送未注册的组播流和 IGMP/MLD 成员关系报告。该设置会改变网桥接口本身的组播路由器状态，以便将 IGMP/MLD 成员关系报告和组播流量发送到网桥接口，用于进一步的组播路由或代理。
- `disabled` - 网桥接口上的组播路由器状态被禁用。无论网桥接口上配置了什么，都不会向网桥接口发送未注册的组播和 IGMP/MLD 成员关系报告。
- `permanent` - 网桥接口上的组播路由器状态被启用。无论网桥接口上配置了什么，未注册的组播和 IGMP/MLD 成员关系报告都会发送到网桥接口本身。
- `temporary-query` - 通过使用 IGMP/MLD 查询自动检测网桥接口上的组播路由器状态。
仅当 `igmp-snooping` 设置为 `yes` 时，该属性才会生效。默认值：temporary-query。
</ArgTableRow>
<ArgTableRow arg="multicast-querier" typ="bool">
组播查询器（Multicast querier）会周期性生成 IGMP/MLD 通用成员查询，所有支持 IGMP/MLD 的设备都会以 IGMP/MLD 成员报告予以响应。通常由 PIM 路由器或 IGMP Proxy 生成这些查询。
通过此属性，可让启用了 IGMP/MLD snooping 的网桥生成 IGMP/MLD 通用成员查询。当二层网络中没有活动的查询器（PIM 路由器或 IGMP Proxy）时，请使用此属性。如果二层网络中没有组播查询器，组播数据库（MDB）不会更新，已学习的表项会超时，IGMP/MLD snooping 也无法正常工作。
仅生成不带标签的 IGMP/MLD 通用成员查询。IGMP 查询以网桥接口自身的 IPv4 地址作为源地址发送（参见 `querier-uses-bridge-address`），MLD 查询以网桥接口的 IPv6 链路本地地址发送。如果检测到外部 IGMP/MLD 查询器（参见监控值 `igmp-querier` 和 `mld-querier`），网桥不会发送查询。
此属性仅在 `igmp-snooping` 设置为 `yes` 时生效。默认：no。
</ArgTableRow>
<ArgTableRow arg="querier-uses-bridge-address" typ="bool">启用后，网桥 IGMP 查询器会使用网桥接口自身的 IPv4 地址作为 IGMP 查询数据包的源地址，而不是默认的 0.0.0.0。部分组播客户端认为来自 0.0.0.0 的查询无效而不予响应，当监听表项超时时，这可能会中断组播流。此设置仅适用于 IPv4（IGMP）。MLD 查询始终使用网桥接口的 IPv6 链路本地地址。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes`，且网桥接口已分配 IPv4 地址时，该属性才会生效。默认值：yes。</ArgTableRow>
<ArgTableRow arg="startup-query-count" typ="num">指定当网桥接口启用或活动查询器超时时，发送常规 IGMP/MLD 查询的次数。仅当 `igmp-snooping` 和 `multicast-querier` 均设置为 `yes` 时，该属性才生效。默认值：2。</ArgTableRow>
<ArgTableRow arg="last-member-query-count" typ="num">在未收到成员报告时，IGMP/MLD snooping 网桥需要经过多少个 `last-member-query-interval` 周期才会停止转发某个组播流。该属性仅在 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时生效。默认值：2。</ArgTableRow>
<ArgTableRow arg="last-member-interval" typ="time" deprecated="1">`last-member-query-interval` 的已弃用别名。</ArgTableRow>
<ArgTableRow arg="last-member-query-interval" typ="time">
当网桥端口上的最后一个客户端取消订阅某个组播组，且网桥充当主动查询器时，网桥会发送特定于该组的 IGMP/MLD 查询，以检查是否还有其他客户端仍在订阅。此设置会更改这些查询的响应时间。如果在特定时间段（`last-member-query-interval` * `last-member-query-count`）内未收到任何成员关系报告，则该组播组会从组播数据库（MDB）中移除。
如果网桥端口配置了 `fast-leave`，则会立即移除该组播组，不发送任何查询。
仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。默认值：1s。
</ArgTableRow>
<ArgTableRow arg="membership-interval" typ="time">当网桥端口未收到 IGMP/MLD 成员报告后，多播数据库（MDB）中的条目经过该时间即被移除。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。默认值：4m20s。</ArgTableRow>
<ArgTableRow arg="querier-interval" typ="time">更改检测到的查询器和组播路由器端口的超时时间。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才会生效。默认值：4m15s。</ArgTableRow>
<ArgTableRow arg="query-interval" typ="time">更改当网桥接口充当 IGMP/MLD 查询器时发送 IGMP/MLD 通用成员查询的间隔。该间隔在最后一个启动查询发送后生效。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。默认：2m5s。</ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time">更改当网桥充当活动 IGMP/MLD 查询器时通用 IGMP/MLD 查询的响应时间。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。默认：10s。</ArgTableRow>
<ArgTableRow arg="startup-query-interval" typ="time">指定启动通用 IGMP/MLD 查询之间的间隔。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。默认：31s250ms。</ArgTableRow>
<ArgTableRow arg="igmp-version" typ="enum (2 | 3) { 2:2, 3:3 }">选择当网桥接口充当 IGMP 查询器时生成 IGMP 成员查询所使用的 IGMP 版本。仅当 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。默认：2。</ArgTableRow>
<ArgTableRow arg="mld-version" typ="enum (1 | 2) { 1:1, 2:2 }">选择当网桥接口作为 MLD 查询器时生成 MLD 成员查询所用的 MLD 版本。仅当网桥具有有效的 IPv6 地址，且 `igmp-snooping` 和 `multicast-querier` 设置为 `yes` 时，该属性才生效。默认值：1。</ArgTableRow>
<ArgTableRow arg="auto-mac" typ="bool">
当配置 `auto-mac=yes` 时，网桥会按以下优先级顺序自动为网桥接口选择 MAC 地址：
1. 从属于该网桥的以太网接口中选择。
2. 从网桥中的非以太网接口中选择，例如 WiFi 或隧道接口。
3. 如果以上来源均不可用，则使用随机生成的地址。
如果配置发生变化，例如向网桥添加新端口，则仅当出现更高优先级的地址来源时，网桥 MAC 地址才会更新。例如，如果网桥最初使用随机生成的 MAC 地址，之后又添加了以太网接口，则 MAC 地址会按当前可用的最高优先级更新。如果当前 MAC 地址所关联的端口被移动到其他网桥，网桥也会更新 MAC 地址。当前 MAC 地址及其优先级会被保存，并在重启后重新使用。
当配置 `auto-mac=no` 时，可以使用 `admin-mac` 属性手动设置静态 MAC 地址。默认值：yes。
</ArgTableRow>
<ArgTableRow arg="admin-mac" typ="macAddr">网桥的静态 MAC 地址。仅当 `auto-mac` 设置为 `no` 时，该属性才生效。默认值：无。</ArgTableRow>
<ArgTableRow arg="ageing-time" typ="time">主机信息在网桥数据库中的保留时长。默认：5m。</ArgTableRow>
<ArgTableRow arg="priority" typ="alt { priority: enum (0x0000 | 0x1000 | 0x2000 | 0x3000 | 0x4000 | 0x5000 | 0x6000 | 0x7000 | 0x8000 | 0x9000 | 0xa000 | 0xb000 | 0xc000 | 0xd000 | 0xe000 | 0xf000) { 0x0000:0x0000, 0x1000:0x1000, 0x2000:0x2000, 0x3000:0x3000, 0x4000:0x4000, 0x5000:0x5000, 0x6000:0x6000, 0x7000:0x7000, 0x8000:0x8000, 0x9000:0x9000, 0xa000:0xa000, 0xb000:0xb000, 0xc000:0xc000, 0xd000:0xd000, 0xe000:0xe000, 0xf000:0xf000 }
, priority: num [0 .. 65535]
 }">网桥优先级，供 STP 和 RSTP 确定根网桥，以及供 MSTP 确定 CIST 和 IST 区域根网桥。当 `protocol-mode` 设置为 `none` 时，该属性无效。网桥优先级必须以 4096（0x1000）为步长设置，最低 12 位将被忽略。有效值为 0x0000、0x1000、0x2000、0x3000、0x4000、0x5000、0x6000、0x7000、0x8000、0x9000、0xa000、0xb000、0xc000、0xd000、0xe000、0xf000，或其对应的十进制值 0、4096、8192、12288、16384、20480、24576、28672、32768、36864、40960、45056、49152、53248、57344、61440。默认值：32768（0x8000）。</ArgTableRow>
<ArgTableRow arg="max-message-age" typ="time">更改根网桥发送的 BPDU 数据包中的 Max Age 值。根网桥发送 BPDU 时，将 Max Age 设置为 `max-message-age` 的值，并将 Message Age 设置为 0。每经过一级网桥，在发送其 BPDU 之前都会递增 Message Age。当网桥收到的 BPDU 中 Message Age 大于或等于 Max Age 时，该 BPDU 将被忽略。该属性仅在 `protocol-mode` 设置为 `stp` 或 `rstp` 时生效。默认值：20s。</ArgTableRow>
<ArgTableRow arg="hello-time" typ="time">根网桥发送 BPDU 的间隔时间。其他网桥从根网桥的 BPDU 中学习 Hello 时间。可接受的值为 1 到 10 秒。当 `protocol-mode` 设置为 `none` 时，该属性无效。默认值：2s。</ArgTableRow>
<ArgTableRow arg="forward-delay" typ="time">网桥接口初始化阶段所花费的时间，即路由器启动后或启用接口后，在网桥开始正常工作之前处于侦听和学习状态的时间。默认值：15s。</ArgTableRow>
<ArgTableRow arg="transmit-hold-count" typ="num">端口发送状态机用于限制发送速率的 Transmit Hold Count。默认值：6。</ArgTableRow>
<ArgTableRow arg="region-name" typ="string">MSTP 区域名称。此属性仅在 `protocol-mode` 设置为 `mstp` 时生效。默认值：空。</ArgTableRow>
<ArgTableRow arg="region-revision" typ="num">MSTP 配置修订号。此属性仅在 `protocol-mode` 设置为 `mstp` 时生效。默认值：0。</ArgTableRow>
<ArgTableRow arg="max-hops" typ="num">在启用了 MSTP 的网络中，同一区域内 BPDU 在被忽略之前可以经过的网桥数量。此属性仅在 `protocol-mode` 设置为 `mstp` 时生效。默认值：20。</ArgTableRow>
<ArgTableRow arg="vlan-filtering" typ="bool">全局启用或禁用网桥的 VLAN 功能。默认值：no。</ArgTableRow>
<ArgTableRow arg="ether-type" typ="enum (0x8100 | 0x88a8 | 0x9100) { 0x8100:0x8100, 0x88a8:0x88a8, 0x9100:0x9100 }">更改用于判断数据包是否带有 VLAN 标签的 EtherType。EtherType 匹配的数据包被视为带标签数据包。该属性仅在 `vlan-filtering` 设置为 `yes` 时生效。默认：0x8100。</ArgTableRow>
<ArgTableRow arg="pvid" typ="num">端口 VLAN ID（pvid）指定未标记的入口流量被分配到哪个 VLAN。例如，它适用于从网桥 IP 地址发送并以网桥端口为目的地的帧。该属性仅在 `vlan-filtering` 设置为 `yes` 时生效。默认：1。</ArgTableRow>
<ArgTableRow arg="frame-types" typ="enum (admit-all | admit-only-vlan-tagged | admit-only-untagged-and-priority-tagged) { admit-all:0, admit-only-vlan-tagged:1, admit-only-untagged-and-priority-tagged:2 }">指定网桥接口（CPU 端口）上允许的帧类型。使用 `admit-only-vlan-tagged` 时，网桥接口不会作为其 `pvid` VLAN 的动态未标记成员添加，并且发往网桥接口的未标记帧会被丢弃，即使它是某个 VLAN 的静态未标记成员。该属性仅在 `vlan-filtering` 设置为 `yes` 时生效。默认：admit-all。</ArgTableRow>
<ArgTableRow arg="ingress-filtering" typ="bool">启用或禁用 VLAN 入口过滤，该功能检查入口端口是否为网桥 VLAN 表中接收到的 VLAN ID 的成员。默认情况下，网桥 VLAN 表中不存在的 VLAN 会在发出前被丢弃，但该属性允许在接收数据包时将其丢弃。将其与 `frame-types` 一起使用，以指定入口流量应为带标签还是未标记。该属性仅在 `vlan-filtering` 设置为 `yes` 时生效。默认：yes。</ArgTableRow>
<ArgTableRow arg="dhcp-snooping" typ="bool">启用或禁用网桥上的 DHCP snooping。DHCP snooping 通过 ACL 规则将 DHCP 流量重定向到 CPU，但不会禁用网桥 fast-path。网桥上的其他流量仍可使用 fast-path 和 fasttrack。默认：否。</ArgTableRow>
<ArgTableRow arg="dhcp-snooping-vlan-ids" typ="multi { vlan-id-range: range [1 .. 4094]
 }">应用 DHCP snooping 的 VLAN ID。列表之外的 VLAN 将直接转发而不进行 snooping。默认对所有 VLAN 进行 snooping。仅当 `dhcp-snooping` 和 `vlan-filtering` 均设置为 `yes` 时，该属性才生效。默认值：1-4094。</ArgTableRow>
<ArgTableRow arg="dhcp-agent-circuit-id" typ="string">
指定添加到流经网桥的 DHCP 消息中的 option 82 的 relay agent circuit-id 子选项值。
字符串长度限制为 255 个字符，默认值为：$(INTERFACE):$(VID)。
字符串值可以包含变量，变量名必须放在括号中，并在前面加上美元符号。
示例：'some_arbitrary_text $(VID) another_piece_of_text $(INTERFACE)'。
支持以下变量：HOSTNAME、INTERFACE、VID 和 BRIDGEMAC。
为兼容先前版本（其中 remote-id 值固定），在未启用 VLAN 过滤的情况下，默认值表达式中出现的分号不会包含在 remote-id 值中。
该设置取代已弃用的 `add-dhcp-option82` 属性。升级时，已启用该属性的网桥会自动转换为 `$(INTERFACE):$(VID)` 值。
</ArgTableRow>
<ArgTableRow arg="dhcp-agent-remote-id" typ="string">
指定要添加到通过网桥的 DHCP 报文中的 option 82 的 relay agent remote-id 子选项值。
字符串长度限制为 255 个字符，默认值为：$(BRIDGEMAC)。
字符串值可以包含变量，变量名必须放在圆括号中，并在前面加上美元符号。
示例：'some_arbitrary_text $(HOSTNAME) another_piece_of_text $(BRIDGEMAC)'。
支持以下变量：HOSTNAME、INTERFACE、VID 和 BRIDGEMAC。
该设置取代已弃用的 `add-dhcp-option82` 属性。升级后，已启用该属性的网桥会自动转换为 `$(BRIDGEMAC)` 值。
</ArgTableRow>
<ArgTableRow arg="dhcp-snooping-option82-policy" typ="enum (drop | keep | replace)">当不受信任的网桥端口上到达的 DHCP Client 消息已携带 Option 82 时采取的操作：`drop` 丢弃该消息，`keep` 使用原始选项转发，`replace` 使用 `dhcp-agent-circuit-id` 和 `dhcp-agent-remote-id` 中设置的值覆盖该选项。在受信任端口上接收的消息始终原样转发。`replace` 策略要求至少配置一个代理 ID 属性。仅当 `dhcp-snooping` 设置为 `yes` 时，该属性才生效。默认：drop。</ArgTableRow>
<ArgTableRow arg="arp-inspection" typ="bool">启用或禁用 ARP 检查。启用后，到达不受信任端口的 ARP 数据包将根据 DHCP snooping 绑定数据库进行验证。发送方 MAC 和 IP 地址对与绑定条目不匹配的数据包将被丢弃。在受信任端口上，所有 ARP 数据包均不经检查直接转发。仅当 `dhcp-snooping` 设置为 `yes` 时，该属性才生效。默认：no。</ArgTableRow>
<ArgTableRow arg="dhcpv6-snooping" typ="bool">启用或禁用网桥上的 DHCPv6 snooping。启用 DHCPv6 snooping 会关闭网桥快速路径，进而影响对经过该网桥的连接进行 fasttrack 的能力。默认：no。</ArgTableRow>
<ArgTableRow arg="dhcpv6-agent-circuit-id" typ="string">
指定要添加到通过网桥的 DHCPv6 消息中的 DHCPv6 option 18 值。字符串长度限制为 255 个字符，默认值为：$(INTERFACE):$(VID)。字符串值可以包含变量，变量名必须置于圆括号内，并在前面添加美元符号。示例：'some_arbitrary_text $(VID) another_piece_of_text $(INTERFACE)'。支持以下变量：HOSTNAME、INTERFACE、VID 和 BRIDGEMAC。
</ArgTableRow>
<ArgTableRow arg="dhcpv6-agent-remote-id" typ="string">
指定要添加到通过网桥的 DHCPv6 消息中的 DHCPv6 option 37 值。字符串长度限制为 255 个字符，默认值为：$(BRIDGEMAC)。字符串值可以包含变量，变量名必须置于圆括号内，并在前面添加美元符号。示例：'some_arbitrary_text $(VID) another_piece_of_text $(INTERFACE)'。支持以下变量：HOSTNAME、INTERFACE、VID 和 BRIDGEMAC。
</ArgTableRow>
<ArgTableRow arg="ip-source-guard" typ="bool">启用或禁用 IP Source Guard。启用后，网桥会依据 DHCP snooping 绑定数据库，校验从非信任端口到达的 IPv4 数据包的源 IP 地址。源 MAC 和 IP 地址对与入口端口绑定条目不匹配的数据包将被丢弃。在信任端口上，所有数据包均不经校验直接转发。该属性还会阻止非信任端口上的 RouterOS MAC 访问功能（MAC Telnet、MAC WinBox 和 MAC ping）。仅当 `dhcp-snooping` 设置为 `yes` 时，该属性才生效。默认值：no。</ArgTableRow>
<ArgTableRow arg="ra-guard" typ="bool">RA guard 是一项安全功能，用于根据已授权的受信任端口列表校验传入的路由器通告（Router Advertisement）。默认：否。</ArgTableRow>
<ArgTableRow arg="port-cost-mode" typ="enum (short | long)">
更改网桥端口的端口 path-cost 和 internal-path-cost 模式，使用基于接口速度的自动值。该设置不影响已手动配置 `path-cost` 或 `internal-path-cost` 的网桥端口。
long 模式下按数据速率计算的 path-cost 分别为：10 Mbps 时为 2,000,000，100 Mbps 时为 200,000，1 Gbps 时为 20,000，10 Gbps 时为 2,000，25 Gbps 时为 800，40 Gbps 时为 500，50 Gbps 时为 400，100 Gbps 时为 200。相同速率下 short 模式的 path-cost 分别为 100、19、4、2、1、1、1 和 1。中间速率按比例计算。
对于硬件卸载的 bond 接口，采用所有 bond 成员端口中最大的 path-cost，且不受 bond 总链路速度的影响。对于虚拟接口（VLAN、EoIP、VXLAN 和非硬件卸载的 bond）以及 wifi、wireless 和 60 GHz 接口，long 模式下分配 path-cost 20,000，short 模式下分配 10。对于动态加入网桥的接口（wifi、wireless、PPP、VPLS），path-cost 默认为 long 模式 20,000、short 模式 10，添加这些接口的服务可以覆盖该值，例如通过 CAPsMAN 的 `datapath.bridge-cost` 设置。
使用端口监视器观察实际应用的 path-cost。仅当 `protocol-mode` 设置为 `stp`、`rstp` 或 `mstp` 时，该属性生效。默认值：long。
</ArgTableRow>
<ArgTableRow arg="mvrp" typ="bool">为网桥启用 MVRP。确保 MAC 地址 01:80:C2:00:00:21 被截获而不转发。必须启用 `vlan-filtering`。默认：no。</ArgTableRow>
<ArgTableRow arg="forward-reserved-addresses" typ="bool">
是否转发 `01:80:C2:00:00:0x` 范围内的 IEEE 保留组播 MAC 地址。符合 R/STP 和 MSTP 标准的网桥不应转发这些数据包。该属性仅在 `protocol-mode` 设置为 `none` 时才能生效。仅设置 `protocol-mode=none` 并不会转发它们。
启用保留 MAC 地址转发可能会影响依赖这些地址的协议。仅在必要时启用转发，例如在扩展长链路的透明网桥设置中、将网桥用作介质转换器或执行网络分析时。
RouterOS 使用的常见地址：
- 01:80:C2:00:00:00 - Spanning Tree Protocol（STP）。
- 01:80:C2:00:00:01 - 以太网流量控制。这是一个例外，网桥不会转发。
- 01:80:C2:00:00:02 - Link Aggregation Control Protocol（LACP）。
- 01:80:C2:00:00:03 - Dot1x 客户端和服务器。
- 01:80:C2:00:00:08 - 适用于 `ether-type=0x88a8` 的 802.1ad 网桥的 Spanning Tree Protocol。
- 01:80:C2:00:00:0D - 适用于 `ether-type=0x88a8` 的 802.1ad 网桥的 Multiple VLAN Registration Protocol。
- 01:80:C2:00:00:0E - Link Layer Discovery Protocol、Multi-chassis Link Aggregation Group 和 Precision Time Protocol。
默认值：no。
</ArgTableRow>
<ArgTableRow arg="max-learned-entries" typ="alt { max-learned-entries: enum (unlimited | auto)
, max-learned-entries: num
 }">设置网桥接口可学习主机的最大数量。`auto` 值取决于已安装的 RAM 容量：64 MB 为 8192，128 MB 为 16384，256 MB 为 32768，512 MB 为 65536，1024 MB 及以上为 131072。设置更高的值或 `unlimited` 会增加内存耗尽的风险。该限制仅适用于网桥接口，不适用于交换机 FDB 表的硬件限制。即使达到网桥限制，交换机仍可在其硬件限制范围内继续学习主机并正确转发，但这些额外的主机不会出现在 `/interface/bridge/host` 表中，也无法被监控。达到该限制还可能影响 MLAG 主机同步。默认值：auto。</ArgTableRow>
<ArgTableRow arg="mlag-peer-port" typ="alt { interface: iface_enum { none }
, interface-bond: iface_enum
 }">
用作对等端口的接口。两台对等设备通过这些对等端口进行跨机箱通信，以建立 MLAG 并更新主机表。  
对等端口可配置为单个以太网接口或绑定接口。不过建议使用绑定接口，因为它有助于避免单个接口故障影响连通性，尤其是在两个 MLAG 节点仍处于运行状态时。  
建议将对等端口使用的未标记 VLAN 与网络的其他部分隔离开，可采用以下方式：分配专用的未标记 VLAN（使用 `pvid`），或将对等端口设置为仅允许 VLAN 标记帧（使用 `frame-types=admit-only-vlan-tagged`）。  
网桥从端口使用的所有 VLAN 也必须在对等端口上配置为标记 VLAN（在 `/interface/bridge/vlan` 表中），以便对等端口成为这些 VLAN 的成员并能够转发数据。
默认值：无。
</ArgTableRow>
<ArgTableRow arg="mlag-priority" typ="num">此设置用于更改选择主 MLAG 节点的优先级。数值越低，优先级越高。如果两个 MLAG 节点的优先级相同，则网桥 MAC 地址较小的节点成为主设备。更改该值会重启 MLAG 会话，对等节点将重新选举主节点。可接受值为 0 到 128。默认值：128。</ArgTableRow>
<ArgTableRow arg="mlag-heartbeat" typ="alt { mlag-heartbeat: enum (none) { none:0 }
, mlag-heartbeat: time [1s .. 10s]
 }">该设置控制发送心跳消息以检查对等端之间连接的频率。如果连续三个间隔未收到心跳消息，对等端会记录警告并结束 MLAG 会话，随后会话会自动重新连接。如果设置为 `none`，则完全不发送心跳消息。默认值：5s。</ArgTableRow>
<ArgTableRow arg="mlag-init-delay" typ="time">
设备重启后，在指定时间内或直到 MLAG 对等端同步其系统 ID（以先发生者为准），使双连接（MLAG）bond 的从接口不加入 LACP bond。将该延迟设置得长于设备启动并重新连接到 MLAG 对等端所需的时间。这可防止 bond 在 MLAG 系统 ID 同步之前使用本地生成的系统 ID 激活，否则会重置对端上的 LACP 会话。  
可接受值为 1m 至 1h。  
默认值：1m。
</ArgTableRow>
<ArgTableRow arg="mlag-lacp-fallback" typ="bool">
指定当 MLAG 对等链路丢失时，双连接（MLAG）bond 的 LACP 系统 ID 会如何处理。设置为 `yes` 时，bond 恢复为其自身的 LACP 系统 ID。设置为 `no` 时，bond 保留 MLAG 系统 ID，从而防止 LACP 对等端在某个 MLAG 节点重启或其的对等链路发生故障时重新协商 bond。辅助节点用于 STP 的网桥 ID 遵循相同设置：设置为 `yes` 时使用其自身的网桥 ID，设置为 `no` 时使用共享的 MLAG 网桥 ID。  
默认值：no。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num">网桥当前实际使用的 MTU 值，当设置 `mtu=auto` 时，该值派生自关联网桥端口中的最低 MTU 值。</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num">网桥可发送的不含 MAC 头的帧的最大大小。网桥会自动将此值设置为所有关联网桥端口中最低的 L2MTU 值。该值无法手动更改。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">网桥接口当前使用的 MAC 地址。该地址根据 `auto-mac` 自动选择，或通过 `admin-mac` 手动设置。</ArgTableRow>
</ArgTable>
