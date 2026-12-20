---
title: "文档更新 - 2026 年 7 月 17 日"
date: 2026-07-17T00:00:00.000Z
slug: /changelog-2026-07-17
source: https://manual.mikrotik.com/changelog/changelog-2026-07-17
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 7 月 17 日"
---

2026 年 7 月 17 日的文档变更摘要。

## 用户指南 {#user-guides}

-   **[PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm/)**：重写了配置示例。基础示例现在将 PIM 接口模板与面向客户端接口的单独 `igmp-interface-template` 分开，以便 PIM 实例获知本地组播组成员关系。静态 RP 示例使用内置 `lo` 接口替代环回网桥，并为 R2 和 R3 添加了 IGMP 查询器配置。
-   **[IGMP Proxy](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy/)**：移除了 `quick-leave` 配置示例。

## 硬件指南 {#hardware-guides}

-   **[hAP ax 2](/hardware/hap-ax-2/) 和 [hAP ax 3](/hardware/hap-ax-3/)**：重命名了 hAP ax 页面，使页面名称与产品一致——原 `hap-ax` 页面现为 `hap-ax-3`，`hap-ax-2` 现包含 hAP ax 2 的内容。指向旧 `hap-ax` URL 的现有书签需要更新。
-   **[无线系统](/hardware/ldf-5-series/)**：为 LDF 5、SXT SA 和 SXT SQ 系列页面以及多个 LTE kit 页面添加了来自 mikrotik.com 的产品图片。
-   **[硬件指南](/hardware/)**：176 个设备页面上的 WinBox 下载链接现使用 `mt.lv/winbox` 快捷方式，默认 IP 地址 `192.168.88.1` 现带有显式的 `http://` 协议链接。
