---
title: "Documentation updates - November 6, 2026"
date: 2026-11-06T00:00:00.000Z
slug: /changelog-2026-11-06
source: https://manual.mikrotik.com/changelog/changelog-2026-11-06
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 6 日文档变更摘要。

## Authentication & AAA

-   **[证书](/docs/authentication-authorization-accounting/certificates/)**：可以使用 `pem` 参数直接粘贴证书或私钥，而不必从文件导入。`/certificate/add` 仅接受未加密的私钥，而 `/certificate/import` 在提供 `passphrase` 时也接受加密的密钥。CLI 参考文档已描述该新参数。

## 桥接与交换 {#bridging--switching}

-   **[VLAN](/docs/bridging-and-switching/vlan/)、[MACVLAN](/docs/bridging-and-switching/macvlan/)、[VXLAN](/docs/bridging-and-switching/vxlan/)**：已记录 `arp-accept`，该参数控制免费 ARP 帧是否创建新的 ARP 条目（默认值：`no`）。

## 入门 {#getting-started}

-   **[保护路由器安全](/docs/getting-started/securing-your-router/)**：DNS 缓存一节现在先介绍路由器充当 DNS 服务器的情况，随后介绍由其他设备处理 DNS、可以关闭 `allow-remote-requests` 的情况。

## 用户指南 {#user-guides}

-   **[BGP route leak prevention](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention/)**: Corrected the notification that a peer sends on a role mismatch: Error Code 2 (OPEN Message Error) with Error Subcode 11 (Role Mismatch).
