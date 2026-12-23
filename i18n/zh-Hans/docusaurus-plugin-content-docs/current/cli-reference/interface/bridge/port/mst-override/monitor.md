---
sidebar_key: "cli-reference/interface/bridge/port/mst-override/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/port/mst-override/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/bridge/port/mst-override/monitor 
**类型：** Command

显示单个 MST 实例的网桥端口角色和状态。详情请参阅 [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol#check-the-mstp-status)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="port" typ="iface_enum">条目的网桥端口。</ArgTableRow>
<ArgTableRow arg="status" typ="enum (inactive | in-bridge | in-bridge | disabled)">
当前端口状态。
- `in-bridge` - 端口已启用且位于网桥中
- `inactive` - 端口已禁用或未运行
- `disabled` - 端口已被管理性禁用
</ArgTableRow>

<ArgTableRow arg="identifier" typ="num">MST 实例标识符。</ArgTableRow>
<ArgTableRow arg="port-id" typ="composite { priority: num
, number: num
 }">STP 使用的端口标识符，显示为 `priority.number`，例如 `0x80.2`：即端口优先级和端口号。</ArgTableRow>
<ArgTableRow arg="role" typ="enum (disabled-port | root-port | designated-port | alternate-port | backup-port | master-port) { disabled-port:0, root-port:1, designated-port:2, alternate-port:3, backup-port:4, master-port:5 }">
MST 实例的端口角色。
- `disabled-port` - 端口已禁用或处于非活动状态
- `root-port` - 端口具有通往该实例区域根网桥的最低开销路径
- `designated-port` - 端口背向区域根网桥，并向下游设备转发流量
- `alternate-port` - 端口面向区域根网桥但未转发流量，是备份路径
- `backup-port` - 端口备份同一网段上的另一个指定端口
- `master-port` - 在区域中连接至 CIST 根网桥的网桥上，该端口是通往区域外的边界端口
</ArgTableRow>

<ArgTableRow arg="learning" typ="bool">端口是否可以学习 MAC 地址，取决于 `learn` 设置和当前 STP 状态。</ArgTableRow>
<ArgTableRow arg="forwarding" typ="bool">端口是否处于转发状态，即未被 (R/M)STP 阻塞。</ArgTableRow>
<ArgTableRow arg="internal-root-path-cost" typ="num">从该端口到 MST 实例区域根网桥的路径内部总开销。</ArgTableRow>
<ArgTableRow arg="designated-bridge-id" typ="composite { number: num
, address: macAddr
 }">从端口优先级向量中获取的指定网桥标识符，显示为 `priority.MAC address`。</ArgTableRow>
<ArgTableRow arg="designated-cost" typ="num">从端口优先级向量中获取的指定根路径开销。</ArgTableRow>
<ArgTableRow arg="designated-internal-cost" typ="num">指定内部根路径开销，取自端口优先级向量，用于 MSTP。</ArgTableRow>
<ArgTableRow arg="designated-port-id" typ="composite { priority: num
, number: num
 }">指定端口标识符，取自端口优先级向量，显示为 `priority.number`。</ArgTableRow>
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
</ArgTable>
