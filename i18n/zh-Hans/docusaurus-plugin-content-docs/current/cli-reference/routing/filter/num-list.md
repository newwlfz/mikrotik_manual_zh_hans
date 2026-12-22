---
sidebar_key: "cli-reference/routing/filter/num-list"
sidebar_position: 6
title: "num-list"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/num-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/filter/num-list
**类型：** 目录

数字列表。AS 路径正则表达式使用列表 `[[:list:]]`，例如 `^[[:list:]]`；数值匹配器使用 `in list`，例如 `if (bgp-input-remote-as in list)`。参见[路由选择与过滤](../../../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">列表的名称。名称相同的条目组成一个列表。</ArgTableRow>
<ArgTableRow arg="range" typ="range">数字或数字范围，例如 `100-1500`。</ArgTableRow>
</ArgTable>
