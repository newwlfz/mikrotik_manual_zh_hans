---
sidebar_key: "network-management/cloud/cloud-backup"
sidebar_position: 2
title: "云备份"
description: "在 MikroTik 云服务器上存储一个加密的 RouterOS 备份，替换或删除该备份，并使用其机密下载密钥在同一台或其他路由器上下载或恢复该备份。"
tags:
  - 'backup'
  - 'cloud'
source: https://manual.mikrotik.com/docs/network-management/cloud/cloud-backup
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "云备份"
---

云备份将路由器配置的加密[备份](/docs/getting-started/configuration-management/backup)存储在 MikroTik 云服务器上。之后你可以将其下载到同一台路由器，或使用其秘密下载密钥下载到另一台路由器，例如替换设备。每台设备有一个备份槽位。

## 上传备份 {#upload-a-backup}

要创建当前配置的备份并一步上传：

```ros
[admin@MikroTik] > /system/backup/cloud/upload-file action=create-and-upload name=home-router password=Str0ng-Passw0rd
  status: finished
[admin@MikroTik] > /system/backup/cloud/print detail
0  name="home-router" size=31.5KiB ros-version="7.25" date=2026-09-24 10:11:16
   status="ok" secret-download-key="Xy3kP9qLm2Rt7vWz8Bn4Cd5"
```

路由器使用 `password` 加密备份，该参数为必填项。请保管好密码：恢复备份时需要用到它。`name` 仅是云列表中的名称。

要上传之前保存的备份文件，请先为其设置密码再保存，以便文件加密。路由器会拒绝未加密的文件，并提示 `src file must be AES encrypted`。

```ros
/system/backup/save name=home-router password=Str0ng-Passw0rd
/system/backup/cloud/upload-file action=upload src-file=home-router.backup name=home-router
```

## 替换或删除备份 {#replace-or-delete-the-backup}

每个槽位只能存放一个备份，因此第二次上传会失败，并提示 `Server error: All slots used. Delete file to free up space.`。要覆盖已存储的备份，请在 `replace` 中填写其名称：

```ros
/system/backup/cloud/upload-file action=create-and-upload name=home-router password=Str0ng-Passw0rd replace=home-router
```

新备份会获得一个新的秘密下载密钥。

要删除备份并释放槽位：

```ros
/system/backup/cloud/remove-file number=0
```

## 下载或恢复备份 {#download-or-restore-the-backup}

要将此路由器的备份下载到其存储：

```ros
/system/backup/cloud/download-file action=download number=0
```

路由器会将文件保存为 `<name>.backup`，或保存在 `dst-file` 中指定的名称下。要从中恢复配置，请使用 [`/system/backup/load`](/docs/getting-started/configuration-management/backup#restore-a-backup)。

要一步完成下载和恢复，请提供备份密码。路由器将恢复配置并重启：

```ros
/system/backup/cloud/download-file action=download-and-apply number=0 password=Str0ng-Passw0rd
```

在另一台路由器上（例如替换设备），使用原路由器的机密下载密钥下载备份：

```ros
/system/backup/cloud/download-file action=download secret-download-key=Xy3kP9qLm2Rt7vWz8Bn4Cd5
```

任何持有密钥的人都可以下载备份文件，但没有密码就无法读取。请妥善保管密钥，并使用强密码。备份还包含制作备份时所使用设备的 MAC 地址（请参阅 [Backup](/docs/getting-started/configuration-management/backup)）。

## 技术细节 {#technical-details}

- 路由器通过 TCP 端口 15252 连接到 `cloud2.mikrotik.com`，以进行云备份。
- `/system/backup/cloud` 中的每条命令都会连接到服务器，`print` 也不例外，因此命令可能需要较长时间才能完成。命令运行期间会显示 `status: working...`。
- `upload-file` 在连接前会检查路由器上的文件：如果没有密码，`create-and-upload` 会因 `missing password` 而失败，`upload` 则会拒绝未加密的文件，并提示 `src file must be AES encrypted`。
- `download-file` 也会使用 `download-and-apply` 保存文件，因此下载的备份在恢复后仍会保留在 `/file` 中。

有关所有命令和属性，请参阅 CLI 参考中的 [`/system/backup/cloud`](/docs/getting-started/configuration-management/backup)。
