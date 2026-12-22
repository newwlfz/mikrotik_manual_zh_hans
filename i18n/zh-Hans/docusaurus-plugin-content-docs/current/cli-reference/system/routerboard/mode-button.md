---
sidebar_key: "cli-reference/system/routerboard/mode-button"
sidebar_position: 1
title: "mode-button"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/mode-button
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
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
<ArgTableRow arg="enabled" typ="bool">启用或禁用该按钮。默认：`no`。</ArgTableRow>
<ArgTableRow arg="hold-time" typ="composite { min: time [0 .. 60]
, max: time [0 .. 60]
 }">仅当按钮被按住的时长在指定范围内时才触发按钮操作，例如 `3..5`。范围：`0s..1m`。默认：`0s..1m`。</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">按下按钮时要运行的脚本名称。必须在 [Script](../../../developer-guides/scripting.md) 菜单中创建并命名脚本。</ArgTableRow>
</ArgTable>
