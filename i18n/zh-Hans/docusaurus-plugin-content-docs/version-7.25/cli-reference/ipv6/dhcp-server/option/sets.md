---
title: "sets"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ipv6/dhcp-server/option/sets
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T16:25:01.593Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ipv6/dhcp-server/option/sets 
**类型：** 目录

可一起分配的 DHCPv6 server 选项组。详情请参阅 [DHCPv6 Server](/docs/network-management/dhcp/dhcpv6-server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the option set.</ArgTableRow>
<ArgTableRow arg="options" typ="multi { array-id, option: enum
 }" mandatory="1">Options (`/ipv6/dhcp-server/option`) in the set.</ArgTableRow>
</ArgTable>
