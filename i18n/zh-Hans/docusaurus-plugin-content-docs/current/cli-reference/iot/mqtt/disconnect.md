---
sidebar_key: "cli-reference/iot/mqtt/disconnect"
sidebar_position: 3
title: "disconnect"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/disconnect
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## iot/mqtt/disconnect
**软件包：** iot
**类型：** 命令

使用 MQTT `DISCONNECT` 数据包关闭与代理的连接。代理不会发布遗嘱消息。使用 `auto-connect=yes` 时，路由器在此命令之后不会重新连接。详情请参阅 [MQTT](../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="broker" typ="enum ()">Name of the broker entry.</ArgTableRow>
</ArgTable>
