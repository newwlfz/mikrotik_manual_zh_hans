---
sidebar_key: "cli-reference/system/routerboard/wps-button"
sidebar_position: 6
title: "wps-button"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/wps-button
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T22:19:59.584Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/routerboard/wps-button
**条件：** !i386
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Enables or disables the button.</ArgTableRow>
<ArgTableRow arg="hold-time" typ="composite { min: time [0 .. 60]
, max: time [0 .. 60]
 }">Triggers the button action only when the button is held for a duration within the specified range.</ArgTableRow>
<ArgTableRow arg="on-event" typ="alt { script: string
 }">The name of the script to run when the button is pressed. You must create and name the script in the [Script](/docs/developer-guides/scripting) menu. WPS buttons is executed with `read,write,reboot,ftp,romon,test` permissions.</ArgTableRow>
</ArgTable>
