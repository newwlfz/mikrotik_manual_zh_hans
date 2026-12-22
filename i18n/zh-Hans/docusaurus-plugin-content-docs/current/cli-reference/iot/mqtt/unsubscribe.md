---
sidebar_key: "cli-reference/iot/mqtt/unsubscribe"
sidebar_position: 7
title: "unsubscribe"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/unsubscribe
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## iot/mqtt/unsubscribe 
**软件包：** iot
**类型：** 命令

取消订阅主题：路由器向代理发送 MQTT `UNSUBSCRIBE`，并从 [`/iot/mqtt/subscriptions`](./subscriptions.md) 中删除该条目。详情请参阅 [MQTT](../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="broker" typ="enum ()">broker 条目的名称。</ArgTableRow>
<ArgTableRow arg="topic" typ="enum ()">此 broker 的现有订阅的主题。如果主题不在 `/iot/mqtt/subscriptions` 中，则会失败并提示 `input does not match any value of topic`。</ArgTableRow>
</ArgTable>
