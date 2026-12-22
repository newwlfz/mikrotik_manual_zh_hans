---
sidebar_key: "cli-reference/task/add"
sidebar_position: 1
title: "add"
source: https://manual.mikrotik.com/docs/cli-reference/task/add
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T14:55:50.594Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## task/add
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="source" typ="string">command that should be executed in the background</ArgTableRow>
<ArgTableRow arg="switch-to" typ="switch">立即切换到后台视图</ArgTableRow>
<ArgTableRow arg="append" typ="switch">将输出追加到文件</ArgTableRow>
<ArgTableRow arg="file-name" typ="file">输出的默认文件名</ArgTableRow>
<ArgTableRow arg="save-interval" typ="time">设置文件名后的自动保存间隔</ArgTableRow>
<ArgTableRow arg="max-lines" typ="num">最大缓冲区行数</ArgTableRow>
<ArgTableRow arg="save-timestamp" typ="switch">在保存的文件中添加时间戳</ArgTableRow>
<ArgTableRow arg="no-header-paging" typ="switch">不在输出中打印页眉</ArgTableRow>
<ArgTableRow arg="max-size" typ="num">最大保存文件大小</ArgTableRow>
</ArgTable>
