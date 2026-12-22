---
sidebar_key: "cli-reference/system/health/settings"
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/system/health/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/health/settings
**条件：** !i386
**系统能力：** health 和 health-settings
**类型：** 设置目录

配置设备的风扇和温度监控行为。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="fan-full-speed-temp" typ="num">设置风扇转速提升至最大可能 RPM 的温度值。风扇控制器从 CPU、PHY、switch 和 SFP 读取温度，并根据温度最高的组件调整风扇转速。范围：-273..65。默认：65。</ArgTableRow>
<ArgTableRow arg="fan-target-temp" typ="num">设置温度最高组件的目标温度。风扇控制器调整风扇行为，使温度保持在目标范围内。范围：-273..65。默认：58。</ArgTableRow>
<ArgTableRow arg="fan-min-speed-percent" typ="num">设置风扇转速的最低百分比，使风扇转速不低于该值。默认值因风扇控制器芯片而异；当前设备默认为 12。范围：0..100。</ArgTableRow>
<ArgTableRow arg="fan-control-interval" typ="time">设置从 CPU、PHY、switch 和 SFP 读取温度数据的时间间隔。此设置直接影响 CPU 使用率。范围：5..30 秒。默认：30 秒。</ArgTableRow>
<ArgTableRow arg="fan-mode" typ="enum (manual | auto) { manual:0, auto:1 }">选择风扇控制模式。使用 `auto` 时，主风扇出现故障后设备会自动切换到辅助风扇。使用 `manual` 时，通过 `use-fan` 和 `use-fan2` 选择要运行的风扇。</ArgTableRow>
<ArgTableRow arg="use-fan" typ="enum (auxiliary | main) { auxiliary:0, main:1 }">选择手动风扇控制模式下要使用的风扇。</ArgTableRow>
<ArgTableRow arg="use-fan2" typ="enum (auxiliary | main) { auxiliary:0, main:1 }">选择手动风扇控制模式下要使用的第二个风扇。</ArgTableRow>
<ArgTableRow arg="fan-switch" typ="enum (auto | on | off) { auto:0, on:1, off:2 }">设置风扇状态：`auto` 遵循自动温度控制，`on` 强制风扇运行，`off` 强制风扇停止。</ArgTableRow>
<ArgTableRow arg="fan-on-threshold" typ="num">设置风扇启动时的温度。</ArgTableRow>
<ArgTableRow arg="cpu-overtemp-check" typ="bool">启用或禁用 CPU 过温监控。适用于 ARM 和 ARM64 设备。默认：no。</ArgTableRow>
<ArgTableRow arg="cpu-overtemp-threshold" typ="num">设置触发过温保护前的最高温度。范围：0..105。默认：105。</ArgTableRow>
<ArgTableRow arg="cpu-overtemp-startup-delay" typ="time">设置启动后延迟多久启用过温监控。默认：1m。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="active-fan" typ="enum (auxiliary | main | none) { auxiliary:0, main:1, none:2 }">当前正在使用的风扇。</ArgTableRow>
<ArgTableRow arg="active-fan2" typ="enum (auxiliary | main | none) { auxiliary:0, main:1, none:2 }">当前正在使用的第二个风扇。</ArgTableRow>
</ArgTable>
