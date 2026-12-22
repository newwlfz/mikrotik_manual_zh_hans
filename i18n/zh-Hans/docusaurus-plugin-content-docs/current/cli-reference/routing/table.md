---
sidebar_key: "cli-reference/routing/table"
sidebar_position: 19
title: "table"
source: https://manual.mikrotik.com/docs/cli-reference/routing/table
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## routing/table {#routingtable}
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
<ArgTableRow arg="U" typ="used">used</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">路由表的名称。</ArgTableRow>
<ArgTableRow arg="fib" typ="switch" unset="1">指示该表中的路由是否会安装到 [FIB](../../user-guides/routing-and-networking-protocols/routing-decision.md#forwarding-information-base) 中的标志。</ArgTableRow>
</ArgTable>
