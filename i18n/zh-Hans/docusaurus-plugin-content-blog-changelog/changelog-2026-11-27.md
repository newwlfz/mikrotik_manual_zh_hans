---
title: "Documentation updates - November 27, 2026"
date: 2026-11-27T00:00:00.000Z
slug: /changelog-2026-11-27
source: https://manual.mikrotik.com/changelog/changelog-2026-11-27
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 27 日文档变更摘要。

## 无线 {#wireless}

-   **[Wi-Fi](/docs/wireless/wifi/)**：新增[带办公室指南的 CAPsMAN 章节](/docs/wireless/wifi/capsman/)，适用于 `/interface/wifi/capsman`。该章节涵盖各组件运行位置、CAP 如何按地址、通过二层、通过邻居列表、使用 DHCP 选项 138 或通过 DNS 查找管理器、UDP 5248 端口、配置顺序和匹配、更改和重新配置、流量处理位置、证书、升级和监控，以及手动设置 CAP。办公室指南将员工和访客分别置于 VLAN 10 和 VLAN 20 并配置 DHCP，调整默认防火墙，启用 VLAN 过滤，并将 CAP 固定到路由器。属性表已移至 CLI 参考。
-   **[Wi-Fi](/docs/wireless/wifi/)**：无线软件包的 CAPsMAN 页面已重写并测试，并进行了第二轮审核。无法访问 `caps-man-addresses` 中地址的 CAP，可以尝试使用其邻居列表中的 CAPsMAN。CA 丢失后，CAP 会因 `ssl: unknown CA certificate` 被拒绝，恢复方法是移除 CAP 上的证书并再次请求。
-   **[Wi-Fi](/docs/wireless/wifi/)、[Wireless](/docs/wireless/abgn/wireless-interface/)、[CAPsMAN](/docs/wireless/abgn/capsman/ap-controller-capsman/)**：新增“仅允许列出的设备”章节，每种访问列表类型各一节，包含每台设备一条接受规则、末尾一条拒绝规则、用于稍后添加设备的 `place-before`，以及带捕获输出的检查。

## 网络管理 {#network-management}

-   **[DHCP server](/docs/network-management/dhcp/server/)**：新增“检测非法 DHCP 服务器”小节。DHCP 警报会将路由器自身的 MAC 指定为 `valid-server`，`on-alert` 脚本会记录所有未知服务器，并可选发送电子邮件；该小节涵盖各项检查、`reset-alert` 以及添加另一台合法服务器。检测约需 1 分钟，已列出的 MAC 在 120 秒内不会上报。
-   **[DHCPv6 server](/docs/network-management/dhcp/dhcpv6-server/)**：新增小节，介绍如何通过选项集发送 DNS 服务器、域搜索列表（选项 24）和 NTP 服务器（选项 56），以及如何在 RouterOS 客户端中通过其自身的选项请求（代码 6）请求这些信息。客户端页面展示如何读取收到的选项，绑定可为单个客户端提供不同的值，而已配置的选项仅在客户端请求时才会发送。每个配置块均已在两台 CHR 上验证，回复也已解码。

## VPN

-   **[ZeroTier](/docs/virtual-private-networks/zerotier-controller/)**：新增自托管控制器指南，已在 hAP ax³ 上测试。内容涵盖 device-mode 检查、安装软件包、启用 `zt1`、使用 `ip-range` 和路由创建私有网络、将控制器路由器本身加入、使用固定地址授权该路由器和一台办公室路由器、必须先于默认丢弃规则的 input 接受规则，以及各项检查。还展示了撤销和移除成员的操作。

## 桥接与交换 {#bridging--switching}

-   **[Bridge](/docs/bridging-and-switching/)**: The legacy property tables of `/interface/bridge`, `mdb`, `monitor`, `settings`, `filter`, `nat`, `vlan` and `vlan/mvrp` moved from the bridge guide and the IGMP/MLD snooping guide into the generated CLI reference, with the union of both copies. Corrected the `vlan-filtering` warning: changing it restarts STP and can block non-edge ports, it does not disable all ports. Added how the bridge priority is rounded down to a multiple of 4096.
-   **[QoS](/docs/bridging-and-switching/quality-of-service/)**: Non-ECT traffic on a queue with ECN is lossy, and the queue CLI row says so.
-   **[VXLAN](/docs/bridging-and-switching/vxlan/)**: The interface also sets the outer multicast egress interface, not only the VTEP.
-   **[NVIDIA DGX Spark clusters](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/)**: The bulk-transfer table is measured again on one build. The rows without ECN are milder than before, a row for the default thresholds with ECN is added, and ECN without PFC loses packets at the switch. The troubleshooting entry no longer claims that text generation nearly stops.

## Authentication & AAA

-   **[Dot1X](/docs/authentication-authorization-accounting/dot1x/)**: Documented the client `check-certificate` property.
-   **[RADIUS](/docs/authentication-authorization-accounting/radius/)**: `NAS-Port` is the index of the interface the Dot1X server runs on, the same value as `IF-MIB::ifIndex`.

## Hardware

-   **Hardware quick guides**: Completed the safety and regulatory guides, fixed stray bold markers, and regenerated the quick-guide PDFs.
