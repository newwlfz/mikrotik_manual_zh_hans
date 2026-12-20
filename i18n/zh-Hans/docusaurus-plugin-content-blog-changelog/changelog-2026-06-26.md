---
title: "文档更新 - 2026 年 6 月 26 日"
date: 2026-06-26T00:00:00.000Z
slug: /changelog-2026-06-26
source: https://manual.mikrotik.com/changelog/changelog-2026-06-26
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 6 月 26 日"
---

2026 年 6 月 26 日文档变更摘要。

## 移动网络 {#mobile-networking}

-   **[LTE/5G 接口](/docs/mobile-networking/lte-5g/)**：新增 `show-capabilities` 命令文档，用于显示调制解调器的功能，例如支持的频段、RAT 模式、APN 数量限制和 passthrough 支持。
-   **[LTE/5G 接口](/docs/mobile-networking/lte-5g/)**：明确 `network-mode` 参数在 5G NSA 下需同时选择 `lte` 和 `5g`；仅选择 `5g` 时只会连接到 5G SA。
-   **[LTE/5G 接口](/docs/mobile-networking/lte-5g/)**：重写监控章节，更新 `/interface/lte/monitor` 输出示例，展示小区级数据和调制解调器元数据。
