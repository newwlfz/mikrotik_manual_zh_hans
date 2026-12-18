---
sidebar_key: "cli-reference/routing/filter/rule"
sidebar_position: 7
title: "rule"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/rule
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:16:28.598Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/filter/rule
**类型：** 目录

路由过滤规则。协议按其名称使用规则链，例如 BGP 连接的 `input.filter` 和 `output.filter-chain`。规则语法、属性及运算符的说明见[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="chain" typ="enum" mandatory="1">Name of the chain the rule belongs to. The rules of a chain run in order. A route that reaches the end of the chain without `accept` is rejected.</ArgTableRow>
<ArgTableRow arg="rule" typ="remote">The rule in the routing filter syntax, for example `if (dst-len > 24) { reject }`. A rule with a syntax error is not added: the command prints the error.</ArgTableRow>
</ArgTable>
