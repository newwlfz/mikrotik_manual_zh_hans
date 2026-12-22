---
sidebar_key: "cli-reference/ipv6/dhcp-relay/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-relay/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ipv6/dhcp-relay/monitor 
**类型：** 命令

显示 DHCPv6 中继的计数器。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="requests" typ="num">中继转发到服务器的客户端消息数量。</ArgTableRow>
<ArgTableRow arg="responses" typ="num">中继投递给客户端的服务器回复数量。</ArgTableRow>
</ArgTable>
