---
title: "文档更新 - 2026 年 9 月 22 日"
date: 2026-09-22T00:00:00.000Z
slug: /changelog-2026-09-22
source: https://manual.mikrotik.com/changelog/changelog-2026-09-22
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 9 月 22 日"
---

2026 年 9 月 22 日文档变更摘要。

## 容器 {#containers}

-   **[应用](/docs/containers/apps/#yaml-reference)**：新增 YAML 字段参考，用于编写自定义应用。涵盖应用级和服务级字段、健康检查、运行时占位符、卷、密钥、配置和网络，每项均附示例。此外还修正了拼写错误和示例格式。
-   **[应用](/docs/containers/apps/#custom-app-store)**：新增自定义应用商店章节：在路由器可访问的服务器上托管一份应用定义的 YAML 列表，并附包含两个应用的示例。

## 桥接与交换 {#bridging--switching}

-   **[桥接与交换](/docs/bridging-and-switching/#create-edge-ports-and-enable-bpdu-guard)**：将边缘端口和 BPDU Guard 示例合并为一个。新示例展示了端口收到 BPDU 时的日志条目和端口非活动标志，以及如何重新启用该端口。删除了使用交换机 ACL 规则丢弃 BPDU 的章节。
