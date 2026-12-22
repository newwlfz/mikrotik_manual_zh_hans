---
sidebar_key: "cli-reference/interface/bridge/vlan"
title: "vlan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/vlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/vlan 
**类型：** 目录

网桥 VLAN 表：每个网桥端口（包括网桥接口本身）可以承载哪些 VLAN ID，以及帧离开端口时是带标签还是不带标签。该表在网桥设置 `vlan-filtering=yes` 时生效。请参阅 [网桥 VLAN 过滤](../../../bridging-and-switching.md#bridge-vlan-filtering) 和 [网桥 VLAN 表](../../../bridging-and-switching/user-guides/bridge-vlan-table.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="Y" typ="managed">managed</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该条目是动态添加的：针对接收未标记帧的端口的 `pvid`（注释 `added by pvid`）、在网桥上创建的 VLAN 接口（`added by vlan on bridge`）、通过 MVRP（`added by mvrp`），或交换机 CPU 端口（`added by switch-cpu`）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="bridge" typ="iface_enum" mandatory="1">此 VLAN 条目适用的网桥接口。</ArgTableRow>
<ArgTableRow arg="vlan-ids" typ="multi { vlan-range: range [1 .. 4094]
 }" mandatory="1">此条目的 VLAN ID 或 VLAN ID 列表。接受 VLAN ID 范围和逗号分隔值，例如 `vlan-ids=100-115,120,122,128-130`。每个 VLAN ID 只能位于一个网桥静态条目中：如果添加的条目包含另一条目已有的 ID 或范围，将失败并提示 `vlan already added`。</ArgTableRow>
<ArgTableRow arg="tagged" typ="multi { array-id, interface: alt { interface: iface_enum
, interface-list: enum
 }
 }">发送带有 VLAN 标签的帧的接口或接口列表。接受逗号分隔值，例如 `tagged=ether1,ether2`。</ArgTableRow>
<ArgTableRow arg="untagged" typ="multi { array-id, interface: alt { interface: iface_enum
, interface-list: enum
 }
 }">发送不带 VLAN 标签的帧的接口或接口列表。接受以逗号分隔的多个值，例如 `untagged=ether3,ether4`。</ArgTableRow>
<ArgTableRow arg="mvrp-forbidden" typ="multi { array-id, interface: alt { interface: iface_enum
, interface-list: enum
 }
 }">忽略所有 MRP 消息并保持 Not Registered（MT）状态、且被禁止声明特定 VLAN ID 的端口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="current-tagged" typ="multi { array-id, interface: iface_enum
 }">显示当前为该 VLAN 带标签成员的端口。</ArgTableRow>
<ArgTableRow arg="current-untagged" typ="multi { array-id, interface: iface_enum
 }">显示当前为该 VLAN 不带标签成员的端口。</ArgTableRow>
</ArgTable>
