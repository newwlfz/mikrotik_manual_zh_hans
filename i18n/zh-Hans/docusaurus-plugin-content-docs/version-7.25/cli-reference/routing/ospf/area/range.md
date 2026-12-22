---
title: "range"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/ospf/area/range
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/ospf/area/range
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="A" typ="advertise">advertise</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="area" typ="enum" mandatory="1">与此范围关联的 OSPF 区域。</ArgTableRow>
<ArgTableRow arg="prefix" typ="address (flags=46/)" mandatory="1">此范围的网络前缀。</ArgTableRow>
<ArgTableRow arg="advertise" typ="bool">是否创建汇总 LSA 并将其通告到相邻区域。</ArgTableRow>
<ArgTableRow arg="cost" typ="num" unset="1">此范围将创建的汇总 LSA 的开销。默认：使用所有所用路由（即位于此范围内的路由）中的最大开销。</ArgTableRow>
</ArgTable>
