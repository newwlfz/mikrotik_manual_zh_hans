---
title: "文档更新 - 2026 年 6 月 17 日"
date: 2026-06-17T00:00:00.000Z
slug: /changelog-2026-06-17
source: https://manual.mikrotik.com/changelog/changelog-2026-06-17
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 6 月 17 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 6 月 17 日文档变更摘要。

## 认证和 AAA {#authentication--aaa}

-   **[证书](/docs/authentication-authorization-accounting/certificates#revoke-a-certificate-and-check-revocation)**：新增了专门的 CRL（证书吊销列表）章节，说明 RouterOS 如何根据 CRL 验证证书。介绍了如何启用 `crl-use=yes` 和 `crl-download=yes`，以及如何通过 URL 手动添加 CRL，或从证书的 CRL Distribution Point 动态添加 CRL。包含 `/certificate/crl` 菜单的属性表（`akid`、`cert`、`dynamic`、`expired`、`fingerprint`、`last-update`、`next-update`、`num`、`removed`、`signature`、`url`）。

## 管理工具 {#management-tools}

-   **[WebFig](/docs/management-tools/webfig)**：重写并更新了 WebFig 页面，措辞更清晰，并使用了全新截图。修订了 HTTPS 设置步骤，改用终端实体证书和 `www-ssl` 服务；整理了终端部分；重构了 **Design Skin** 部分，对各项操作（隐藏菜单/子菜单/标签页、重命名、备注、只读、标志）给出了更清晰的说明，并补充了数字区间（`1..10`）和前缀（`station$`）字段限制的示例。
