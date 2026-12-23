---
sidebar_key: "cli-reference/interface/wireless/manual-tx-power-table"
sidebar_position: 9
title: "manual-tx-power-table"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/manual-tx-power-table
captured_at: '2026-12-23T17:12:36.472Z'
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
<ArgTableRow arg="name" typ="string">要应用 tx 功率的无线接口名称。</ArgTableRow>
</ArgTable>
