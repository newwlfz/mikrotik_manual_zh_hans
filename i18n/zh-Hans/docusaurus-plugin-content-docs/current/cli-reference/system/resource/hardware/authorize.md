---
sidebar_key: "cli-reference/system/resource/hardware/authorize"
sidebar_position: 1
title: "authorize"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource/hardware/authorize
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/resource/hardware/authorize 
**条件：** !powerpc, !smips
**类型：** Command
允许或禁止使用 USB 硬件设备（在 `usb-settings` 中启用授权时使用）。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="allow" typ="bool">授权 USB 设备（`yes`）或使其保持不可用（`no`）</ArgTableRow>
</ArgTable>
