---
sidebar_key: "cli-reference/iot/mqtt/subscriptions"
title: "subscriptions"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/subscriptions
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## iot/mqtt/subscriptions
**包：** iot
**类型：** 目录

已保存的订阅。路由器每次连接到代理时都会订阅此列表中的每个主题。[`subscribe`](./subscribe.md) 命令会添加条目并立即订阅。使用 `add` 在此处添加的条目会在下次连接时送达代理。接收到的消息位于 [`recv`](./subscriptions/recv.md)。详情请参阅 [MQTT](../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="broker" typ="enum ()">broker 条目的名称。</ArgTableRow>
<ArgTableRow arg="topic" typ="string">订阅的主题。允许使用通配符 `+` 和 `#`。</ArgTableRow>
<ArgTableRow arg="qos" typ="num">路由器为此订阅请求的最大服务质量：0、1 或 2。默认：0。</ArgTableRow>
<ArgTableRow arg="on-message" typ="string">在收到此订阅的每条消息时运行的脚本。脚本中，`$msgData` 保存消息，`$msgTopic` 保存消息发布到的主题。在通过 `/system/script/run` 从该脚本启动的脚本中，这些变量不存在，并且其他脚本的全局变量在该脚本中为空。当一条消息匹配多个订阅时，运行最具体订阅的脚本：确切主题优先，其次是 `+` 通配符，最后是层级最多的 `#` 通配符。broker 的 `parallel-scripts-limit` 限制同时运行的脚本数量。</ArgTableRow>
</ArgTable>
