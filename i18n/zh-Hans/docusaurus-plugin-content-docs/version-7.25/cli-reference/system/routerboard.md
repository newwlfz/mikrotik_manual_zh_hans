---
title: "routerboard"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/routerboard
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/routerboard
**条件：** !i386
**类型：** 设置目录

该菜单可查看 RouterBOARD 设备的基本硬件和固件信息。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="routerboard" typ="bool">指示设备是否为 RouterBOARD 设备。</ArgTableRow>
<ArgTableRow arg="board-name" typ="string"></ArgTableRow>
<ArgTableRow arg="model" typ="string">RouterBOARD 型号。</ArgTableRow>
<ArgTableRow arg="revision" typ="string"></ArgTableRow>
<ArgTableRow arg="serial-number" typ="string">设备的唯一序列号。</ArgTableRow>
<ArgTableRow arg="firmware-type" typ="string">设备使用的引导加载程序固件类型。</ArgTableRow>
<ArgTableRow arg="minimum-firmware" typ="string">出厂时安装的固件版本。</ArgTableRow>
<ArgTableRow arg="current-firmware" typ="string">当前使用的 RouterBOOT 加载程序版本。请勿将其与 RouterOS 操作系统版本混淆。</ArgTableRow>
<ArgTableRow arg="upgrade-firmware" typ="string">RouterOS 升级可能包含新的 RouterBOOT 版本文件，但必须手动应用。此行指示设备上是否发现了新的 RouterBOOT 文件。该文件可能包含在最近的 RouterOS 升级中，或作为 FWF 文件手动上传。无论哪种情况，这里都会显示最新的可用版本。</ArgTableRow>
</ArgTable>
