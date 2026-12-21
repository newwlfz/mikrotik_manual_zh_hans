---
title: "文档更新 - 2026 年 8 月 24 日"
date: 2026-08-24T00:00:00.000Z
slug: /changelog-2026-08-24
source: https://manual.mikrotik.com/changelog/changelog-2026-08-24
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 8 月 24 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 8 月 24 日所做的文档变更摘要。

## 入门 {#getting-started}

-   **[升级](/docs/getting-started/installation-and-upgrade/upgrade)**：将独立的 Upgrade Server 页面并入本页面的“标准升级”章节，并将 `system/package/update` CLI 参数移入 CLI 参考。

## 硬件 {#hardware}

-   **[RouterBOARD](/docs/hardware/routerboard)**: 将 RouterBOARD 按钮和设置参数移至 CLI 参考，并改写相关说明文字（同时相应更新了 [FlashFig](/docs/management-tools/flashfig)）。

## CLI 参考 {#cli-reference}

-   **[CLI 参考](/docs/cli-reference)**: 删除了若干错误生成的占位页面（例如不适用于此处的 Bridge MSRP 子菜单），不再显示空菜单目录，并修复了由此产生的 switch 规则交叉引用失效问题。

## 用户指南 {#user-guides}

-   **[Route Distinguisher and Route Target](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target)**：更正了 Route Distinguisher 的大小说明（64-bit → 8-byte），并修复了一个格式错误的表格。
