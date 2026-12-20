---
title: "文档更新 - 2026 年 11 月 3 日"
date: 2026-11-03T00:00:00.000Z
slug: /changelog-2026-11-03
source: https://manual.mikrotik.com/changelog/changelog-2026-11-03
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 3 日"
---

2026 年 11 月 3 日的文档变更摘要。

## 无线 {#wireless}

-   **[配置 EasyMesh](/docs/wireless/wifi/configuring-easymesh/)**：Wi-Fi EasyMesh 的新指南，EasyMesh 是 Wi-Fi Alliance 的多 AP 网络标准，在 `wifi-qcom` 和 `wifi-qcom-ac` 的 CLI 中可用。指南介绍了 controller、agent 和 controller-and-agent 角色以及 fronthaul 和 backhaul 网络，然后逐步说明 controller 和 agent 配置、通过有线 backhaul 入网或使用 WPS 按钮通过无线 backhaul 入网、`topology`、`bss` 和 `sta` 状态表，以及故障排查。[Wi-Fi](/docs/wireless/wifi/#wifi-easymesh) 页面链接了该指南，并将 `easymesh` 列为 `manager` 值。

## 桥接与交换 {#bridging--switching}

-   **[网桥和交换](/docs/bridging-and-switching/#arp-inspection-and-ip-source-guard)**：IP Source Guard 会在非信任端口上阻止 MAC Telnet、MAC WinBox 和 MAC ping，因为这些数据包的源地址为 `0.0.0.0`，不匹配任何 DHCP snooping 绑定。新增的警告和 `ip-source-guard` 描述中已说明这一点，[MAC server](/docs/management-tools/mac-server/) 页面也有相关说明。
-   **[L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading/#crs3xx-switch-98dx3xxx-and-98dx2xxx-series)**：CRS3xx 98DX3xxx 和 98DX2xxx 章节将 VRRP 卸载列为这些交换芯片不支持的功能，现以警告形式显示。

## 容器 {#containers}

-   **[Apps](/docs/containers/apps/)**：`auto-update` 的描述指出，自动更新在设备重启时触发。
