---
sidebar_key: "cli-reference/interface/ethernet/poe/power-cycle"
sidebar_position: 2
title: "power-cycle"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/poe/power-cycle
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/poe/power-cycle 
**系统能力：**（poe 或 poe-in）
**类型：** 命令

关闭指定 PoE out 端口上的 PoE 输出供电，持续 `duration`，然后再将其开启。在电源循环期间，监视器会显示 `poe-out-status: power-cycle`，日志中会记录一条 `power_reset` 警告。参见 [PoE](../../../../hardware/poe-out.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="duration" typ="time">断电持续时间。范围：`0s..1m`。默认值：`5s`。</ArgTableRow>
</ArgTable>
