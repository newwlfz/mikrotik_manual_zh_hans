---
title: "与 MikroTik 云服务通信"
description: "本页详细介绍 MikroTik RouterOS 与云服务器和 MikroTik 服务之间的连接，列出子菜单、域名、默认状态，以及为每种连接类型禁用通信的方法。"
tags:
  - 'cloud'
  - 'backup'
source: https://manual.mikrotik.com/docs/7.24/network-management/cloud/communication-mikrotik-cloud-servers
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "与 MikroTik 云服务通信"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

下表列出了 RouterOS 可能向 MikroTik 服务器发起的全部连接信息，以及如何禁用这些连接的说明。

| 子菜单 | 域名 | 默认启用/活动 | 确保通信被禁用/不活动 |
| :-- | :-- | :-- | :-- |
| **system clock time-zone-autodetect** | cloud2.mikrotik.com | 是 | `/system/clock/set` time-zone-autodetect=no（[参见 Clock 文档](../../system-information-and-utilities/clock.md)） |
| **system backup cloud** | cloud2.mikrotik.com | 否 | 仅在执行 upload-file、download-file、remove-file 命令时才会发起通信。（[参见备份](./communication-mikrotik-cloud-servers.md#cloud-backup)） |
| **ip cloud update-time** | cloud2.mikrotik.com | 是 | `/ip/cloud/set` update-time=no（[参见更新时间](./communication-mikrotik-cloud-servers.md#update-time)） |
| **ip cloud ddns-enabled** | cloud2.mikrotik.com | 否 | `/ip/cloud/set` ddns-enabled=auto（[参见 DDNS](./communication-mikrotik-cloud-servers.md#ddns)） |
| **ip cloud back-to-home-vpn** | cloud2.mikrotik.com | 否 | `/ip/cloud/set` back-to-home-vpn=revoked-and-disabled（[参见 BTH VPN](./back-to-home.md#ip-cloud)） |
| **ip cloud back-to-home-file** | cloud2.mikrotik.com | 否 | 仅在启用或禁用“ip cloud back-to-home-file”中的文件共享时才会发起通信。（[参见文件共享](./file-share.md)） |
| **system license** | licence.mikrotik.com | 是（仅适用于 [CHRs](../../getting-started/routeros-licensing/chr.md)） | 对于 CHRs，无法通过 RouterOS 中的特定命令或设置禁用与许可证服务器的通信。（[参见 CHR 许可证](../../getting-started/routeros-licensing/chr/chr-licensing.md)） |
| **interface lte firmware-upgrade** | upgrade.mikrotik.com | 否 | 仅在执行 firmware-upgrade 命令时才会发起通信。（[参见 LTE 固件升级](../../mobile-networking/lte-5g.md#modem-firmware-upgrade-command)） |
| **interface detect-internet** | cloud.mikrotik.com | 否 | `/interface/detect-internet/set` detect-interface-list=none（[参见 Detect Internet](../../diagnostics-monitoring-and-troubleshooting/detect-internet.md)） |
| **system package update** | upgrade.mikrotik.com | 否 | 通信仅由 check-for-updates 命令和从升级服务器下载软件包的操作发起。（[参见软件包更新](../../getting-started/installation-and-upgrade/packages.md)） |
| **system swos upgrade** | upgrade.mikrotik.com | 否 | 仅在执行 upgrade 命令时才会发起通信。（[参见 SwOS 升级](../../bridging-and-switching/marvell-prestera-switch-chip-features.md#configuring-swos-using-routeros)） |
