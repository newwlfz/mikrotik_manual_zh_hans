---
title: "Communication with MikroTik Cloud Services"
description: 'Every connection RouterOS makes to MikroTik servers: the menu that starts it, the server, whether it runs by default, and how to turn it off.'
tags:
  - 'cloud'
  - 'backup'
source: https://manual.mikrotik.com/docs/7.25/network-management/cloud/communication-mikrotik-cloud-servers
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T07:12:59.075Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 仅针对下表中的服务连接 MikroTik 服务器。默认情况下，路由器在启动时会向云服务器请求时间和时区，而 Cloud Hosted Router (CHR) 会检查其许可证。其余服务仅在启用或运行相应命令后才会运行。

| 菜单 | 服务器 | 默认开启 | 如何关闭 |
| :-- | :-- | :-- | :-- |
| `/system/clock` `time-zone-autodetect` | `cloud2.mikrotik.com` | 是 | `/system/clock/set time-zone-autodetect=no`（参见[时钟](/docs/system-information-and-utilities/clock)） |
| `/ip/cloud` `update-time` | `cloud2.mikrotik.com` | 是 | `/ip/cloud/set update-time=no`（参见[时间更新](/docs/network-management#time-update)） |
| `/ip/cloud` `ddns-enabled` | `cloud2.mikrotik.com` | 否 | `/ip/cloud/set ddns-enabled=auto`，同时关闭 Back To Home（远程回家）（参见[DDNS](/docs/network-management#ddns)） |
| `/ip/cloud` `back-to-home-vpn` | `cloud2.mikrotik.com` 和中继服务器 | 否 | `/ip/cloud/set back-to-home-vpn=revoked-and-disabled`（参见[Back To Home](/docs/network-management/cloud/back-to-home)） |
| `/ip/cloud/back-to-home-file` | `cloud2.mikrotik.com` 和中继服务器 | 否 | 删除所有文件共享（参见[文件共享](/docs/network-management/cloud/file-share)） |
| `/system/backup/cloud` | `cloud2.mikrotik.com` | 否 | 仅对 `print`、`upload-file`、`download-file` 和 `remove-file` 命令运行（参见[云备份](/docs/network-management/cloud/cloud-backup)） |
| `/system/license` | `licence.mikrotik.com` | 仅在 CHR 上 | 在 CHR 上无法关闭（参见[CHR 授权](/docs/getting-started/routeros-licensing/chr/chr-licensing)） |
| `/interface/lte` `firmware-upgrade` | `upgrade.mikrotik.com` | 否 | 仅对 `firmware-upgrade` 命令运行（参见[LTE 固件升级](/docs/mobile-networking/lte-5g#modem-firmware-upgrade-command)） |
| `/interface/detect-internet` | `cloud.mikrotik.com` | 否 | `/interface/detect-internet/set detect-interface-list=none`（参见[检测互联网](/docs/diagnostics-monitoring-and-troubleshooting/detect-internet)） |
| `/system/package/update` | `upgrade.mikrotik.com` | 否 | 仅对 `check-for-updates` 命令和软件包下载运行（参见[软件包](/docs/getting-started/installation-and-upgrade/packages)） |
| `/system/swos` `upgrade` | `upgrade.mikrotik.com` | 否 | 仅对 `upgrade` 命令运行（参见[SwOS 升级](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#configuring-swos-using-routeros)） |

## 技术细节 {#technical-details}

The router uses the following ports:

- `cloud2.mikrotik.com`: UDP port 15252 for DDNS and TCP port 15252 for cloud backup. The name resolves to more than one address, and the router tries another one when a server does not answer.
- `cloud.mikrotik.com`: UDP port 30000 for Detect Internet.
