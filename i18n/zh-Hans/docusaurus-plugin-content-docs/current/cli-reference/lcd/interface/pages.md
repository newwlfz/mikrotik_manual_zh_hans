---
sidebar_key: "cli-reference/lcd/interface/pages"
sidebar_position: 3
title: "pages"
source: https://manual.mikrotik.com/docs/cli-reference/lcd/interface/pages
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## lcd/interface/pages 
**条件：** !smips
**系统能力：** lcd
**类型：** 目录

All Interface Graph 屏幕的页面。最多 5 页。请参阅 [LCD 触摸屏](../../../hardware/lcd-touchscreen.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">显示物理接口的内置页面。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interfaces" typ="multi { array-id, interface: iface_enum
 }" mandatory="1">页面上显示的接口，1 到 12。每个接口都必须在 `/lcd/interface` 中有对应条目。</ArgTableRow>
</ArgTable>
