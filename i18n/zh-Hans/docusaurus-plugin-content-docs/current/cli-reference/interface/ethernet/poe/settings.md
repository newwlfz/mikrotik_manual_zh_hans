---
sidebar_key: "cli-reference/interface/ethernet/poe/settings"
sidebar_position: 3
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/poe/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/poe/settings
**系统能力：**（poe 或 poe-in）和 poesettings
**类型：** 设置目录

全局 PoE 设置。仅部分 PoE 设备具有此菜单（CRS328-24P-4S+ 和 hAP ac³ 上不存在该菜单）；属性取决于设备的供电来源。详情请参阅 [PoE](../../../../hardware/poe-out.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ether1-poe-in-long-cable" typ="bool" syscap="poeattiny">当设备本身通过长网线经 PoE in 供电时，将其设置为 `yes`。该设置会禁用严格的输入电流监控（短路检测），以免长网线被误判为短路。这是有潜在危险的设置，请谨慎使用。它还可能影响由 DC 接口供电的 PSE 上的 PoE out 行为。</ArgTableRow>
<ArgTableRow arg="psu-max-power" typ="num" syscap="poepwrchg">可从该供电来源汲取的最大功率，单位为瓦特。默认值：`96`。</ArgTableRow>
<ArgTableRow arg="psu1-max-power" typ="num" syscap="poepwrchg">可从该供电来源汲取的最大功率，单位为瓦特。默认值：`96`。</ArgTableRow>
<ArgTableRow arg="psu2-max-power" typ="num" syscap="poepwrchg">可从该电源获取的最大功率，单位为瓦特。默认：`96`。</ArgTableRow>
<ArgTableRow arg="jack-max-power" typ="num" syscap="poepwrchg">可从该电源获取的最大功率，单位为瓦特。默认：`96`。</ArgTableRow>
<ArgTableRow arg="jack1-max-power" typ="num" syscap="poepwrchg">可从该电源获取的最大功率，单位为瓦特。默认：`96`。</ArgTableRow>
<ArgTableRow arg="jack2-max-power" typ="num" syscap="poepwrchg">可从该电源获取的最大功率，单位为瓦特。默认：`96`。</ArgTableRow>
<ArgTableRow arg="2pin-max-power" typ="num" syscap="poepwrchg">可从该电源获取的最大功率（瓦）。默认：`96`。</ArgTableRow>
<ArgTableRow arg="2pin1-max-power" typ="num" syscap="poepwrchg">可从该电源获取的最大功率（瓦）。默认：`96`。</ArgTableRow>
<ArgTableRow arg="2pin2-max-power" typ="num" syscap="poepwrchg">可从该电源获取的最大功率（瓦）。默认：`96`。</ArgTableRow>
<ArgTableRow arg="poe-in-max-power" typ="num" syscap="poepwrchg">当设备（PSE）本身通过 PoE 输入供电时，PoE 供电器（例如 802.3bt）可提供的最大功率。用于计算 PoE 输出预算。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="version" typ="string" syscap="poeattiny">PoE 控制器（ATtiny）固件版本。</ArgTableRow>
<ArgTableRow arg="routerboard-max-self-power" typ="num" syscap="poepwrchg">设备为自身预留的功率。</ArgTableRow>
<ArgTableRow arg="routerboard-max-total-power" typ="num" syscap="poepwrchg">板卡自身的最大功耗，不含 PoE 输出。用于在由 PSU 功率决定预算的设备上计算 PoE 输出预算（PoE 预算 = PSU 功率 - routerboard 功率）。</ArgTableRow>
<ArgTableRow arg="poe-out-limit-power" typ="num" syscap="poepwrchg">PoE 输出总预算上限。</ArgTableRow>
<ArgTableRow arg="psu-poe-out-max-power" typ="num" syscap="poepwrchg">此电源的 PoE 输出上限，单位为瓦。</ArgTableRow>
<ArgTableRow arg="psu1-poe-out-max-power" typ="num" syscap="poepwrchg">此电源的 PoE 输出上限，单位为瓦。</ArgTableRow>
<ArgTableRow arg="psu2-poe-out-max-power" typ="num" syscap="poepwrchg">此电源的 PoE 输出上限，单位为瓦。</ArgTableRow>
<ArgTableRow arg="jack-poe-out-max-power" typ="num" syscap="poepwrchg">此电源的 PoE 输出上限，单位为瓦。</ArgTableRow>
<ArgTableRow arg="jack1-poe-out-max-power" typ="num" syscap="poepwrchg">此电源的 PoE 输出功率上限，单位为瓦。</ArgTableRow>
<ArgTableRow arg="jack2-poe-out-max-power" typ="num" syscap="poepwrchg">此电源的 PoE 输出功率上限，单位为瓦。</ArgTableRow>
<ArgTableRow arg="2pin-poe-out-max-power" typ="num" syscap="poepwrchg">此电源的 PoE 输出功率上限，单位为瓦。</ArgTableRow>
<ArgTableRow arg="2pin1-poe-out-max-power" typ="num" syscap="poepwrchg">此电源的 PoE 输出功率上限，单位为瓦。</ArgTableRow>
<ArgTableRow arg="2pin2-poe-out-max-power" typ="num" syscap="poepwrchg">此供电电源的 PoE 输出上限，单位为瓦。</ArgTableRow>
<ArgTableRow arg="poe-in-poe-out-max-power" typ="num" syscap="poepwrchg">使用 PoE in 注入器为设备供电时的 PoE 输出上限，单位为瓦。</ArgTableRow>
</ArgTable>
