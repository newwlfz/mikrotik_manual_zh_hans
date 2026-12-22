---
sidebar_key: "cli-reference/iot/mqtt/subscriptions/recv"
title: "recv"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/subscriptions/recv
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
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
<ArgTableRow arg="broker" typ="enum ()">消息来自的 Broker。</ArgTableRow>
<ArgTableRow arg="topic" typ="string">消息发布到的主题。</ArgTableRow>
<ArgTableRow arg="data" typ="string">消息。</ArgTableRow>
<ArgTableRow arg="time" typ="date">路由器收到消息的时间。</ArgTableRow>
</ArgTable>
