---
title: "文档更新 - 2026 年 6 月 19 日"
date: 2026-06-19T00:00:00.000Z
slug: /changelog-2026-06-19
source: https://manual.mikrotik.com/changelog/changelog-2026-06-19
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 6 月 19 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 6 月 19 日的文档变更摘要。

## 管理工具 {#management-tools}

-   **[WebFig](/docs/management-tools/webfig#enable-https)**：重构了“启用 HTTPS”章节，使其围绕仅在 LAN 中使用的场景展开。现在该章节先介绍自签名证书（当通过路由器的私有 LAN IP 访问路由器时的默认方式，因为公共 CA 无法为私有地址签发证书），并说明如何通过信任路由器的根 CA 来消除浏览器警告。Let's Encrypt/ACME 路径现在被明确限定为适用于通过真实公网域名访问的路由器的选项，并说明了私有 IP、名称匹配和 split-DNS 方面的注意事项，以及无需 WAN 端口的 DNS-01 验证方式。

## 认证与 AAA {#authentication--aaa}

-   **[Certificates](/docs/authentication-authorization-accounting/certificates#acme-client)**：整理了 Let's Encrypt/ACME、CRL 和 Settings 章节。命令和参数引用（`a` 标志、`crl-use`、`crl-download`、`/certificate/settings`）现在格式化为行内代码，而不再使用损坏的斜体或引号标记；IP Cloud DNS-01 的说明句子已澄清，并添加了指向 IP Cloud DDNS 页面的链接；第一个 `add-acme` 示例使用了具体的域名。

## 入门 {#getting-started}

-   **[首次配置](/docs/getting-started/first-time-configuration)**：新增无线设置视频，现以标准 `<video>` 播放器嵌入，视频片段来自 `static/videos/`。
