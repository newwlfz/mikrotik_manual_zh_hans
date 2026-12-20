---
title: "文档更新 - 2026 年 11 月 20 日"
date: 2026-11-20T00:00:00.000Z
slug: /changelog-2026-11-20
source: https://manual.mikrotik.com/changelog/changelog-2026-11-20
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 20 日"
---

2026 年 11 月 20 日文档变更摘要。

## VPN

-   **[IPsec](/docs/virtual-private-networks/ipsec/)**：原先单个 1,600 行的页面现已拆分成为七页：概念（含菜单与配置方案表格）、[站点到站点](/docs/virtual-private-networks/ipsec/site-to-site/)、使用证书的 road warrior、使用 EAP 和 User Manager 的 road warrior、[基于路由的 IPsec 与 XFRM](/docs/virtual-private-networks/ipsec/route-based-ipsec-xfrm/)、防火墙与路由，以及故障排查。每个主题均在两台 CHR 上重建，并提供直达链接。站点到站点页面现在说明了何时需要额外的 NAT 和 FastTrack 规则：默认的 masquerade 规则带有 `ipsec-policy=out,none`，因此无需单独的 NAT 绕过规则。split-tunnel 丢弃规则置于默认 IPsec 接受规则之前，在该位置仍可匹配。EAP 页面使用 `/certificate/add-acme` 替代已过时的 `enable-ssl-certificate`。
-   **[L2TP](/docs/virtual-private-networks/l2tp/)、[SSTP](/docs/virtual-private-networks/sstp/)、[OpenVPN](/docs/virtual-private-networks/openvpn/)、[PPPoE](/docs/virtual-private-networks/pppoe/)、[6to4](/docs/virtual-private-networks/6to4/)**：各页面现在均以所适用的任务开头，以故障排查结尾，而 [VPN 索引](/docs/virtual-private-networks/) 则是一张说明何种场景使用何种隧道的表格。L2TP 在两侧都将所有流量保持在 UDP 1701 上。OpenVPN 默认使用 Blowfish 和 SHA1，因此示例中设置为 AES-256-GCM，且 27 个字符的用户名限制已取消。SSTP 涵盖所有 `tls-version` 值以及连接失败时的消息。PPPoE 涵盖 1492 的 MTU、MRRU、通过 PPP 的 IPv6 前缀委派以及位于两条链路上的客户端。6to4 涵盖针对 IP 协议 41 的防火墙规则以及被路由的前缀。

## 高可用性解决方案 {#high-availability-solutions}

-   **[Failover](/docs/high-availability-solutions/load-balancing/failover-wan-backup/)、[PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier/)、[Bonding](/docs/high-availability-solutions/bonding/)、[Bonding 示例](/docs/high-availability-solutions/user-guides/bonding-examples/)、[高可用性索引](/docs/high-availability-solutions/)**：围绕完整示例进行了重构。Failover 从网关检查开始，并通过测试主机添加递归路由，同时明确指出 WAN 接口列表以及 DHCP 和 PPPoE 客户端的路由。负载均衡索引新增了一张表格，说明各种场景应使用何种方案。PCC 示例在说明之前已完整给出，并修复了两个错误：output 链需要为已连接网络添加 accept 规则，以便路由器仍能访问自身的 LAN；main 表中的路由需要启用 `check-gateway`，这样当某个运营商网关发生故障时，组不会丢失连接。两个页面均已在一台运行默认配置规则的 RouterOS 路由器上经过测试；在该默认配置中，第二个 WAN 端口必须不在网桥中，并位于 WAN 接口列表内。

## 桥接与交换 {#bridging--switching}

-   **[NVIDIA DGX Spark 集群](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/)**: 新增页面，介绍基于 CRS504、CRS804 和 CRS812 交换机构建的 DGX Spark 单元集群。内容包括如何规划集群和选择交换机、布线以及每个 QSFP 端口上的两个接口、100 Gbit/s 的 CRS504 网络架构，以及 200 Gbit/s 的 CRS804 网络架构，包括流量类别 3 上的 PFC、主机 DSCP 信任，以及在两个接口上运行 NCCL。拥塞检查指明了应查看的交换机计数器和主机计数器，并给出了模型服务的示例结果。[QoS](/docs/bridging-and-switching/quality-of-service/) 页面在 RoCE 示例中链接到该页面。
-   **[QoS](/docs/bridging-and-switching/quality-of-service/)**: RoCE 示例设置了显式 PFC 阈值：128 KiB 时暂停，64 KiB 时恢复。使用 `auto` 阈值时，无损池填满后交换机会暂停每个端口；而显式阈值仅暂停发送方。PFC 接收端口的出站速率由交换机根据链路速度确定，因此示例不再设置 `egress-rate-queue3`。

## Authentication & AAA

-   **[Dot1X](/docs/authentication-authorization-accounting/dot1x/)**: 页面现在以任务开头：对端口上的设备进行认证，从 RADIUS 分配 VLAN，配置 guest、reject 和 server-fail VLAN，进行 MAC 认证、重新认证和计费，配置动态交换机规则，将 RouterOS 端口用作请求者，以及提供故障排除表。属性表已移至 CLI 参考，新的[章节索引](/docs/authentication-authorization-accounting/)说明了各页面的用途。
-   **[RADIUS](/docs/authentication-authorization-accounting/radius/), [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa/), [User Manager](/docs/authentication-authorization-accounting/user-manager/)**: 新增了默认防火墙对各项服务的处理方式。在 input 规则接受 UDP 1701 之前，L2TP 客户端无法连接。已连接的 PPP 用户可以访问整个 LAN，但在路由器上只能执行 Ping；仅接受一个地址并丢弃其余地址的 `vpn-in` 链会将该用户限制为只能访问该设备。只有先在默认 drop 规则之前接受 UDP 3799，来自 WAN 侧的 Disconnect-Request 才会得到响应。PPP AAA 还指明了启用 L2TP 服务器的命令，并从 `Mikrotik-Group` 中获取 RADIUS 用户的配置文件。User Manager 警告称，`use-profiles` 适用于所有用户，并显示两个许可证表。

## 网络管理 {#network-management}

-   **[DHCP server](/docs/network-management/dhcp/server/)**：新增 IPv6-mostly 示例。在服务器上启用 `ipv6-only-preferred` 后，支持 DHCP 选项 108 的客户端不会获得地址和租约，而其他客户端会获得租约，且路由器通告携带在 `/ipv6/nd` 中设置的 PREF64 前缀。该示例包含对租约列表的检查。
-   **[反向代理](/docs/network-management/proxy/reverse-proxy/)**：规则中的 `vrf` 选择与服务器连接的 VRF，而 `/ip/service` 中的 `vrf` 选择代理监听所在的 VRF。已使用位于 `main` 的服务器和位于某个 VRF 的另一台服务器进行测试。

## CLI Reference

-   **[Dot1X](/docs/cli-reference/interface/dot1x/server/)、[PPPoE 客户端](/docs/cli-reference/interface/pppoe-client/)、[User Manager](/docs/cli-reference/user-manager/)、[XFRM](/docs/cli-reference/interface/xfrm/)**：为当天重建的页面填充了行，包括 Dot1X 服务器和客户端属性、PPPoE 客户端设置，以及 User Manager 属性、付款和用户组条目。
