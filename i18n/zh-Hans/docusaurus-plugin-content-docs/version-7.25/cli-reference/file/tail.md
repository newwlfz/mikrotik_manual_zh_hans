---
title: "tail"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/file/tail
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T20:43:45.184Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## file/tail
**类型：** 命令

打印文件内容的最后几行。使用 `as-value` 时，各行以字符串数组形式在 `lines` 中返回。详见 [文件](/docs/system-information-and-utilities/files#head-or-tail-a-file) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="n" typ="num" unset="1">Number of lines to output from the end of the file. Range: 1..1000. Default: 10.</ArgTableRow>
<ArgTableRow arg="numbered" typ="switch">Show line numbers in front of each line.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="lines" typ="object { line: string
 }">The output lines returned as an array of strings.</ArgTableRow>
</ArgTable>
