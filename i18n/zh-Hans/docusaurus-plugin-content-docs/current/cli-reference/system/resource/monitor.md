---
sidebar_key: "cli-reference/system/resource/monitor"
sidebar_position: 4
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/monitor
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:51:58.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/resource/monitor
**类型：** Command
实时系统资源监控输出（表格持续刷新；经过 `duration` 后停止）。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu-used" typ="num">Total CPU usage across cores</ArgTableRow>
<ArgTableRow arg="cpu-used-per-core" typ="multi { cpu-used: num
 }" syscap="smp">One line per core with its percent usage</ArgTableRow>
<ArgTableRow arg="free-memory" typ="num">Free memory in KiB</ArgTableRow>
</ArgTable>
