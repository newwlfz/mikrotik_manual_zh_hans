---
sidebar_key: "cli-reference/file/head"
sidebar_position: 2
title: "head"
source: https://manual.mikrotik.com/docs/cli-reference/file/head
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T20:10:00.998Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## file/head
**类型：** 命令

打印文件内容的前几行。使用 `as-value` 时，各行将以字符串数组的形式在 `lines` 中返回。参阅 [文件](/docs/system-information-and-utilities/files#head-or-tail-a-file) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="n" typ="num" unset="1">Number of lines to output from the beginning of the file. Range: 1..1000. Default: 10.</ArgTableRow>
<ArgTableRow arg="numbered" typ="switch">Show line numbers in front of each line.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="lines" typ="object { line: string
 }">The output lines returned as an array of strings.</ArgTableRow>
</ArgTable>
