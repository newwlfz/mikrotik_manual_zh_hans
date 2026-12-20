---
title: "文档更新 - 2026 年 10 月 23 日"
date: 2026-10-23T00:00:00.000Z
slug: /changelog-2026-10-23
source: https://manual.mikrotik.com/changelog/changelog-2026-10-23
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 23 日"
---

2026 年 10 月 23 日文档变更摘要。

## Authentication & AAA

-   **[Certificates](/docs/authentication-authorization-accounting/certificates/)**、**[User](/docs/authentication-authorization-accounting/user/)**：使用弱 RSA 公开指数（7 或更低）的证书和 SSH 密钥仍可继续使用，但在 `/certificate/print`、`/user/ssh-keys` 和 `/user/ssh-keys/private` 的输出中会以注释 `key uses insecure RSA public exponent!` 标记。请将其替换为更强的密钥。同时已添加到 7.25 手册。

## 管理工具 {#management-tools}

-   **[SSH](/docs/management-tools/ssh/)**：公开指数较弱的 RSA 主机密钥会自动重新生成，并记录该事件（`host key uses insecure RSA public exponent! Host key will be regenerated!`）。重新生成后，固定了旧密钥的客户端会报告指纹不匹配。该内容也已添加至 7.25 手册。
