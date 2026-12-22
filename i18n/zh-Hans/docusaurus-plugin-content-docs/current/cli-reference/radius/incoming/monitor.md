---
sidebar_key: "cli-reference/radius/incoming/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/radius/incoming/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## radius/incoming/monitor
**类型：** 命令

显示 Disconnect 和 CoA 请求的计数器。完整指南请参阅 [RADIUS](../../../authentication-authorization-accounting.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="requests" typ="num">Valid requests received.</ArgTableRow>
<ArgTableRow arg="bad-requests" typ="num">Requests dropped because of a wrong signature.</ArgTableRow>
<ArgTableRow arg="acks" typ="num">Requests answered with Disconnect-ACK or CoA-ACK.</ArgTableRow>
<ArgTableRow arg="naks" typ="num">Requests answered with Disconnect-NAK or CoA-NAK, for example when no session matches.</ArgTableRow>
</ArgTable>
