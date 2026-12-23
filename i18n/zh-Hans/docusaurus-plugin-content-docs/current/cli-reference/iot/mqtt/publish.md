---
sidebar_key: "cli-reference/iot/mqtt/publish"
sidebar_position: 4
title: "publish"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/publish
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## iot/mqtt/publish 
**软件包：** iot
**类型：** Command

向代理上的主题发布消息。示例请参阅 [MQTT](/docs/internet-of-things)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="broker" typ="enum ()">要发布到的消息代理条目的名称。</ArgTableRow>
<ArgTableRow arg="topic" typ="string">消息的主题，最多 16384 个字符。不允许使用通配符 `+` 和 `#`：否则命令会失败并提示 `Invalid topic`。</ArgTableRow>
<ArgTableRow arg="message" typ="string">消息（有效载荷），最多 32768 个字符。</ArgTableRow>
<ArgTableRow arg="qos" typ="num">
消息的 MQTT 服务质量。值大于 2 会失败并提示 `Max QoS is 2`。
- `0`（默认）- 最多接收一次：发送一次，无确认。
- `1` - 至少接收一次：持续发送，直到消息代理通过 `PUBACK` 确认。
- `2` - 恰好接收一次：四个数据包的交换（`PUBLISH`、`PUBREC`、`PUBREL`、`PUBCOMP`）。
</ArgTableRow>
<ArgTableRow arg="retain" typ="bool">要求代理将该消息保留为话题的保留消息。代理会向之后订阅该话题的每个客户端发送保留消息。默认：否。</ArgTableRow>
<ArgTableRow arg="disconnect-after" typ="bool">消息发送后断开与代理的连接。默认：否。</ArgTableRow>
<ArgTableRow arg="force" typ="bool">当路由器未连接到代理时，先连接再发布。连接在之后保持打开。使用 `force=no` 时，命令失败并报 `Broker not connected`。默认：是。</ArgTableRow>
</ArgTable>
