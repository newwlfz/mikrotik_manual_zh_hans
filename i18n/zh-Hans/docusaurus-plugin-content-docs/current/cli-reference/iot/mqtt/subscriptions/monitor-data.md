---
sidebar_key: "cli-reference/iot/mqtt/subscriptions/monitor-data"
sidebar_position: 1
title: "monitor-data"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/subscriptions/monitor-data
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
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
<ArgTableRow arg="data" typ="string">The message.</ArgTableRow>
<ArgTableRow arg="time" typ="date">When the router received the message.</ArgTableRow>
<ArgTableRow arg="topic" typ="string">Topic the message was published to.</ArgTableRow>
<ArgTableRow arg="broker" typ="enum ()">Broker the message came from.</ArgTableRow>
</ArgTable>
