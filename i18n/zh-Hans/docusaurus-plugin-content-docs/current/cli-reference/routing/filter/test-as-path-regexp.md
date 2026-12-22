---
sidebar_key: "cli-reference/routing/filter/test-as-path-regexp"
sidebar_position: 10
title: "test-as-path-regexp"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/test-as-path-regexp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## routing/filter/test-as-path-regexp
**类型：** 命令

用 AS path 正则表达式测试 AS path，其匹配方式与路由过滤器中的 `bgp-as-path` 匹配器相同。详情请参阅[路由选择与过滤](../../../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="regexp" typ="string">The regexp to test, for example `^65002`. Number lists are used as `[[:list:]]`. In a quoted string, write `$` as `\$`.</ArgTableRow>
<ArgTableRow arg="as-path" typ="object { as: num
 }">AS numbers of the path, separated by commas, for example `as-path=1234,5678`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="result" typ="string">`match` or `no match`.</ArgTableRow>
</ArgTable>
