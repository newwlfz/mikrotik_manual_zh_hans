---
sidebar_key: "cli-reference/ipv6/dhcp-relay/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-relay/monitor
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T12:49:20.527Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/dhcp-relay/monitor 
**类型：** 命令

显示 DHCPv6 中继的计数器。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="requests" typ="num">Number of client messages the relay forwarded to the servers.</ArgTableRow>
<ArgTableRow arg="responses" typ="num">Number of server replies the relay delivered to clients.</ArgTableRow>
</ArgTable>
