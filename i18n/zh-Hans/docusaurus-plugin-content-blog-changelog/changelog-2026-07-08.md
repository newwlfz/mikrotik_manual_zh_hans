---
title: "文档更新 - 2026 年 7 月 8 日"
date: 2026-07-08T00:00:00.000Z
slug: /changelog-2026-07-08
source: https://manual.mikrotik.com/changelog/changelog-2026-07-08
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 7 月 8 日"
---

2026 年 7 月 8 日文档变更摘要。

## 管理工具 {#management-tools}

-   **[Console](/docs/management-tools/console/)**：将单独的“Command Line Interface”页面合并到 Console 页面，使所有 CLI/控制台内容集中在一处，并相应更新了 Scripting、Bluetooth 和 MQTT 页面中的交叉引用，同时修复了 Quick Typing 部分的一个小格式问题。

## 开发人员指南 {#developer-guides}

-   **[Scripting](/docs/developer-guides/scripting/)**：为 `print` 命令记录了 `order-by` 参数，该参数最多按三个属性对输出排序（在属性前加 `-` 表示降序），并提供了示例。

## 高可用性解决方案 {#high-availability-solutions}

-   **[VRRP](/docs/high-availability-solutions/vrrp/)**：新增 `v3-checksum-as-v2` 设置，用于控制 VRRPv3 IPv4 校验和是否包含 IPv4 伪首部。默认值（`no`）与 FRR 等基于 Linux 的实现一致；如需兼容 Cisco 及其他厂商，请将其设为 `yes`。该设置仅适用于 VRRPv3 IPv4，且同一 Virtual Router 内的所有路由器必须使用相同的值，以避免“bad checksum”错误。
