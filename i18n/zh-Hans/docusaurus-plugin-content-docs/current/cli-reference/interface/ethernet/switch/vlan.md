---
sidebar_key: "cli-reference/interface/ethernet/switch/vlan"
sidebar_position: 27
title: "vlan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/vlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/vlan 
**系统能力：** musicswitch
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="vlan-id" typ="num" mandatory="1">VLAN 成员条目的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="ports" typ="multi { array-id }" mandatory="1">VLAN 的成员端口。</ArgTableRow>
<ArgTableRow arg="svl" typ="bool">
在 UFDB 和 MFDB 中查找时使用的 FDB 查找模式。
- `svl` - 共享 VLAN 学习，学习和查找基于 MAC 地址，而不是 VLAN ID。
- `ivl` - 独立 VLAN 学习，学习和查找同时基于 MAC 地址和 VLAN ID。
</ArgTableRow>
<ArgTableRow arg="learn" typ="bool">启用或禁用 VLAN 的源 MAC 学习。</ArgTableRow>
<ArgTableRow arg="flood" typ="bool">按 VLAN 启用或禁用强制 VLAN 泛洪。启用后，将忽略在 UFDB 或 MFDB 中查找到的目的 MAC 结果，并强制该数据包在 VLAN 内泛洪。</ArgTableRow>
<ArgTableRow arg="ingress-mirror" typ="bool">按 VLAN 启用入向镜像，以支持基于 VLAN 的镜像功能。</ArgTableRow>
<ArgTableRow arg="qos-group" typ="enum (none) { none:0xffffffff }">在 QoS group 菜单中定义的 QoS 组。</ArgTableRow>
</ArgTable>

## interface/ethernet/switch/vlan 
**系统能力：** rbswitch and oldswitch
**类型：** Directory

保留在此菜单中的交换机芯片（QCA8337、Atheros8327、Atheros8316、Atheros8227、Atheros7240）的 VLAN 表。每个条目将 VLAN ID 映射到可承载该 VLAN 的端口。`/interface/ethernet/switch/port` 中的 `vlan-mode` 和 `vlan-header` 属性决定端口如何使用该表。其他交换机芯片改用网桥 VLAN 过滤。详情请参阅 [Switch chip features](/docs/bridging-and-switching/switch-chip-features) 的 VLAN 表一节。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled：该条目未使用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">Invalid：该条目未被交换芯片使用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum" mandatory="1">相应 VLAN 条目所属的交换机名称。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" mandatory="1">VLAN 成员条目的 VLAN ID。范围：0..4095。</ArgTableRow>
<ArgTableRow arg="ports" typ="multi { array-id, port: enum
 }" mandatory="1">VLAN 的成员端口，以逗号分隔，例如 `ports=ether1,ether2`。添加交换机 CPU 端口（例如 `switch1-cpu`），使 VLAN 能够到达路由器本身。</ArgTableRow>
<ArgTableRow arg="independent-learning" typ="bool">是否使用独立 VLAN 学习（IVL，`yes`）或共享 VLAN 学习（SVL，`no`）。使用 IVL 时，交换机按 VLAN 学习 MAC 地址，因此同一 MAC 地址可用于多个 VLAN。默认：`yes`。</ArgTableRow>
</ArgTable>
