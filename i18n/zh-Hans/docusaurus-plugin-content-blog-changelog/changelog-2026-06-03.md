---
title: "文档更新 - 2026 年 6 月 3 日"
date: 2026-06-03T00:00:00.000Z
slug: /changelog-2026-06-03
source: https://manual.mikrotik.com/changelog/changelog-2026-06-03
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 6 月 3 日"
---

更新于 2026 年 6 月 3 日的文档变更摘要。

## Authentication & AAA

-   **[证书](/docs/authentication-authorization-accounting/certificates/)**：更新了 ACME 示例，使 Let's Encrypt 证书生成在省略 `directory-url` 时使用默认目录 URL。
-   **[证书](/docs/authentication-authorization-accounting/certificates/)**：为 `trust-store` 和 `builtin-trust-store` 证书设置新增了受支持的值 `wiliot` 和 `logging`。

## 开发者指南 {#developer-guides}

-   **[REST API](/docs/developer-guides/rest-api/)**：阐明了通过 `www` 和 `www-ssl` 服务进行 HTTP 和 HTTPS 访问的方式，并添加了指向 IP Service 和 Certificate 文档的链接。

## 移动网络 {#mobile-networking}

-   **[LTE/5G](/docs/mobile-networking/lte-5g/)**：新增离线 FOTA/DFOTA 调制解调器固件升级指南，包括针对本地文件和 HTTP URL 的 `firmware-file` 示例、调制解调器兼容性表以及安全警告。

## 网络管理 {#network-management}

-   **[DNS](/docs/network-management/dns/)**：新增 DNS over HTTPS 说明，涉及使用内置证书颁发机构存储以及在 ARM64、x86 和 CHR 设备上进行 HTTP/2 协商。
