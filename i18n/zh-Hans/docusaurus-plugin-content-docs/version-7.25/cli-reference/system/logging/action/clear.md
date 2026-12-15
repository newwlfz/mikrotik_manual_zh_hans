---
title: "clear"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/logging/action/clear
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T21:17:38.691Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## system/logging/action/clear 
**类型：** 命令

清空 memory 操作的缓冲区，例如执行 `/system/logging/action/clear action=memory` 清空默认缓冲区。启用 `memory-stop-on-full=yes` 的缓冲区在清空后可再次接受新条目。disk 操作会返回 `cleanup not supported on this target` 并拒绝执行。参阅 [`/system/logging/action`](/docs/cli-reference/system/logging) 和 [日志](/docs/diagnostics-monitoring-and-troubleshooting/log)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="action" typ="enum">Name of the memory action whose buffer to empty.</ArgTableRow>
</ArgTable>
