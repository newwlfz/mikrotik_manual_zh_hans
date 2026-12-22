---
sidebar_key: "cli-reference/openflow/meter"
sidebar_position: 3
title: "meter"
source: https://manual.mikrotik.com/docs/cli-reference/openflow/meter
captured_at: '2026-12-21T10:04:37.938Z'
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
<ArgTableRow arg="I" typ="inactive">该条目处于非活动状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum">用于安装该计量器的控制器名称。</ArgTableRow>
<ArgTableRow arg="id" typ="num">计量器的标识符。</ArgTableRow>
<ArgTableRow arg="band-count" typ="num">计量器中包含的频段数量。</ArgTableRow>
<ArgTableRow arg="bands" typ="string">定义速率和数据包处理方式的 meter 频段列表。</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">meter 处理的字节数。</ArgTableRow>
<ArgTableRow arg="packets" typ="num">meter 处理的数据包数。</ArgTableRow>
<ArgTableRow arg="duration" typ="time">自 meter 安装以来经过的时间。</ArgTableRow>
</ArgTable>
