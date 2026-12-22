---
sidebar_key: "cli-reference/file/read"
sidebar_position: 3
title: "read"
source: https://manual.mikrotik.com/docs/cli-reference/file/read
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## file/read
**类型：** 命令

读取文件内容的一部分，并将其以字符串形式通过 `data` 返回。该功能适用于任意大小的文件，`contents` 属性则限制为略低于 60 KiB。参阅 [文件](../../system-information-and-utilities/files.md#read-file-contents) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">Name of the file to read.</ArgTableRow>
<ArgTableRow arg="chunk-size" typ="num">Chunk size to read from the file. Required. Range: 1..32768.</ArgTableRow>
<ArgTableRow arg="offset" typ="num">Offset where to start reading the file. A chunk that continues past the end of the file is shortened; an offset past the end fails.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="data" typ="string">The read data returned as a string.</ArgTableRow>
</ArgTable>
