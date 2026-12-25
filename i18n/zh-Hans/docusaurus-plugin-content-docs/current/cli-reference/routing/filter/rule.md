---
sidebar_key: "cli-reference/routing/filter/rule"
sidebar_position: 7
title: "rule"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/rule
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## routing/filter/rule
**类型：** 目录

路由过滤规则。协议按其名称使用规则链，例如 BGP 连接的 `input.filter` 和 `output.filter-chain`。规则语法、属性及运算符的说明见[路由选择与过滤](../../../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="chain" typ="enum" mandatory="1">规则所属的链的名称。链中的规则按顺序执行。到达链末尾仍未 `accept` 的路由将被拒绝。</ArgTableRow>
<ArgTableRow arg="rule" typ="remote">路由过滤语法中的规则，例如 `if (dst-len > 24) { reject }`。存在语法错误的规则不会被添加：命令会打印错误。</ArgTableRow>
</ArgTable>
