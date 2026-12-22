---
sidebar_key: "cli-reference/user-manager/router/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/router/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/router/monitor
**软件包：** userman-5
**类型：** 命令

路由器的请求计数器。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="broken-requests" typ="num">无法读取的请求。</ArgTableRow>
<ArgTableRow arg="unknown-requests" typ="num">未知类型的请求。</ArgTableRow>
<ArgTableRow arg="access-requests" typ="num">收到的 Access-Request 消息。</ArgTableRow>
<ArgTableRow arg="access-failures" typ="num">被拒绝的 Access-Request 消息。</ArgTableRow>
<ArgTableRow arg="accounting-requests" typ="num">已接收的 Accounting-Request 消息。</ArgTableRow>
<ArgTableRow arg="accounting-failures" typ="num">失败的 Accounting-Request 消息。</ArgTableRow>
<ArgTableRow arg="disconnect-ack" typ="num">路由器已确认的断开连接请求。</ArgTableRow>
<ArgTableRow arg="disconnect-nak" typ="num">路由器已拒绝的断开连接请求。</ArgTableRow>
<ArgTableRow arg="coa-ack" typ="num">路由器已确认的 Change of Authorization 请求。</ArgTableRow>
<ArgTableRow arg="coa-nak" typ="num">路由器已拒绝的 Change of Authorization 请求。</ArgTableRow>
<ArgTableRow arg="sent-from-cache" typ="num">因重复请求而重新发送的回复。</ArgTableRow>
</ArgTable>
