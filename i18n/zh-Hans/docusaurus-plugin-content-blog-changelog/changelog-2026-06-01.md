---
title: "文档更新 - 2026 年 6 月 1 日"
date: 2026-06-01T00:00:00.000Z
slug: /changelog-2026-06-01
source: https://manual.mikrotik.com/changelog/changelog-2026-06-01
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 6 月 1 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 6 月 1 日文档变更摘要。

## 网络管理 {#network-management}

-   **[反向代理](/docs/network-management/proxy/reverse-proxy)**：新增 `vrf` 参数，用于选择反向代理记录使用的虚拟路由转发实例。更新 `ip-address` 属性，注明现在同时支持 IPv4 和 IPv6 服务器地址（此前仅支持 IPv4）。
-   将侧边栏类别 **IP 服务** 重命名为 **网络服务**。

## 桥接与交换 {#bridging--switching}

-   **[L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading)**：从 Marvell 交换芯片能力表中移除了重复的 **98DX8525** 行。

## CLI 参考 {#cli-reference}

-   **[CLI 参考](/docs/cli-reference)**：在起始页中新增了参数类型参考。该参考记录了文档中使用的所有参数类型，包括 `address`、`enum`、`num`、`time`、`iface_enum` 和 `ipPrefix`，以便理解每个命令属性显示的类型。
-   **[CLI 参考](/docs/cli-reference)**：修复了该章节在文件夹结构调整后出现的失效交叉引用链接，包括 BGP 页面上的网桥链接。
