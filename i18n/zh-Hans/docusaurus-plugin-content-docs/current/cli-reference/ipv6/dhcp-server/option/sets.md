---
sidebar_key: "cli-reference/ipv6/dhcp-server/option/sets"
sidebar_position: 1
title: "sets"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-server/option/sets
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## ipv6/dhcp-server/option/sets 
**类型：** 目录

可一起分配的 DHCPv6 server 选项组。详情请参阅 [DHCPv6 Server](../../../../network-management/dhcp/dhcpv6-server.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the option set.</ArgTableRow>
<ArgTableRow arg="options" typ="multi { array-id, option: enum
 }" mandatory="1">Options (`/ipv6/dhcp-server/option`) in the set.</ArgTableRow>
</ArgTable>
