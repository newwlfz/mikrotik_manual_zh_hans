---
title: "文档更新 - 2026 年 6 月 8 日"
date: 2026-06-08T00:00:00.000Z
slug: /changelog-2026-06-08
source: https://manual.mikrotik.com/changelog/changelog-2026-06-08
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 6 月 8 日"
---

2026 年 6 月 8 日文档变更摘要。

## CLI Reference

-   **[IPv6 地址](/docs/cli-reference/ipv6/address/)**：改进 `from-pool-policy` 选项描述，采用更清晰的格式和更好的示例。重写 `auto-link-local` 描述，更清楚地说明手动添加链路本地地址会覆盖自动生成的地址。
-   **[IPv6 Mangle](/docs/cli-reference/ipv6/firewall/mangle/)**：将 `action` 参数冗长的行内描述重新格式化为针对每个 action 值的规范项目符号列表。改进 `dnpt` 和 `snpt` 的描述，分别明确为“目标 IPv6 网络前缀转换”和“源 IPv6 网络前缀转换”。
-   **[IPv6 邻居发现](/docs/cli-reference/ipv6/nd/)**：修正 `ra-lifetime` 的 RFC 章节引用（6.2.3 → 6.2.1）。扩展 `advertise-dns` 参数选项，为全部三个值（`no`、`yes`、`self`）提供恰当的描述。改进 `ra-preference` 描述，使用正确的参数名。
-   **[IPv6 ND 前缀](/docs/cli-reference/ipv6/nd/prefix/)**：为 `dhcp6-pd-preferred` 参数描述添加正确的 RFC 9762 链接。
-   **[IPv6 ND 设置](/docs/cli-reference/ipv6/nd/settings/)**：改进菜单描述，并重写 `router-advertisement-ignored-options` 的描述以使其更清晰。
-   **[IPv6 邻居](/docs/cli-reference/ipv6/neighbor/)**：澄清 `stale` 邻居状态描述（使用“将继续发送流量”，而非“发送流量”）。
-   **[IPv6 地址池](/docs/cli-reference/ipv6/pool/)**：更新描述，明确该菜单处理的是 IPv6 前缀（而非 IP 地址）。
-   **[IPv6 设置](/docs/cli-reference/ipv6/settings/)**：修正失效的 Fast Path 链接，使其指向 Packet Flow 文档。简化重启说明，删除冗余措辞。
-   **[IPv4 防火墙过滤器](/docs/cli-reference/ip/firewall/filter/)**：修正 ICMP `reject-with` 参数——此前引用的是 ICMPv6 错误类型（ICMP 类型 1），现在正确显示 IPv4 ICMP 类型 3 值并附有恰当的错误描述。添加 `tcp-reset` 描述（发送设置了 RST 标志的 TCP 段）。扩展 `connection-nat-state`，记录端点无关 NAT 的 `ein-snat` 和 `ein-dnat` 值。
-   **[IPv4 防火墙 Mangle](/docs/cli-reference/ip/firewall/mangle/)**：修正 `fasttrack-connection` 描述（“显示 fasttrack 计数器”→“为 FastTrack 标记连接”）。修正 `new-priority` 中的“ets”→“Sets”拼写错误。修正 `mark-routing` 描述末尾的重复句点。在所有防火墙表中统一将 `rst` TCP 标志描述从“丢弃连接”改为“重置连接”。
-   **[IPv6 防火墙过滤器](/docs/cli-reference/ipv6/firewall/filter/)**：扩展 `reject-with` 参数，详细说明每种 ICMPv6 错误类型及其对应的 ICMP 类型/代码值，并提供指向 IANA ICMPv6 参数注册表的链接。
-   **[磁盘](/docs/cli-reference/disk/)**：修正自加密标志描述——从显示的标志名称中移除冗余的“tcg-opal-”前缀。
-   **[IP 设置](/docs/cli-reference/ip/settings/)**：为 `accept-source-route` 添加安全警告，指出接受源路由数据包存在欺骗风险。将 `rp-filter` 选项重新格式化为规范的项目符号列表，并明确 `strict` 模式会导致非对称/VPN 路由出现问题。修正失效的 Fast Path 链接。

## 入门 {#getting-started}

-   **[MikroTik 硬件授权](/docs/getting-started/routeros-licensing/mikrotik-hardware/)**: 新增“自定义无线信道”章节，介绍适用于 Atheros 92xx 设备的 Advanced Channels 功能，涵盖扩展扫描列表、以 kHz 为粒度的精确频率自定义以及非标准信道宽度。

## 桥接与交换 {#bridging--switching}

-   **[SwOS](/docs/bridging-and-switching/)**：为 CSS106、CSS610 和 GPEN21 交换机型号新增 81 张 SwOS 截图，涵盖 VLAN 配置、统计信息、系统设置、ACL、链路状态、IGMP 等内容。
