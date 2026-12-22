---
sidebar_key: "cli-reference/interface/ethernet/poe/power-cycle"
sidebar_position: 2
title: "power-cycle"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/poe/power-cycle
captured_at: '2026-12-21T10:04:37.938Z'
---

-----------

## interface/ethernet/poe/power-cycle 
**系统能力：**（poe 或 poe-in）
**类型：** 命令

Turns off PoE out power on the given PoE out port for `duration`, then turns it on again. During the power cycle, the monitor shows `poe-out-status: power-cycle` and the log a `power_reset` warning. See [PoE](../../../../hardware/poe-out.md).

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="duration" typ="time">How long the power stays off. Range: `0s..1m`. Default: `5s`.</ArgTableRow>
</ArgTable>
