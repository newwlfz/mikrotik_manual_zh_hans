---
sidebar_key: "cli-reference/system/backup/cloud"
title: "cloud"
source: https://manual.mikrotik.com/docs/cli-reference/system/backup/cloud
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T19:20:21.960Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/backup/cloud
**类型：** 目录

此设备的备份存储在 MikroTik 云服务器上。每个设备只有一个备份槽位。此菜单中的所有命令（包括 `print`）均连接到 `cloud2.mikrotik.com`。示例请参阅 [云备份](/docs/network-management/cloud/cloud-backup)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Name of the backup, set with `name` in `upload-file`. `download-file` saves the backup as `<name>.backup` unless `dst-file` is given.</ArgTableRow>
<ArgTableRow arg="size" typ="num">Size of the encrypted backup file.</ArgTableRow>
<ArgTableRow arg="ros-version" typ="string">RouterOS version that created the backup.</ArgTableRow>
<ArgTableRow arg="date" typ="date">Time of the upload.</ArgTableRow>
<ArgTableRow arg="status" typ="string">State of the stored backup. `ok` when the backup can be downloaded.</ArgTableRow>
<ArgTableRow arg="secret-download-key" typ="string">Key that downloads this backup on any router, with `download-file secret-download-key=<key>`. Replacing the backup generates a new key. Anyone who has the key can download the file, but cannot read it without the backup password.</ArgTableRow>
</ArgTable>
