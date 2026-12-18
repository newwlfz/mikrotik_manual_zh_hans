---
sidebar_key: "cli-reference/radius/incoming/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/radius/incoming/monitor
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T15:46:33.646Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## radius/incoming/monitor
**类型：** 命令

显示 Disconnect 和 CoA 请求的计数器。完整指南请参阅 [RADIUS](/docs/authentication-authorization-accounting)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="requests" typ="num">Valid requests received.</ArgTableRow>
<ArgTableRow arg="bad-requests" typ="num">Requests dropped because of a wrong signature.</ArgTableRow>
<ArgTableRow arg="acks" typ="num">Requests answered with Disconnect-ACK or CoA-ACK.</ArgTableRow>
<ArgTableRow arg="naks" typ="num">Requests answered with Disconnect-NAK or CoA-NAK, for example when no session matches.</ArgTableRow>
</ArgTable>
