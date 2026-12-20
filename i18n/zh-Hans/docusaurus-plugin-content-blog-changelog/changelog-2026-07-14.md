---
title: "文档更新 - 2026 年 7 月 14 日"
date: 2026-07-14T00:00:00.000Z
slug: /changelog-2026-07-14
source: https://manual.mikrotik.com/changelog/changelog-2026-07-14
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "文档更新 - 2026 年 7 月 14 日"
---

2026 年 7 月 14 日文档变更摘要。

## 桥接与交换 {#bridging--switching}

-   **[L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading/)**：补充了硬件卸载 VRF 支持的文档。新增的“硬件卸载 VRF”一节列出了支持该功能的交换芯片（98DX8xxx、98DX4xxx、98DX325x、98CX8410、98DX7xxx）和不支持的芯片（98DX3xxx、98DX2xxx）、各芯片的 VRF 表上限（512 或 1024）、接口关联规则，以及通过 `/interface/ethernet/switch/rule` 中的 `new-vrf` 选项为入口流量分配 VRF。Marvell Prestera 交换芯片功能页面新增了相应的 VRF 条目。
-   **[网桥](/docs/bridging-and-switching/)**：新增“DHCP Snooping 绑定表”一节，介绍基于 `/interface/bridge/host` 构建的 DHCPv4 Snooping 绑定数据库，包括 `dhcpv4-status`、`dhcpv4-ip`、`dhcpv4-server-id` 和 `dhcpv4-expires-after` 字段，VLAN 过滤下的 MAC–VLAN 标识，以及 WinBox/控制台截图。

## 容器 {#containers}

-   **[Containers](/docs/containers/)**：统一了属性表中类型/默认值的格式，修复了编号列表缩进显示错误的问题，并修正了少量语法问题。
