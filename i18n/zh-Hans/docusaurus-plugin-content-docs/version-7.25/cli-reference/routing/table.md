---
title: "table"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/table
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T20:19:00.164Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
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
<ArgTableRow arg="name" typ="string">Name of the routing table.</ArgTableRow>
<ArgTableRow arg="fib" typ="switch" unset="1">Flag indicating whether routes in this table will be installed in the [FIB](/docs/user-guides/routing-and-networking-protocols/routing-decision#forwarding-information-base).</ArgTableRow>
</ArgTable>
