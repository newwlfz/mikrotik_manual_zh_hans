---
title: "文档更新 - 2026 年 10 月 14 日"
date: 2026-10-14T00:00:00.000Z
slug: /changelog-2026-10-14
source: https://manual.mikrotik.com/changelog/changelog-2026-10-14
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 10 月 14 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 10 月 14 日文档变更摘要。

## 系统 {#system}

-   **[Device mode](/docs/system-information-and-utilities/device-mode)**：已在 RouterOS 7.26beta1 上重写并测试。所有示例和输出均已更新，并验证了以下机制：通过 reset 或 mode 按钮或断电重启进行确认（常规重启不会确认）、模式替换与按功能更新、`print config` 仅显示非默认设置、更新尝试计数器及其重置窗口（`activation-timeout`），以及为已禁用功能创建的配置处于未激活状态。

## CLI 参考 {#cli-reference}

-   **[`/system/device-mode`](/docs/cli-reference/system/device-mode)**，**[`/system/device-mode/update`](/docs/cli-reference/system/device-mode/update)**：已补充菜单简介和所有参数说明，包括每个功能开关控制哪些工具和菜单（`bandwidth-test` 下的 `speed-test`、`traffic-gen` 下的 `ping-speed`）以及尝试计数器的重置窗口。

## 管理工具 {#management-tools}

-   **[WinBox](/docs/management-tools/winbox)**: Resources 区域中的部分字段可交互：点击字段会打开配置界面中的相关部分。
