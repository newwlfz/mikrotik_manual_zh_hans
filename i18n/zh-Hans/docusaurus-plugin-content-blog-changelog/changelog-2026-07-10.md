---
title: "文档更新 - 2026 年 7 月 10 日"
date: 2026-07-10T00:00:00.000Z
slug: /changelog-2026-07-10
source: https://manual.mikrotik.com/changelog/changelog-2026-07-10
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 7 月 10 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 7 月 10 日文档变更摘要。

## 桥接与交换 {#bridging--switching}

-   **[Bridge](/docs/bridging-and-switching)**：将桥接硬件卸载支持表重构为按芯片类别分组的独立表格，便于阅读，并统一了交换芯片名称的写法（例如 `QCA-8337` → `QCA8337`）。
-   **[Switch chip features](/docs/bridging-and-switching/switch-chip-features)**：对交换芯片功能表进行了转置和简化。

## 认证与 AAA {#authentication--aaa}

-   **[Dot1x](/docs/authentication-authorization-accounting/dot1x)**：将 `reauth-timeout` 属性重命名为 `reauth-period`，以与 RouterOS 保持一致。
