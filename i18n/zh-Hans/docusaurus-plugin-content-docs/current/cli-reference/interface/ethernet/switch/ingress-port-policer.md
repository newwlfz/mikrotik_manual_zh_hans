---
sidebar_key: "cli-reference/interface/ethernet/switch/ingress-port-policer"
sidebar_position: 7
title: "ingress-port-policer"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/ingress-port-policer
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/ingress-port-policer 
**系统能力：** musicswitch
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="port" typ="enum" mandatory="1">入口端口 policer 条目所用的物理端口或 trunk。</ArgTableRow>
<ArgTableRow arg="rate" typ="num" mandatory="1">最大数据速率限制。</ArgTableRow>
<ArgTableRow arg="burst" typ="num">突发允许时可传输的最大数据速率。</ArgTableRow>
<ArgTableRow arg="meter-unit" typ="enum (bit | packet) { bit:0, packet:1 }">流量入方向端口 policer 速率的计量单位。</ArgTableRow>
<ArgTableRow arg="meter-len" typ="enum (layer-1 | layer-2 | layer-3) { layer-1:0, layer-2:1, layer-3:2 }">
设置用于计量的数据包字节长度的数据包分类。
- `layer-1` - 包含整个二层帧、FCS、包间间隔和前导码。
- `layer-2` - 包含二层帧和 FCS。
- `layer-3` - 仅包含三层和以太网填充，不包含二层帧头和 FCS。
</ArgTableRow>
<ArgTableRow arg="yellow-action" typ="enum (drop | forward | remark) { drop:0, forward:1, remark:2 }">超出流量时执行的操作。</ArgTableRow>
<ArgTableRow arg="new-dei-for-yellow" typ="alt { spcial-dei: enum (remap) { remap:0xffffffff }
, dei: num [ .. 1]
 }">当 yellow-action 为 remark 时，对超出流量重标记 DEI。</ArgTableRow>
<ArgTableRow arg="new-pcp-for-yellow" typ="alt { special-pcp: enum (remap) { remap:0xffffffff }
, pcp: num [ .. 7]
 }">如果 yellow-action 为 remark，则为超出流量重新标记 PCP。</ArgTableRow>
<ArgTableRow arg="new-dscp-for-yellow" typ="alt { special-dscp: enum (remap) { remap:0xffffffff }
, dscp: num [ .. 63]
 }">如果 yellow-action 为 remark，则为超出流量重新标记 DSCP。</ArgTableRow>
<ArgTableRow arg="packet-types" typ="ubit (arp-or-nd, tcp-control, broadcast, unregistered-multicast, registered-multicast, unknown-unicast, known-unicast)">入端口 policer 条目适用的匹配数据包类型。</ArgTableRow>
</ArgTable>
