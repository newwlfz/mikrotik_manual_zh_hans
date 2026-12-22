---
sidebar_key: "cli-reference/radius/incoming/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/radius/incoming/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## radius/incoming/monitor
**类型：** 命令

显示 Disconnect 和 CoA 请求的计数器。完整指南请参阅 [RADIUS](../../../authentication-authorization-accounting.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="requests" typ="num">收到的有效请求。</ArgTableRow>
<ArgTableRow arg="bad-requests" typ="num">由于签名错误而丢弃的请求。</ArgTableRow>
<ArgTableRow arg="acks" typ="num">以 Disconnect-ACK 或 CoA-ACK 应答的请求。</ArgTableRow>
<ArgTableRow arg="naks" typ="num">以 Disconnect-NAK 或 CoA-NAK 应答的请求，例如没有匹配会话时。</ArgTableRow>
</ArgTable>
