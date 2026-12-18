---
sidebar_key: "cli-reference/ip/proxy/refreshes"
sidebar_position: 10
title: "refreshes"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy/refreshes
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T11:19:16.107Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/proxy/refreshes
**类型：** 设置目录

统计代理在应答客户端之前向服务器重新验证的缓存对象。重新验证对象时，代理发送带 `If-Modified-Since` 或 `If-None-Match` 的条件请求。每个计数器统计一种原因。有关缓存的概述，请参阅 [Web Proxy](/docs/network-management/proxy/web-proxy)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="url-requests" typ="num">Objects whose URL has a query string. The proxy revalidates them on every request.</ArgTableRow>
<ArgTableRow arg="request-max-age" typ="num"></ArgTableRow>
<ArgTableRow arg="expired" typ="num"></ArgTableRow>
<ArgTableRow arg="response-max-age" typ="num"></ArgTableRow>
<ArgTableRow arg="config-max-fresh" typ="num"></ArgTableRow>
<ArgTableRow arg="heuristic" typ="num"></ArgTableRow>
<ArgTableRow arg="other" typ="num">Other reasons, for example an object that has an `ETag` header but no `Last-Modified` header.</ArgTableRow>
</ArgTable>
