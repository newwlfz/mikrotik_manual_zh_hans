---
sidebar_key: "cli-reference/radius/monitor"
sidebar_position: 2
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/radius/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## radius/monitor 
**类型：** 命令

显示单个条目的请求计数器。完整指南请参阅 [RADIUS](../../authentication-authorization-accounting.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="pending" typ="num">等待应答的请求。</ArgTableRow>
<ArgTableRow arg="requests" typ="num">发送到服务器的请求，不包括重发的请求。</ArgTableRow>
<ArgTableRow arg="accepts" typ="num">收到的 Access-Accept 应答。</ArgTableRow>
<ArgTableRow arg="rejects" typ="num">收到的 Access-Reject 应答。</ArgTableRow>
<ArgTableRow arg="challenges" typ="num"></ArgTableRow>
<ArgTableRow arg="accounting-responses" typ="num">收到的计费请求应答。</ArgTableRow>
<ArgTableRow arg="other-replies" typ="num"></ArgTableRow>
<ArgTableRow arg="resends" typ="num">在 `timeout` 之后重新发送的请求。</ArgTableRow>
<ArgTableRow arg="timeouts" typ="num">所有尝试后仍未收到应答的请求。</ArgTableRow>
<ArgTableRow arg="bad-replies" typ="num">被丢弃的应答：签名错误，或 `require-message-auth` 要求提供 Message-Authenticator 但缺失。</ArgTableRow>
<ArgTableRow arg="last-request-rtt" typ="time">上一次请求与其应答之间的时间。</ArgTableRow>
</ArgTable>
