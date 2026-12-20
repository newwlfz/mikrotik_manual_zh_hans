---
title: "文档更新 - 2026 年 7 月 20 日"
date: 2026-07-20T00:00:00.000Z
slug: /changelog-2026-07-20
source: https://manual.mikrotik.com/changelog/changelog-2026-07-20
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 7 月 20 日"
---

2026 年 7 月 20 日的文档变更摘要。

## Site

-   **文档版本管理**：当前文档已冻结为版本 **7.24**，现在可从版本下拉列表中选择。冻结版本不纳入搜索引擎索引，并且对于在当前文档中仍然存在的页面，站内搜索不再返回来自冻结版本的重复结果。

## Authentication & AAA

-   **[证书](/docs/authentication-authorization-accounting/certificates/)**：文档中所有 `certificate` 属性现在都链接回证书存储。受影响的页面包括 [RADIUS](/docs/authentication-authorization-accounting/radius/)、[User Manager](/docs/authentication-authorization-accounting/user-manager/)、[Container 应用](/docs/containers/apps/)、[LoRa](/docs/internet-of-things/lora/general-properties/)、[MQTT](/docs/internet-of-things/mqtt/)、[Wiliot](/docs/internet-of-things/wiliot/)、[TR-069](/docs/management-tools/tr-069/)、[OpenFlow](/docs/network-management/openflow/)、[Fetch](/docs/system-information-and-utilities/fetch/)、[IPsec](/docs/virtual-private-networks/ipsec/)、[OpenVPN](/docs/virtual-private-networks/openvpn/) 和 [SSTP](/docs/virtual-private-networks/sstp/)。

## 无线 {#wireless}

-   **[WiFi](/docs/wireless/wifi/)**：明确了 Network 小节：不带 `labels` 的 `/interface/wifi/network` 条目适用于所有接口，示例现已标注为网络预设和射频预设。MLO 示例新增了 `security.passphrase` 值。
