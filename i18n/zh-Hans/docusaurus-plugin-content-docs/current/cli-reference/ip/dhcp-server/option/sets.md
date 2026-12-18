---
sidebar_key: "cli-reference/ip/dhcp-server/option/sets"
sidebar_position: 1
title: "sets"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/option/sets
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T08:18:56.947Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dhcp-server/option/sets 
**类型：** 目录

DHCP 服务器选项组，可通过 `dhcp-option-set` 一同分配给网络、服务器、租约或匹配器。详情请参阅 [DHCP Server](/docs/cli-reference/ip/dhcp-server/option/docs/network-management/dhcp/server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the option set.</ArgTableRow>
<ArgTableRow arg="options" typ="multi { array-id, option: enum
 }" mandatory="1">Options (`/ip/dhcp-server/option`) in the set.</ArgTableRow>
</ArgTable>
