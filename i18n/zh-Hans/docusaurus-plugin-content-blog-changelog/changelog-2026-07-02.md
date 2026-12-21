---
title: "文档更新 - 2026 年 7 月 2 日"
date: 2026-07-02T00:00:00.000Z
slug: /changelog-2026-07-02
source: https://manual.mikrotik.com/changelog/changelog-2026-07-02
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 7 月 2 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 7 月 2 日的文档变更摘要。

## 认证和 AAA {#authentication--aaa}

-   **[Certificates](/docs/authentication-authorization-accounting/certificates)**：新增“Manual ACME renewal”章节，记录 `/certificate/acme-renew` 命令及用法示例。同时说明 PKCS12 导出使用 AES 加密，PKCS12 导入同时支持 AES 和 3DES 解密。

## 系统 {#system}

-   **[Wake on LAN](/docs/system-information-and-utilities/wake-on-lan)**：重构了该页面——属性表已替换为指向 CLI 参考的链接，措辞更加简洁，并新增了一张 Wake on LAN 工具的 WinBox 截图。`interface` 和 `mac` 参数现已在 CLI 参考中说明。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Ping](/docs/diagnostics-monitoring-and-troubleshooting/ping)**：新增了指向 CLI 参考的交叉链接，其中每个 ping 参数现在都有说明——`address`、`interval`、`size`、`ttl`、`dscp`、`do-not-fragment`、`src-address`、`arp-ping`、`count`、`interface` 和 `vrf`，以及所有只读结果字段，例如 `packet-loss`、`min-rtt`、`avg-rtt` 和 `max-rtt`。
