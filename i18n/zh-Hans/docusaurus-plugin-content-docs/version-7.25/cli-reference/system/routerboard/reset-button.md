---
title: "reset-button"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/routerboard/reset-button
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/routerboard/reset-button
**条件：** !i386
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">启用或禁用该按钮。</ArgTableRow>
<ArgTableRow arg="hold-time" typ="composite { min: time [0 .. 60]
, max: time [0 .. 60]
 }">仅当按钮按住时长在指定范围内时才触发按钮操作。</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">按下按钮时要运行的脚本名称。必须在 [Script](../../../developer-guides/scripting.md) 菜单中创建并命名该脚本。Reset 使用 `read,write,reboot,ftp,romon,test` 权限执行。</ArgTableRow>
</ArgTable>
