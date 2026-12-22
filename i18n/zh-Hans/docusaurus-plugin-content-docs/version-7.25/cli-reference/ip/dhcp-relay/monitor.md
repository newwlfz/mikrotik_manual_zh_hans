---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/dhcp-relay/monitor
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/dhcp-relay/monitor 
**类型：** 命令

显示 DHCP Relay 的计数器。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="requests" typ="num">中继转发至服务器的客户端请求数。</ArgTableRow>
<ArgTableRow arg="responses" typ="num">中继投递给客户端的服务器响应数。</ArgTableRow>
</ArgTable>
