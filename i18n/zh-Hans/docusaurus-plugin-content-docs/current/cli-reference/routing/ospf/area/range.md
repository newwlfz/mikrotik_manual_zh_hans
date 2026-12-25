---
sidebar_key: "cli-reference/routing/ospf/area/range"
sidebar_position: 1
title: "range"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/area/range
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## routing/ospf/area/range
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="A" typ="advertise">advertise</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="area" typ="enum" mandatory="1">与此范围关联的 OSPF 区域。</ArgTableRow>
<ArgTableRow arg="prefix" typ="address (flags=46/)" mandatory="1">此范围的网络前缀。</ArgTableRow>
<ArgTableRow arg="advertise" typ="bool">是否创建汇总 LSA 并将其通告到相邻区域。使用 `yes` 时，ABR 会为该范围通告一条汇总，并为活动范围安装黑洞路由。使用 `no` 时，该范围内的任何内容都不会通告到区域之外。</ArgTableRow>
<ArgTableRow arg="cost" typ="num" unset="1">此范围将创建的汇总 LSA 的开销。默认 - 使用所用所有路由（即属于此范围的路由）中的最大开销。</ArgTableRow>
</ArgTable>
