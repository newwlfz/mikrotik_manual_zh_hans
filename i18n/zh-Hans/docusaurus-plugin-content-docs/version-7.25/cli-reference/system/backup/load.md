---
title: "load"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/backup/load
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T20:19:00.164Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## system/backup/load
**类型：** 命令

该命令从 [备份文件](/docs/getting-started/configuration-management/backup) 加载配置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="file">File name for the backup file.</ArgTableRow>
<ArgTableRow arg="password" typ="string">Password for the encrypted backup file.</ArgTableRow>
<ArgTableRow arg="force-v6-to-v7-configuration-upgrade" typ="bool">This setting after loading the config (if backup has the ROSv6 config) is forcing to run configuration conversion to v7.</ArgTableRow>
</ArgTable>
