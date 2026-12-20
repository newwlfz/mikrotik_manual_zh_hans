---
title: "文档更新 - 2026 年 5 月 27 日"
date: 2026-05-27T00:00:00.000Z
slug: /changelog-2026-05-27
source: https://manual.mikrotik.com/changelog/changelog-2026-05-27
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 5 月 27 日"
---

2026 年 5 月 27 日的文档变更摘要。

## 扩展功能 {#extended-features}

-   **[Container 应用](/docs/containers/apps/)**：新增 `network-outgoing-access` 参数，用于控制 Container 应用是否具有出站网络访问权限。设置为 `no` 时，系统会自动创建一条 Mangle drop 规则，阻止该特定 Container 的出站流量。

## 入门 {#getting-started}

-   **[Backup](/docs/getting-started/configuration-management/backup/)**：明确了引言描述——备份功能将路由器配置保存为二进制文件（此前被描述为“克隆”），使措辞更准确。
