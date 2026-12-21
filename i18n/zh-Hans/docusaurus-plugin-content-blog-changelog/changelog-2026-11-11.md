---
title: "文档更新 - 2026 年 11 月 11 日"
date: 2026-11-11T00:00:00.000Z
slug: /changelog-2026-11-11
source: https://manual.mikrotik.com/changelog/changelog-2026-11-11
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 11 月 11 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 11 日文档变更摘要。

## CLI 参考 {#cli-reference}

-   **[路由/BGP 连接](/docs/cli-reference/routing/bgp/connection)**：`remote.ttl` 未设置时默认使用 `local.ttl`，因此在默认 `local.ttl=255` 下，只有单跳对等体才能建立会话。对于多跳对等体，请将 `remote.ttl` 设置为低于对等体数据包到达时的 TTL，或不设置 `local.ttl` 以禁用最小值限制。该属性会影响 EBGP 对等体。

## 无线 {#wireless}

-   **[配置 MeshPoint](/docs/wireless/wifi/configuring-meshpoint)**：说明了信道选择。当 mesh 在多个信道上可见时，初始扫描会选择 MAC 地址最低的对等节点的信道，并且射频每 2–3 小时再次扫描。`channel.reselect-interval` 或 `channel.reselect-time` 控制后台扫描，重新选择可能会短暂中断 mesh。

## 硬件 {#hardware}

-   **[TG-LR82](/hardware/tg-lr82/)、[TG-LR92](/hardware/tg-lr92/)**：硬件规格已与产品数据保持一致，并改进了产品页面与设置指南之间的链接。
