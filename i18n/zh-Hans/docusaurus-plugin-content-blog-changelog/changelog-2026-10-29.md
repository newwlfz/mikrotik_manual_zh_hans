---
title: "文档更新 - 2026 年 10 月 29 日"
date: 2026-10-29T00:00:00.000Z
slug: /changelog-2026-10-29
source: https://manual.mikrotik.com/changelog/changelog-2026-10-29
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 29 日"
---

2026 年 10 月 29 日文档更改汇总。

## 桥接与交换 {#bridging--switching}

-   **[其他交换芯片功能](/docs/bridging-and-switching/switch-chip-features/#port-isolation)**：端口隔离 `forwarding-override` 可以引用接口列表。其端口会被添加到显式列出的端口集合中，生成的集合显示在只读的 `current-forwarding-override` 中，接口列表无法排除某个端口。[`/interface/ethernet/switch/port-isolation`](/docs/cli-reference/interface/ethernet/switch/port-isolation/) 参考文档描述了其所有参数。

## 高可用性解决方案 {#high-availability-solutions}

-   **[多机箱链路聚合组](/docs/high-availability-solutions/multi-chassis-link-aggregation-group/)**：必须关闭整个交换机的 L3 hardware offloading（`/interface/ethernet/switch/set 0 l3-hw-offloading=no`）；仅在单个交换机端口上关闭是不够的。
