---
sidebar_key: "cli-reference/user-manager/database"
title: "database"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/database
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/database 
**软件包：** userman-5
**类型：** 设置目录

User Manager 数据库的位置和大小。该数据库不属于系统备份的一部分：使用 `save` 和 `load`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="db-path" typ="string">Folder of the database files. Default: `/user-manager5`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="found-legacy-db-path" typ="string">Folder of a RouterOS v6 User Manager database found on the router. Use it as `database-path` of `migrate-legacy-db`.</ArgTableRow>
<ArgTableRow arg="db-size" typ="num">Size of the database.</ArgTableRow>
<ArgTableRow arg="free-disk-space" typ="num">Free space on the disk that has the database.</ArgTableRow>
</ArgTable>
