---
sidebar_key: "cli-reference/user-manager/database"
title: "database"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/database
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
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
<ArgTableRow arg="db-path" typ="string">数据库文件所在的文件夹。默认值：`/user-manager5`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="found-legacy-db-path" typ="string">路由器上找到的 RouterOS v6 User Manager 数据库所在的文件夹。将其用作 `migrate-legacy-db` 的 `database-path`。</ArgTableRow>
<ArgTableRow arg="db-size" typ="num">数据库大小。</ArgTableRow>
<ArgTableRow arg="free-disk-space" typ="num">包含该数据库的磁盘上的可用空间。</ArgTableRow>
</ArgTable>
