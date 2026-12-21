---
title: "文档更新 - 2026 年 10 月 21 日"
date: 2026-10-21T00:00:00.000Z
slug: /changelog-2026-10-21
source: https://manual.mikrotik.com/changelog/changelog-2026-10-21
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 10 月 21 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 10 月 21 日的文档变更摘要。

## 管理工具 {#management-tools}

-   **[CMR](/docs/management-tools/cmr)**：新增当前 CMR 版本中的控制台选项，并逐项对照 CMR 服务器的控制台进行验证：客户端与服务器一样接受 `pairing-requirement=confirm`，`auto-labels` 接受 `ssid`，`port-labels` 使用 `/` 分隔单个端口的标签、使用 `,` 分隔多个端口，且 `/cmr/device/export` 和 `/cmr/device/add` 可打印和创建设备条目。[CMR-Client](/docs/management-tools/cmr/client) 页面和 [`/cmr/client`](/docs/cli-reference/cmr/client) CLI 参考文档描述了客户端侧的 `confirm`。

## 认证和 AAA {#authentication--aaa}

-   **[Certificates](/docs/authentication-authorization-accounting/certificates)**：新增说明：证书的 ACME 更新进行期间无法删除该证书。如果 ACME 证书续订失败并停留在错误状态，`remove` 会失败并提示 `cannot remove certificate while acme update is in progress`；请重启路由器，然后再删除该证书。该说明也已添加到 7.25 和 7.24 手册中。
