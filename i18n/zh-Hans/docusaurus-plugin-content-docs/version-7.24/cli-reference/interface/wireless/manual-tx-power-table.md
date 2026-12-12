---
title: "manual-tx-power-table"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/wireless/manual-tx-power-table
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T20:05:27.020Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wireless/manual-tx-power-table
**软件包：** wireless-rep
**类型：** 目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="manual-tx-powers" typ="multi { array-id, array-id, manual-tx-power: composite { rate: enum ()
, tx-power: num [-30 .. 40]
 }
 }"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
</ArgTable>
