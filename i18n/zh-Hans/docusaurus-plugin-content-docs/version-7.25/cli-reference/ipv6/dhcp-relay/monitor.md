---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ipv6/dhcp-relay/monitor
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T15:56:52.809Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ipv6/dhcp-relay/monitor 
**类型：** 命令

显示 DHCPv6 中继的计数器。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="requests" typ="num">Number of client messages the relay forwarded to the servers.</ArgTableRow>
<ArgTableRow arg="responses" typ="num">Number of server replies the relay delivered to clients.</ArgTableRow>
</ArgTable>
