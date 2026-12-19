---
sidebar_key: "network-management/cloud/communication-mikrotik-cloud-servers"
sidebar_position: 3
title: "与 MikroTik 云服务通信"
description: "RouterOS 与 MikroTik 服务器建立的每一个连接：发起该连接的菜单、服务器、是否默认启用，以及如何关闭。"
tags:
  - 'cloud'
  - 'backup'
source: https://manual.mikrotik.com/docs/network-management/cloud/communication-mikrotik-cloud-servers
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "与 MikroTik 云服务通信"
---

RouterOS 仅针对下表中的服务连接 MikroTik 服务器。默认情况下，路由器在启动时会向云服务器请求时间和时区，而 Cloud Hosted Router (CHR) 会检查其许可证。其余服务仅在启用或运行相应命令后才会运行。

| 菜单 | 服务器 | 默认开启 | 如何关闭 |
| :-- | :-- | :-- | :-- |
| `/system/clock` `time-zone-autodetect` | `cloud2.mikrotik.com` | 是 | `/system/clock/set time-zone-autodetect=no`（参见[时钟](/docs/system-information-and-utilities/clock)） |
| `/ip/cloud` `update-time` | `cloud2.mikrotik.com` | 是 | `/ip/cloud/set update-time=no`（参见[时间更新](/docs/network-management/cloud/docs/network-management/cloud#time-update)） |
| `/ip/cloud` `ddns-enabled` | `cloud2.mikrotik.com` | 否 | `/ip/cloud/set ddns-enabled=auto`，同时关闭 Back To Home（远程回家）（参见[DDNS](/docs/network-management/cloud/docs/network-management/cloud#ddns)） |
| `/ip/cloud` `back-to-home-vpn` | `cloud2.mikrotik.com` 和中继服务器 | 否 | `/ip/cloud/set back-to-home-vpn=revoked-and-disabled`（参见[Back To Home](/docs/network-management/cloud/back-to-home)） |
| `/ip/cloud/back-to-home-file` | `cloud2.mikrotik.com` 和中继服务器 | 否 | 删除所有文件共享（参见[文件共享](/docs/network-management/cloud/file-share)） |
| `/system/backup/cloud` | `cloud2.mikrotik.com` | 否 | 仅对 `print`、`upload-file`、`download-file` 和 `remove-file` 命令运行（参见[云备份](/docs/network-management/cloud/cloud-backup)） |
| `/system/license` | `licence.mikrotik.com` | 仅在 CHR 上 | 在 CHR 上无法关闭（参见[CHR 授权](/docs/getting-started/routeros-licensing/chr/chr-licensing)） |
| `/interface/lte` `firmware-upgrade` | `upgrade.mikrotik.com` | 否 | 仅对 `firmware-upgrade` 命令运行（参见[LTE 固件升级](/docs/mobile-networking/lte-5g#modem-firmware-upgrade-command)） |
| `/interface/detect-internet` | `cloud.mikrotik.com` | 否 | `/interface/detect-internet/set detect-interface-list=none`（参见[检测互联网](/docs/diagnostics-monitoring-and-troubleshooting/detect-internet)） |
| `/system/package/update` | `upgrade.mikrotik.com` | 否 | 仅对 `check-for-updates` 命令和软件包下载运行（参见[软件包](/docs/getting-started/installation-and-upgrade/packages)） |
| `/system/swos` `upgrade` | `upgrade.mikrotik.com` | 否 | 仅对 `upgrade` 命令运行（参见[SwOS 升级](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#configuring-swos-using-routeros)） |

## 技术细节 {#technical-details}

路由器使用以下端口：

- `cloud2.mikrotik.com`：UDP 端口 15252 用于 DDNS，TCP 端口 15252 用于云备份。该名称会解析为多个地址，当服务器无响应时，路由器会尝试另一个地址。
- `cloud.mikrotik.com`：UDP 端口 30000 用于 Detect Internet。
