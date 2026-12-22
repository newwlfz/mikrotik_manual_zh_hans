---
sidebar_key: "cli-reference/radius/monitor"
sidebar_position: 2
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/radius/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## radius/monitor 
**类型：** 命令

显示单个条目的请求计数器。完整指南请参阅 [RADIUS](../../authentication-authorization-accounting.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="pending" typ="num">Requests that wait for an answer.</ArgTableRow>
<ArgTableRow arg="requests" typ="num">Requests sent to the server, without the resent ones.</ArgTableRow>
<ArgTableRow arg="accepts" typ="num">Access-Accept answers received.</ArgTableRow>
<ArgTableRow arg="rejects" typ="num">Access-Reject answers received.</ArgTableRow>
<ArgTableRow arg="challenges" typ="num"></ArgTableRow>
<ArgTableRow arg="accounting-responses" typ="num">Answers to accounting requests received.</ArgTableRow>
<ArgTableRow arg="other-replies" typ="num"></ArgTableRow>
<ArgTableRow arg="resends" typ="num">Requests sent again after `timeout`.</ArgTableRow>
<ArgTableRow arg="timeouts" typ="num">Requests that got no answer after all tries.</ArgTableRow>
<ArgTableRow arg="bad-replies" typ="num">Answers that were dropped: a wrong signature, or no Message-Authenticator while `require-message-auth` asks for it.</ArgTableRow>
<ArgTableRow arg="last-request-rtt" typ="time">Time between the last request and its answer.</ArgTableRow>
</ArgTable>
