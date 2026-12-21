---
sidebar_key: "cli-reference/iot/mqtt/subscriptions/recv"
title: "recv"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/subscriptions/recv
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## iot/mqtt/subscriptions/recv 
**软件包：** iot
**类型：** 目录

订阅上收到的消息。该列表保留最近约 1024 条消息：新消息会将最旧的消息挤出。即使消息的 `on-message` 脚本未启动，该消息也会被添加。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="broker" typ="enum ()">Broker the message came from.</ArgTableRow>
<ArgTableRow arg="topic" typ="string">Topic the message was published to.</ArgTableRow>
<ArgTableRow arg="data" typ="string">The message.</ArgTableRow>
<ArgTableRow arg="time" typ="date">When the router received the message.</ArgTableRow>
</ArgTable>
