---
sidebar_key: "cli-reference/system/routerboard/reset-button"
sidebar_position: 2
title: "reset-button"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/reset-button
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## system/routerboard/reset-button
**条件：** !i386
**类型：** 设置目录

按下 Reset 按钮时运行脚本。请参阅 [模式按钮和复位按钮](../resource/hardware.md#mode-and-reset-buttons)。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="enabled" typ="bool">启用或禁用按钮。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="hold-time" typ="composite { min: time [0 .. 60]
, max: time [0 .. 60]
 }">仅当按钮按住的持续时间处于指定范围内时触发按钮操作，例如 `3..5`。范围：`0s..1m`。默认值：`0s..1m`。</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">按下按钮时要运行的脚本名称。必须在 [Script](../../../developer-guides/scripting.md) 菜单中创建并命名该脚本。Reset 使用 `read,write,reboot,ftp,romon,test` 权限执行。</ArgTableRow>
</ArgTable>
