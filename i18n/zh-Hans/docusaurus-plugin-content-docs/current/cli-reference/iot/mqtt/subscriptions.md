---
sidebar_key: "cli-reference/iot/mqtt/subscriptions"
title: "subscriptions"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/subscriptions
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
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
<ArgTableRow arg="broker" typ="enum ()">Name of the broker entry.</ArgTableRow>
<ArgTableRow arg="topic" typ="string">Topic of the subscription. The wildcards `+` and `#` are allowed.</ArgTableRow>
<ArgTableRow arg="qos" typ="num">Maximum quality of service the router asks for on this subscription: 0, 1 or 2. Default: 0.</ArgTableRow>
<ArgTableRow arg="on-message" typ="string">Script that runs for every message received on this subscription. Inside it, `$msgData` holds the message and `$msgTopic` the topic it was published to. The variables do not exist in a script started from it with `/system/script/run`, and global variables of other scripts are empty in it. When a message matches several subscriptions, the script of the most specific one runs: the exact topic, then a `+` wildcard, then the `#` wildcard with the most levels. The broker's `parallel-scripts-limit` limits how many scripts run at once.</ArgTableRow>
</ArgTable>
