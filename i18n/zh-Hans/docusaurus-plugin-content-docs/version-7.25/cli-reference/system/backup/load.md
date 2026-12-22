---
title: "load"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/backup/load
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/backup/load
**类型：** 命令

该命令从 [备份文件](../../../getting-started/configuration-management/backup.md) 加载配置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="file">备份文件的文件名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">加密备份文件的密码。</ArgTableRow>
<ArgTableRow arg="force-v6-to-v7-configuration-upgrade" typ="bool">加载配置后（如果备份中包含 ROSv6 配置），该设置会强制进行到 v7 的配置转换。</ArgTableRow>
</ArgTable>
