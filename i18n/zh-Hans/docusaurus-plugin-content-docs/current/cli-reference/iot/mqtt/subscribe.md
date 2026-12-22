---
sidebar_key: "cli-reference/iot/mqtt/subscribe"
sidebar_position: 5
title: "subscribe"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/subscribe
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## iot/mqtt/subscribe 
**软件包：** iot
**类型：** 命令

在代理上订阅主题，并将订阅保存到 [`/iot/mqtt/subscriptions`](./subscriptions.md)。连接处于打开状态时，路由器会立即订阅。每次连接时，路由器都会订阅所有已保存的主题。详情请参阅 [MQTT](../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="broker" typ="enum ()">代理条目的名称。</ArgTableRow>
<ArgTableRow arg="topic" typ="string">要订阅的主题，最长 16384 个字符。允许使用通配符 `+`（单层）和 `#`（其余所有层级）。</ArgTableRow>
<ArgTableRow arg="qos" typ="num">路由器为该订阅请求的最大服务质量：0、1 或 2。默认值：0。</ArgTableRow>
<ArgTableRow arg="force" typ="bool">当路由器未连接到代理时，先连接再订阅。使用 `force=no` 时，命令会失败并提示 `Broker not connected`。默认值：yes。</ArgTableRow>
</ArgTable>
