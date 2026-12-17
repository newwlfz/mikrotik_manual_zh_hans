---
title: "了解 OSPF"
description: "OSPF 协议基础概述。"
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/unicast/ospf/understanding-ospf
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "了解 OSPF"
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

OSPF 是一种内部网关协议（IGP），旨在同一自治系统（AS）内的路由器之间分发路由信息。

该协议基于链路状态技术，相比 RIP 等距离矢量协议具有多项优势：

- 不存在跳数限制。
- 使用组播地址发送路由信息更新。
- 仅在网络拓扑发生变化时发送更新。
- 通过将路由器划分为区域来逻辑定义网络。
- 注入 AS 的外部路由会被传递并标记。

然而，OSPF 也存在一些缺点：

- OSPF 对 CPU 和内存的占用较高，因为 SPF 算法必须维护多份路由信息。
- 与 RIP 相比，它的实现更为复杂。

## Terminology

请先了解以下术语，以便理解 OSPF 的工作方式。这些术语将在本文档中反复出现。

- **Neighbor**：运行 OSPF、且相邻接口属于同一区域的已连接（相邻）路由器。除非手动配置邻居，否则由 Hello 数据包发现邻居。
- **Adjacency**：路由器与其对应的 DR 和 BDR 之间的逻辑连接。除非建立邻接关系，否则路由器之间不会交换路由信息。
- **Link**：分配给某一网络的网络或路由器接口。
- **Interface**：路由器上的物理接口。将接口添加到 OSPF 后，它便成为用于构建链路数据库的链路。
- **LSA**：链路状态通告（Link State Advertisement），一种携带链路状态和路由信息、在 OSPF 邻居之间共享的数据包。
- **DR**：指定路由器（Designated Router），为尽量减少所建立的邻接关系数量而选出的路由器。OSPF 在广播网络中使用该选项。
- **BDR**：备份指定路由器（Backup Designated Router），DR 的热备份。BDR 接收来自相邻路由器的全部路由更新，但不泛洪 LSA 更新。
- **[Area](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links)**：用于构建分层网络的逻辑分组。
- **ABR**：区域边界路由器（Area Border Router），连接多个区域的路由器。ABR 负责所连区域之间的汇总和更新抑制。
- **ASBR**：自治系统边界路由器（Autonomous System Boundary Router），连接到外部网络（位于不同 AS）的路由器。当在该路由器上将其他协议的路由导入 OSPF 时，该路由器即成为 ASBR。
- **NBMA**：非广播多路访问网络（Non-broadcast multi-access networks）。这类网络允许多路访问，但不具备广播能力。在这类网络上必须手动配置 OSPF 邻居。
- **Broadcast**：具备广播能力的网络，例如以太网。
- **Point-to-point**：无需 DR 和 BDR 的网络类型。
- **Router-ID**：用于标识 OSPF 路由器的 IP 地址。如果未手动配置 OSPF 的 [`router-id`](/docs/cli-reference/routing/ospf/instance#router-id)，路由器将使用其已分配 IP 地址之一作为 Router-ID。
- **Link State**：两台路由器之间链路的状态，用于确定路由器接口与其相邻路由器之间的关系。
- **Cost**：链路状态协议为每条链路分配的值。[`cost`](/docs/cli-reference/routing/ospf/interface-template#cost) 值取决于介质的速率。每个路由器接口在出方向都有一个关联的 cost，称为接口输出 cost。
- **Autonomous System**：使用同一路由协议交换路由信息的一组路由器。

## 支持的标准 {#supported-standards}

- RFC [2328](https://tools.ietf.org/html/rfc2328) - OSPF 版本 2
- RFC [3101](https://tools.ietf.org/html/rfc3101) - OSPF 非完全末梢区域（NSSA）选项
- RFC [3630](https://tools.ietf.org/html/rfc3630) - OSPF 版本 2 的流量工程（TE）扩展
- RFC [4577](https://tools.ietf.org/html/rfc4577) - OSPF 作为 BGP/MPLS IP 虚拟专用网络（VPN）的提供商/客户边缘协议
- RFC [5329](https://tools.ietf.org/html/rfc5329) - OSPF 版本 3 的流量工程扩展
- RFC [5340](https://tools.ietf.org/html/rfc5340) - 用于 IPv6 的 OSPF
- RFC [5643](https://tools.ietf.org/html/rfc5643) - OSPFv3 管理信息库
- RFC [6549](https://tools.ietf.org/html/rfc6549) - OSPFv2 多实例扩展
- RFC [6565](https://tools.ietf.org/html/rfc6565) - OSPFv3 作为提供商边缘到客户边缘（PE-CE）路由协议
- RFC [6845](https://tools.ietf.org/html/rfc6845) - OSPF 混合广播与点对多点接口类型
- RFC [7471](https://tools.ietf.org/html/rfc7471) - OSPF 流量工程（TE）度量扩展
