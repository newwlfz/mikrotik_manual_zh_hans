---
title: "入门"
description: "入门部分提供 RouterOS 初始设置的基本说明，包括连接方式、管理界面访问以及使 MikroTik 路由器投入使用的基础安全任务。"
tags:
  - 'first-time-configuration'
source: https://manual.mikrotik.com/docs/7.24/getting-started
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "开始使用"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

入门指南涵盖 RouterOS 的初始设置、配置管理、安装、许可、升级、备份以及首次安全任务。使用本节内容可将路由器投入运行，并维护基础系统。

## 快速开始：连接到路由器 {#quickstart-connect-to-your-router}

如果刚拆封 MikroTik 设备，并希望访问其管理界面：

1. 用以太网线将计算机连接到路由器上**除** `ether1` 之外的任意端口。
2. 接通电源。等待约一分钟，让设备完成启动。
3. 可通过以下任一方式访问管理界面：
   - 在浏览器中访问 **`http://192.168.88.1`**（WebFig）
   - **[WinBox](https://mikrotik.com/download)**：适用于 Windows、macOS 和 Linux 的桌面图形界面
   - **MikroTik 移动应用**（iOS / Android）
4. 以用户 **`admin`** 身份登录。设备专用密码印在**路由器上的贴纸**上（设备包装盒上也有）。

已登录。当您准备实际配置互联网访问、Wi-Fi、防火墙规则等内容时，请参阅完整的[首次配置](./getting-started/first-time-configuration.md)指南。

<DocCardList />
