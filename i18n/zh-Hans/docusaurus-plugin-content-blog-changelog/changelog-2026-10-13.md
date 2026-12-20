---
title: "文档更新 - 2026 年 10 月 13 日"
date: 2026-10-13T00:00:00.000Z
slug: /changelog-2026-10-13
source: https://manual.mikrotik.com/changelog/changelog-2026-10-13
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 13 日"
---

2026 年 10 月 13 日文档变更摘要。

## 用户指南 {#user-guides}

-   **[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering/#community-regexp-matching)**：新增“Community Regexp Matching”章节。一条 community list 条目可包含具体的 `communities` 或 `regexp`，同一个列表可同时混用两者。regexp 与每条 community 的打印形式进行匹配：标准 communities 匹配 `asn:value` 或已知的 well-known 名称，扩展 communities 匹配带类型的 `rt:`/`soo:` 形式，large communities 匹配三个十进制字段。示例根据 large communities 的管理域删除或拒绝路由。此外新增：对于不含 community 属性的路由，“any”匹配器返回 false，“subset”匹配器返回 true，因此可使用 `bgp-communities-empty`（或扩展和 large 变体）测试属性是否为空；对列表使用 `delete` 时也会删除与其 regexp 条目匹配的 communities，而 `append` 和 `set` 仅使用具体值。

## 入门 {#getting-started}

-   **[IPv6 Neighbor Discovery](/docs/getting-started/networking-fundamentals/ipv6-neighbor-discovery/)**: 接口 `all` 的 `/ipv6/nd` 条目优先级低于为特定接口配置的条目。

## 管理工具 {#management-tools}

-   **[CMR](/docs/management-tools/cmr/#run-script-permissions)**：“run-script 权限”一节将 `/system backup save`、`/system reset-configuration` 和 `/file copy` 列为被拒绝的命令。`/export` 可以正常工作并返回客户端的配置，因此 `run-script` 可收集整个设备群的配置导出；敏感值保持隐藏（`/export` 不包含这些值，`show-sensitive` 不会显示它们，而 `get` 将其显示为 `*`）。

## 硬件 {#hardware}

-   **[KNOT LR8G kit](/hardware/knot-lr8g-kit/)**、**[KNOT LR9G kit](/hardware/knot-lr9g-kit/)**：已针对 G 套件更正：GPS 模块位于 LoRa 卡上（不支持 GLONASS、BeiDou 或 Galileo），microUSB 端口仅用于连接外设，不用于供电。GNSS 配置章节现已改为 GPS 配置，并链接到 GPS 指南；BG77 AT 命令说明已替换为两项天线检查（从 LoRa 卡到 SMA 端口的 U.FL 尾纤，以及 SMA 端口上标记为 GNSS 的外部天线）。已提供 Modbus 配置指南的链接。
