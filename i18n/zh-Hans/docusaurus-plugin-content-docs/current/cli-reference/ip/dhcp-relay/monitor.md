---
sidebar_key: "cli-reference/ip/dhcp-relay/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-relay/monitor
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T07:48:23.301Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dhcp-relay/monitor 
**类型：** 命令

显示 DHCP Relay 的计数器。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="requests" typ="num">Number of client requests the relay forwarded to the servers.</ArgTableRow>
<ArgTableRow arg="responses" typ="num">Number of server replies the relay delivered to clients.</ArgTableRow>
</ArgTable>
