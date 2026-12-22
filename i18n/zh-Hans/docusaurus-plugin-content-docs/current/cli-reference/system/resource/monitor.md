---
sidebar_key: "cli-reference/system/resource/monitor"
sidebar_position: 4
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/resource/monitor
**类型：** Command
实时系统资源监控输出（表格持续刷新；经过 `duration` 后停止）。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu-used" typ="num">所有核心的总 CPU 使用率</ArgTableRow>
<ArgTableRow arg="cpu-used-per-core" typ="multi { cpu-used: num
 }" syscap="smp">每个核心占一行，显示其使用百分比</ArgTableRow>
<ArgTableRow arg="free-memory" typ="num">可用内存，单位为 KiB</ArgTableRow>
</ArgTable>
