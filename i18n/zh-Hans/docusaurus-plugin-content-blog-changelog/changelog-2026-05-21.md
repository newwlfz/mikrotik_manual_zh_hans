---
title: "Documentation updates - May 21, 2026"
date: 2026-05-21T00:00:00.000Z
slug: /changelog-2026-05-21
source: https://manual.mikrotik.com/changelog/changelog-2026-05-21
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 5 月 21 日文档更改摘要。

## 网桥和交换 {#bridging--switching}

-   **[网桥和交换](/docs/bridging-and-switching/)**: 恢复了整个 Bridge 主题中的插图——有关交换芯片功能、VLAN、QoS、CRS1xx/2xx 示例、二层错误配置、生成树和无线 VLAN trunk 页面的图表现已重新显示。
-   **[交换芯片功能](/docs/bridging-and-switching/switch-chip-features/)**: 修复了功能比较表的脚注，这些脚注此前无法显示。有关 RouterOS v7 中带宽限制、2048 项主机表上的 Shared VLAN Learning，以及 Switch 菜单对 VLAN 的有限支持的注释现显示在表格下方。多个内联的“Caution”/“Important”段落已转换为规范的提示块。
-   **[服务质量](/docs/bridging-and-switching/quality-of-service/)**: 修复了交换芯片 QoS 表中损坏的脚注标记，这些标记涉及 max-fill 统计信息、current-value 报告以及 98CX8410 上不可用的统计信息。
-   **[Marvell Prestera 交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features/)**: 更正了多个格式错误的提示块，使 L3 硬件卸载说明、10Gbps 端口上的 `egress-rate`/`storm-rate` 硬件限制以及交换机 ACL 修改警告能够正确显示。还改写了 VLAN 间路由和 DHCP Server 说明的措辞。

## Containers

-   **[Containers](/docs/containers/)**: Expanded the `stop-signal` description to explain that different Linux signals allow graceful shutdown, immediate termination, or application-specific actions, and tidied the `memory-max` entry.
