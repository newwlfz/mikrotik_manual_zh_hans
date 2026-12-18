---
sidebar_key: "cli-reference/openflow/meter"
sidebar_position: 3
title: "meter"
source: https://manual.mikrotik.com/docs/cli-reference/openflow/meter
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T14:47:24.858Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## openflow/meter 
**软件包：** openflow
**类型：** 目录

子菜单列出控制器安装的流量表。流量表支持在输出前和应用动作指令前进行速率监控。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">The entry is inactive.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum">Controller name that installed the meter.</ArgTableRow>
<ArgTableRow arg="id" typ="num">Identifier of the meter.</ArgTableRow>
<ArgTableRow arg="band-count" typ="num">Number of meter bands in the meter.</ArgTableRow>
<ArgTableRow arg="bands" typ="string">List of meter bands that define the rate and how packets are processed.</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">Number of bytes processed by the meter.</ArgTableRow>
<ArgTableRow arg="packets" typ="num">Number of packets processed by the meter.</ArgTableRow>
<ArgTableRow arg="duration" typ="time">Time since the meter was installed.</ArgTableRow>
</ArgTable>
