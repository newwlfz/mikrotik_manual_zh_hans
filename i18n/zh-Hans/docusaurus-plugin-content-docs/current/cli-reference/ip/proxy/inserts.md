---
sidebar_key: "cli-reference/ip/proxy/inserts"
sidebar_position: 7
title: "inserts"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy/inserts
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T11:19:16.107Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/proxy/inserts 
**类型：** 设置目录

代理写入其缓存的对象计数器。有关缓存的概述，请参阅 [Web Proxy](/docs/network-management/proxy/web-proxy)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="successes" typ="num">Objects stored in the cache.</ArgTableRow>
<ArgTableRow arg="denied" typ="num">Responses not stored because a [`/ip/proxy/cache`](/docs/cli-reference/ip/proxy/cache) rule with `action=deny` matched the request.</ArgTableRow>
<ArgTableRow arg="too-large" typ="num"></ArgTableRow>
<ArgTableRow arg="no-memory" typ="num"></ArgTableRow>
<ArgTableRow arg="errors" typ="num"></ArgTableRow>
</ArgTable>
