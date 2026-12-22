---
sidebar_key: "cli-reference/system/backup/cloud"
title: "cloud"
source: https://manual.mikrotik.com/docs/cli-reference/system/backup/cloud
captured_at: '2026-12-21T10:04:37.938Z'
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
<ArgTableRow arg="name" typ="string">备份的名称，通过 `upload-file` 中的 `name` 设置。除非指定了 `dst-file`，否则 `download-file` 会将备份保存为 `<name>.backup`。</ArgTableRow>
<ArgTableRow arg="size" typ="num">加密备份文件的大小。</ArgTableRow>
<ArgTableRow arg="ros-version" typ="string">创建该备份的 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="date" typ="date">上传时间。</ArgTableRow>
<ArgTableRow arg="status" typ="string">已存储备份的状态。当备份可以下载时为 `ok`。</ArgTableRow>
<ArgTableRow arg="secret-download-key" typ="string">用于在任意路由器上通过 `download-file secret-download-key=<key>` 下载此备份的密钥。替换备份会生成新密钥。任何持有该密钥的人都可以下载文件，但如果没有备份密码则无法读取。</ArgTableRow>
</ArgTable>
