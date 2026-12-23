---
sidebar_key: "cli-reference/interface/ethernet/switch/shaper"
sidebar_position: 23
title: "shaper"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/shaper
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/shaper 
**系统能力：** musicswitch
**类型：** Directory

流量整形（traffic shaping）用于限制从接口发出的数据流的速率和突发大小。整形器通过令牌桶实现。如果数据包超过最大速率或突发大小，即令牌不足以发送该数据包，则该数据包会被缓存在缓冲区中，直到有足够的令牌再将其发送出去。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="port" typ="enum" mandatory="1">流量整形器的物理端口。</ArgTableRow>
<ArgTableRow arg="target" typ="enum (queue0 | queue1 | queue2 | queue3 | queue4 | queue5 | queue6 | queue7 | wrr-group0 | wrr-group1 | port) { queue0:0, queue1:1, queue2:2, queue3:3, queue4:4, queue5:5, queue6:6, queue7:7, wrr-group0:8, wrr-group1:9, port:10 }">
每个端口（包括 CPU 端口）支持三级整形器。
- `port` - 条目适用于交换芯片的端口。
- `wrr-group0` 或 `wrr-group1` - 条目适用于端口上的 2 个加权轮询（WRR）队列组之一。
- `queue0`-`queue7` - 条目适用于端口上的 8 个队列之一。
</ArgTableRow>
<ArgTableRow arg="meter-unit" typ="enum (bit | packet) { bit:0, packet:1 }">流量整形器速率的计量单位。</ArgTableRow>
<ArgTableRow arg="rate" typ="num">最大数据速率限制。</ArgTableRow>
<ArgTableRow arg="burst" typ="num">突发允许时可传输的最大数据速率。</ArgTableRow>
</ArgTable>
