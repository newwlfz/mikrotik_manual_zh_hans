---
sidebar_key: "cli-reference/system/routerboard/reset-button"
sidebar_position: 2
title: "reset-button"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/reset-button
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:51:58.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/routerboard/reset-button
**条件：** !i386
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Enables or disables the button.</ArgTableRow>
<ArgTableRow arg="hold-time" typ="composite { min: time [0 .. 60]
, max: time [0 .. 60]
 }">Triggers the button action only when the button is held for a duration within the specified range.</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">The name of the script to run when the button is pressed. You must create and name the script in the [Script](/docs/developer-guides/scripting) menu. Reset is executed with `read,write,reboot,ftp,romon,test` permissions.</ArgTableRow>
</ArgTable>
