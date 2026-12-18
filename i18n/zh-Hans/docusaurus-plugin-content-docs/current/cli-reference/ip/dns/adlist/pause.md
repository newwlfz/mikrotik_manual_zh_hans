---
sidebar_key: "cli-reference/ip/dns/adlist/pause"
sidebar_position: 1
title: "pause"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dns/adlist/pause
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T08:18:56.947Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dns/adlist/pause 
**类型：** 命令

在指定时间内停止所有 adlist 的拦截功能，例如 `/ip/dns/adlist/pause duration=10m`。时间到期后，拦截将自动恢复。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="duration" typ="time">How long to stop blocking. `duration=0` ends an active pause.</ArgTableRow>
</ArgTable>
