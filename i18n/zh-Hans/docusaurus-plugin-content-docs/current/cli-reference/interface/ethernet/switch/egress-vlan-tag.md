---
sidebar_key: "cli-reference/interface/ethernet/switch/egress-vlan-tag"
sidebar_position: 4
title: "egress-vlan-tag"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/egress-vlan-tag
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T22:38:40.418Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/egress-vlan-tag
**系统能力：** musicswitch
**类型：** 目录

出口数据包可以分配不同的 VLAN 标签格式。当数据包发送到出口端口（目的端口）时，可以移除、添加 VLAN 标签，或保持原样。每个端口都独立控制出口 VLAN 标签格式。标签格式包括：

- 未标记
- 已标记
- 未修改

Egress VLAN Tag 表包含 4096 个条目，用于 VLAN 标记选择。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="vlan-id" typ="num" mandatory="1">VLAN ID which is tagged in egress.</ArgTableRow>
<ArgTableRow arg="tagged-ports" typ="multi { array-id }">Ports that are tagged in egress.</ArgTableRow>
</ArgTable>
