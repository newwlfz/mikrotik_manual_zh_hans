---
sidebar_key: "cli-reference/routing/filter/rule"
sidebar_position: 7
title: "rule"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/rule
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/filter/rule
**类型：** 目录

路由过滤规则。协议按其名称使用规则链，例如 BGP 连接的 `input.filter` 和 `output.filter-chain`。规则语法、属性及运算符的说明见[路由选择与过滤](../../../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="chain" typ="enum" mandatory="1">规则所属的链的名称。链中的规则按顺序执行。到达链末尾仍未 `accept` 的路由将被拒绝。</ArgTableRow>
<ArgTableRow arg="rule" typ="remote">路由过滤语法中的规则，例如 `if (dst-len > 24) { reject }`。存在语法错误的规则不会被添加：命令会打印错误。</ArgTableRow>
</ArgTable>
