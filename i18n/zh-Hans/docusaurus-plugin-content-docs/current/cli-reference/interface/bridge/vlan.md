---
sidebar_key: "cli-reference/interface/bridge/vlan"
title: "vlan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/vlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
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
<ArgTableRow arg="X" typ="disabled">The entry is disabled.</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">The entry was added dynamically: for the `pvid` of ports that accept untagged frames (comment `added by pvid`), for a VLAN interface created on the bridge (`added by vlan on bridge`), by MVRP (`added by mvrp`), or for the switch CPU port (`added by switch-cpu`).</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="bridge" typ="iface_enum" mandatory="1">The bridge interface to which this VLAN entry applies.</ArgTableRow>
<ArgTableRow arg="vlan-ids" typ="multi { vlan-range: range [1 .. 4094]
 }" mandatory="1">The VLAN ID or list of VLAN IDs for this entry. Accepts VLAN ID ranges and comma-separated values, for example `vlan-ids=100-115,120,122,128-130`. Each VLAN ID can be in only one static entry of a bridge: adding an entry with an ID or range that another entry already has fails with `vlan already added`.</ArgTableRow>
<ArgTableRow arg="tagged" typ="multi { array-id, interface: alt { interface: iface_enum
, interface-list: enum
 }
 }">Interfaces or interface list that transmit frames with a VLAN tag. Accepts comma-separated values, for example `tagged=ether1,ether2`.</ArgTableRow>
<ArgTableRow arg="untagged" typ="multi { array-id, interface: alt { interface: iface_enum
, interface-list: enum
 }
 }">Interfaces or interface list that transmit frames without a VLAN tag. Accepts comma-separated values, for example `untagged=ether3,ether4`.</ArgTableRow>
<ArgTableRow arg="mvrp-forbidden" typ="multi { array-id, interface: alt { interface: iface_enum
, interface-list: enum
 }
 }">Ports that ignore all MRP messages and remain Not Registered (MT), and that are prevented from declaring a specific VLAN ID.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="current-tagged" typ="multi { array-id, interface: iface_enum
 }">Shows the ports that are current tagged members of the VLAN.</ArgTableRow>
<ArgTableRow arg="current-untagged" typ="multi { array-id, interface: iface_enum
 }">Shows the ports that are current untagged members of the VLAN.</ArgTableRow>
</ArgTable>
