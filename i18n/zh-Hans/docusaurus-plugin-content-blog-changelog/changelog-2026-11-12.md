---
title: "文档更新 - 2026年11月12日"
date: 2026-11-12T00:00:00.000Z
slug: /changelog-2026-11-12
source: https://manual.mikrotik.com/changelog/changelog-2026-11-12
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026年11月12日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 12 日的文档变更摘要。

## 防火墙和 QoS {#firewall--qos}

-   **[数据包流](/docs/firewall-and-quality-of-service/packet-flow-in-routeros)**：替换了数据包流示意图，并重写了描述该图的各个章节：总体示意图、网桥、路由和 MPLS 的详细部分、各链中的功能，以及 VRF 流量经过的链。
-   **[RAW](/docs/firewall-and-quality-of-service/firewall/raw)**：全面修订了该页面。内容现涵盖在连接跟踪之前丢弃不需要的流量、使用 `action=notrack` 排除流量（包括单一服务示例）、将规则分组到链中、IPv6 表，以及 RAW 与 filter 的区别。所有规则属性和 action 列表均在 CLI 参考中说明。

## 桥接与交换 {#bridging--switching}

-   **[交换芯片功能](/docs/bridging-and-switching/switch-chip-features)、[QoS](/docs/bridging-and-switching/quality-of-service)、[Marvell Prestera](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)**：记录了 Prestera 到 CPU 的 QoS：流量类别、TO\_CPU switch-cpu 队列，以及将匹配流量发送到 CPU 的 `traffic-class=7` ACL 路由。同时也说明了交换机规则属性。
