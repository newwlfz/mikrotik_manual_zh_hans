---
sidebar_key: "cli-reference/lcd/backlight"
sidebar_position: 1
title: "backlight"
source: https://manual.mikrotik.com/docs/cli-reference/lcd/backlight
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## lcd/backlight 
**条件：** !smips
**系统能力：** lcd
**类型：** 命令

打开或关闭 LCD 背光。当 `/lcd` 中的 LCD 被禁用时，命令会失败并提示 `lcd is disabled`。请参阅 [LCD 触摸屏](../../hardware/lcd-touchscreen.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (off | on)">`on` 打开 LCD 背光，`off` 关闭背光。屏幕内容保持不变，触摸屏幕会再次打开背光。</ArgTableRow>
</ArgTable>
