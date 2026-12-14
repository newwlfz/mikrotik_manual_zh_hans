---
title: "VPLS"
description: "VPLS 页面介绍 MikroTik RouterOS 的虚拟专用局域网服务（VPLS）接口，详细说明其作为使用 LDP 或 MP-BGP 协议的透明以太网隧道的用途。内容涵盖 VPLS 的伪线信令、分片和基于 BGP 的自动发现等功能，以及 MPLS 标签分发的前提条件和 i"
tags:
  - 'vpls'
  - 'ldp'
  - 'bgp'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/mpls/vpls
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T00:15:52.874Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

虚拟专用局域网服务（VPLS）接口可以看作与 [EoIP](/docs/virtual-private-networks/eoip) 接口一样的隧道接口，用于在客户站点之间实现透明以太网段转发。

VPLS 隧道的协商可由 LDP 协议或 MP-BGP 完成：隧道两端会交换各自将在隧道中使用的标签。

隧道中的数据转发通过在数据包上添加 2 个标签实现：隧道标签和传输标签，其中传输标签确保流量送达隧道的另一端。

MikroTik RouterOS 实现以下 VPLS 功能：

- VPLS LDP 信令（RFC 4762）。
- Cisco 风格的静态 VPLS 伪线（RFC 4447 FEC type 0x80）。
- VPLS 伪线分片与重组（RFC 4623）。
- VPLS 基于 MP-BGP 的自动发现与信令（RFC 4761）。
- Cisco VPLS 基于 BGP 的自动发现（draft-ietf-l2vpn-signaling-08）。
- 支持基于 BGP 的 VPLS 使用多个 import/export route-target 扩展团体（同时支持 RFC 4761 和 draft-ietf-l2vpn-signaling-08）。

## VPLS 前提条件 {#vpls-prerequisites}

为使 VPLS 能够传输 MPLS 数据包，骨干网上应已运行一种标签分发协议；该协议可以是 LDP、RSVP-TE 或静态绑定。

继续操作前，请先熟悉 [LDP 所需的前提条件](/docs/user-guides/routing-and-networking-protocols/mpls/ldp#prerequisites-for-mpls) 以及 RSVP-TE 的前提条件。

如果将 BGP 用作 VPLS 发现与信令协议，骨干网应运行 iBGP，最好部署路由反射器。

## 示例配置 {#example-setup}

假设我们已经有一套可用的 LDP 配置，参见 [LDP 配置示例](/docs/user-guides/routing-and-networking-protocols/mpls/ldp#example-setup)。

路由器 R1、R3 和 R4 连接到客户 A 的站点，路由器 R1 和 R3 连接到客户 B 的站点。客户需要在各站点之间实现透明的 L2 连通性。
