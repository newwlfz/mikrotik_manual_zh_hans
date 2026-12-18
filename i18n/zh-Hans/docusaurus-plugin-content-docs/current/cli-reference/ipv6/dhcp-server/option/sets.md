---
sidebar_key: "cli-reference/ipv6/dhcp-server/option/sets"
sidebar_position: 1
title: "sets"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-server/option/sets
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T12:49:20.527Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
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
