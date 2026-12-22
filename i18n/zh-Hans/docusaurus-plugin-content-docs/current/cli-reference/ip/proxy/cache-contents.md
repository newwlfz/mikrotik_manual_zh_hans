---
sidebar_key: "cli-reference/ip/proxy/cache-contents"
sidebar_position: 3
title: "cache-contents"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy/cache-contents
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/proxy/cache-contents
**类型：** 目录

Web Proxy 缓存中的对象。删除条目后，代理将在下一次请求时从服务器 Fetch 该对象。要清空整个缓存，请使用 [`clear-cache`](./clear-cache.md)。缓存概述请参阅 [Web Proxy](../../../network-management/proxy/web-proxy.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="uri" typ="string">对象的 URL。</ArgTableRow>
<ArgTableRow arg="file-size" typ="num">对象大小，单位为 KiB。</ArgTableRow>
<ArgTableRow arg="last-modified" typ="date">代理存储该对象的日期。它不是响应的 `Last-Modified` 标头。</ArgTableRow>
<ArgTableRow arg="last-modified-time" typ="date">代理存储该对象的时间。</ArgTableRow>
<ArgTableRow arg="last-accessed" typ="date"></ArgTableRow>
<ArgTableRow arg="last-accessed-time" typ="date"></ArgTableRow>
</ArgTable>
