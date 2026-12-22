---
sidebar_key: "cli-reference/task/add"
sidebar_position: 1
title: "add"
source: https://manual.mikrotik.com/docs/cli-reference/task/add
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## task/add
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="source" typ="string">command that should be executed in the background</ArgTableRow>
<ArgTableRow arg="switch-to" typ="switch">switch to background view immediately</ArgTableRow>
<ArgTableRow arg="append" typ="switch">append output to file</ArgTableRow>
<ArgTableRow arg="file-name" typ="file">default filename for output</ArgTableRow>
<ArgTableRow arg="save-interval" typ="time">autosave interval for when filename is set</ArgTableRow>
<ArgTableRow arg="max-lines" typ="num">maximum buffer lines</ArgTableRow>
<ArgTableRow arg="save-timestamp" typ="switch">add a timestamp to the saved file</ArgTableRow>
<ArgTableRow arg="no-header-paging" typ="switch">don't page header to output</ArgTableRow>
<ArgTableRow arg="max-size" typ="num">maximum save file size</ArgTableRow>
</ArgTable>
