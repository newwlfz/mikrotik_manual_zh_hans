---
sidebar_key: "getting-started"
title: "入门"
description: "入门：连接到新的 MikroTik 路由器，设置互联网访问、本地网络和 Wi-Fi，保护路由器安全，安装和升级 RouterOS，管理配置和许可证，并了解网络基础知识。"
tags:
  - 'first-time-configuration'
source: https://manual.mikrotik.com/docs/getting-started
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:46:58.961Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "入门"
---

这些页面介绍如何启用新路由器并维护基础系统。如果使用的是新的 MikroTik 路由器，请从 [首次配置](/docs/getting-started/first-time-configuration) 开始：其中说明了如何连接到路由器并登录，以及如何设置互联网访问。

| 任务 | 页面 | 菜单 |
| :-- | :-- | :-- |
| 连接新路由器，设置互联网访问、NAT 和 Wi-Fi | [首次配置](/docs/getting-started/first-time-configuration) | `/ip/dhcp-client`, `/ip/firewall/nat` |
| 在无默认配置的路由器上设置本地网络 | [手动网络设置](/docs/getting-started/manual-network-setup) | `/interface/bridge`, `/ip/dhcp-server` |
| 保护路由器免受未经授权的访问 | [保护路由器安全](/docs/getting-started/securing-your-router) | `/user`, `/ip/service` |
| 了解基础知识：分层、Ethernet、IPv4、ARP、TCP 和 IPv6 | [网络基础](/docs/getting-started/networking-fundamentals) | `/ip/address`, `/ip/arp`, `/ipv6/address` |
| 安装 RouterOS、添加软件包并升级 | [安装和升级](/docs/getting-started/installation-and-upgrade) | `/system/package` |
| 备份、导出、导入和重置配置 | [配置管理](/docs/getting-started/configuration-management) | `/system/backup`, `/export` |
| 了解 RouterOS 在 MikroTik 硬件、CHR 和 x86 上的许可方式 | [RouterOS 许可](/docs/getting-started/routeros-licensing) | `/system/license` |
| 查看各架构支持的功能 | [软件规格](/docs/getting-started/software-specifications) | |
| 将路由器从 RouterOS v6 升级到 v7 | [升级到 v7](/docs/getting-started/upgrading-to-v7) | `/system/package/update` |
| 为 MikroTik 支持创建诊断文件 | [Supout.rif](/docs/getting-started/supout-rif) | `/system/sup-output` |

<DocCardList />
