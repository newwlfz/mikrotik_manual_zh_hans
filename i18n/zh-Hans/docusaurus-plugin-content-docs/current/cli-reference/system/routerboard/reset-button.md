---
sidebar_key: "cli-reference/system/routerboard/reset-button"
sidebar_position: 2
title: "reset-button"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/reset-button
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/routerboard/reset-button
**条件：** !i386
**类型：** 设置目录

按下 Reset 按钮时运行脚本。请参阅 [模式按钮和复位按钮](../resource/hardware.md#mode-and-reset-buttons)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">启用或禁用按钮。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="hold-time" typ="composite { min: time [0 .. 60]
, max: time [0 .. 60]
 }">仅当按钮按住的持续时间处于指定范围内时触发按钮操作，例如 `3..5`。范围：`0s..1m`。默认值：`0s..1m`。</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">按下按钮时要运行的脚本名称。必须在 [Script](../../../developer-guides/scripting.md) 菜单中创建并命名该脚本。Reset 使用 `read,write,reboot,ftp,romon,test` 权限执行。</ArgTableRow>
</ArgTable>
