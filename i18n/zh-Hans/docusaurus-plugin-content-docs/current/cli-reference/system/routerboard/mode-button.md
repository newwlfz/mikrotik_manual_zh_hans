---
sidebar_key: "cli-reference/system/routerboard/mode-button"
sidebar_position: 1
title: "mode-button"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/mode-button
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/routerboard/mode-button 
**条件：** !i386
**类型：** 设置目录

当按下 Mode 按钮时运行脚本。在未配备 Mode 按钮的设备上，`print` 不会显示任何设置。详情请参阅 [Mode and reset buttons](../resource/hardware.md#mode-and-reset-buttons)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Enables or disables the button. Default: `no`.</ArgTableRow>
<ArgTableRow arg="hold-time" typ="composite { min: time [0 .. 60]
, max: time [0 .. 60]
 }">Triggers the button action only when the button is held for a duration within the specified range, for example `3..5`. Range: `0s..1m`. Default: `0s..1m`.</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">The name of the script to run when the button is pressed. You must create and name the script in the [Script](../../../developer-guides/scripting.md) menu.</ArgTableRow>
</ArgTable>
