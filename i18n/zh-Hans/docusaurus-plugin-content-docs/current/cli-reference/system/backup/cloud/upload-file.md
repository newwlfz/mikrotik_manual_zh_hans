---
sidebar_key: "cli-reference/system/backup/cloud/upload-file"
sidebar_position: 3
title: "upload-file"
source: https://manual.mikrotik.com/docs/cli-reference/system/backup/cloud/upload-file
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/backup/cloud/upload-file 
**类型：** Command

将 AES 加密备份上传到云服务器中此设备的槽位。当该槽位已被占用时，上传失败并返回 `Server error: All slots used. Delete file to free up space.`，除非 `replace` 指定了已存储的备份。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="action" typ="enum (upload | create-and-upload)">
- `create-and-upload` - 创建当前配置的备份，使用 `password` 加密并上传。
- `upload` - 上传 `src-file` 中指定的备份文件。
</ArgTableRow>
<ArgTableRow arg="name" typ="string">云列表中备份的名称。不必与文件名一致。</ArgTableRow>
<ArgTableRow arg="replace" typ="enum">要覆盖的已存储备份的名称。新备份会获得新的 `secret-download-key`。</ArgTableRow>
<ArgTableRow arg="src-file" typ="file">通过 `action=upload` 上传的备份文件。该文件必须使用密码保存（`/system/backup/save password=...`），否则命令将失败并提示 `src file must be AES encrypted`。</ArgTableRow>
<ArgTableRow arg="password" typ="string">使用 `action=create-and-upload` 加密备份的密码。该操作必需；恢复备份时需要该密码。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">命令的进度：运行期间显示 `working...`，完成时显示 `finished`，或显示错误消息，例如来自云服务器的错误消息。</ArgTableRow>
</ArgTable>
