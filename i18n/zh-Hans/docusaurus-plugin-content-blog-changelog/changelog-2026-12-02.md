---
title: "文档更新 - 2026 年 12 月 2 日"
date: 2026-12-02T00:00:00.000Z
slug: /changelog-2026-12-02
source: https://manual.mikrotik.com/changelog/changelog-2026-12-02
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:52:29.405Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 12 月 2 日"
---

2026 年 12 月 2 日的文档变更摘要。

## 用户指南 {#user-guides}

-   **[Routing](/docs/user-guides/routing-and-networking-protocols/)**：路由章节逐页重构，每个示例都在实验路由器上导入并采集了输出。
-   **[Policy routing](/docs/user-guides/routing-and-networking-protocols/policy-routing/)、[Routing decision](/docs/user-guides/routing-and-networking-protocols/routing-decision/)、[BFD](/docs/user-guides/routing-and-networking-protocols/unicast/bfd/)、[RIP](/docs/user-guides/routing-and-networking-protocols/unicast/rip/)、[RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki/)**：使用经实验室验证的示例重写，CLI 行仅在已验证的位置填写。
-   **[BGP](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/)**：重写了 BGP 基础、对等会话、下一跳选择、路由泄漏防护、FAQ 和章节索引，补充了约 60 行 BGP CLI，并将路由反射器图片替换为示意图。未配置角色的对等体仍可建立会话。
-   **[BGP](/docs/user-guides/routing-and-networking-protocols/unicast/evpn/)**：新增 RouterOS spine 和 leaf 的 VXLAN EVPN 示例，包含自动 RD 和 RT、VNI 范围、控制平面上的 ESI 多归属、iBGP 路由反射器变体以及 MTU。
-   **[IS-IS](/docs/user-guides/routing-and-networking-protocols/unicast/is-is/)**：围绕一个包含 L1、L1/L2 和 L2 路由器的三路由器示例全面改写，涵盖 LSP 数据库、DIS、路由过滤器、默认路由、重分发和 Cisco 互操作。
-   **[MPLS](/docs/user-guides/routing-and-networking-protocols/mpls/)**：该章节已全面改写：LDP、使用 CSPF 和 reoptimize 的流量工程、EXP 位、基于 LDP 和 BGP 的 VPLS，以及带 MTU 示例的 Control Word。
-   **[VRF](/docs/user-guides/routing-and-networking-protocols/vrf/)**：全面改写：VRF-lite、通过静态路由泄漏、BGP VPN 以及与 main 之间的泄漏，还有使用两台 RouterOS PE 的 MPLS VPN。
-   **[Multicast](/docs/user-guides/routing-and-networking-protocols/multicast/)**：重写了 PIM-SM、IGMP Proxy 和 GMP，并新增一个 IGMP Proxy IPTV 示例，使用默认的配置名称和防火墙规则。
-   **[Route distinguisher and route target](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target/)**：修正了 RD 类型表，说明了路由器如何选择 RD 和 RT 类型、每个 VRF 一个 RD，并新增一个两个客户位于同一子网的 L3VPN 示例。[multi-core support](/docs/user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support/) 页面新增了真实的任务列表、实验室中的进程输出、单进程设置以及输入和输出亲和性值。

## 桥接与交换 {#bridging--switching}

-   **[网桥](/docs/bridging-and-switching/)**：在 QCA8386 设备上，DHCPv6 snooping 和 RA guard 会关闭硬件卸载，因此功能表将这两项标记为不支持硬件卸载。

## 诊断和监控 {#diagnostics--monitoring}

-   **[流量生成器](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator/)**：说明了 stream ID，省略时由路由器自动分配。

## 硬件 {#hardware}

-   **[IAQM THC2PV](/hardware/iaqm-thc2pv-w-and-iaqm-thc2pv-g/)**：更新了新版快速指南的文档 ID。
-   **硬件快速指南**：两份 LMT 5G 指南已整理：精简了步骤，每张照片都放在对应步骤旁，WPS 照片改为右对齐，并补充了文档 ID。

## 入门 {#getting-started}

-   **[RouterOS 授权](/docs/getting-started/routeros-licensing/)**：修正了步骤编号。此前，图片或子标题之后的步骤会另起一个有序列表并从 1 重新开始；现在每个操作流程都是一个完整的列表，图片缩进到其所说明的步骤中，CHR 付款和转移步骤连续编号。

## CLI Reference

-   **[BGP](/docs/cli-reference/routing/bgp/)、[MPLS](/docs/cli-reference/mpls/ldp/)、[VRF](/docs/cli-reference/ip/vrf/)**：补全了路由部分重构中重建的页面所对应的条目，包括 BGP 连接、模板、VPLS 和 VPN 页面，以及路由过滤器、OSPF、BFD、PIM-SM、IGMP Proxy、GMP、IS-IS、LDP、流量工程和 VPLS 监视器条目。
