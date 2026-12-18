---
sidebar_key: "cli-reference/system/logging/action/clear"
sidebar_position: 1
title: "clear"
source: https://manual.mikrotik.com/docs/cli-reference/system/logging/action/clear
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T20:52:04.474Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/logging/action/clear 
**类型：** 命令

清空 memory 操作的缓冲区，例如执行 `/system/logging/action/clear action=memory` 清空默认缓冲区。启用 `memory-stop-on-full=yes` 的缓冲区在清空后可再次接受新条目。disk 操作会返回 `cleanup not supported on this target` 并拒绝执行。参阅 [`/system/logging/action`](/docs/cli-reference/system/logging/action) 和 [日志](/docs/cli-reference/system/logging/action/docs/diagnostics-monitoring-and-troubleshooting/log)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="action" typ="enum">Name of the memory action whose buffer to empty.</ArgTableRow>
</ArgTable>
