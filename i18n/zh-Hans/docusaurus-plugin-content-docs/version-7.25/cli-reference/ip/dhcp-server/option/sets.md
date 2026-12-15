---
title: "sets"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/dhcp-server/option/sets
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T13:04:27.579Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ip/dhcp-server/option/sets 
**类型：** 目录

DHCP 服务器选项组，可通过 `dhcp-option-set` 一同分配给网络、服务器、租约或匹配器。详情请参阅 [DHCP Server](/docs/network-management/dhcp/server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the option set.</ArgTableRow>
<ArgTableRow arg="options" typ="multi { array-id, option: enum
 }" mandatory="1">Options (`/ip/dhcp-server/option`) in the set.</ArgTableRow>
</ArgTable>
