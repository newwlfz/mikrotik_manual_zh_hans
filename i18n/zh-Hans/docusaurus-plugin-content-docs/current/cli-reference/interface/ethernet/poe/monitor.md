---
sidebar_key: "cli-reference/interface/ethernet/poe/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/poe/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/poe/monitor 
**系统能力：** (poe or poe-in)
**类型：** Command

显示指定端口的 PoE 状态；`monitor [find]` 显示所有端口。当端口为 PD 供电时，会显示电压、电流、功率和 power pair 字段。详情请参阅 [PoE](/docs/hardware/poe-out)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口的名称。</ArgTableRow>
<ArgTableRow arg="port-type" typ="enum (poe-out | poe-in | poe-in/poe-out) { poe-out:0, poe-in:1, poe-in/poe-out:2 }" syscap="(poe or poe-in)">接口是否支持 PoE 输出、PoE 输入或两者兼有（`poe-out`、`poe-in`、`poe-in/poe-out`）。</ArgTableRow>
<ArgTableRow arg="poe-out" typ="enum (off | auto-on | forced-on | forced-on-a | forced-on-bt) { off:0, auto-on:1, forced-on:2, forced-on-a:3, forced-on-bt:4 }" syscap="poe">已配置的 PoE 输出模式。</ArgTableRow>
<ArgTableRow arg="poe-voltage" typ="enum (auto | low | high) { auto:0, low:1, high:2 }" syscap="poe">PoE 输出电压选择（`auto`、`low`、`high`）。仅在支持可切换电压模式的 PSE 上显示。</ArgTableRow>
<ArgTableRow arg="poe-out-status" typ="enum (disabled | waiting-for-load | powered-on | overload | short-circuit | voltage-too-low | current-too-low | power-cycle | voltage-too-high | controller-error | controller-upgrade | voltage-on-poe-in | no-valid-PSU | controller-init | low-voltage-too-low | lldp-power-off | low-voltage-pd-detected) { disabled:1, waiting-for-load:2, powered-on:3, overload:4, short-circuit:5, voltage-too-low:6, current-too-low:7, power-cycle:8, voltage-too-high:9, controller-error:10, controller-upgrade:11, voltage-on-poe-in:12, no-valid-PSU:13, controller-init:14, low-voltage-too-low:15, lldp-power-off:16, low-voltage-pd-detected:17 }">端口当前的 PoE 输出状态，例如 `powered-on`、`waiting-for-load`、`short-circuit`、`disabled`（`poe-out=off`）或 `power-cycle`（在电源循环期间；日志中称为 `power_reset`）。每个状态均在 [PoE 输出状态](/docs/hardware/poe-out#poe-out-statuses) 中说明。</ArgTableRow>
<ArgTableRow arg="poe-out-voltage" typ="num">施加到 PD 的电压。</ArgTableRow>
<ArgTableRow arg="poe-out-current" typ="num">PD 消耗的电流（mA）。</ArgTableRow>
<ArgTableRow arg="poe-out-power" typ="num">PD 的功耗。</ArgTableRow>
<ArgTableRow arg="poe-out-power-pair" typ="enum (b | a | bt) { b:0, a:1, bt:2 }">
PSE 向 PD 供电的线对：
- `a` - 1,2 (+) 3,6 (-)。
- `b` - 4,5 (+) 7,8 (-)。
- `bt` - 全部 4 对。
</ArgTableRow>
<ArgTableRow arg="power-cycle-host-alive" typ="bool">受监控主机是否可达。启用 power-cycle ping watchdog 时显示。</ArgTableRow>
<ArgTableRow arg="power-cycle-after" typ="time">端口进行断电重启前等待的时间。启用 power-cycle ping watchdog 时显示。</ArgTableRow>
</ArgTable>
