---
sidebar_key: "cli-reference/interface/ethernet/switch/acl/policer"
sidebar_position: 1
title: "policer"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/acl/policer
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/acl/policer 
**系统能力：** musicswitch
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">ACL 中使用的 Policer 名称。</ArgTableRow>
<ArgTableRow arg="yellow-rate" typ="num" mandatory="1">黄色丢弃优先级数据包的最大数据速率限制。</ArgTableRow>
<ArgTableRow arg="yellow-burst" typ="num">黄色丢弃优先级数据包在允许突发时可传输的最大数据速率。</ArgTableRow>
<ArgTableRow arg="red-rate" typ="num">红色丢弃优先级数据包的最大数据速率限制。</ArgTableRow>
<ArgTableRow arg="red-burst" typ="num">允许突发时，red 丢弃优先级数据包可传输的最大数据速率。</ArgTableRow>
<ArgTableRow arg="meter-unit" typ="enum (bit | packet) { bit:0, packet:1 }">ACL 流量速率的计量单位。</ArgTableRow>
<ArgTableRow arg="meter-len" typ="enum (layer-1 | layer-2 | layer-3) { layer-1:0, layer-2:1, layer-3:2 }">
设置用于计量的数据包字节长度的数据包分类。
- `layer-1` - 包含整个二层帧 + FCS + 帧间隔 + 前导码。
- `layer-2` - 包含二层帧 + FCS。
- `layer-3` - 仅包含三层 + 以太网填充，不含二层帧头和 FCS。
</ArgTableRow>
<ArgTableRow arg="color-awareness" typ="bool">
`yes` - 使 policer 考虑预着色的丢弃优先级。
`no` - 忽略丢弃优先级。
</ArgTableRow>
<ArgTableRow arg="bucket-coupling" typ="bool"></ArgTableRow>
<ArgTableRow arg="yellow-action" typ="enum (drop | forward | remark) { drop:0, forward:1, remark:2 }">对超出流量执行的操作，流量使用黄色丢弃优先级。</ArgTableRow>
<ArgTableRow arg="new-dei-for-yellow" typ="alt { spcial-dei: enum (remap) { remap:0xffffffff }
, dei: num [ .. 1]
 }">黄色丢弃优先级数据包的新 DEI。</ArgTableRow>
<ArgTableRow arg="new-pcp-for-yellow" typ="alt { special-pcp: enum (remap) { remap:0xffffffff }
, pcp: num [ .. 7]
 }">黄色丢弃优先级数据包的新 PCP。</ArgTableRow>
<ArgTableRow arg="new-dscp-for-yellow" typ="alt { special-dscp: enum (remap) { remap:0xffffffff }
, dscp: num [ .. 63]
 }">黄色丢弃优先级数据包的新 DSCP。</ArgTableRow>
<ArgTableRow arg="red-action" typ="enum (drop | forward | remark) { drop:0, forward:1, remark:2 }">对超出流量的 red 丢弃优先级执行的操作。</ArgTableRow>
<ArgTableRow arg="new-dei-for-red" typ="alt { spcial-dei: enum (remap) { remap:0xffffffff }
, dei: num [ .. 1]
 }">为 red 丢弃优先级数据包设置新的 DEI。</ArgTableRow>
<ArgTableRow arg="new-pcp-for-red" typ="alt { special-pcp: enum (remap) { remap:0xffffffff }
, pcp: num [ .. 7]
 }">为 red 丢弃优先级数据包设置新的 PCP。</ArgTableRow>
<ArgTableRow arg="new-dscp-for-red" typ="alt { special-dscp: enum (remap) { remap:0xffffffff }
, dscp: num [ .. 63]
 }">为 red 丢弃优先级数据包设置新的 DSCP。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="green-counter" typ="num"></ArgTableRow>
<ArgTableRow arg="yellow-counter" typ="num"></ArgTableRow>
<ArgTableRow arg="red-counter" typ="num"></ArgTableRow>
</ArgTable>
