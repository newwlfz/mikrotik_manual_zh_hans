---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/ospf/routing-calculation"
sidebar_position: 3
title: "路由表计算"
description: "基本了解最短路径计算。"
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/ospf/routing-calculation
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "路由表计算"
---

链路状态数据库描述了路由器，以及互连这些路由器并可用于转发的链路。它还包含每条链路的开销（度量值）。该度量值用于计算通往目标网络的最短路径。

每台路由器都可以为自身的链路方向通告不同的开销。这会产生非对称链路：发往目标的数据包沿一条路径传输，而响应则沿另一条路径传输。非对称路径会增加故障排查的难度。
在 [`/routing/ospf/interface-template`](/docs/cli-reference/routing/ospf/interface-template) 菜单中更改开销值，或在 [`/routing/ospf/interface`](/docs/cli-reference/routing/ospf/interface) 菜单中创建静态 OSPF 接口。例如，要匹配 ether2 接口并将开销设置为 100：

```ros
/routing/ospf/interface-template
add interfaces=ether2 cost=100 area=backbone_v2
```

RouterOS 为每个接口分配的开销均为 1，与接口速率无关。Cisco 路由器上接口的开销与该接口的带宽成反比：带宽越高，开销越低。若要在 RouterOS 上获得类似的开销，请按公式 `Cost = 100000000/bw_in_bps` 设置每个接口的开销。以 100 Mbit/s 作为参考基准时，每条 100 Mbit/s 或更高速率的链路开销均为 1。对于更高速率的网络，请使用更大的参考值，例如 `Cost = 10000000000/bw_in_bps`（10 Gbit/s），这样 1 Gbit/s 链路对应的开销为 10。

OSPF 路由器使用 Dijkstra 的最短路径优先（SPF）算法来计算最短路径。该算法将路由器置于树的根节点，并根据到达目标所需的累计开销计算到每个目标的最短路径。尽管所有路由器都使用相同的链路状态数据库，但每台路由器都会计算自己的树。

## SPT 计算 {#spt-calculation}

假设有以下网络。该网络由 4 台路由器组成。出接口的 OSPF 开销显示在代表链路的线路附近。要为路由器 R1 构建最短路径树，请将 R1 作为根，并计算每个目的地的最小开销。

```mermaid
graph LR

    R1[R1]
    R2[R2]
    R3[R3]
    R4[R4]
    N1[192.168.1.0]:::N1
    N2[172.16.1.0]:::N2
    N3[192.168.2.0]:::N3

    %% Connections within 192.168.1.0
    R1 -- "cost:10" --> N1
    N1 --- R2
    N1 --- R3

    R2 -- "cost:10" --> N2
    R4 -- "cost:4" --> N2

    R3 -- "cost:6" --> N3
    N3 --> R4

%% Style the network node
    classDef N1,N2,N3 stroke:#4682b4,stroke-width:3px,rx:50%,ry:30%
```

已找到到达 172.16.1.0 网络的多条最短路径。这允许对发往目的地的流量进行负载均衡。此类路由称为[等价多路径（ECMP）](/docs/user-guides/routing-and-networking-protocols/routing-decision#multipath-ecmp-routes)。构建最短路径树后，路由器会相应地构建路由表。各网络根据树中计算出的开销到达。

```mermaid
graph 

    R1[R1]
    R2[R2]
    R3[R3]
    R4[R4]
    N1[192.168.1.0]:::N1
    N2[172.16.1.0]:::N2
    N3[192.168.2.0]:::N3

    %% Connections within 192.168.1.0
    R1 -- "cost:10" --> N1
    R1 -- "cost:10" --> R3
    R1 -- "cost:10" --> R2

    R2 -- "cost:10" --> N2
    R4 -- "cost:4" --> N2

    R3 -- "cost:6" --> N3
    R3 -- "cost:6" --> R4

    R1 -- "Total cost:16" --> N3
    R1 --> R2
    R2 -- "Total cost:20" --> N2

    R1 --> R4
    R4 -- "Total cost:20" --> N2

%% Style all dotted lines red (including the new one)
    linkStyle 7,8,9,10,11 stroke:#ff0000,stroke-width:2px,stroke-dasharray:5,5,color:#ff0000

%% Style the network node
    classDef N1,N2,N3 stroke:#4682b4,stroke-width:3px,rx:50%,ry:30%
```

路由表计算看起来很简单；然而，当使用某些 OSPF 扩展或计算 OSPF 区域时，路由计算会变得更加复杂。

## 转发地址 {#forwarding-address}

OSPF 路由器可以将 **forwarding-address** 设置为自身以外的地址，表示可能使用其他下一跳。大多数情况下，转发地址被设置为 **0.0.0.0**，这意味着只能通过发布该路由的路由器才能到达该路由。

当满足以下条件时，LSA 中会设置转发地址：

- 下一跳接口上必须启用 OSPF。
- 下一跳地址必须落在 OSPF networks 所涵盖的网络范围内。

接收此类 LSA 的路由器，如果 OSPF 能够解析转发地址，则可以使用该转发地址。

考虑以下示例设置：
![R1 和 R2 位于 10.1.101.0/24 网段，LAN 路由器位于 .1，R3 位于它们之后并运行 OSPF。从 R2 到 192.168.0.0/24 的流量经由 R1 转发](/img/2071a998272aed8b.jpg#gh-light-mode-only)
![R1 和 R2 位于 10.1.101.0/24 网段，LAN 路由器位于 .1，R3 位于它们之后并运行 OSPF。从 R2 到 192.168.0.0/24 的流量经由 R1 转发](/img/4ae83be109501252.png#gh-dark-mode-only)

路由器 **R1** 到外部网络 _192.168.0.0/24_ 有一条静态路由。OSPF 在 R1、R2 和 R3 之间运行，该静态路由被分发到 OSPF 网络中。

这种环境中的问题显而易见。R2 无法直接到达外部网络。从 **R2** 发往 LAN 网络的流量将经由路由器 **R1** 转发，但网络图显示 **R2** 可以直接到达连接 LAN 网络的路由器。

了解转发地址的条件后，您可以让路由器 **R1** 设置转发地址。将 10.1.101.0/24 网络添加到路由器 **R1** 配置中的 OSPF 网络：

```ros
/routing/ospf/interface-template
add area=backbone_v2 networks=10.1.101.0/24
```

R1 随后通告外部路由时使用 `forwarding-address=10.1.101.1`，而不是 `0.0.0.0`。可在任意 OSPF 路由器上检查 LSA：

```ros
/routing/ospf/lsa/print where type="external"
```

连接到 10.1.101.0/24 的路由器（例如 R2）随后会将发往 192.168.0.0/24 的流量直接发送到 10.1.101.1，而不是经由 R1。R2 上的路由显示其网关为 `10.1.101.1`。如果静态路由的网关位于未运行 OSPF 的网络中，则转发地址保持为 `0.0.0.0`。

:::tip
10.1.101.0/24 网络中的路由器之间不需要建立 OSPF 邻接关系。
:::
