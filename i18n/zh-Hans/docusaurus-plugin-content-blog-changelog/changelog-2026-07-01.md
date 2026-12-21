---
title: "文档更新 - 2026 年 7 月 1 日"
date: 2026-07-01T00:00:00.000Z
slug: /changelog-2026-07-01
source: https://manual.mikrotik.com/changelog/changelog-2026-07-01
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 7 月 1 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 7 月 1 日文档变更摘要。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch)**：探针类型列表（Simple、ICMP、TCP-conn、HTTP-GET、HTTPS-GET、DNS）现已加粗以提升可读性，同时修正了若干拼写和措辞问题。CLI 参考中的每个 ICMP、TCP-conn 和 HTTP/S-GET 参数现在都直接链接到本页对应的探针类型章节。

## 网络管理 {#network-management}

-   **[Socksify](/docs/network-management/socks/socksify)**：新增指向 CLI 参考的交叉链接，并为所有 Socksify 参数补充说明和默认值——`connection-timeout`（60s）、`port`（952）、`socks5-server`（0.0.0.0，仅 IPv4）、`socks5-port`（1080）、`socks5-user` 和 `socks5-password`。`X` 标志现注明为默认设置。

## CLI 参考 {#cli-reference}

-   **[/app](/docs/cli-reference/app)**：为 Container 应用标志（`X`、`R`、`c`、`s`）和所有参数补充说明，包括 `container-command-lines`、`auto-update`、`use-https`、`network`、`network-pvid`、`network-outgoing-access`、`firewall-redirects`、`yaml` 和 `required-mounts`。
-   **[/beep](/docs/cli-reference/beep) 和 [/blink](/docs/cli-reference/blink)**：新增命令说明和参数详情——beep 的 `frequency`（Hz）和 `length`，blink 的 `duration`。注明 beep 仅在配备蜂鸣器的设备上受支持。
