---
sidebar_key: "cli-reference/ip/proxy/refreshes"
sidebar_position: 10
title: "refreshes"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy/refreshes
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/proxy/refreshes
**类型：** 设置目录

统计代理在应答客户端之前向服务器重新验证的缓存对象。重新验证对象时，代理发送带 `If-Modified-Since` 或 `If-None-Match` 的条件请求。每个计数器统计一种原因。有关缓存的概述，请参阅 [Web Proxy](../../../network-management/proxy/web-proxy.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="url-requests" typ="num">URL 带有查询字符串的对象。代理会在每次请求时重新验证这些对象。</ArgTableRow>
<ArgTableRow arg="request-max-age" typ="num"></ArgTableRow>
<ArgTableRow arg="expired" typ="num"></ArgTableRow>
<ArgTableRow arg="response-max-age" typ="num"></ArgTableRow>
<ArgTableRow arg="config-max-fresh" typ="num"></ArgTableRow>
<ArgTableRow arg="heuristic" typ="num"></ArgTableRow>
<ArgTableRow arg="other" typ="num">其他原因，例如对象带有 `ETag` 标头但没有 `Last-Modified` 标头。</ArgTableRow>
</ArgTable>
