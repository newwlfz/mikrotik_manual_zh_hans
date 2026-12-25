---
sidebar_key: "cli-reference/mpls/ldp/advertise-filter"
sidebar_position: 2
title: "advertise-filter"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/ldp/advertise-filter
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## mpls/ldp/advertise-filter 
**条件：** !smips
**类型：** 目录

决定路由器向 LDP 邻居通告哪些标签绑定的有序规则列表。未匹配任何规则的绑定也会被通告。更改仅在 LDP 实例重启后才会应用于邻居已有的映射。请参阅 [LDP](../../../user-guides/routing-and-networking-protocols.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="vrf" typ="enum (any) { any:0xffffffff }" unset="1"></ArgTableRow>
<ArgTableRow arg="prefix" typ="address (flags=46/)" unset="1">要匹配的前缀。规则会匹配包含该前缀的绑定。</ArgTableRow>
<ArgTableRow arg="neighbor" typ="address (flags=46/)" unset="1">该过滤器适用的邻居。</ArgTableRow>
<ArgTableRow arg="advertise" typ="bool" unset="1">是否向指定前缀的邻居通告标签绑定。若参数未设置，则不匹配的前缀不会被通告。</ArgTableRow>
</ArgTable>
