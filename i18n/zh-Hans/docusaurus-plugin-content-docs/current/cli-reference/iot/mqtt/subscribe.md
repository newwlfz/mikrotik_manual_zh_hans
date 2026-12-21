---
sidebar_key: "cli-reference/iot/mqtt/subscribe"
sidebar_position: 5
title: "subscribe"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/subscribe
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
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
<ArgTableRow arg="broker" typ="enum ()">Name of the broker entry.</ArgTableRow>
<ArgTableRow arg="topic" typ="string">Topic to subscribe to, up to 16384 characters. The wildcards `+` (one level) and `#` (all remaining levels) are allowed.</ArgTableRow>
<ArgTableRow arg="qos" typ="num">Maximum quality of service the router asks for on this subscription: 0, 1 or 2. Default: 0.</ArgTableRow>
<ArgTableRow arg="force" typ="bool">When the router is not connected to the broker, connect first and then subscribe. With `force=no`, the command fails with `Broker not connected`. Default: yes.</ArgTableRow>
</ArgTable>
