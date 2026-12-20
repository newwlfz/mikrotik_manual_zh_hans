---
title: "文档更新 - 2026 年 7 月 6 日"
date: 2026-07-06T00:00:00.000Z
slug: /changelog-2026-07-06
source: https://manual.mikrotik.com/changelog/changelog-2026-07-06
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 7 月 6 日"
---

2026 年 7 月 6 日文档变更摘要。

## 桥接与交换 {#bridging--switching}

-   **[Bridge](/docs/bridging-and-switching/)**：记录了 STP/MSTP `priority` 字段的有效值步进规则。Bridge 和 MSTI 优先级必须以 4096（0x1000）为步进设置——最低的 12 位被忽略——并列出完整的有效十六进制/十进制值；网桥端口和 MST-override 端口优先级必须以 16（0x10）为步进设置，现使用明确的 `0x00`–`0xf0` 值集。此外还修复了迁移过程中损坏的 `port-cost-mode` 路径开销参考表，将其渲染为包含 Long 和 Short 两列的规范可折叠表格。
-   **[Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol/)**：将相同的优先级步进和有效值细节应用于 CIST/MSTI/端口优先级说明。

## 系统 {#system}

-   **[Neighbor discovery](/docs/system-information-and-utilities/neighbor-discovery/)**：新增“LLDP neighbors”一节，说明只读菜单 `/ip/neighbor/lldp`，该菜单仅显示通过 LLDP 发现的邻居的详细 LLDP TLV（chassis ID、port ID、system name/description），并附有示例输出，同时说明 `lldpRemTable` SNMP 表不包含仅由 CDP/MNDP 发现的条目。
