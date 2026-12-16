---
title: "备份"
description: "RouterOS 备份功能支持保存和恢复路由器配置（包括 MAC 地址），并可选加密或非加密存储。该功能支持将备份保存到文件并重新加载到同一设备，同时提示注意版本兼容性与敏感数据处理。"
tags:
  - 'backup'
  - 'system-configuration'
  - 'encryption'
source: https://manual.mikrotik.com/docs/7.25/getting-started/configuration-management/backup
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "备份"
translated_at: "2026-12-16T06:00:35.220Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

RouterOS 的备份功能可将路由器配置保存为二进制格式的文件，之后可在同一设备上重新应用。系统备份文件还包含设备的 MAC 地址，加载备份文件时这些地址会被恢复。

应在相同版本的 RouterOS 上恢复备份。

如果路由器上安装了 The Dude 或 User-manager，系统备份不包含这些服务的配置。使用工具提供的机制保存并导出这些服务的配置。

:::warning
系统备份包含有关设备及其配置的[敏感信息](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)；请始终考虑加密备份文件，并将备份文件存放在安全位置。
:::

## 保存备份 {#saving-a-backup}

通过运行 `/system/backup/save` 命令生成备份文件。参数说明请参阅 [CLI 参考](/docs/cli-reference/system/backup/save)。

生成的备份文件位于 [`/file`](/docs/cli-reference/file) 菜单中，可通过 FTP 或其他管理工具下载。

:::danger
在 v6.43 之前的 RouterOS 版本中，未提供密码时，备份文件将使用当前用户的密码加密，除非使用 *dont-encrypt* 属性，或当前用户的密码为空。
:::

## 加载备份 {#loading-a-backup}

通过执行 `/system/backup/load` 命令加载备份文件。参数说明请参阅 [CLI 参考](/docs/cli-reference/system/backup/load)。

## 示例 {#example}

将路由器的配置保存到文件 test 并使用密码：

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

您可将设备的备份文件安全地存储在 MikroTik 云服务器上。详情请参阅 [云备份](/docs/network-management/cloud/cloud-backup)。
