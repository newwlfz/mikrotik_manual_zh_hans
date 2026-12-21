---
title: "文档更新 - 2026 年 6 月 9 日"
date: 2026-06-09T00:00:00.000Z
slug: /changelog-2026-06-09
source: https://manual.mikrotik.com/changelog/changelog-2026-06-09
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 6 月 9 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 6 月 9 日文档变更摘要。

## 硬件 {#hardware}

-   **[硬件指南](/docs/hardware)**：新增从 Confluence 导入的“硬件指南”章节，涵盖 60 GHz 产品、配件、室内无线、IoT 产品、LTE 产品、RouterBoard、交换机和无线系统，所有页面均采用统一的页面结构和认证徽章。

## 物联网 {#internet-of-things}

-   **[Bluetooth](/docs/internet-of-things/bluetooth)**：将 KNOT 和 Bluetooth 指南（通知指南、信标管理器应用、GPIO 脉冲输入）从硬件章节移至 IoT，并删除了由此产生的重复页面。

## 移动网络 {#mobile-networking}

-   **[BG77 Modem AT Commands](/docs/mobile-networking/bg77-modem-at-commands)**：将 BG77 调制解调器 AT 命令指南从 Hardware 移至 Mobile Networking 章节。

## CLI 参考 {#cli-reference}

-   **[Netwatch](/docs/cli-reference/tool/netwatch)**：为所有 netwatch 探测参数添加了说明。
-   将原本合并在一起的 MPLS 和队列 CLI 参考页面拆分为每个子菜单单独一页，并将连接跟踪参数移至[专用页面](/docs/cli-reference/ip/firewall/connection/tracking)。

## 容器 {#containers}

-   **[Container](/docs/containers)**：新增一条警告：Container 需要配置 DNS，否则 Container 不会启动。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Packet Sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)**：更正了流量生成器的 PCAPNG 信息：该格式从 RouterOS 7.21 开始支持。

## 入门 {#getting-started}

-   **[软件包](/docs/getting-started/installation-and-upgrade/packages)**：更新了软件包列表——添加了 `wifi-mediatek` 和 `wifi-qcom-be` 驱动程序软件包，并整理了架构列表和格式。还更新了架构参考名称，并修正了相关页面中的拼写错误。
