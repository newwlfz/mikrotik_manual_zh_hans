---
sidebar_key: "cli-reference/routing/filter/num-list"
sidebar_position: 6
title: "num-list"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/num-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## routing/filter/num-list
**类型：** 目录

数字列表。AS 路径正则表达式使用列表 `[[:list:]]`，例如 `^[[:list:]]`；数值匹配器使用 `in list`，例如 `if (bgp-input-remote-as in list)`。参见[路由选择与过滤](../../../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">Name of the list. Entries with the same name form one list.</ArgTableRow>
<ArgTableRow arg="range" typ="range">Number or range of numbers, for example `100-1500`.</ArgTableRow>
</ArgTable>
