---
title: "文档更新 - 2026 年 6 月 18 日"
date: 2026-06-18T00:00:00.000Z
slug: /changelog-2026-06-18
source: https://manual.mikrotik.com/changelog/changelog-2026-06-18
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 6 月 18 日"
---

2026 年 6 月 18 日文档变更摘要

## 入门 {#getting-started}

-   **[首次配置](/docs/getting-started/first-time-configuration/)**：大幅精简了该指南。将 WAN/互联网部分整合到带有 CLI 和 WinBox 选项卡式示例的章节中，明确了运行默认配置时 NAT 与网桥行为的区别，合并了验证步骤，并修正了若干命令错误。无线部分精简至基础内容，并附上指向“无线”章节的链接，删除了重复的 CLI 部分，修复了步骤编号错误以及步骤 4 的格式问题（现已改为合适的标题）。同时重新排列了“入门”侧边栏，使其符合新用户的操作流程。
-   **[手动网络设置](/docs/getting-started/manual-network-setup/)**：新增页面。将手动（无默认配置）设置流程从“首次配置”指南中拆分出来，单独成页。
-   **[保护路由器安全](/docs/getting-started/securing-your-router/)**：将去重后的安全和防火墙内容从“首次配置”指南移至此专用页面。

## 桥接与交换 {#bridging--switching}

-   **[SwOS Troubleshooting](/docs/bridging-and-switching/swos/troubleshooting/)**：清理了页面，移除了冗余的“Applies To”和“See Also”章节以及失效的外部 Confluence 交叉引用，并简化了固件下载链接。[CSS106](/docs/bridging-and-switching/swos/css106/) 和 [CSS610](/docs/bridging-and-switching/swos/css610/) 页面已更新为链接到内部 Neighbor Discovery 文档，而非旧的外部帮助站点。
