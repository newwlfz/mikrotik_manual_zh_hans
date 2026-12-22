---
title: "meter"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/openflow/meter
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## openflow/meter 
**软件包：** openflow
**类型：** 目录

子菜单列出控制器安装的流量表。流量表支持在输出前和应用动作指令前进行速率监控。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum">安装该 meter 的控制器名称。</ArgTableRow>
<ArgTableRow arg="id" typ="num">meter 的标识符。</ArgTableRow>
<ArgTableRow arg="band-count" typ="num">该 meter 中 meter band 的数量。</ArgTableRow>
<ArgTableRow arg="bands" typ="string">定义速率和数据包处理方式的 meter band 列表。</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">计量器处理的字节数。</ArgTableRow>
<ArgTableRow arg="packets" typ="num">计量器处理的数据包数。</ArgTableRow>
<ArgTableRow arg="duration" typ="time">计量器安装后的时间。</ArgTableRow>
</ArgTable>
