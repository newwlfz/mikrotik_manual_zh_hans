---
title: "文档更新 - 2026年11月13日"
date: 2026-11-13T00:00:00.000Z
slug: /changelog-2026-11-13
source: https://manual.mikrotik.com/changelog/changelog-2026-11-13
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026年11月13日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 13 日的文档变更摘要。

## 防火墙与 QoS {#firewall--qos}

-   **[队列](/docs/firewall-and-quality-of-service/queues)**：重写了队列文档，并加入了经过测试的示例：HTB、PCQ、突发、队列大小以及每种队列类型，另附简单队列和队列树 CLI 参考页面（目标上传/下载方向、优先级、父级、数据包标记）。
-   **[CAKE](/docs/firewall-and-quality-of-service/queues/queue-types/cake)**：CAKE 队列类型上的 `cake-memlimit` 用于限制其内存使用量。与等效的队列树相比，CAKE 队列在简单队列中可以缓冲更多流量，因此队列索引页和队列大小页面均指向该参数。
-   **[RAW](/docs/firewall-and-quality-of-service/firewall/raw)**：新增了针对未跟踪流量的无状态警告、过滤规则必须接受未跟踪数据包的警告，以及经过筛选的检查输出。
-   **[Layer7](/docs/firewall-and-quality-of-service/firewall/layer7)**：全面修订了该页面。Layer7 检测仅将正则表达式与 IPv4 ICMP、TCP 和 UDP 流的有效载荷进行匹配 — 不适用于 IPv6，也不在 RAW 中生效。该页面介绍了检测窗口、正则表达式语法（十六进制转义使用双反斜杠；不支持 POSIX 字符类或八进制转义）、RDP 和 Telnet 示例，以及匹配器的开销。

## 高可用性解决方案 {#high-availability-solutions}

-   **[VRRP](/docs/high-availability-solutions/vrrp)**：全面修订了页面和[配置示例](/docs/high-availability-solutions/user-guides/vrrp-configuration-examples)。所有 CLI 行均已说明，包括 `group-authority`（由单个接口控制组的状态）、`vrid`、`priority` 和 ARP 设置。

## VPN

-   **[PPTP](/docs/virtual-private-networks/pptp)**：全面修订了页面，并补全了客户端和服务器 CLI 参考：新增客户端条目默认禁用，`max-mtu` 和 `max-mru` 默认为 1450，服务器设置也已说明。
-   **[IPIP](/docs/virtual-private-networks/ipip)**：全面修订了页面以及 `ipip` 和 `ipipv6` CLI 参考。防火墙将外层数据包匹配为 `protocol=ipencap`，`mtu=auto` 会为外层 IPv4 报头减去 20 字节，keepalive 使用 `interval,retries` 格式。

## 桥接与交换 {#bridging--switching}

-   **[MACVLAN](/docs/bridging-and-switching/macvlan)**：全面修订该页面，内容涵盖何时使用 MACVLAN 而非 VLAN、父接口要求、VLAN 优先级、私有模式和网桥模式、MTU 以及故障排查。所有接口属性均在 CLI 参考中说明。

## 管理工具 {#management-tools}

-   **[SSH](/docs/management-tools/ssh)**：known-hosts 部分介绍密钥格式、每个路由器地址对应一个密钥，以及如何替换密钥。

## 硬件 {#hardware}

-   **[LtAP LTE12 ax](/hardware/ltap-lte12-ax/)**：更新了该页面，内容涵盖 LTE 类别 12、双频 Wi-Fi 6 接入点、eSIM 和 GPS，包括规格与安全章节。
