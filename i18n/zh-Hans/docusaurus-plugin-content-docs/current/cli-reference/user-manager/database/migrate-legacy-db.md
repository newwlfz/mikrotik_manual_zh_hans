---
sidebar_key: "cli-reference/user-manager/database/migrate-legacy-db"
sidebar_position: 2
title: "migrate-legacy-db"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/database/migrate-legacy-db
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/database/migrate-legacy-db 
**包：** userman-5
**类型：** 命令

将 RouterOS v6 的 User Manager 数据库迁移至当前 User Manager 的数据库：用户、配置文件、限制条件、它们之间的关联以及路由器。请参阅 [升级到 v7](/docs/getting-started/upgrading-to-v7)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="database-path" typ="file">Folder that holds the RouterOS v6 User Manager database, for example `user-manager`. The `found-legacy-db-path` value of `/user-manager/database` shows the folder that the router found.</ArgTableRow>
<ArgTableRow arg="overwrite" typ="bool">Whether to delete the data of the current database before the migration. Without `overwrite=yes`, the command stops with an error when the current database already contains data.</ArgTableRow>
</ArgTable>
