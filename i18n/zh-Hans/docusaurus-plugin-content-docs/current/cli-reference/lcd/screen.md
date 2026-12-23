---
sidebar_key: "cli-reference/lcd/screen"
sidebar_position: 5
title: "screen"
source: https://manual.mikrotik.com/docs/cli-reference/lcd/screen
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## lcd/screen 
**条件：** !smips
**系统能力：** lcd
**类型：** 目录

Informative Slideshow 的幻灯片以及每张幻灯片的显示时长。请参阅 [LCD 触摸屏](../../hardware/lcd-touchscreen.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">该幻灯片是内置条目。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该幻灯片不会包含在 Informative Slideshow 中。最后一个已启用的幻灯片无法禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="timeout" typ="time">幻灯片在 Informative Slideshow 中的显示时长。范围：1s..1m。默认值：10s。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">幻灯片名称：Aggregate traffic、Aggregate packets、Resources、System、Health 或 Date & time。</ArgTableRow>
</ArgTable>
