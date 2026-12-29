---
sidebar_key: "getting-started"
title: "入门"
description: "入门：连接到新的 MikroTik 路由器，设置互联网访问、本地网络和 Wi-Fi，保护路由器安全，安装和升级 RouterOS，管理配置和许可证，并了解网络基础知识。"
tags:
  - 'first-time-configuration'
source: https://manual.mikrotik.com/docs/getting-started
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "入门"
---

这些页面介绍如何启用新路由器并维护基础系统。如果使用的是新的 MikroTik 路由器，请从 [首次配置](./getting-started/first-time-configuration.md) 开始：其中说明了如何连接到路由器并登录，以及如何设置互联网访问。

| Task | Page | Menu |
| :-- | :-- | :-- |
| 连接新路由器，设置互联网访问、NAT 和 Wi-Fi | [首次配置](./getting-started/first-time-configuration.md) | `/ip/dhcp-client`, `/ip/firewall/nat` |
| 在无默认配置的路由器上设置本地网络 | [手动网络设置（无默认配置）](./getting-started/manual-network-setup.md) | `/interface/bridge`, `/ip/dhcp-server` |
| 保护路由器免受未授权访问 | [保护路由器安全](./getting-started/securing-your-router.md) | `/user`, `/ip/service` |
| 学习基础知识：分层、以太网、IPv4、ARP、TCP 和 IPv6 | [网络基础](./getting-started/networking-fundamentals.md) | `/ip/address`, `/ip/arp`, `/ipv6/address` |
| 安装 RouterOS、添加软件包并升级 | [安装和升级](./getting-started/installation-and-upgrade.md) | `/system/package` |
| 备份、导出、导入和重置配置 | [配置管理](./getting-started/configuration-management.md) | `/system/backup`, `/export` |
| 了解 RouterOS 在 MikroTik 硬件、CHR 和 x86 上的许可方式 | [RouterOS 许可证](./getting-started/routeros-licensing.md) | `/system/license` |
| 查看每种架构支持的功能 | [软件规格](./getting-started/software-specifications.md) | |
| 将路由器从 RouterOS v6 升级到 v7 | [升级到 v7](./getting-started/upgrading-to-v7.md) | `/system/package/update` |
| 了解互联网缓慢或中断的原因 | [互联网缓慢或中断](/docs/diagnostics-monitoring-and-troubleshooting/internet-slow-or-down) | `/ping`, `/tool/torch` |
| 为 MikroTik 支持创建诊断文件 | [Supout.rif](./getting-started/supout-rif.md) | `/system/sup-output` |

<DocCardList />
