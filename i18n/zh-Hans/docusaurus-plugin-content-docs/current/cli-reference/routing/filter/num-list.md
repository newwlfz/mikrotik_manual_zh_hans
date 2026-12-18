---
sidebar_key: "cli-reference/routing/filter/num-list"
sidebar_position: 6
title: "num-list"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/num-list
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:16:28.598Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/filter/num-list
**类型：** 目录

数字列表。AS 路径正则表达式使用列表 `[[:list:]]`，例如 `^[[:list:]]`；数值匹配器使用 `in list`，例如 `if (bgp-input-remote-as in list)`。参见[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">Name of the list. Entries with the same name form one list.</ArgTableRow>
<ArgTableRow arg="range" typ="range">Number or range of numbers, for example `100-1500`.</ArgTableRow>
</ArgTable>
