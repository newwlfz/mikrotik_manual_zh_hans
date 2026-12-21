---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links"
sidebar_position: 4
title: "区域和虚拟链路"
description: "理解 OSPF 区域和虚链路的概念。"
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "区域和虚拟链路"
---

OSPF 的一个显著特点是能够将一个 AS 划分为多个路由区域，每个区域都有自己的一组邻居。设想一个包含 300 多台路由器且彼此之间存在多条链路的大型网络。每当链路发生抖动或网络中发生其他拓扑变化时，该变化都会被泛洪到网络中的所有 OSPF 设备。这会给网络带来沉重负载，甚至导致服务中断，因为对于如此规模的网络，[网络收敛](/docs/user-guides/routing-and-networking-protocols/routing-decision) 可能需要一些时间。

大型单区域网络可能会引发严重问题：

- 每当网络拓扑发生变化时，每台路由器都会重新计算数据库。该过程会消耗 CPU 资源。
- 每台路由器都保存着完整的链路状态数据库，其中显示了整个网络的拓扑。这会占用内存资源。
- 路由表的完整副本以及路由表条目数量可能远大于网络数量，从而占用更多内存资源。
- 更新大型数据库需要更多带宽。

引入区域可以实现更好的资源管理，因为某个区域内部的拓扑变化不会被泛洪到网络中的其他区域。区域的概念简化了网络管理，并支持区域间的路由汇总，从而显著减少每个 OSPF 邻居需要存储的数据库大小。这意味着每个区域都有自己的链路状态数据库和相应的最短路径树。有关 OSPF 邻居如何相互发现并同步数据库的详细信息，请参阅[邻居关系](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship)。

区域的结构对其他区域不可见。这种信息隔离使得在使用多个区域时协议更具可扩展性。路由表计算占用的 CPU 资源更少，路由流量也得以减少。

然而，多区域部署会带来额外的复杂性。路由器少于 50 台时，不应划分区域。单个区域中的最大路由器数量主要取决于用于路由表计算的 CPU 性能。

![OSPF autonomous system AS1 with a backbone area, area 1 with an ASBR connected to a BGP router in AS2, and area 2, joined by ABRs](/img/9ea2d8342282c898.png#gh-light-mode-only)
![OSPF autonomous system AS1 with a backbone area, area 1 with an ASBR connected to a BGP router in AS2, and area 2, joined by ABRs](/img/5a10dfe626a5e2b8.png#gh-dark-mode-only)

每个 OSPF 区域都有一个唯一的 32 位标识（Area ID）。Area ID 为 0.0.0.0 的区域（称为骨干区域）是主区域，其他任何区域都应连接到该区域。连接到多个区域的路由器称为 **ABR**（区域边界路由器），其主要职责是在所连接的区域之间进行汇总和更新抑制。连接到另一个路由域的路由器称为 **ASBR**（自治系统边界路由器）。

每个区域都有自己的链路状态数据库，由 router-LSA 和 network-LSA 组成，描述该区域内所有路由器之间的互连方式。该区域的详细拓扑信息对其他所有区域隐藏。router-LSA 和 network-LSA 不会泛洪到区域边界之外。区域边界路由器（**ABR**）通过 OSPF summary-LSA 将一个区域的寻址信息泄漏到另一个区域。这样，路由器在向另一个区域的目的地址转发数据时可以选择最佳的区域边界路由器，这称为**区域间路由**。有关路由表计算方式的更多信息，请参阅[路由表计算](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/routing-calculation)。

区域间的路由信息交换本质上是一种距离矢量算法。为防止出现算法收敛问题（例如计数到无穷），所有区域都必须直接连接到**骨干区域**，从而形成简单的中心辐射式拓扑。骨干区域的 area-ID 始终为 0.0.0.0，且不能更改。有关路由决策过程的更多信息，请参阅[路由决策](/docs/user-guides/routing-and-networking-protocols/routing-decision)。

在 [`/routing/ospf/area`](/docs/cli-reference/routing/ospf/area) 菜单中配置 RouterOS 区域。例如，以下是一个 ABR 路由器的配置，该路由器连接了多个区域、一个 Stub 区域和一个默认区域：

```ros
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
add name=stub_area area-id=1.1.1.1 instance=v2inst type=stub
add name=another_area area-id=2.2.2.2 instance=v2inst type=default
```

OSPF 可以具有 5 种区域类型，通过 [`type`](/docs/cli-reference/routing/ospf/area#type) 参数配置。每种区域类型定义了该区域支持哪些类型的 LSA：

- 标准/默认 - 可在此区域中传输 OSPF 数据包。支持类型 1、2、3、4 和 5 的 LSAs。
- 骨干 - 如前所述，这是其他所有区域连接的主区域。其与标准区域基本相同，但以 ID 0.0.0.0 标识。
- 末节 - 此区域不接受任何外部路由。
- 完全末节 - 一种末节区域，同样不接受区域间路由，仅接受来自 ABR 的默认路由。
- 非完全末节（NSSA） - 末节区域的一种变体，其中路由器可以导入外部路由。

## LSA 类型 {#lsa-types}

在继续深入了解每种区域类型之前，请先熟悉 LSA 类型：

- ***type 1*** - （Router LSA）由区域内的路由器发送，包含直连链路的列表。这些 LSA 不会离开该区域。
- ***type 2*** - （Network LSA）为区域中的每个“传输网络”生成。传输网络至少有两台直连的 OSPF 路由器。以太网就是传输网络的一个示例。Type 2 LSA 列出组成该传输网络的每台所连接路由器，并由 DR 生成。
- ***type 3*** - （Summary LSA）ABR 发送 Type 3 Summary LSA。Type 3 LSA 将某个区域拥有的所有网络通告给 OSPF 自治系统中的其他区域。默认情况下，OSPF 会为源区域中定义的每个子网通告 Type 3 LSA，这可能导致泛洪问题。应在 ABR 上使用手动汇总。
- ***type 4*** - （ASBR-Summary LSA）通告 ASBR 地址并表明 ASBR 所在位置，通告其地址而非其路由表。
- ***type 5*** - （External LSA）通告通过 ASBR 学习到的路由，并泛洪到除末节区域、完全末节区域和 NSSA 区域之外的所有区域。此 LSA 分为两个子类型：***external type 1*** 和 ***external type 2***。
- ***type 6*** - （Group Membership LSA）为 OSPF 的组播扩展定义，RouterOS 不使用。
- ***type 7*** - Type 7 LSA 向 ABR 通知导入 NSSA 区域的外部路由。区域边界路由器随后将这些 LSA 转换为 **type 5** 外部 LSA，并泛洪到 OSPF 网络的其余部分。
- ***type 8*** - External Attributes LSA（OSPFv2）/ link-local LSA（OSPFv3）。
- ***type 9*** - Link-Local Scope Opaque（OSPFv2）/ Intra Area Prefix LSA（OSPFv3）。此类 LSA 不会泛洪到本地（子）网络之外。
- ***type 10*** - Area Local Scope Opaque。此类 LSA 不会泛洪到其关联区域的范围之外。
- ***type 11*** - Opaque LSA，在整个 AS 中泛洪（范围与 **type 5** 相同）。不会在末节区域和 NSSA 中泛洪。

:::note
如果没有任何 ASBR，网络中就没有 LSA Type 4 和 Type 5。
:::

## 标准区域 {#standard-area}

该区域支持 1、2、3、4 和 5 类 LSA。

![R3 in area 1, R1 as the ABR between area 1 and the backbone, R2 in the backbone](/img/9645f9b3ee7f9728.jpg#gh-light-mode-only)
![R3 in area 1, R1 as the ABR between area 1 and the backbone, R2 in the backbone](/img/40a928bda151d8ac.png#gh-dark-mode-only)

这是一个带默认区域的简单多区域网络。在此示例中，area1 中的所有网络都会泛洪到骨干区域，骨干区域中的所有网络也会泛洪到 area1。

**R1**

```ros
/ip/address/add address=10.0.3.1/24 interface=ether1
/ip/address/add address=10.0.2.1/24 interface=ether2
/routing/ospf/instance
add name=v2inst version=2 router-id=1.0.0.1
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
add name=area1 area-id=1.1.1.1 type=default instance=v2inst
/routing/ospf/interface-template
add networks=10.0.2.0/24 area=backbone_v2
add networks=10.0.3.0/24 area=area1
```

**R2**

```ros
/ip/address/add address=10.0.1.1/24 interface=ether2
/ip/address/add address=10.0.2.2/24 interface=ether1
/routing/ospf/instance
add name=v2inst version=2 router-id=1.0.0.2
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
/routing/ospf/interface-template
add networks=10.0.2.0/24 area=backbone_v2
add networks=10.0.1.0/24 area=backbone_v2
```

**R3**

```ros
/ip/address/add address=10.0.3.2/24 interface=ether2
/ip/address/add address=10.0.4.1/24 interface=ether1
/routing/ospf/instance
add name=v2inst version=2 router-id=1.0.0.3
/routing/ospf/area
add name=area1 area-id=1.1.1.1 type=default instance=v2inst
/routing/ospf/interface-template
add networks=10.0.3.0/24 area=area1
add networks=10.0.4.0/24 area=area1
```

## 末节区域 {#stub-area}

末节区域的主要用途是阻止此类区域承载外部路由。从这些区域到外部世界的路由基于默认路由。末节区域可减小区域内的数据库规模以及区域内路由器的内存需求。

![R2 and R3 in area 1 connected to the ABR R1, which also connects to the backbone](/img/cfd7aadcf0fea194.jpg#gh-light-mode-only)
![R2 and R3 in area 1 connected to the ABR R1, which also connects to the backbone](/img/68d33098a30f4218.png#gh-dark-mode-only)

末梢区域有一些限制。ASBR 路由器不能位于该区域内部，并且末梢区域不能用作虚链路的传输区域。存在这些限制的原因是末梢区域被配置为不承载外部路由。

该区域支持 1、2 和 3 类 LSA。

考虑前面的示例，其中 area1 被配置为 stub 区域。R2 和 R3 不接收外部路由。它们仍会接收 R1 从骨干区域通告的域间路由（type 3 LSA），以及来自 R1 的默认路由，因为 R1 设置了 [`default-cost`](/docs/cli-reference/routing/ospf/area#default-cost)。

R1:

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.0.0.1
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
add name=area1 area-id=1.1.1.1 type=stub default-cost=10 instance=v2inst
/routing/ospf/interface-template
add networks=10.0.0.0/24 area=backbone_v2
add networks=10.0.1.0/24 area=area1
add networks=10.0.3.0/24 area=area1
```

R2:

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.0.0.2
/routing/ospf/area
add name=area1 area-id=1.1.1.1 type=stub instance=v2inst
/routing/ospf/interface-template
add networks=10.0.1.0/24 area=area1
```

R3:

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.0.0.3
/routing/ospf/area
add name=area1 area-id=1.1.1.1 type=stub instance=v2inst
/routing/ospf/interface-template
add networks=10.0.3.0/24 area=area1
```

如果未设置 [`default-cost`](/docs/cli-reference/routing/ospf/area#default-cost)，ABR 不会向 stub 区域发起默认路由，该区域内的路由器也就没有通往外部目的地的路由。请在 ABR 上设置该参数。

## 完全末梢区域 {#totally-stubby-area}

Totally stubby area 是 stub 区域的扩展。Totally stubby area 会阻止外部路由和汇总（域间）路由进入该区域。该区域会获得其区域内路由，并且在 ABR 设置了 `default-cost` 时获得一条默认路由。配置 totally stubby area 时，需要在 stub 区域的基础上额外添加 [`no-summaries`](/docs/cli-reference/routing/ospf/area#no-summaries) 标志。该区域支持 Type 1、Type 2 LSA，以及携带默认路由的 Type 3 LSA。

```ros
/routing/ospf/area
add name=totally_stubby_area area-id=1.1.1.1 instance=v2inst type=stub \
    no-summaries default-cost=10
```

## NSSA

非完全末梢区域（NSSA）适用于需要注入外部路由，但不需要注入 type 5 LSA 路由的情况。有关 NSSA 的 RFC 参考，另请参阅 [了解 OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/understanding-ospf#supported-standards)。

![R3 connected over RIP to R2 in area 1, R2 connected to the ABR R1, which also connects to the backbone](/img/2679895c4a889aa5.jpg#gh-light-mode-only)
![R3 connected over RIP to R2 in area 1, R2 connected to the ABR R1, which also connects to the backbone](/img/6550f8718446a2a6.png#gh-dark-mode-only)

图中展示了两个区域（骨干区域和 area1）以及一条 RIP 连接，该连接指向位于 area1 的路由器。area1 必须配置为末梢区域，但外部 RIP 路由也必须注入到骨干区域。此时应将 area1 配置为 NSSA。

本配置示例不涵盖 [RIP](/docs/user-guides/routing-and-networking-protocols/unicast/rip) 配置。

**R1**

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.0.0.1
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
add name=area1 area-id=1.1.1.1 type=nssa instance=v2inst
/routing/ospf/interface-template
add networks=10.0.0.0/24 area=backbone_v2
add networks=10.0.1.0/24 area=area1
```

**R2**

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.0.0.2 redistribute=rip
/routing/ospf/area
add name=area1 area-id=1.1.1.1 type=nssa instance=v2inst
/routing/ospf/interface-template
add networks=10.0.1.0/24 area=area1
```

:::info
虚链路不能跨越 NSSA 区域使用。当 NSSA 有多个 ABR 时，Router ID 最高的 ABR 会将 type-7 LSA 转换为 type-5 LSA。使用 [`nssa-translator`](/docs/cli-reference/routing/ospf/area#nssa-translator) 参数选择转换器。
:::

## 外部路由信息和默认路由 {#external-routing-information-and-default-route}

在 OSPF 路由域的边缘，可以发现运行其他某种路由协议的路由器，称为 **AS 边界路由器（ASBR）**。这些路由器的职责是：将从其他路由协议学习到的路由信息导入 OSPF 路由域。外部路由可根据度量值类型分两个不同级别导入。

- Type1 - OSPF 度量值是内部 OSPF 开销与外部路由开销之和。
- Type2 - OSPF 度量值仅等于外部路由开销。

:::tip
Type 1 外部路径始终优先于 Type 2 外部路径。当所有路径均为 Type 2 外部路径时，始终优先选择所通告的 Type 2 度量值最小的路径。（RFC2328）
:::

ASBR 按以下方式选择其作为外部路由通告的路由：

- [`redistribute`](/docs/cli-reference/routing/ospf/instance#redistribute) 选择所列类型的活动路由，例如静态路由或直连路由。未设置过滤器时，这些路由以外部类型 1 路由、度量值 1 进行通告。
- [`out-filter-chain`](/docs/cli-reference/routing/ospf/instance#out-filter-chain) 使所选路由通过[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)，该过滤器可以拒绝这些路由，或设置外部类型（`ospf-ext-type`）、度量值（`ospf-ext-metric`）及其他属性。
- 设置 `out-filter-chain` 而未设置 `redistribute` 时，过滤器会获取路由器的所有活动路由，包括管理网络等直连路由。应将 `redistribute` 与过滤器一起设置，或确保过滤器仅接受要通告的路由。

以下配置示例选择并重分发所有静态路由和 RIP 路由：

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.2.3.4 redistribute=static,rip
```

默认路由需要 [`originate-default`](/docs/cli-reference/routing/ospf/instance#originate-default) 参数：

```ros
/routing/ospf/instance
set v2inst originate-default=if-installed
```

默认路由遵循以下规则：

- 未设置 `originate-default` 时，与 `redistribute` 匹配的默认路由（例如使用 `redistribute=static` 的静态默认路由）会像其他已选中的路由一样被通告。
- 设置 `originate-default=never` 时，不会通告默认路由，即使它与 `redistribute` 匹配也是如此。
- 设置 `originate-default=always` 时，即使路由器没有默认路由，OSPF 也会通告 `0.0.0.0/0`。使用 `if-installed` 时，仅在路由器存在活动默认路由期间才通告 `0.0.0.0/0`。
- 由 `always` 或 `if-installed` 创建的默认路由同样会经过 `out-filter-chain`。过滤器可以设置其属性，例如 metric 和外部类型，而 `reject` 会将其移除。如果过滤器拒绝所有未明确接受的内容，也会移除该默认路由，因此当 OSPF 应通告默认路由时，请在过滤器中接受 `0.0.0.0/0`。

有关重分发值的完整列表，请参阅 [`/routing/ospf/instance`](/docs/cli-reference/routing/ospf/instance)。

## 路由汇总 {#route-summarization}

路由汇总是将多条路由合并为一条通告。区域间汇总在区域边界路由器（ABR）上进行，外部路由汇总在重分发路由的 ASBR 上进行。

应朝骨干区域方向进行汇总。这样，骨干区域会接收所有聚合后的路由，并将其以汇总后的形式注入其他区域。汇总分为两种类型：区域间汇总和外部路由汇总。

区域间路由汇总作用于区域边界（ABR）。它不适用于通过重分发注入 OSPF 的外部路由。默认情况下，ABR 会为特定区域中的每条路由创建一个汇总 LSA，并在相邻区域中通告该 LSA。

范围允许为多条路由仅创建一个汇总 LSA，并向相邻区域只发送一条通告，或完全抑制通告。

如果为某个范围配置了 [`advertise`](/docs/cli-reference/routing/ospf/area/range) 参数，那么只要特定区域在该范围下存在任何路由，就会为该范围通告一条汇总 LSA。否则（当 `advertise` 参数被禁用时），不会创建汇总 LSA，也不会在区域边界之外通告。

区域间路由汇总可在 [`/routing/ospf/area/range`](/docs/cli-reference/routing/ospf/area/range) 菜单中配置。

以两个区域为例：骨干区域和 area1。area1 中有若干条来自 10.0.0.0/16 范围的 /24 路由，既然可以汇总，就不必把每条 /24 子网都泛洪到骨干区域。在连接 area1 与骨干区域的路由器上，可以设置区域范围：

```ros
/routing/ospf/area/range
add prefix=10.0.0.0/16 area=area1 advertise=yes cost=10
```

[`advertise`](/docs/cli-reference/routing/ospf/area/range) 和 [`cost`](/docs/cli-reference/routing/ospf/area/range) 参数说明请参阅 [`/routing/ospf/area/range`](/docs/cli-reference/routing/ospf/area/range#cost)。

:::info
对于活动范围（即至少有一条来自指定区域的 OSPF 路由落在其内），会创建一条类型为 'blackhole' 的路由并将其安装到路由表中。
:::

外部路由汇总可通过使用[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)实现。沿用上一个示例，但 area1 已重分发来自其他协议的 /24 路由。要发送单个汇总 LSA，请添加[黑洞路由](/docs/cli-reference/ip/route)并配置适当的 [`/routing/filter/rule`](/docs/cli-reference/routing/filter/rule)，以仅接受汇总后的路由：

```ros
/ip/route/add dst-address=10.0.0.0/16 blackhole
/routing/ospf/instance
set v2inst out-filter-chain=ospf_out
/routing/filter/rule
add chain=ospf_out rule="if (dst == 10.0.0.0/16) {accept} else {reject}"
```

## 虚拟链路 {#virtual-link}

所有 OSPF 区域都必须连接到骨干区域，但有时物理连接不可行。为克服此限制，可通过 **虚拟链路** 在逻辑上连接区域。

使用虚拟链路的两种常见场景：

- 将分段的骨干区域连接起来。
- 连接与骨干区域没有直接连接的远程区域。

### 分区骨干网络 {#partitioned-backbone}

OSPF 允许通过虚拟链路连接骨干区域中不连续的部分。当两个独立的 OSPF 网络合并为一个大型网络时，可能需要这样做。可以在多个独立的 ABR 之间配置虚拟链路，这些 ABR 从各自一侧连接骨干区域，并且具有一个共同区域。

![Two backbone parts joined by a virtual link between R2 and R1 across area 1](/img/ef8fd4be4ae15662.jpg#gh-light-mode-only)
![Two backbone parts joined by a virtual link between R2 and R1 across area 1](/img/618a626465d2c05c.png#gh-dark-mode-only)

当不存在公共区域时，可以创建额外的区域作为传输区域。如上图所示。

当非骨干区域发生分区时，不需要使用虚链路。OSPF 不会主动尝试修复区域分区。区域发生分区后，每个组成部分都会成为一个独立的区域。骨干区域在这些新区域之间执行路由。部分目的地可通过**区域内**路由到达。区域分区需要使用**区域间**路由。

但是，要在分区后保持完整的路由，地址范围不得拆分到区域分区的多个组成部分中。

### 与骨干区域没有物理连接 {#no-physical-connection-to-a-backbone}

区域可能没有到骨干区域的物理连接。虚链路为断开连接的区域提供一条通往骨干区域的逻辑路径。必须在共享同一区域的两个 ABR 之间建立链路，并且其中一个 ABR 要连接到骨干区域。

![R3 in area 1, R2 between area 1 and area 2, R1 between area 2 and the backbone, and a virtual link from R2 to R1 across area 2](/img/e642c0bd34f2b743.jpg#gh-light-mode-only)
![R3 in area 1, R2 between area 1 and area 2, R1 between area 2 and the backbone, and a virtual link from R2 to R1 across area 2](/img/2a58e5cf11fcca93.png#gh-dark-mode-only)

R1 和 R2 都是 ABR，并且 R1 连接到骨干区域。Area2 将用作**传输区域**，R1 是进入骨干区域的**入口点**。必须在两台路由器上配置虚链路。

在 [`/routing/ospf/interface`](/docs/cli-reference/routing/ospf/interface) 菜单中添加虚拟链路配置。[`vlink-transit-area`](/docs/cli-reference/routing/ospf/interface#vlink-transit-area) 和 [`vlink-neighbor-id`](/docs/cli-reference/routing/ospf/interface#vlink-neighbor-id) 参数必须在两台路由器上都进行配置。根据图示的配置如下（R1 的 Router ID 为 1.1.1.1，R2 的为 2.2.2.2，且两者都配置了 `area2`）：

R1:

```ros
/routing/ospf/interface
add type=virtual-link area=backbone_v2 \
    vlink-transit-area=area2 vlink-neighbor-id=2.2.2.2
```

R2 未连接到骨干区域，因此它需要骨干区域来建立虚拟链路：

```ros
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
/routing/ospf/interface
add type=virtual-link area=backbone_v2 \
    vlink-transit-area=area2 vlink-neighbor-id=1.1.1.1
```
