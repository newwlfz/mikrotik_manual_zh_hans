---
sidebar_key: "cli-reference/iot/mqtt/subscriptions/monitor-data"
sidebar_position: 1
title: "monitor-data"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/subscriptions/monitor-data
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## iot/mqtt/subscriptions/monitor-data
**软件包：** iot
**类型：** 命令

显示订阅上收到的最后一条消息，并在有新消息到达时刷新。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="data" typ="string">消息。</ArgTableRow>
<ArgTableRow arg="time" typ="date">路由器收到消息时。</ArgTableRow>
<ArgTableRow arg="topic" typ="string">消息发布到的主题。</ArgTableRow>
<ArgTableRow arg="broker" typ="enum ()">消息来自的代理。</ArgTableRow>
</ArgTable>
