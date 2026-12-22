---
sidebar_key: "cli-reference/ip/dns/adlist/pause"
sidebar_position: 1
title: "pause"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dns/adlist/pause
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/dns/adlist/pause 
**类型：** 命令

在指定时间内停止所有 adlist 的拦截功能，例如 `/ip/dns/adlist/pause duration=10m`。时间到期后，拦截将自动恢复。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="duration" typ="time">停止阻止的持续时间。`duration=0` 用于结束当前暂停。</ArgTableRow>
</ArgTable>
