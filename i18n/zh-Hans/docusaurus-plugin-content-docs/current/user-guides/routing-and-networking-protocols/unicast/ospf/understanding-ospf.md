---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/ospf/understanding-ospf"
sidebar_position: 1
title: "了解 OSPF"
description: "OSPF 协议基础概述。"
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/ospf/understanding-ospf
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "了解 OSPF"
---

OSPF 是一种内部网关协议（IGP），旨在同一自治系统（AS）内的路由器之间分发路由信息。

该协议基于链路状态技术，相比 RIP 等距离矢量协议具有多项优势：

- 不存在跳数限制。
- 使用组播地址发送路由信息更新。
- 仅在网络拓扑发生变化时发送更新。
- 通过将路由器划分为区域来逻辑定义网络。
- 注入 AS 的外部路由会被传递并标记。

然而，OSPF 也存在一些缺点：

- OSPF 比距离矢量协议需要更多的 CPU 和内存，因为每台路由器都要保存其所属区域的链路状态数据库，并基于该数据库运行 SPF 计算。
- 其实现比 RIP 更复杂。

## Terminology

请先了解以下术语，以便理解 OSPF 的工作方式。这些术语将在本文档中反复出现。

- **邻居**：运行 OSPF 且接口分配到同一区域的直连路由器。除非手动配置邻居，否则通过 Hello 数据包发现邻居。
- **邻接**：邻居之间同步链路状态数据库所形成的关系。在点对点链路上，两个邻居形成邻接关系。在广播和 NBMA 网络上，每台路由器只与 DR 和 BDR 形成邻接关系。未形成邻接关系时，路由器之间不会交换路由信息。
- **链路**：分配到任意给定网络的一个网络或路由器接口。
- **接口**：路由器上的接口，例如以太网端口、VLAN、网桥或隧道。将接口添加到 OSPF 后，它便成为用于构建链路数据库的链路。
- **LSA**：链路状态通告（Link State Advertisement），在 OSPF 邻居之间共享的、包含链路状态和路由信息的数据包。
- **DR**：指定路由器（Designated Router），为尽量减少形成的邻接关系数量而选出的路由器。OSPF 在广播网络中使用该选项。
- **BDR**：备份指定路由器（Backup Designated Router），DR 的热备份。BDR 接收来自相邻路由器的所有路由更新，但不泛洪 LSA 更新。
- **[区域](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links)**：用于建立分层网络的逻辑分组。
- **ABR**：区域边界路由器（Area Border Router），连接到多个区域的路由器。ABR 负责所连接区域之间的汇总和更新抑制。
- **ASBR**：自治系统边界路由器（Autonomous System Boundary Router），连接到外部网络（位于不同 AS）的路由器。当在该路由器上将其他协议的路由导入 OSPF 时，该路由器便成为 ASBR。
- **NBMA**：非广播多路访问网络（Non-broadcast multi-access）。此类网络允许多路访问，但不具备广播能力。在这些网络上必须手动配置 OSPF 邻居。
- **广播**：具备广播能力的网络，例如以太网。
- **点对点**：不需要 DR 和 BDR 的网络类型。
- **Router-ID**：以 IPv4 地址形式书写的 32 位数字，用于标识 OSPF 路由器。OSPF 域中的每台路由器都需要唯一的 Router ID。默认情况下，OSPF 的 [`router-id`](/docs/cli-reference/routing/ospf/instance#router-id) 为 `main`，它采用 `/routing/id` 中 `main` 条目的 ID，即路由器自身的一个 IP 地址。请设置固定地址，例如环回接口的地址，以免地址变化时 ID 随之改变。
- **链路状态**：两台路由器之间链路的状态。它定义了路由器接口与其相邻路由器之间的关系。
- **开销**：链路状态协议分配给每条链路的数值。每个路由器接口在输出侧都关联一个 [`cost`](/docs/cli-reference/routing/ospf/interface-template#cost)，称为接口输出开销。在 RouterOS 中，除非另行设置，否则每个接口上的值为 1。
- **自治系统**：使用共同路由协议交换路由信息的一组路由器。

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
