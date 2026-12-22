---
sidebar_key: "cli-reference/file/head"
sidebar_position: 2
title: "head"
source: https://manual.mikrotik.com/docs/cli-reference/file/head
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## file/head
**类型：** 命令

打印文件内容的前几行。使用 `as-value` 时，各行将以字符串数组的形式在 `lines` 中返回。参阅 [文件](../../system-information-and-utilities/files.md#head-or-tail-a-file) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="n" typ="num" unset="1">Number of lines to output from the beginning of the file. Range: 1..1000. Default: 10.</ArgTableRow>
<ArgTableRow arg="numbered" typ="switch">Show line numbers in front of each line.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="lines" typ="object { line: string
 }">The output lines returned as an array of strings.</ArgTableRow>
</ArgTable>
