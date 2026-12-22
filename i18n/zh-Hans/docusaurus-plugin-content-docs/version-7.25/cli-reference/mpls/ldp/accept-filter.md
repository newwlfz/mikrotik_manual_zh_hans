---
title: "accept-filter"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/mpls/ldp/accept-filter
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/ldp/accept-filter 
**条件：** !smips
**类型：** 目录

应从 LDP 邻居接受的标签绑定列表。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="vrf" typ="enum (any) { any:0xffffffff }" unset="1"></ArgTableRow>
<ArgTableRow arg="prefix" typ="address (flags=46/)" unset="1">该过滤规则所匹配的前缀。</ArgTableRow>
<ArgTableRow arg="neighbor" typ="address (flags=46/)" unset="1">此过滤器适用的邻居。</ArgTableRow>
<ArgTableRow arg="accept" typ="bool" unset="1">是否接受来自邻居的、针对指定前缀的标签绑定。若参数未设置，则不接受匹配的前缀。</ArgTableRow>
</ArgTable>
