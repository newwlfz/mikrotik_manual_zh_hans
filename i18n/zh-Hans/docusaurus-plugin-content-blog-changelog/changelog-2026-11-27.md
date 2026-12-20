---
title: "文档更新 - 2026 年 11 月 27 日"
date: 2026-11-27T00:00:00.000Z
slug: /changelog-2026-11-27
source: https://manual.mikrotik.com/changelog/changelog-2026-11-27
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:52:29.405Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 27 日"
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

-   **[Bridge](/docs/bridging-and-switching/)**：`/interface/bridge`、`mdb`、`monitor`、`settings`、`filter`、`nat`、`vlan` 和 `vlan/mvrp` 的旧版属性表已从网桥指南和 IGMP/MLD snooping 指南移至自动生成的 CLI 参考中，并合并了两处副本的内容。修正了 `vlan-filtering` 警告：修改该选项会重启 STP，并可能阻塞非边缘端口，它不会禁用所有端口。新增了网桥优先级向下取整为 4096 的倍数的说明。
-   **[QoS](/docs/bridging-and-switching/quality-of-service/)**：启用了 ECN 的队列上的非 ECT 流量是有损的，队列的 CLI 行中也已说明这一点。
-   **[VXLAN](/docs/bridging-and-switching/vxlan/)**：该接口还会设置外层组播出接口，而不仅限于 VTEP。
-   **[NVIDIA DGX Spark clusters](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/)**：批量传输表已在某个构建版本上重新测量。不带 ECN 的行比之前更温和，新增了一行带 ECN 的默认阈值数据，而没有 PFC 的 ECN 会在交换机处丢包。故障排查条目不再声称文本生成几乎停止。

## Authentication & AAA

-   **[Dot1X](/docs/authentication-authorization-accounting/dot1x/)**：记录了客户端 `check-certificate` 属性。
-   **[RADIUS](/docs/authentication-authorization-accounting/radius/)**：`NAS-Port` 是 Dot1X 服务器运行所在接口的索引，与 `IF-MIB::ifIndex` 的值相同。

## 硬件 {#hardware}

-   **硬件快速指南**：已完成安全与法规指南，修复了多余的粗体标记，并重新生成了快速指南 PDF。
