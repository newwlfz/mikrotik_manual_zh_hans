---
sidebar_key: "cli-reference/tool/traffic-monitor"
sidebar_position: 27
title: "traffic-monitor"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/traffic-monitor 
**类型：** 目录

阈值触发：当接口的发送或接收速率越过阈值时，运行[脚本](../../developer-guides/scripting.md)（`on-event`）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">流量监控条目的名称</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">监视其速率的接口</ArgTableRow>
<ArgTableRow arg="traffic" typ="enum (transmitted | received) { transmitted:1, received:2 }">监视方向：`transmitted` 或 `received`</ArgTableRow>
<ArgTableRow arg="trigger" typ="enum (above | below | always) { above:1, below:2, always:3 }">`on-event` 的运行时机：当速率越过 `above` 阈值、越过 `below` 阈值时，或设为 `always`（每次轮询时）。</ArgTableRow>
<ArgTableRow arg="threshold" typ="num">触发条件比对的流量速率，单位为比特每秒</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">满足触发条件时运行的脚本</ArgTableRow>
</ArgTable>
