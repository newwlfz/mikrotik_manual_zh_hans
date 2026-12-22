---
sidebar_key: "cli-reference/routing/ospf/area/range"
sidebar_position: 1
title: "range"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/area/range
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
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
<ArgTableRow arg="advertise" typ="bool">是否创建汇总 LSA 并将其通告到相邻区域。使用 `yes` 时，ABR 会为该范围通告一条汇总，并为活动范围安装黑洞路由。使用 `no` 时，该范围内的任何内容都不会通告到区域之外。</ArgTableRow>
<ArgTableRow arg="cost" typ="num" unset="1">此范围将创建的汇总 LSA 的开销。默认 - 使用所用所有路由（即属于此范围的路由）中的最大开销。</ArgTableRow>
</ArgTable>
