---
sidebar_key: "cli-reference/mpls/mangle"
title: "mangle"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/mangle
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T14:18:08.401Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## mpls/mangle
**类型：** 目录

按 EXP 位匹配 MPLS 数据包的规则，会为队列树添加数据包标记并修改 EXP 位。对于给定的 EXP 值和链，所有匹配规则都会同时生效，依据数据包到达时所带的 EXP 值，并且每个动作只能由一条规则设置。请参阅 [EXP 位与 MPLS 队列](/docs/user-guides/routing-and-networking-protocols/mpls/exp-bit-and-mpls-queuing)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="chain" typ="ubit (forward, output)" unset="1">
- `forward` - Packets the router label-switches.
- `output` - Packets the router sends after it added the label.
</ArgTableRow>
<ArgTableRow arg="exp" typ="ubit (0, 1, 2, 3, 4, 5, 6, 7)" unset="1">EXP values (0 to 7) the rule matches, in the top label as the packet arrived.</ArgTableRow>
<ArgTableRow arg="set-exp" typ="enum (0 | 1 | 2 | 3 | 4 | 5 | 6 | 7) { 0:0, 1:1, 2:2, 3:3, 4:4, 5:5, 6:6, 7:7 }" unset="1">New EXP value of the label.</ArgTableRow>
<ArgTableRow arg="set-mark" typ="enum" unset="1">Packet mark to add. A queue tree with an interface as the parent can queue the marked packets.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="packets" typ="num">Number of packets the rule matched.</ArgTableRow>
</ArgTable>
