---
sidebar_key: "cli-reference/lcd/interface"
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/lcd/interface
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## lcd/interface 
**Conditions:** !smips
**系统能力：** lcd
**类型：** 目录

LCD 屏幕显示的接口，包含其幻灯片显示时间和图形缩放比例。请参阅 [LCD 触摸屏](../../hardware/lcd-touchscreen.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">物理接口的内置条目。无法删除。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">该条目对应的接口不存在，例如未安装其软件包时的无线接口。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该接口不会出现在 Stat Slideshow 中。</ArgTableRow>
<ArgTableRow arg="D" typ="displayed">Stats 屏幕显示的接口。使用 `/lcd/interface/display` 设置。</ArgTableRow>
<ArgTableRow arg="W" typ="default-wireless">默认无线接口。使用 `/lcd/interface/default-wireless` 设置。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">该条目所属的接口。物理接口具有内置条目；最多可添加 10 个其他接口。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">接口在 Stat Slideshow 中显示的时长。范围：1s..1m。默认：10s。</ArgTableRow>
<ArgTableRow arg="max-speed" typ="num" mandatory="1">用于在 All Interface 图表和 Interface 界面中计算带宽使用量的速率。添加接口时为必填项。内置条目的默认值：auto。</ArgTableRow>
</ArgTable>
