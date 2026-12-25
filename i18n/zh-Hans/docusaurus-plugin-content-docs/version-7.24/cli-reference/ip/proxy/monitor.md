---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/proxy/monitor
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## ip/proxy/monitor 
**类型：** 命令

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="status" typ="enum (stopped | running | invalid-address | building-cache | passthrough) { stopped:0, running:1, invalid-address:4, building-cache:5 }"></ArgTableRow>
<ArgTableRow arg="uptime" typ="time"></ArgTableRow>
<ArgTableRow arg="client-connections" typ="num"></ArgTableRow>
<ArgTableRow arg="server-connections" typ="num"></ArgTableRow>
<ArgTableRow arg="requests" typ="num"></ArgTableRow>
<ArgTableRow arg="hits" typ="num"></ArgTableRow>
<ArgTableRow arg="cache-used" typ="num"></ArgTableRow>
<ArgTableRow arg="total-ram-used" typ="num"></ArgTableRow>
<ArgTableRow arg="received-from-servers" typ="num"></ArgTableRow>
<ArgTableRow arg="sent-to-clients" typ="num"></ArgTableRow>
<ArgTableRow arg="hits-sent-to-clients" typ="num"></ArgTableRow>
</ArgTable>
