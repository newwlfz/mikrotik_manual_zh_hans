---
sidebar_key: "cli-reference/interface/bridge/port/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/port/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/bridge/port/monitor 
**类型：** Command

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="alt { interface: iface_enum
, interface-list: enum
 }">要监控的接口名称或接口列表。</ArgTableRow>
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
- `root-port` - 端口朝向根网桥，且到根网桥的路径开销最低；除根网桥自身外，每个网桥有一个
- `designated-port` - 端口背离根网桥，向下游设备转发流量
- `alternate-port` - 端口朝向根网桥但不转发流量，是通往根网桥的备用路径
- `backup-port` - 端口背离根网桥，备份同一网段上的另一个指定端口
在 RouterOS 中，即使 `protocol-mode` 设置为 `stp`，该字段也会显示 `alternate-port` 和 `backup-port` 等 RSTP 角色名称。STP 对所有阻塞端口的处理方式相同，因此这不会影响运行。
详情请参阅 [STP 和 RSTP](/docs/bridging-and-switching/user-guides/spanning-tree-protocol#stp-and-rstp)。
</ArgTableRow>
<ArgTableRow arg="edge-port" typ="bool">端口当前是否为边缘端口。</ArgTableRow>
<ArgTableRow arg="edge-port-discovery" typ="bool">端口是否设置为自动检测其为边缘端口。</ArgTableRow>
<ArgTableRow arg="point-to-point-port" typ="bool">与相邻网桥的链路是全双工（`yes`）还是半双工（`no`）。</ArgTableRow>
<ArgTableRow arg="external-fdb" typ="bool">端口是否使用注册表而不是转发数据库，例如未启用桥接模式的 Wireless 接口。</ArgTableRow>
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
<ArgTableRow arg="designated-internal-cost" typ="num">指定内部根路径开销，取自端口优先级向量，用于 MSTP。</ArgTableRow>
<ArgTableRow arg="designated-port-id" typ="composite { priority: num
, number: num
 }">指定端口标识符，取自端口优先级向量，显示为 `priority.number`。</ArgTableRow>
<ArgTableRow arg="designated-message-age" typ="num">指定端口的报文老化时间，取自端口优先级向量。该值在 BPDU 经过网桥时递增，一旦超过网桥的 `max-message-age`，BPDU 将被丢弃。</ArgTableRow>
<ArgTableRow arg="designated-max-age" typ="num">指定端口的最大老化时间，取自端口优先级向量。BPDU 可通过的网桥数量由 `max-message-age` 参数允许的范围决定。</ArgTableRow>
<ArgTableRow arg="designated-remaining-hops" typ="num">对于 MSTP，BPDU 在到达目的地前仍可经过的跳数。</ArgTableRow>
<ArgTableRow arg="tx-rx-bpdu" typ="composite { tx: num
, rx: num
 }">端口发送和接收的 BPDU 数量。</ArgTableRow>
<ArgTableRow arg="discard-transitions" typ="num">端口进入 discarding 状态的次数。</ArgTableRow>
<ArgTableRow arg="forward-transitions" typ="num">端口进入 forwarding 状态的次数。</ArgTableRow>
<ArgTableRow arg="tx-rx-tc" typ="composite { tx: num
, rx: num
 }">端口发送和接收的拓扑变更消息数量。</ArgTableRow>
<ArgTableRow arg="topology-changes" typ="num">端口的拓扑变更计数器。</ArgTableRow>
<ArgTableRow arg="last-topology-change" typ="time">自端口上次发生拓扑变更以来经过的时间。</ArgTableRow>
<ArgTableRow arg="host-moves" typ="num">主机 MAC 地址被移动到该端口的次数。</ArgTableRow>
<ArgTableRow arg="multicast-router" typ="bool">是否在端口上检测到组播路由器。仅在启用 `igmp-snooping` 时显示。</ArgTableRow>
<ArgTableRow arg="hw-offload-group" typ="enum">卸载该端口的交换芯片，例如 `switch1`。</ArgTableRow>
<ArgTableRow arg="declared-vlan-ids" typ="multi { vlan-range: range
 }">端口通过 MVRP 声明的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="registered-vlan-ids" typ="multi { vlan-range: range
 }">端口通过 MVRP 注册到的 VLAN ID。</ArgTableRow>
</ArgTable>
