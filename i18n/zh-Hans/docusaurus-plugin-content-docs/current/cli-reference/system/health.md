---
sidebar_key: "cli-reference/system/health"
title: "health"
source: https://manual.mikrotik.com/docs/cli-reference/system/health
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T20:21:19.170Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/health 
**条件：** i386
**类型：** 设置目录

基于 x86 (i386) 设备的硬件健康监控。使用 `/system/health/print` 读取传感器数值。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="state-after-reboot" typ="enum (disabled | enabled)">Enables or disables hardware health monitoring after a reboot.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="core" typ="num">CPU core voltage.</ArgTableRow>
<ArgTableRow arg="3.3v" typ="num">3.3 V supply line voltage.</ArgTableRow>
<ArgTableRow arg="5v" typ="num">5 V supply line voltage.</ArgTableRow>
<ArgTableRow arg="12v" typ="num">12 V supply line voltage.</ArgTableRow>
<ArgTableRow arg="lm87-temp" typ="num">Temperature measured by the LM87 sensor.</ArgTableRow>
<ArgTableRow arg="cpu-temp" typ="num">CPU temperature.</ArgTableRow>
<ArgTableRow arg="board-temp" typ="num">Board temperature.</ArgTableRow>
<ArgTableRow arg="voltage1" typ="num">Voltage measured by sensor 1.</ArgTableRow>
<ArgTableRow arg="voltage2" typ="num">Voltage measured by sensor 2.</ArgTableRow>
<ArgTableRow arg="voltage3" typ="num">Voltage measured by sensor 3.</ArgTableRow>
<ArgTableRow arg="voltage4" typ="num">Voltage measured by sensor 4.</ArgTableRow>
<ArgTableRow arg="voltage5" typ="num">Voltage measured by sensor 5.</ArgTableRow>
<ArgTableRow arg="voltage6" typ="num">Voltage measured by sensor 6.</ArgTableRow>
<ArgTableRow arg="voltage7" typ="num">Voltage measured by sensor 7.</ArgTableRow>
<ArgTableRow arg="voltage8" typ="num">Voltage measured by sensor 8.</ArgTableRow>
<ArgTableRow arg="voltage9" typ="num">Voltage measured by sensor 9.</ArgTableRow>
<ArgTableRow arg="voltage10" typ="num">Voltage measured by sensor 10.</ArgTableRow>
<ArgTableRow arg="temp1" typ="num">Temperature measured by sensor 1.</ArgTableRow>
<ArgTableRow arg="temp2" typ="num">Temperature measured by sensor 2.</ArgTableRow>
<ArgTableRow arg="temp3" typ="num">Temperature measured by sensor 3.</ArgTableRow>
<ArgTableRow arg="fan1" typ="num">Speed of fan 1 in RPM.</ArgTableRow>
<ArgTableRow arg="fan2" typ="num">Speed of fan 2 in RPM.</ArgTableRow>
<ArgTableRow arg="fan3" typ="num">Speed of fan 3 in RPM.</ArgTableRow>
<ArgTableRow arg="state" typ="enum (disabled | enabled)">Health monitoring state.</ArgTableRow>
</ArgTable>

## system/health 
**条件：** !i386
**系统能力：** health
**类型：** 目录

非 x86 设备上的硬件健康监控。使用 `/system/health/print` 列出每个受监控参数的名称、当前值和类型。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Name of the monitored parameter, for example `voltage`, `cpu-temperature` or `fan1-speed`.</ArgTableRow>
<ArgTableRow arg="value" typ="alt { valuet: num
, valuer: num
, valuev: num
, valuea: num
, valuew: num
, valueb: enum (ok | fail | not-present | idle | no-input) { ok:0, fail:1, not-present:2, idle:3, no-input:4 }
, values: string
 }">Current value of the parameter. The value and its unit depend on the parameter `type`.</ArgTableRow>
<ArgTableRow arg="type" typ="enum (C | RPM | V | A | W |  | )">Type of the measured value: `C` is degrees Celsius, `RPM` is fan speed, `V` is voltage, `A` is current and `W` is power consumption.</ArgTableRow>
</ArgTable>
