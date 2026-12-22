---
title: "sets"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/dhcp-server/option/sets
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/dhcp-server/option/sets 
**类型：** 目录

DHCP 服务器选项组，可通过 `dhcp-option-set` 一同分配给网络、服务器、租约或匹配器。详情请参阅 [DHCP Server](../../../../network-management/dhcp/server.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">选项集的名称。</ArgTableRow>
<ArgTableRow arg="options" typ="multi { array-id, option: enum
 }" mandatory="1">该选项集中的选项（`/ip/dhcp-server/option`）。</ArgTableRow>
</ArgTable>
