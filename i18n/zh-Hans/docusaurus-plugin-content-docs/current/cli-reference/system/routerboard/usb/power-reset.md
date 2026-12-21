---
sidebar_key: "cli-reference/system/routerboard/usb/power-reset"
sidebar_position: 1
title: "power-reset"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/usb/power-reset
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/routerboard/usb/power-reset 
**条件：** !i386, !i386, !powerpc
**类型：** 命令

关闭 USB 端口的电源，持续时间为 `duration`，例如在无法物理接触设备时重启 3G/LTE 调制解调器。该命令不输出任何内容。部分板卡不支持 USB 电源重置，请参阅 [USB 功能](../../../../hardware/usb-features.md#restart-a-usb-device-with-a-power-reset)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="duration" typ="time">Time during which the USB power stays off. Default: `3s`.</ArgTableRow>
<ArgTableRow arg="bus" typ="num">USB bus on which the power reset is done, on boards with several USB buses. Range: `0..3`. Default: `1`.</ArgTableRow>
</ArgTable>
