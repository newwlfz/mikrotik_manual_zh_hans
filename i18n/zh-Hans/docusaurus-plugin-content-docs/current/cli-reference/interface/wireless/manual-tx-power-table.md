---
sidebar_key: "cli-reference/interface/wireless/manual-tx-power-table"
sidebar_position: 9
title: "manual-tx-power-table"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/manual-tx-power-table
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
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
<ArgTableRow arg="name" typ="string">Name of the wireless interface to which tx powers will be applied.</ArgTableRow>
</ArgTable>
