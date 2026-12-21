---
sidebar_key: "management-tools"
title: "管理工具"
description: "管理工具文档提供对 RouterOS 管理接口和实用工具的访问，包括 WinBox、WebFig、SSH、RoMON、Dude、Quick Set、FlashFig、品牌定制选项，以及用于设备管理和定制的移动应用。"
tags:
  - 'management'
  - 'ssh'
  - 'winbox'
source: https://manual.mikrotik.com/docs/management-tools
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "管理工具"
---

本节介绍用于访问、配置和管理 RouterOS 设备的接口和实用程序：

- 图形界面：
  - [WebFig](./management-tools/webfig.md)：通过 Web 浏览器配置和监控路由器，也支持通过 HTTPS 进行。
  - [WinBox](./management-tools/winbox.md)：适用于 Windows、Linux 和 macOS 的 WinBox v4 应用程序。
  - [WinBox v3（旧版）](./management-tools/winbox-legacy.md)：旧版 Windows WinBox 应用程序，可通过 Wine 在 Linux 和 macOS 上运行。
  - [MikroTik 移动应用](./management-tools/mikrotik-mobile-app.md)：通过 Android 或 iOS 设备设置和配置路由器。
- 命令行：
  - [控制台](./management-tools/console.md)：RouterOS 命令行及其菜单层级、命令、输入模式和按键。
  - [串行控制台](./management-tools/serial-console.md)：通过串行端口访问设备，以及 null-modem 线缆的接线方式。
  - [SSH](./management-tools/ssh.md)：RouterOS 的 SSH 服务器和客户端、密钥和身份验证。
- 初始设置和批量配置：
  - [快速设置](./management-tools/quick-set.md)：在 WinBox 中通过少量设置完成家用路由器的设置。
  - [FlashFig](./management-tools/flashfig.md)：从 Windows 计算机向多台新设备应用配置，每台只需几秒钟。
- 无需 IP 配置的访问：
  - [RoMON](./management-tools/romon.md)：路由器之间的 MAC 层管理覆盖网络。
  - [MAC 服务器](./management-tools/mac-server.md)：使用 MAC Telnet 和 MAC WinBox 通过 MAC 地址访问路由器。
- 集中管理：
  - [TR-069](./management-tools/tr-069.md)：通过 TR-069（CWMP）自动配置服务器管理设备。
  - [CMR](./management-tools/cmr.md)：监控、更新 RouterOS 设备群并接收其告警。
    - [CMR-Client](./management-tools/cmr/client.md)：连接到 CMR 服务器的设备端组件。
  - [Dude](./management-tools/dude.md)：旧版网络监控服务器和客户端。
- [品牌定制](./management-tools/branding.md)：使用品牌包自定义默认配置、徽标和 WebFig 页面。

<DocCardList />
