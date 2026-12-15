---
title: "egress-vlan-tag"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/egress-vlan-tag
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T00:32:47.386Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/egress-vlan-tag
**系统能力：** musicswitch
**类型：** 目录

出口数据包可采用不同的 VLAN 标签格式。数据包发送到出口端口（目标端口）时，可移除 VLAN 标签、添加 VLAN 标签，或保留原有 VLAN 标签。每个端口可单独控制出口 VLAN 标签格式。标签格式包括：
- Untagged
- Tagged
- Unmodified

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
