---
sidebar_key: "cli-reference/disk/copy"
sidebar_position: 4
title: "copy"
source: https://manual.mikrotik.com/docs/cli-reference/disk/copy
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## disk/copy 
**条件：** !smips
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="src" typ="enum">源磁盘、分区或文件。</ArgTableRow>
<ArgTableRow arg="dst" typ="enum">目标磁盘、分区或文件。其大小必须至少与所复制的数据相同。</ArgTableRow>
<ArgTableRow arg="src-offset" typ="num">源中复制开始的字节偏移量。默认值：0。</ArgTableRow>
<ArgTableRow arg="dst-offset" typ="num">目标中写入数据的字节偏移量。默认值：0。</ArgTableRow>
<ArgTableRow arg="size" typ="num">要复制的字节数。不指定时，将复制整个源。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">复制进度：`<bytes copied> / <total bytes> (<percent>%)`。</ArgTableRow>
</ArgTable>
