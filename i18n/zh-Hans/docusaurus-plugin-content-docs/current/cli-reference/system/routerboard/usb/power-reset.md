---
sidebar_key: "cli-reference/system/routerboard/usb/power-reset"
sidebar_position: 1
title: "power-reset"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/usb/power-reset
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## system/routerboard/usb/power-reset 
**条件：** !i386, !i386, !powerpc
**类型：** 命令

关闭 USB 端口的电源，持续时间为 `duration`，例如在无法物理接触设备时重启 3G/LTE 调制解调器。该命令不输出任何内容。部分板卡不支持 USB 电源重置，请参阅 [USB 功能](../../../../hardware/usb-features.md#restart-a-usb-device-with-a-power-reset)。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="duration" typ="time">USB 电源保持关闭的时间。默认值：`3s`。</ArgTableRow>
<ArgTableRow arg="bus" typ="num">在具有多个 USB 总线的板卡上，执行电源复位的 USB 总线。取值范围：`0..3`。默认值：`1`。</ArgTableRow>
</ArgTable>
