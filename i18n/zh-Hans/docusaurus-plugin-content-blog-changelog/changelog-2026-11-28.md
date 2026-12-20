---
title: "Documentation updates - November 28, 2026"
date: 2026-11-28T00:00:00.000Z
slug: /changelog-2026-11-28
source: https://manual.mikrotik.com/changelog/changelog-2026-11-28
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 28 日的文档变更摘要。

## 入门 {#getting-started}

-   **[保护你的路由器](/docs/getting-started/securing-your-router/)**：示例现在将 WAN 上的 WinBox 和 SSH 接受规则替换为适用于 IPv4 和 IPv6 的 WireGuard 输入规则，并通过隧道管理路由器。该页面说明这些规则仅为示例，未采用默认配置的路由器完全没有防火墙。该页面在删除 `admin` 之前创建账户，强制要求密码长度和类别，更正了 MAC 访问、SMB `auto`、`www-ssl`、`strong-crypto` 和 TLS 服务的说明文本，建议使用 DoH 上游并关闭磁盘和媒体的自动共享。[暴力破解防护](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention/)、[Cloud](/docs/network-management/cloud/) 和 [Services](/docs/system-information-and-utilities/services/) 页面也采用了相同的更正。

## 高可用性解决方案 {#high-availability-solutions}

-   **[Failover](/docs/high-availability-solutions/load-balancing/failover-wan-backup/)**: The printed output now uses the addresses and interfaces of the article's own ISP1 and ISP2 example instead of a different test network. The two-host section adds the second host per link and replaces the default routes, so the two distance 1 routes form one ECMP entry. The switch time is the measured one: three failed checks 10 seconds apart, about 20 seconds.
-   **[Load balancing](/docs/high-availability-solutions/load-balancing/), [PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier/)**: Bonding reaches a per-packet spread only with `balance-rr`, every other mode keeps a connection on one link. In PCC, the port fields come from the transport header and hash only TCP, UDP, UDPLITE, SCTP and DCCP, and the seed changes at every load.

## Developer Guides

-   **[Scripting](/docs/developer-guides/scripting/)**: Corrected the types. `nil` is the type of a value with no data, while an unassigned variable reports `nothing`, as the device does. `transform` takes `rot13`, and the spaced name is rejected. `:pick` returns the single element or character without an end index. An undeclared variable is a syntax error, and a variable name with a dash is a parse error unless it is in double quotes.
