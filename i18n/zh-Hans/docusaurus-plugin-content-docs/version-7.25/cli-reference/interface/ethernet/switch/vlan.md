---
title: "vlan"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/vlan
captured_at: '2026-12-12T06:33:11.813Z'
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

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum" mandatory="1">相应 VLAN 条目所属的交换机名称。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" mandatory="1">VLAN 成员条目的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="ports" typ="multi { array-id, port: enum
 }" mandatory="1">VLAN 的成员端口。</ArgTableRow>
<ArgTableRow arg="independent-learning" typ="bool">是否使用 shared-VLAN-learning（SVL）或 independent-VLAN-learning（IVL）。</ArgTableRow>
</ArgTable>
