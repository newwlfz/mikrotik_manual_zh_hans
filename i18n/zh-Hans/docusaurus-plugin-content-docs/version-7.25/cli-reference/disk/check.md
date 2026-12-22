---
title: "check"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/disk/check
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## disk/check 
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="output" typ="string">检查工具的输出：对于 ext4，`e2fsck` 会通过，并输出一行包含文件和块使用情况的摘要信息。</ArgTableRow>
</ArgTable>
