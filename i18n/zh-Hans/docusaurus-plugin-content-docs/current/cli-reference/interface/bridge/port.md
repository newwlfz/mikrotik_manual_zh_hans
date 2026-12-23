---
sidebar_key: "cli-reference/interface/bridge/port"
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/bridge/port 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offload">hw-offload</ArgTableRow>
<ArgTableRow arg="Y" typ="managed">managed</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="alt { interface: iface_enum
, interface-list: enum
 }" mandatory="1">要添加到网桥的接口或接口列表。</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" mandatory="1">端口所属的网桥接口。</ArgTableRow>
<ArgTableRow arg="priority" typ="enum (0x00 | 0x10 | 0x20 | 0x30 | 0x40 | 0x50 | 0x60 | 0x70 | 0x80 | 0x90 | 0xa0 | 0xb0 | 0xc0 | 0xd0 | 0xe0 | 0xf0) { 0x00:0x00, 0x10:0x10, 0x20:0x20, 0x30:0x30, 0x40:0x40, 0x50:0x50, 0x60:0x60, 0x70:0x70, 0x80:0x80, 0x90:0x90, 0xa0:0xa0, 0xb0:0xb0, 0xc0:0xc0, 0xd0:0xd0, 0xe0:0xe0, 0xf0:0xf0 }">
STP 用于确定根端口的端口优先级，MSTP 也用它确定区域之间的根端口。必须以 16（0x10）为步长设置。
默认值：0x80。
</ArgTableRow>
<ArgTableRow arg="path-cost" typ="num">
接口路径开销，供 STP 和 RSTP 确定最佳路径，并供 MSTP 确定区域间的最佳路径。若未设置，网桥将根据接口速率和 `port-cost-mode` 设置自动确定开销。使用 `!path-cost` 清除手动设置的值：
```ros
/interface/bridge/port/set [find interface=sfp28-1] !path-cost
```
使用 [port monitor](/docs/cli-reference/interface/bridge/docs/cli-reference/interface/bridge/port/monitor) 查看已应用的路径开销。当 `protocol-mode` 设置为 `none` 时，该属性不生效。
</ArgTableRow>
<ArgTableRow arg="internal-path-cost" typ="num">
区域内 MSTI0 对应接口的路径开销。若未设置，网桥会根据接口速率和 `port-cost-mode` 设置自动确定开销。使用 `!internal-path-cost` 清除手动设置的值：
```ros
/interface/bridge/port/set [find interface=sfp28-1] !internal-path-cost
```
使用 [端口监控](/docs/cli-reference/interface/bridge/docs/cli-reference/interface/bridge/port/monitor) 查看实际生效的内部路径开销。仅当 `protocol-mode` 设置为 `mstp` 时，该属性才有效。
</ArgTableRow>
<ArgTableRow arg="edge" typ="enum (auto | yes | no | yes-discover | no-discover) { auto:0, yes:1, no:2, yes-discover:3, no-discover:4 }">
端口是否为边缘端口，以及能否自动发现其为边缘端口。边缘端口连接到没有其他网桥的 LAN，因此会跳过学习状态和侦听状态，直接进入转发状态。
当 `protocol-mode` 设置为 `none` 时，该属性无效。
- `auto`（默认）- 与 `no-discover` 相同，此外还会将禁用网桥模式的 Wireless 接口视为边缘端口，且不进行发现
- `yes` - 边缘端口，不进行发现，直接转换为转发状态
- `yes-discover` - 边缘端口，进行发现，直接转换为转发状态
- `no` - 非边缘端口，不进行发现，参与学习和侦听并等待 BPDU 协商，因此如果没有 BPDU 到达，可能无限期保持非转发状态
- `no-discover` - 非边缘端口，进行发现，如果未收到 BPDU，可成为边缘端口
</ArgTableRow>

<ArgTableRow arg="point-to-point" typ="enum (auto | yes | no) { auto:0, yes:1, no:2 }">
端口是否通过点对点链路连接到唯一的另一个网桥，该设置会跳过等待其他设备发送 BPDU 的检查，并加快 (R/M)STP 收敛。仅当通过该链路可访问多台设备（例如集线器或无线介质）时，才设为 `no`。对于全双工以太网链路，`auto` 会启用点对点运行。
默认值：auto。当 `protocol-mode` 设为 `none` 时，该属性无效。
</ArgTableRow>
<ArgTableRow arg="learn" typ="enum (auto | yes | no) { auto:0, yes:2, no:1 }">
端口上的 MAC 学习行为。
默认值：auto。
- `yes` - 启用 MAC 学习
- `no` - 禁用 MAC 学习
- `auto` - 当端口为处于 `ap-bridge`、`bridge` 或 `wds-slave` 模式且已禁用桥接模式的无线接口时，使用无线注册表代替 MAC 学习
</ArgTableRow>

<ArgTableRow arg="horizon" typ="num">
水平分割组。同一组中的端口不会相互转发流量，从而防止桥接环路。水平分割是一项软件功能，会禁用端口上的硬件卸载。
默认：无。
</ArgTableRow>
<ArgTableRow arg="hw" typ="bool">
允许在支持硬件卸载的接口上启用或禁用[硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)。对于 [EoIP](/docs/cli-reference/interface/eoip) 或 [VLAN](/docs/cli-reference/interface/bridge/vlan) 等软件接口，该选项将被忽略。某些网桥和端口设置会自动禁用卸载，请参见 `print` 中的 `H` 标志。
默认：是。
</ArgTableRow>
<ArgTableRow arg="auto-isolate" typ="bool">
启用后，在收到来自相邻网桥的 BPDU 之前，阻止端口从 discarding 状态转为 forwarding 状态。可使用该选项保持网段隔离，直到确认另一侧的网桥已就绪。
默认值：no。仅当 `protocol-mode` 设置为 `rstp` 或 `mstp` 且 `edge` 设置为 `no` 时，该属性才会生效。
</ArgTableRow>
<ArgTableRow arg="restricted-role" typ="bool">
启用后，可防止该端口成为 CIST 或任何 MSTI 的根端口，使其在接收到更优 BPDU 时保持为替代端口，并在不再接收后恢复转发。等效于 root guard。
默认：no。仅当 `protocol-mode` 设置为 `stp`、`rstp` 或 `mstp` 时，该属性才生效。
</ArgTableRow>
<ArgTableRow arg="restricted-tcn" typ="bool">
启用后，可阻止该端口将接收到的拓扑变更通知传播到其他端口，也阻止该端口为自身引起的变更生成通知。使用该属性可防止相邻网桥刷新本地网络中的 MAC 地址。
默认值：no。仅当 `protocol-mode` 设置为 `stp`、`rstp` 或 `mstp` 时，该属性才生效。
</ArgTableRow>
<ArgTableRow arg="pvid" typ="num">
端口 VLAN ID。将未标记的入站流量分配到此 VLAN。接受未标记帧的端口会作为此 VLAN 的未标记成员添加，并带有动态 VLAN 条目（注释 `added by pvid`），与同一 VLAN ID 的静态条目分开。
仅当 `vlan-filtering` 设置为 `yes` 时，此属性才生效。默认：1。
</ArgTableRow>
<ArgTableRow arg="frame-types" typ="enum (admit-all | admit-only-vlan-tagged | admit-only-untagged-and-priority-tagged) { admit-all:0, admit-only-vlan-tagged:1, admit-only-untagged-and-priority-tagged:2 }">
端口允许进入的帧类型。具有 `admit-all` 或 `admit-only-untagged-and-priority-tagged` 的端口会作为其 `pvid` VLAN 的 untagged 成员被添加，并带有动态 VLAN 条目（注释为 `added by pvid`）。具有 `admit-only-vlan-tagged` 的端口则不会。即使 `ingress-filtering=no`，端口也会丢弃其不允许的帧类型。
该属性仅在 `vlan-filtering` 设置为 `yes` 时生效。默认值：admit-all。
</ArgTableRow>
<ArgTableRow arg="ingress-filtering" typ="bool">
检查入接口在网桥 VLAN 表中是否为所接收 VLAN ID 的成员，并丢弃该端口不属于其成员的 VLAN 帧。与 `frame-types` 结合使用，可选择带标签或不带标签的入站流量。
默认值：yes。该属性仅在 `vlan-filtering` 设置为 `yes` 时生效。
</ArgTableRow>
<ArgTableRow arg="unknown-unicast-flood" typ="bool">
是否将未知单播流量泛洪到此端口。仅控制出方向流量。在网桥主机表中学习到目标 MAC 地址之前，流量都属于未知单播，因此静态主机条目可避免首批数据包被丢弃。
默认值：yes。
</ArgTableRow>
<ArgTableRow arg="unknown-multicast-flood" typ="bool">
网桥是否将未知组播流量泛洪到此端口。仅控制出站流量，该设置涵盖所有组播，包括非 IP、IPv4、IPv6 以及链路本地范围（如 `224.0.0.0/24` 和 `ff02::1`）。启用 `igmp-snooping` 并检测到 IGMP/MLD 查询器时，网桥会自动限制未知 IP 组播的泛洪，因此进行 IGMP/MLD snooping 时无需此设置。当该设置与 `igmp-snooping` 同时禁用时，仅将 MDB 表中的组播组发送到端口。
默认：是。
</ArgTableRow>
<ArgTableRow arg="broadcast-flood" typ="bool">
网桥是否向该端口泛洪广播流量。仅控制出方向流量。广播流量使用 `FF:FF:FF:FF:FF:FF` 作为目标 MAC 地址，并承载 DHCP、ARP、NDP 和 BOOTP（Netinstall）等协议。该设置不会限制向 CPU 的泛洪。
默认：yes。
</ArgTableRow>
<ArgTableRow arg="tag-stacking" typ="bool">
将所有入站帧视为不带标签。无论帧是否已带有标签，都会使用端口的 `pvid` 和网桥的 `ether-type` 为其添加一个额外的 VLAN 标签。
默认：否。该属性仅在 `vlan-filtering` 设置为 `yes` 时生效。
</ArgTableRow>
<ArgTableRow arg="bpdu-guard" typ="bool">
当端口收到 BPDU 时，会将其置为 disabled 角色，并保持该状态，直到手动禁用并重新启用该端口，即使 BPDU 已停止到达也是如此。端口会显示注释 `BPDU guard changed port role to disabled due to received BPDU frame, manual bridge port re-enable is required`，日志中会出现 `bridge,stp,warning` 条目 `bpdu-guard disabling <port> due to received bpdu`。用于保护网桥免受与 BPDU 相关的攻击。
当 `protocol-mode` 设置为 `none` 时，该属性无效。默认：no。
</ArgTableRow>
<ArgTableRow arg="trusted" typ="bool">
允许 DHCP 数据包通过此端口发往 DHCP Server，并防止在该端口上收到的 DHCP Server 消息被丢弃。主要用于阻止未经授权的 DHCP Server 向用户提供恶意信息。
默认：no。仅当 `dhcp-snooping` 设置为 `yes` 时，该属性才生效。
</ArgTableRow>
<ArgTableRow arg="trusted-ra" typ="bool">
允许 IPv6 Router Advertisement 消息通过端口。对于连接到合法路由器的端口，将其设置为 `yes`；保持为 `no` 可阻止未授权的来源。
默认值：no。仅当 `ra-guard` 设置为 `yes` 时，该属性才生效。
</ArgTableRow>
<ArgTableRow arg="trusted-dhcpv6" typ="bool">
允许通过该端口将 DHCPv6 数据包转发至 DHCPv6 Server。主要用于防止未经授权的 DHCPv6 服务器向用户提供恶意信息。
默认：no。该属性仅在 `dhcpv6-snooping` 设置为 `yes` 时生效。
</ArgTableRow>
<ArgTableRow arg="trusted-arp" typ="bool">
转发在此端口上接收的 ARP 数据包，而不依据 DHCP snooping 绑定数据库对其进行验证。禁用时，发送方 MAC 和 IP 与绑定条目不匹配的 ARP 数据包将被丢弃。
默认值：no。仅当 `arp-inspection` 设置为 `yes` 时，该属性才生效。
</ArgTableRow>
<ArgTableRow arg="trusted-ipsg" typ="bool">
转发在此端口上接收的 IPv4 数据包，而不根据 DHCP snooping 绑定数据库对其进行验证。用于将单个接入端口从 IP Source Guard 中豁免，同时不允许来自该端口的 DHCP Server 报文。
默认值：no。仅当 `ip-source-guard` 设置为 `yes` 且端口设置为 `trusted=no` 时，该属性才生效。
</ArgTableRow>
<ArgTableRow arg="mvrp-registrar-state" typ="enum (normal | fixed)">
端口的 MVRP 注册器行为。
默认值：normal。
- `fixed` - 忽略所有 MRP 消息，并在每个已配置的 VLAN 中保持注册（IN）状态
- `normal` - 按标准处理 MRP 消息
</ArgTableRow>

<ArgTableRow arg="mvrp-applicant-state" typ="enum (normal-participant | non-participant)">
端口的 MVRP applicant 行为。
默认值：normal-participant。
- `non-participant` - 端口不发送任何 MRP 消息
- `normal-participant` - 端口正常参与 MRP 交换
</ArgTableRow>

<ArgTableRow arg="multicast-router" typ="enum (disabled | temporary-query | permanent) { disabled:0, temporary-query:1, permanent:2 }">
该端口是否被视为组播路由器端口，未注册的组播流和 IGMP/MLD 成员报告将发送到该端口。使用该属性可将成员报告引导到选定端口，用于组播路由或代理。
默认值：temporary-query。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。
- `disabled` - 该端口不被视为组播路由器，无论连接了什么，都不会向其发送任何内容
- `permanent` - 该端口始终被视为组播路由器，无论连接了什么，未注册的组播和成员报告都会发送到该端口
- `temporary-query` - 组播路由器状态根据 IGMP/MLD 查询自动检测
</ArgTableRow>

<ArgTableRow arg="fast-leave" typ="bool">
一旦收到 IGMP/MLD 离开消息，立即停止向该端口转发组播流量，而不先检查是否还有其他客户端仍需要该组。
默认值：no。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="parent" typ="enum">该端口所展开自的接口列表名称。该字段仅存在于由 `interface-list` 条目创建的动态端口上，通过接口名称添加的端口不含该字段。</ArgTableRow>
<ArgTableRow arg="status" typ="enum (inactive | in-bridge | in-bridge | disabled)">
当前端口状态。
- `in-bridge` - 端口已启用且位于网桥中
- `inactive` - 端口已禁用或未运行
- `disabled` - 端口已被管理性禁用
</ArgTableRow>

<ArgTableRow arg="port-id" typ="composite { priority: num
, number: num
 }">STP 使用的端口标识符，显示为 `priority.number`。优先级是端口优先级的高字节，编号是端口索引。</ArgTableRow>
<ArgTableRow arg="role" typ="enum (disabled-port | root-port | designated-port | alternate-port | backup-port) { disabled-port:0, root-port:1, designated-port:2, alternate-port:3, backup-port:4 }">
由 (R/M)STP 算法分配的端口角色。
- `disabled-port` - 端口已禁用或处于非活动状态
- `root-port` - 该端口朝向根桥，并具有到根桥的最低开销路径，除根桥自身外，每个网桥各有一个
- `designated-port` - 该端口背向根桥，向下游设备转发流量
- `alternate-port` - 该端口朝向根桥但不转发流量，是通往根桥的备用路径
- `backup-port` - 该端口背向根桥，用于备份同一网段上的另一个指定端口
</ArgTableRow>

<ArgTableRow arg="edge-port" typ="bool">端口当前是否为边缘端口。</ArgTableRow>
<ArgTableRow arg="edge-port-discovery" typ="bool">端口是否设置为自动检测其为边缘端口。</ArgTableRow>
<ArgTableRow arg="point-to-point-port" typ="bool">与相邻网桥的链路是全双工（`yes`）还是半双工（`no`）。</ArgTableRow>
<ArgTableRow arg="external-fdb-status" typ="bool">端口是否使用注册表而不是转发数据库，例如未启用桥接模式的 Wireless 接口。</ArgTableRow>
<ArgTableRow arg="sending-rstp" typ="bool">端口发送的是 RSTP 或 MSTP BPDU（`yes`），而非 STP BPDU（`no`）。当 RSTP 或 MSTP 端口收到 STP BPDU 时，该端口会切换为 STP BPDU 类型。这并不表示实际发送了 BPDU。</ArgTableRow>
<ArgTableRow arg="learning" typ="bool">端口是否可以学习 MAC 地址，取决于 `learn` 设置和当前 STP 状态。</ArgTableRow>
<ArgTableRow arg="forwarding" typ="bool">端口是否处于转发状态，即未被 (R/M)STP 阻塞。</ArgTableRow>
<ArgTableRow arg="actual-path-cost" typ="num">当前应用于端口的路径开销，可手动设置，也可由网桥根据接口速率和 `port-cost-mode` 确定。</ArgTableRow>
<ArgTableRow arg="root-path-cost" typ="num">从该端口到根网桥的路径总开销。</ArgTableRow>
<ArgTableRow arg="internal-root-path-cost" typ="num">对于 MSTP，从该端口到区域根网桥的路径内部总开销。</ArgTableRow>
<ArgTableRow arg="designated-bridge-id" typ="composite { number: num
, address: macAddr
 }">从端口优先级向量中获取的指定网桥标识符，显示为 `priority.MAC address`。</ArgTableRow>
<ArgTableRow arg="designated-cost" typ="num">从端口优先级向量中获取的指定根路径开销。</ArgTableRow>
<ArgTableRow arg="designated-port-id" typ="composite { priority: num
, number: num
 }">指定端口标识符，取自端口优先级向量，显示为 `priority.number`。</ArgTableRow>
<ArgTableRow arg="tx-bpdu" typ="num">该端口发送的 BPDU 数量。</ArgTableRow>
<ArgTableRow arg="rx-bpdu" typ="num">该端口接收的 BPDU 数量。</ArgTableRow>
<ArgTableRow arg="discard-transitions" typ="num">端口进入 discarding 状态的次数。</ArgTableRow>
<ArgTableRow arg="forward-transitions" typ="num">端口进入 forwarding 状态的次数。</ArgTableRow>
<ArgTableRow arg="tx-tc" typ="num">端口发送的拓扑变更消息数量。</ArgTableRow>
<ArgTableRow arg="rx-tc" typ="num">端口接收的拓扑变更消息数量。</ArgTableRow>
<ArgTableRow arg="topology-changes" typ="num">端口的拓扑变更计数器。</ArgTableRow>
<ArgTableRow arg="last-topology-change" typ="time">自端口上次发生拓扑变更以来经过的时间。</ArgTableRow>
<ArgTableRow arg="host-moves" typ="num">主机 MAC 地址被移动到该端口的次数。</ArgTableRow>
<ArgTableRow arg="multicast-router" typ="bool">是否在端口上检测到组播路由器。仅在启用 `igmp-snooping` 时显示。</ArgTableRow>
<ArgTableRow arg="hw-offload-group" typ="enum">卸载该端口的交换芯片，例如 `switch1`。</ArgTableRow>
<ArgTableRow arg="declared-vlan-ids" typ="multi { vlan-range: range
 }">端口通过 MVRP 声明的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="registered-vlan-ids" typ="multi { vlan-range: range
 }">端口通过 MVRP 注册到的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="hw-offload" typ="bool">端口当前是否已卸载到交换芯片。</ArgTableRow>
<ArgTableRow arg="debug-info" typ="string">端口的内部调试信息。</ArgTableRow>
</ArgTable>
