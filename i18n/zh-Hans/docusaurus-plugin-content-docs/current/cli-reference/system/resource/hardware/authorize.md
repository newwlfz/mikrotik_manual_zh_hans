---
sidebar_key: "cli-reference/system/resource/hardware/authorize"
sidebar_position: 1
title: "authorize"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/hardware/authorize
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## system/resource/hardware/authorize 
**条件：** !powerpc, !smips
**类型：** Command
允许或禁止使用 USB 硬件设备（在 `usb-settings` 中启用授权时使用）。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="allow" typ="bool">Authorize the USB device (`yes`) or keep it unusable (`no`)</ArgTableRow>
</ArgTable>
