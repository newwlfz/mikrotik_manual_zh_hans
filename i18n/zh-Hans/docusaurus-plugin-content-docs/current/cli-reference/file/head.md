---
sidebar_key: "cli-reference/file/head"
sidebar_position: 2
title: "head"
source: https://manual.mikrotik.com/docs/cli-reference/file/head
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## file/head
**类型：** 命令

打印文件内容的前几行。使用 `as-value` 时，各行将以字符串数组的形式在 `lines` 中返回。参阅 [文件](../../system-information-and-utilities/files.md#head-or-tail-a-file) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="n" typ="num" unset="1">从文件开头输出的行数。范围：1..1000。默认值：10。</ArgTableRow>
<ArgTableRow arg="numbered" typ="switch">在每行前面显示行号。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="lines" typ="object { line: string
 }">返回的输出行以字符串数组形式给出。</ArgTableRow>
</ArgTable>
