---
sidebar_key: "cli-reference/system/backup/cloud/remove-file"
sidebar_position: 2
title: "remove-file"
source: https://manual.mikrotik.com/docs/cli-reference/system/backup/cloud/remove-file
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/backup/cloud/remove-file 
**类型：** 命令

删除云服务器上的备份，并释放该设备的备份槽位。按列表中的编号指定备份，例如 `remove-file number=0`。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">命令的进度：运行期间显示 `working...`，完成时显示 `finished`，或显示错误消息，例如来自云服务器的错误消息。</ArgTableRow>
</ArgTable>
