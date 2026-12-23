---
sidebar_key: "cli-reference/system/backup/cloud/download-file"
sidebar_position: 1
title: "download-file"
source: https://manual.mikrotik.com/docs/cli-reference/system/backup/cloud/download-file
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/backup/cloud/download-file 
**类型：** Command

从云服务器下载备份：按列表中的编号下载本设备的备份（`number=0`），或按 `secret-download-key` 下载任意备份。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="secret-download-key" typ="string">要下载的备份密钥，在该备份的上传路由器上显示为 `secret-download-key`。使用该密钥可将备份下载到另一台路由器。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (download | download-and-apply)">
备份的处理方式：
- `download` - 将备份文件保存到路由器存储中。
- `download-and-apply` - 保存备份文件，使用 `password` 从中恢复配置，然后重启。
</ArgTableRow>
<ArgTableRow arg="dst-file" typ="string">保存的文件名；会自动添加 `.backup`。若不指定，文件将保存为 `<name>.backup`。</ArgTableRow>
<ArgTableRow arg="password" typ="string">备份的密码，用于 `action=download-and-apply`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">命令的进度：运行期间显示 `working...`，完成时显示 `finished`，或显示错误消息，例如来自云服务器的错误消息。</ArgTableRow>
</ArgTable>
