---
title: "lookups"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/proxy/lookups
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/proxy/lookups 
**类型：** 设置目录

代理在其缓存中查找的请求计数。有关缓存的概述，请参阅 [Web Proxy](../../../network-management/proxy/web-proxy.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="successes" typ="num">由缓存直接应答的请求。</ArgTableRow>
<ArgTableRow arg="not-found" typ="num">请求的对象不在缓存中。</ArgTableRow>
<ArgTableRow arg="non-cacheable" typ="num">由于请求方法（例如 `POST` 和 `HEAD`），代理不会在缓存中查找的请求。</ArgTableRow>
<ArgTableRow arg="denied" typ="num">匹配带 `action=deny` 的 [`/ip/proxy/cache`](./cache.md) 规则的请求。</ArgTableRow>
<ArgTableRow arg="expired" typ="num">对于在缓存中找到的对象，代理再次从服务器获取该对象的请求。</ArgTableRow>
<ArgTableRow arg="no-expiration-info" typ="num"></ArgTableRow>
</ArgTable>
