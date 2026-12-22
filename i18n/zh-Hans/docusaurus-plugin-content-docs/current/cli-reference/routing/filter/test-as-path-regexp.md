---
sidebar_key: "cli-reference/routing/filter/test-as-path-regexp"
sidebar_position: 10
title: "test-as-path-regexp"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/test-as-path-regexp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/filter/test-as-path-regexp
**类型：** 命令

用 AS path 正则表达式测试 AS path，其匹配方式与路由过滤器中的 `bgp-as-path` 匹配器相同。详情请参阅[路由选择与过滤](../../../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="regexp" typ="string">要测试的正则表达式，例如 `^65002`。数字列表使用 `[[:list:]]`。在带引号的字符串中，将 `$` 写作 `\$`。</ArgTableRow>
<ArgTableRow arg="as-path" typ="object { as: num
 }">路径的 AS 号，以逗号分隔，例如 `as-path=1234,5678`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="result" typ="string">`match` or `no match`.</ArgTableRow>
</ArgTable>
