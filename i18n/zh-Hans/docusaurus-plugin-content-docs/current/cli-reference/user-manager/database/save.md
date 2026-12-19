---
sidebar_key: "cli-reference/user-manager/database/save"
sidebar_position: 4
title: "save"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/database/save
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/database/save 
**软件包：** userman-5
**类型：** 命令

将数据库保存到 `.umb` 文件。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="file">Name of the file. The extension `.umb` is added.</ArgTableRow>
<ArgTableRow arg="overwrite" typ="bool">Replaces a file with the same name. Without it, the command fails when the file exists.</ArgTableRow>
</ArgTable>
