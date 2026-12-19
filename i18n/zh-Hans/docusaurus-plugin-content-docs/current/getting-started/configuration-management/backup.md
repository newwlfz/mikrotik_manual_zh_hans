---
sidebar_key: "getting-started/configuration-management/backup"
sidebar_position: 1
title: "备份"
description: "将 RouterOS 配置保存为二进制文件，对其进行加密，之后在同一台设备上恢复。"
tags:
  - 'backup'
  - 'system-configuration'
  - 'encryption'
source: https://manual.mikrotik.com/docs/getting-started/configuration-management/backup
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:45:46.251Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "备份"
---

系统备份将整个路由器配置保存到单个二进制文件中。在执行有风险的更改之前保存备份，例如在升级或批量修改防火墙之前，并在配置出现问题时恢复。对于可能中断连接的更改，或计划撤销的更改，[安全模式](/docs/getting-started/configuration-management#work-safely-with-safe-mode)和[撤销/重做](/docs/getting-started/configuration-management#undo-and-redo-changes)是更轻量的替代方案。

备份用于在其制作设备上进行灾难恢复。备份中保存的证书私钥使用与设备硬件绑定的密钥加密，并且包含设备的 MAC 地址。在另一台设备上恢复时，证书的私钥将无法使用，设备会使用旧设备的 SSH 主机密钥，而在同型号设备上，以太网端口会采用旧设备的 MAC 地址。如果旧设备已丢失，仍可在替换设备上恢复备份，然后：

- 从导出的文件导入证书，或创建新证书；请参阅 [证书](/docs/authentication-authorization-accounting/certificates#move-the-authority-to-another-router)。
- 生成新的 SSH 主机密钥，并将其指纹提供给 SSH 客户端；请参阅 [SSH](/docs/management-tools/ssh#server-host-key)：

  ```ros
  /ip/ssh/regenerate-host-key
  ```

- 使用 `/interface/ethernet/reset-mac-address [find]` 为端口分配各自的 MAC 地址。`auto-mac=no` 的网桥会保留旧设备的 `admin-mac`。

要在旧配置仍可使用时将配置迁移到新设备，请使用 `show-sensitive` 导出并导入；参见[导出配置](/docs/getting-started/configuration-management#export-the-configuration)，该文还列出了导出内容不包含的项目，例如用户账户和证书。请单独迁移以下内容：

- 带私钥的证书：将其导出并在新设备上导入；参见[证书](/docs/authentication-authorization-accounting/certificates#move-the-authority-to-another-router)。
- SSH 主机密钥：参见 [SSH](/docs/management-tools/ssh#server-host-key)。
- 供 SSH 客户端使用的用户私钥：路由器无法导出这些私钥，因此请重新导入原始密钥文件。

:::warning
备份包含敏感参数，例如密码和密钥；参见[含敏感参数的菜单列表](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)。未设置密码保存的备份会以可读形式存储配置。请加密备份并将其保存在安全的位置。
:::

## 保存备份 {#save-a-backup}

将配置保存到备份文件：

```ros
[admin@MikroTik] > /system/backup/save name=config-before-update password=StrongPass
Configuration backup saved
```

该命令会在 [`/file`](/docs/cli-reference/file) 菜单中创建文件 `config-before-update.backup`：

```ros
[admin@MikroTik] > /file/print where name~"config-before-update"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                         TYPE    SIZE     LAST-MODIFIED      
0 config-before-update.backup  backup  35.8KiB  2026-10-16 07:15:38
```

将副本存储到路由器之外，例如通过 [WinBox 或 FTP](/docs/system-information-and-utilities/files) 下载该文件。要定期创建备份，请添加运行保存命令的 scheduler 条目；详情请参阅 [scheduler 示例](/docs/system-information-and-utilities/scheduler)。

提供 `password` 以加密备份文件。未提供密码时，备份以未加密方式存储。`encryption` 用于选择算法：默认为 `aes-sha256`，也可使用 `rc4` 以兼容较旧的 RouterOS 版本。即使提供了密码，`dont-encrypt=yes` 也会以未加密方式存储备份。

## 恢复备份 {#restore-a-backup}

将备份文件上传到设备，例如使用 [WinBox 或 FTP](/docs/system-information-and-utilities/files)。使用与 `save` 时相同的名称指定备份，不带 `.backup` 扩展名。加载备份文件并确认重启：

```ros
[admin@MikroTik] > /system/backup/load name=config-before-update password=StrongPass
Restore and reboot? [y/N]: y
Restoring system configuration
System configuration restored, rebooting now
```

路由器将以恢复后的配置重启。输入 `n` 可取消恢复。省略 `password` 时，RouterOS 会提示输入密码；对于未加密的备份，任意密码均可。

:::note
请在制作该备份时所用的同一 RouterOS 版本上恢复备份。要加载在 RouterOS v6 上制作的备份，请添加 `force-v6-to-v7-configuration-upgrade=yes`。
:::

## 备份不包含的内容 {#what-the-backup-does-not-contain}

系统备份不包含 [The Dude](/docs/management-tools/dude) 和 [User Manager](/docs/authentication-authorization-accounting/user-manager) 的数据库。两者将数据单独存储在设备上，因此请使用各自的备份机制来保存这些数据库。

## 云备份 {#cloud-backup}

在 MikroTik 云服务器上存储备份的加密副本，稍后将其下载到同一设备或替换设备。在替换设备上恢复云备份与在其他设备上恢复任何备份具有相同的限制：需重新导入证书并生成新的 SSH 主机密钥。详情请参阅 [云备份](/docs/network-management/cloud/cloud-backup)。

## 故障排查 {#troubleshoot}

- 恢复失败并提示 `failure: bad password`。密码与 `save` 时使用的密码不匹配；错误密码会在确认之后的恢复过程中报告。
- 脚本中运行 `load` 时未提供 `password` 参数，会失败并提示 `missing value(s) of argument(s) password`。请通过参数传递密码；脚本中无法使用交互式提示。
