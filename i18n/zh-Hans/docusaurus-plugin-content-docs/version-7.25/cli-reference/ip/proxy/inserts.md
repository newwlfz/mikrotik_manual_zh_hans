---
title: "inserts"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/proxy/inserts
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/proxy/inserts 
**类型：** 设置目录

代理写入其缓存的对象计数器。有关缓存的概述，请参阅 [Web Proxy](../../../network-management/proxy/web-proxy.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="successes" typ="num">缓存中存储的对象。</ArgTableRow>
<ArgTableRow arg="denied" typ="num">由于匹配到 `action=deny` 的 [`/ip/proxy/cache`](./cache.md) 规则，响应未被存储。</ArgTableRow>
<ArgTableRow arg="too-large" typ="num"></ArgTableRow>
<ArgTableRow arg="no-memory" typ="num"></ArgTableRow>
<ArgTableRow arg="errors" typ="num"></ArgTableRow>
</ArgTable>
