---
sidebar_key: "cli-reference/user-manager/database/migrate-legacy-db"
sidebar_position: 2
title: "migrate-legacy-db"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/database/migrate-legacy-db
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/database/migrate-legacy-db 
**包：** userman-5
**类型：** 命令

将 RouterOS v6 的 User Manager 数据库迁移至当前 User Manager 的数据库：用户、配置文件、限制条件、它们之间的关联以及路由器。请参阅 [升级到 v7](../../../getting-started/upgrading-to-v7.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="database-path" typ="file">存放 RouterOS v6 User Manager 数据库的文件夹，例如 `user-manager`。`/user-manager/database` 的 `found-legacy-db-path` 值显示路由器找到的文件夹。</ArgTableRow>
<ArgTableRow arg="overwrite" typ="bool">是否在迁移前删除当前数据库的数据。未设置 `overwrite=yes` 时，如果当前数据库已包含数据，命令会报错并停止。</ArgTableRow>
</ArgTable>
