---
title: "cloud"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/backup/cloud
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/backup/cloud
**类型：** 目录

此设备的备份存储在 MikroTik 云服务器上。每个设备只有一个备份槽位。此菜单中的所有命令（包括 `print`）均连接到 `cloud2.mikrotik.com`。示例请参阅 [云备份](../../../network-management/cloud/cloud-backup.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">备份的名称，通过 `upload-file` 中的 `name` 设置。若未指定 `dst-file`，`download-file` 会将备份保存为 `<name>.backup`。</ArgTableRow>
<ArgTableRow arg="size" typ="num">加密备份文件的大小。</ArgTableRow>
<ArgTableRow arg="ros-version" typ="string">创建该备份的 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="date" typ="date">上传时间。</ArgTableRow>
<ArgTableRow arg="status" typ="string">已存储备份的状态。当备份可以下载时为 `ok`。</ArgTableRow>
<ArgTableRow arg="secret-download-key" typ="string">可在任何路由器上下载此备份的密钥，通过 `download-file secret-download-key=<key>` 使用。替换备份会生成新密钥。任何拥有该密钥的人都可以下载文件，但如果没有备份密码则无法读取。</ArgTableRow>
</ArgTable>
