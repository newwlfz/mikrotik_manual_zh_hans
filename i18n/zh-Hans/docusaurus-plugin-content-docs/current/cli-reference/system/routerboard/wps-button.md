---
sidebar_key: "cli-reference/system/routerboard/wps-button"
sidebar_position: 6
title: "wps-button"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/wps-button
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/routerboard/wps-button
**条件：** !i386
**类型：** 设置目录

当按下 WPS 按钮时运行脚本（D53、C53、S53 和 H53 系列）。在没有 WPS 按钮的设备上，`print` 不显示任何设置。请参阅 [模式按钮和复位按钮](../resource/hardware.md#mode-and-reset-buttons)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Enables or disables the button. Default: `no`.</ArgTableRow>
<ArgTableRow arg="hold-time" typ="composite { min: time [0 .. 60]
, max: time [0 .. 60]
 }">Triggers the button action only when the button is held for a duration within the specified range, for example `3..5`. Range: `0s..1m`. Default: `0s..1m`.</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">The name of the script to run when the button is pressed. You must create and name the script in the [Script](../../../developer-guides/scripting.md) menu. WPS buttons is executed with `read,write,reboot,ftp,romon,test` permissions.</ArgTableRow>
</ArgTable>
