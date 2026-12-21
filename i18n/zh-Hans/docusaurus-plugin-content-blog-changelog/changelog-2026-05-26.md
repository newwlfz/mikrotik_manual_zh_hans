---
title: "文档更新 - 2026 年 5 月 26 日"
date: 2026-05-26T00:00:00.000Z
slug: /changelog-2026-05-26
source: https://manual.mikrotik.com/changelog/changelog-2026-05-26
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 5 月 26 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 5 月 26 日文档更改摘要。

## 无线 {#wireless}

-   **[WiFi](/docs/wireless/wifi)：已记录 Wi-Fi 7 MLO 参数** — 新增 `mld-interface` 和 `mld-name` 参数，可在 Wi-Fi 7（802.11be）硬件上启用多链路操作。CAPsMAN 配置新增 `multi-link-mode` 和 `supported-hw-caps`。`supported-bands` 扩展了 `6ghz-ax`、`6ghz-be`、`2ghz-be`。
-   **[IS-IS](/docs/user-guides/routing-and-networking-protocols/unicast/is-is) 文档已更新** — 对整个 IS-IS 路由协议页面进行了修正、补充并改进了语法。

## 身份验证与 AAA {#authentication--aaa}

-   **[RADIUS](/docs/authentication-authorization-accounting/radius)：明确了 RadSec 行为** — RADIUS 服务器必须使用 `radsec` 作为共享密钥；启用 RadSec 后，RouterOS 会覆盖共享密钥和端口，将其改为 TCP 2083，无论手动设置如何。

## 网络管理 {#network-management}

-   **[SOCKS](/docs/network-management/socks)：已记录用户身份验证** — `/socks/users` 菜单现已完整记录（此前为“Work in Progress”）。介绍如何启用基于密码的身份验证（`auth-method=password`）以及管理凭据。
-   **[VRF](/docs/user-guides/routing-and-networking-protocols/vrf) 文档已更新** — VRF 页面经过大幅修订，改进了结构和交叉引用链接。

## IP 服务 {#ip-services}

-   **[DNS](/docs/network-management/dhcp)：新增参数文档** — 在 DHCP 和 IPv6 Neighbor Discovery 页面中新增了 `add-dns-entries` 和 `add-dns-entries-suffix`。

## 移动网络 {#mobile-networking}

-   **[LTE](/docs/mobile-networking/lte-5g)：新增两个参数文档** — `esim-channel`（用于 eSIM 的自动/AT 控制通道）和 `link-recovery-timer`（LTE 接口未运行时，重新配置前等待的秒数）。已移除未发布功能的占位条目。

## 入门 {#getting-started}

-   **[Getting Started](/docs/getting-started) 章节重新组织** — 调整了图片位置，修复了失效链接，并在整个 Getting Started 章节中补充了交叉引用。

## CLI 参考 {#cli-reference}

-   **新增 IPv4/IPv6 地址和邻居参数** — [`/ip/address`](/docs/cli-reference/ip/address)、[`/ipv6/address`](/docs/cli-reference/ipv6/address)、[`/ipv6/nd`](/docs/cli-reference/ipv6/nd) 和 `/ipv6/pool` 现在在 CLI Reference 中提供完整的参数说明。
-   **路由文章：新增 CLI 交叉引用链接** — 所有路由文档页面现在都链接到对应的 CLI Reference 条目。
