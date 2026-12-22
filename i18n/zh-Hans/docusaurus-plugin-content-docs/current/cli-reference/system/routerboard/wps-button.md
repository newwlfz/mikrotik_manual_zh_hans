---
sidebar_key: "cli-reference/system/routerboard/wps-button"
sidebar_position: 6
title: "wps-button"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/wps-button
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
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
<ArgTableRow arg="enabled" typ="bool">启用或禁用按钮。默认：`no`。</ArgTableRow>
<ArgTableRow arg="hold-time" typ="composite { min: time [0 .. 60]
, max: time [0 .. 60]
 }">仅当按钮按住时长处于指定范围内时触发按钮操作，例如 `3..5`。范围：`0s..1m`。默认：`0s..1m`。</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">按下按钮时要运行的脚本名称。必须在 [Script](../../../developer-guides/scripting.md) 菜单中创建并命名脚本。WPS 按钮以 `read,write,reboot,ftp,romon,test` 权限执行。</ArgTableRow>
</ArgTable>
