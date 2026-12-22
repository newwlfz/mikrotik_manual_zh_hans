---
sidebar_key: "cli-reference/disk/check"
sidebar_position: 3
title: "check"
source: https://manual.mikrotik.com/docs/cli-reference/disk/check
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## disk/check 
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="output" typ="string">检查工具的输出：对于 ext4，`e2fsck` 会通过，并输出一行包含文件和块使用情况的摘要信息。</ArgTableRow>
</ArgTable>
