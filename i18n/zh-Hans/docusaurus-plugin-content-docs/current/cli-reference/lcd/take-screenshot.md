---
sidebar_key: "cli-reference/lcd/take-screenshot"
sidebar_position: 7
title: "take-screenshot"
source: https://manual.mikrotik.com/docs/cli-reference/lcd/take-screenshot
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## lcd/take-screenshot 
**条件：** !smips
**系统能力：** lcd
**类型：** 命令

将当前 LCD 画面以 BMP 图像的形式保存到路由器的文件列表中。当在 `/lcd` 中禁用 LCD 时，该操作会失败并提示 `lcd is disabled`。详情请参阅 [LCD 触摸屏](../../hardware/lcd-touchscreen.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file-name" typ="string">要保存的文件名，按原样写入；不会添加扩展名。若同名文件已存在，将被覆盖。必需。</ArgTableRow>
</ArgTable>
