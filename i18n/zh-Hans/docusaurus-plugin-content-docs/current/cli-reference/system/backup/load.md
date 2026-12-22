---
sidebar_key: "cli-reference/system/backup/load"
sidebar_position: 2
title: "load"
source: https://manual.mikrotik.com/docs/cli-reference/system/backup/load
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## system/backup/load
**类型：** 命令

从 [备份文件](../../../getting-started/configuration-management.md) 加载由 `/system/backup/save` 保存的配置，确认后重启路由器。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="file">Name of the backup file, as given to `save` (without the `.backup` extension).</ArgTableRow>
<ArgTableRow arg="password" typ="string">Password used to decrypt the backup file. When omitted, RouterOS asks for it. For an unencrypted backup, any password works.</ArgTableRow>
<ArgTableRow arg="force-v6-to-v7-configuration-upgrade" typ="bool">Whether to load a backup made on RouterOS v6 and convert its configuration to v7. The flag has no effect on a backup made on v7.</ArgTableRow>
</ArgTable>
