---
sidebar_key: "cli-reference/routing/filter/test-as-path-regexp"
sidebar_position: 10
title: "test-as-path-regexp"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/test-as-path-regexp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:45:06.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/filter/test-as-path-regexp
**类型：** 命令

用 AS path 正则表达式测试 AS path，其匹配方式与路由过滤器中的 `bgp-as-path` 匹配器相同。详情请参阅[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="regexp" typ="string">The regexp to test, for example `^65002`. Number lists are used as `[[:list:]]`. In a quoted string, write `$` as `\$`.</ArgTableRow>
<ArgTableRow arg="as-path" typ="object { as: num
 }">AS numbers of the path, separated by commas, for example `as-path=1234,5678`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="result" typ="string">`match` or `no match`.</ArgTableRow>
</ArgTable>
