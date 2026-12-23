---
sidebar_key: "cli-reference/interface/ethernet/switch/egress-vlan-translation"
sidebar_position: 5
title: "egress-vlan-translation"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/egress-vlan-translation
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/egress-vlan-translation 
**系统能力：** musicswitch
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ports" typ="multi { array-id }" mandatory="1">VLAN 转换规则匹配的交换机端口。</ArgTableRow>
<ArgTableRow arg="service-vlan-format" typ="enum (untagged-or-tagged | priority-tagged-or-tagged | tagged | any) { untagged-or-tagged:0, priority-tagged-or-tagged:1, tagged:2, any:3 }">VLAN 转换规则适用的带服务标签的帧类型。</ArgTableRow>
<ArgTableRow arg="service-vid" typ="num">与服务标签的 VLAN ID 匹配。</ArgTableRow>
<ArgTableRow arg="service-pcp" typ="num">与服务标签的 PCP 匹配。</ArgTableRow>
<ArgTableRow arg="service-dei" typ="num">与服务标签的 DEI 匹配。</ArgTableRow>
<ArgTableRow arg="customer-vlan-format" typ="enum (untagged-or-tagged | priority-tagged-or-tagged | tagged | any) { untagged-or-tagged:0, priority-tagged-or-tagged:1, tagged:2, any:3 }">VLAN 转换规则适用的带客户标签的帧类型。</ArgTableRow>
<ArgTableRow arg="customer-vid" typ="num">匹配客户标签的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="customer-pcp" typ="num">匹配客户标签的 PCP。</ArgTableRow>
<ArgTableRow arg="customer-dei" typ="num">匹配客户标签的 DEI。</ArgTableRow>
<ArgTableRow arg="new-service-vid" typ="alt { special-vid: enum (customer-vid) { customer-vid:4096 }
, vid: num [ .. 4095]
 }">新的服务 VLAN ID 替换匹配的服务 VLAN ID。</ArgTableRow>
<ArgTableRow arg="new-customer-vid" typ="alt { special-vid: enum (service-vid) { service-vid:4096 }
, vid: num [ .. 4095]
 }">新的客户 VLAN ID 替换匹配的客户 VLAN ID。</ArgTableRow>
<ArgTableRow arg="pcp-propagation" typ="bool">
启用或禁用 PCP 传播。
- 如果端口类型为 Edge，则客户 PCP 从服务 PCP 复制。
- 如果端口类型为 Network，则服务 PCP 从客户 PCP 复制。
</ArgTableRow>
<ArgTableRow arg="swap-vids" typ="enum (no | assign-cvid-to-svid) { no:0, assign-cvid-to-svid:0 }"></ArgTableRow>
</ArgTable>
