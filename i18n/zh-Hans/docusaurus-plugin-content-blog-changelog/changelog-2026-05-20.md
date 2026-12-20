---
title: "文档更新 - 2026 年 5 月 20 日"
date: 2026-05-20T00:00:00.000Z
slug: /changelog-2026-05-20
source: https://manual.mikrotik.com/changelog/changelog-2026-05-20
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "文档更新 - 2026 年 5 月 20 日"
---

2026 年 5 月 20 日文档变更摘要。

## 入门 {#getting-started}

-   **[RouterOS 许可](/docs/getting-started/routeros-licensing/)**：重组了许可文档。x86 许可内容已合并到一个[单独的 x86 许可页面](/docs/getting-started/routeros-licensing/x86/)，而不再作为单独的子页面，同时重新整理了随附的截图。

## 容器 {#containers}

-   **[Containers](/docs/containers/)**：已记录通过 `devices=serial0:""` 将串行终端传递到 Container，并注明必须先释放 `/system/console` 下的 RouterOS 串行控制台。

## 无线 {#wireless}

-   **[Nv2](/docs/wireless/abgn/nv2/)**：移除冗余子标题，将协议概述重组为连贯的正文，并整理了同步和配置示例部分。
-   **[频谱扫描](/docs/wireless/abgn/spectral-scan/)**：修正了 `range` 选项列表的格式，并将不受支持的芯片组提示从 danger 降级为 warning 提示。
