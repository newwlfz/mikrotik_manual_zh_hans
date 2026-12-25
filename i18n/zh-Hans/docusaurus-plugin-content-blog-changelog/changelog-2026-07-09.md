---
title: "文档更新 - 2026 年 7 月 9 日"
date: 2026-07-09T00:00:00.000Z
slug: /changelog-2026-07-09
source: https://manual.mikrotik.com/changelog/changelog-2026-07-09
captured_at: '2026-12-24T07:50:15.627Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "文档更新 - 2026 年 7 月 9 日"
---

2026 年 7 月 9 日文档变更摘要。

## 桥接与交换 {#bridging--switching}

-   **[Bridge IGMP/MLD snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)**：新增 `querier-uses-bridge-address` 网桥设置（默认 `yes`），使网桥 IGMP querier 使用网桥接口自身的 IPv4 地址作为查询数据包的源地址，而不是 `0.0.0.0`。部分组播客户端会拒绝来自 `0.0.0.0` 的查询，这可能在 snooping 条目超时时中断组播流。该设置仅适用于 IPv4（IGMP），且需同时启用 `igmp-snooping` 和 `multicast-querier`，并且网桥具有 IPv4 地址；MLD 查询始终使用网桥的 IPv6 链路本地地址。
