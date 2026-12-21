---
sidebar_key: "cli-reference/iot/mqtt/connect"
sidebar_position: 2
title: "connect"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/connect
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## iot/mqtt/connect 
**软件包：** iot
**类型：** 命令

连接一次代理。连接丢失后如需重新连接，请在 [broker](./brokers.md) 上设置 `auto-connect=yes`。执行命令后，检查 broker 列表中的 `connected`：当 broker 拒绝登录时，日志显示 `mqtt,warning peer disconnected`。详情请参阅 [MQTT](../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="broker" typ="enum ()">Name of the broker entry.</ArgTableRow>
</ArgTable>
