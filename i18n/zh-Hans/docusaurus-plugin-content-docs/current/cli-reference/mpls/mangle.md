---
sidebar_key: "cli-reference/mpls/mangle"
title: "mangle"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/mangle
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## mpls/mangle 
**类型：** Directory

按 EXP 位匹配 MPLS 数据包的规则，会为队列树添加数据包标记并修改 EXP 位。对于给定的 EXP 值和链，所有匹配规则都会同时生效，依据数据包到达时所带的 EXP 值，并且每个动作只能由一条规则设置。请参阅 [EXP 位与 MPLS 队列](/docs/user-guides/routing-and-networking-protocols/mpls/exp-bit-and-mpls-queuing)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="chain" typ="ubit (forward, output)" unset="1">
- `forward` - 路由器进行标签交换的数据包。
- `output` - 路由器在添加标签后发送的数据包。
</ArgTableRow>
<ArgTableRow arg="exp" typ="ubit (0, 1, 2, 3, 4, 5, 6, 7)" unset="1">规则匹配的 EXP 值（0 至 7），位于数据包到达时的顶层标签中。</ArgTableRow>
<ArgTableRow arg="set-exp" typ="enum (0 | 1 | 2 | 3 | 4 | 5 | 6 | 7) { 0:0, 1:1, 2:2, 3:3, 4:4, 5:5, 6:6, 7:7 }" unset="1">标签的新 EXP 值。</ArgTableRow>
<ArgTableRow arg="set-mark" typ="enum" unset="1">要添加的数据包标记。以接口为父级的队列树可以对这些标记的数据包进行排队。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="packets" typ="num">匹配该规则的数据包数量。</ArgTableRow>
</ArgTable>
