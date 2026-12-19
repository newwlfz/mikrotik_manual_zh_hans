---
sidebar_key: "getting-started/configuration-management/backup"
sidebar_position: 1
title: "Backup"
description: 'Save the RouterOS configuration to a binary file, encrypt it, and restore it later on the same device.'
tags:
  - 'backup'
  - 'system-configuration'
  - 'encryption'
source: https://manual.mikrotik.com/docs/getting-started/configuration-management/backup
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

系统备份将整个路由器配置保存到单个二进制文件中。在执行有风险的更改之前保存备份，例如在升级或批量修改防火墙之前，并在配置出现问题时恢复。对于可能中断连接的更改，或计划撤销的更改，[安全模式](/docs/getting-started/configuration-management#work-safely-with-safe-mode)和[撤销/重做](/docs/getting-started/configuration-management#undo-and-redo-changes)是更轻量的替代方案。

备份用于在其制作设备上进行灾难恢复。备份中保存的证书私钥使用与设备硬件绑定的密钥加密，并且包含设备的 MAC 地址。在另一台设备上恢复时，证书的私钥将无法使用，设备会使用旧设备的 SSH 主机密钥，而在同型号设备上，以太网端口会采用旧设备的 MAC 地址。如果旧设备已丢失，仍可在替换设备上恢复备份，然后：

- 从导出的文件导入证书，或创建新证书；请参阅 [证书](/docs/authentication-authorization-accounting/certificates#move-the-authority-to-another-router)。
- 生成新的 SSH 主机密钥，并将其指纹提供给 SSH 客户端；请参阅 [SSH](/docs/management-tools/ssh#server-host-key)：

  ```ros
  /ip/ssh/regenerate-host-key
  ```

- 使用 `/interface/ethernet/reset-mac-address [find]` 为端口分配各自的 MAC 地址。`auto-mac=no` 的网桥会保留旧设备的 `admin-mac`。

To move a configuration to a device while the old one still works, export it with `show-sensitive` and import it; see [Export the configuration](/docs/getting-started/configuration-management#export-the-configuration), which also lists what the export does not contain, such as user accounts and certificates. Move these separately:

- Certificates with their private keys: export them and import them on the new device; see [Certificates](/docs/authentication-authorization-accounting/certificates#move-the-authority-to-another-router).
- The SSH host key: see [SSH](/docs/management-tools/ssh#server-host-key).
- Private keys of users for the SSH client: the router cannot export them, so import the original key files again.

:::warning
A backup contains sensitive parameters, such as passwords and keys; see the [list of menus with sensitive parameters](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters). A backup saved without a password stores the configuration in readable form. Encrypt the backup and keep it in a safe place.
:::

## Save a backup

Save the configuration to a backup file:

```ros
[admin@MikroTik] > /system/backup/save name=config-before-update password=StrongPass
Configuration backup saved
```

The command creates the file `config-before-update.backup` in the [`/file`](/docs/cli-reference/file) menu:

```ros
[admin@MikroTik] > /file/print where name~"config-before-update"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                         TYPE    SIZE     LAST-MODIFIED      
0 config-before-update.backup  backup  35.8KiB  2026-10-16 07:15:38
```

Store a copy off the router, for example by downloading the file with [WinBox or FTP](/docs/system-information-and-utilities/files). To create backups regularly, add a scheduler entry that runs the save command; see the [scheduler example](/docs/system-information-and-utilities/scheduler).

Provide a `password` to encrypt the backup file. Without a password, the backup is stored unencrypted. `encryption` selects the algorithm: `aes-sha256` by default, or `rc4` for compatibility with older RouterOS versions. `dont-encrypt=yes` stores the backup unencrypted even when a password is given.

## Restore a backup

Upload the backup file to the device, for example with [WinBox or FTP](/docs/system-information-and-utilities/files). Give the backup name as you used with `save`, without the `.backup` extension. Load the backup file and confirm the reboot:

```ros
[admin@MikroTik] > /system/backup/load name=config-before-update password=StrongPass
Restore and reboot? [y/N]: y
Restoring system configuration
System configuration restored, rebooting now
```

The router reboots with the restored configuration. Answer `n` to cancel the restore. When `password` is omitted, RouterOS asks for it; for an unencrypted backup, any password works.

:::note
Restore the backup on the same RouterOS version the backup was made on. To load a backup made on RouterOS v6, add `force-v6-to-v7-configuration-upgrade=yes`.
:::

## What the backup does not contain

The system backup does not include the databases of [The Dude](/docs/management-tools/dude) or [User Manager](/docs/authentication-authorization-accounting/user-manager). Both store their data separately on the device, so use their own backup mechanisms to save these databases.

## Cloud backup

Store an encrypted copy of the backup on the MikroTik cloud server and download it later to the same or a replacement device. A cloud backup restored on a replacement device has the same limits as any backup restored on another device: import the certificates again and generate a new SSH host key. See [Cloud backup](/docs/network-management/cloud/cloud-backup).

## Troubleshoot

- The restore fails with `failure: bad password`. The password does not match the one used with `save`; a wrong password is reported during the restore, after the confirmation.
- A script that runs `load` without the `password` argument fails with `missing value(s) of argument(s) password`. Pass the password as an argument; the interactive prompt is not available in scripts.
