---
title: "pause"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/dns/adlist/pause
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T13:04:27.579Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ip/dns/adlist/pause 
**类型：** 命令

在指定时间内停止所有 adlist 的拦截功能，例如 `/ip/dns/adlist/pause duration=10m`。时间到期后，拦截将自动恢复。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="duration" typ="time">How long to stop blocking. `duration=0` ends an active pause.</ArgTableRow>
</ArgTable>
