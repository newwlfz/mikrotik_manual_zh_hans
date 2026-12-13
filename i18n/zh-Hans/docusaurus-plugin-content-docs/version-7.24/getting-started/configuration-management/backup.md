---
title: "备份"
description: "RouterOS 备份功能支持保存和恢复路由器配置（包括 MAC 地址），并可选加密或非加密存储。该功能支持将备份保存到文件并重新加载到同一设备，同时提示注意版本兼容性与敏感数据处理。"
tags:
  - 'backup'
  - 'system-configuration'
  - 'encryption'
source: https://manual.mikrotik.com/docs/7.24/getting-started/configuration-management/backup
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "备份"
translated_at: "2026-12-13T08:43:16.703Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 的备份功能可将路由器配置保存为二进制格式的文件，之后可在同一设备上重新应用。系统备份文件还包含设备的 MAC 地址，加载备份文件时这些地址会被恢复。

建议在相同版本的 RouterOS 上恢复备份。

:::danger
如果路由器上安装了 The Dude 或 User-manager，则系统备份不会包含这些服务的配置，因此需要格外注意保存这些服务的配置。如需保存配置，请使用提供的工具机制进行保存/导出。

**警告：** 系统备份包含有关设备及其配置的敏感信息；请务必考虑对备份文件进行加密，并将备份文件保存在安全的位置。
:::

## 保存备份 {#saving-a-backup}

**子菜单：** `/system/backup/save`

| 属性 | 说明 |
| :-- | :-- |
| **dont-encrypt**（*yes \| no*；默认值：**no**） | 禁用备份文件加密。请注意，自 RouterOS v6.43 起，若未提供密码，备份文件不会加密。 |
| **encryption**（*aes-sha256 \| rc4*；默认值：**aes-sha256**） | 用于加密备份文件的加密算法。请注意，`rc4` 不被视为安全的加密方法，仅为了兼容旧版 RouterOS 而提供。 |
| **name**（*string*；默认值：**[identity]-[date]-[time].backup**） | 备份文件的文件名。 |
| **password**（*string*；默认值：） *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 加密备份文件的密码。请注意，自 RouterOS v6.43 起，若未提供密码，备份文件不会加密。 |

:::danger
在早于 v6.43 的 RouterOS 版本中，如果未提供密码，则备份文件将使用当前用户的密码加密，除非使用了 *dont-encrypt* 属性或当前用户的密码为空。
:::

备份文件将出现在 `/file` 菜单下，可通过 FTP 或 Winbox 下载。

## 加载备份 {#loading-a-backup}

加载无密码备份：

```ros
[admin@MikroTik] > /system/backup/load name=auto-before-reset.backup password=""
```

| 属性 | 描述 |
| :-- | :-- |
| **name**（*string*；默认值：） | 备份文件的文件名。 |
| **password**（*string*；默认值：） *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 加密备份文件的密码。 |

## 示例 {#example}

将路由器配置保存到文件 test 并设置密码：

```ros
[admin@MikroTik] > /system/backup/save name=test password=<YOUR_PASSWORD> 
Configuration backup saved 
```

查看路由器上存储的文件：

```ros
[admin@MikroTik] > /file/print 
# NAME TYPE SIZE CREATION-TIME 
0 test.backup backup 12567 2018-09-08 21:07:50 
[admin@MikroTik] >
```

载入已保存的备份文件 test：

```ros
[admin@MikroTik] > /system/backup/load name=test 
password: <YOUR_PASSWORD> 
Restore and reboot? [y/N]: y 
Restoring system configuration 
System configuration restored, rebooting now
```

## 云备份 {#cloud-backup}

自 RouterOS v6.44 起，可以将设备的备份文件安全存储在 MikroTik 的 Cloud 服务器上。详情请参阅 [IP/Cloud](/docs/network-management/cloud) 页面。
