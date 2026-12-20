---
title: "文档更新 - 2026 年 11 月 9 日"
date: 2026-11-09T00:00:00.000Z
slug: /changelog-2026-11-09
source: https://manual.mikrotik.com/changelog/changelog-2026-11-09
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 9 日"
---

2026 年 11 月 9 日的文档变更摘要。

## 无线 {#wireless}

-   **[配置 MeshPoint](/docs/wireless/wifi/configuring-meshpoint/)**：新增 IEEE 802.11s MeshPoint 模式指南：设置 Mesh ID 和 WPA3-PSK 安全性，桥接 mesh 接口和 AP 接口，并验证对等链路。该指南仅适用于 `wifi-qcom-be` 和 `wifi-mediatek`，且需在 CLI 中配置。[Wi-Fi](/docs/wireless/wifi/) 页面链接了该指南，并介绍了 `meshpoint` 模式。

## 网络管理 {#network-management}

-   **[Back To Home（远程回家）](/docs/network-management/cloud/back-to-home/)**：记录了 **Disable VPN when home** 选项：使用 **Create new** 创建隧道时，应用会保存路由器的 RouterOS 标识符；当 MikroTik 发现在本地 Wi-Fi 中找到该路由器时，会暂停隧道。该选项不适用于通过二维码或分享链接导入的隧道，且在移动数据下不会执行检查。

## 硬件 {#hardware}

-   **[TG-LR 设置指南](/hardware/tg-lr-setup-guide/)**：生成的设置指南已从 IoT 文档移至硬件部分，位于 TG-LR 产品页面旁边。
