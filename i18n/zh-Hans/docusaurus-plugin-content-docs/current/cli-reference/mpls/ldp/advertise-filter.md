---
sidebar_key: "cli-reference/mpls/ldp/advertise-filter"
sidebar_position: 2
title: "advertise-filter"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/ldp/advertise-filter
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T14:18:08.401Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## mpls/ldp/advertise-filter 
**条件：** !smips
**类型：** 目录

决定路由器向 LDP 邻居通告哪些标签绑定的有序规则列表。未匹配任何规则的绑定也会被通告。更改仅在 LDP 实例重启后才会应用于邻居已有的映射。请参阅 [LDP](/docs/user-guides/routing-and-networking-protocols)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="vrf" typ="enum (any) { any:0xffffffff }" unset="1"></ArgTableRow>
<ArgTableRow arg="prefix" typ="address (flags=46/)" unset="1">Prefix to match. A rule matches a binding whose prefix it includes.</ArgTableRow>
<ArgTableRow arg="neighbor" typ="address (flags=46/)" unset="1">Neighbor to which this filter applies.</ArgTableRow>
<ArgTableRow arg="advertise" typ="bool" unset="1">Whether to advertise label bindings to the neighbors for the specified prefix. If parameter is unset then matching prefix is not advertised.</ArgTableRow>
</ArgTable>
