---
title: "Areas and Virtual Links"
description: 'Understand the concept of OSPF areas and virtual links.'
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T01:15:24.423Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

![](/img/9ea2d8342282c898.png#gh-light-mode-only)
![](/img/5a10dfe626a5e2b8.png#gh-dark-mode-only)

每个 OSPF 区域都有一个唯一的 32 位标识（Area ID）。Area ID 为 0.0.0.0 的区域（称为骨干区域）是主区域，其他任何区域都应连接到该区域。连接到多个区域的路由器称为 **ABR**（区域边界路由器），其主要职责是在所连接的区域之间进行汇总和更新抑制。连接到另一个路由域的路由器称为 **ASBR**（自治系统边界路由器）。

每个区域都有自己的链路状态数据库，由 router-LSAs 和 network-LSAs 组成，用于描述该区域内所有路由器如何互连。该区域拓扑的详细信息对其他所有区域均不可见。Router-LSAs 和 network-LSAs 不会泛洪到该区域边界之外。区域边界路由器（**ABR**s）通过 OSPF summary-LSAs 将地址信息从一个区域泄漏到另一个区域。这使路由器在将数据转发到另一区域的目的地时可以选择最佳的区域边界路由器，这一过程称为**区域内路由**。有关路由表计算方式的详细信息，请参阅[路由表计算](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/routing-calculation)。

区域间的路由信息交换本质上是一种距离矢量算法。为防止出现算法收敛问题（例如计数到无穷），所有区域都必须直接连接到**骨干区域**，从而形成简单的中心辐射式拓扑。骨干区域的 area-ID 始终为 0.0.0.0，且不能更改。有关路由决策过程的更多信息，请参阅[路由决策](/docs/user-guides/routing-and-networking-protocols/routing-decision)。

在 [`/routing/ospf/area`](/docs/cli-reference/routing/ospf/area) 菜单中配置 RouterOS 区域。例如，以下是一个 ABR 路由器的配置，该路由器连接了多个区域、一个 Stub 区域和一个默认区域：

```ros
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
add name=stub_area area-id=1.1.1.1 instance=v2inst type=stub
add name=another_area area-id=2.2.2.2 instance=v2inst type=default
```

OSPF 可以具有 5 种区域类型，通过 [`type`](/docs/cli-reference/routing/ospf/interface-template#type) 参数配置。每种区域类型定义了该区域支持哪些类型的 LSA：

- Standard/default - OSPF 数据包可在此区域中传输。它支持 1、2、3、4 和 5 类 LSA。
- Backbone - 如前所述，这是其他任何区域连接的主区域。它基本上与标准区域相同，但以 ID 0.0.0.0 标识。
- [Stub](#stub-area) - 此区域不接受任何外部路由。
- [Totally stubby](#totally-stubby-area) - Stub 区域的一种变体。
- [Not-so-stubby (NSSA)](#nssa) - Stub 区域的一种变体。

## LSA 类型 {#lsa-types}

在继续深入了解每种区域类型之前，请先熟悉 LSA 类型：

- ***type 1*** - （Router LSA）由区域内的路由器发送，包含直连链路的列表。这些 LSA 不会跨越 ABR 或 ASBR。
- ***type 2*** - （Network LSA）为区域内的每个“传输网络”生成。传输网络至少有两台直连的 OSPF 路由器。以太网就是传输网络的一个示例。Type 2 LSA 列出组成该传输网络的各台直连路由器，并由 DR 生成。
- ***type 3*** - （Summary LSA）由 ABR 发送 Type 3 Summary LSA。Type 3 LSA 将某个区域所拥有的网络通告给 OSPF AS 中的其余区域。默认情况下，OSPF 会为源区域内定义的每个子网通告 Type 3 LSA，这可能导致泛洪问题。应在 ABR 上使用手动汇总。
- ***type 4*** - （ASBR-Summary LSA）通告 ASBR 地址并指明 ASBR 所在的位置，通告的是其地址而不是其路由表。
- ***type 5*** - （External LSA）通告通过 ASBR 学习到的路由，并泛洪到除 Stub 区域以外的所有区域。该 LSA 分为两个子类型：***external type 1*** 和 ***external type 2***。
- ***type 6*** - （Group Membership LSA）为 OSPF 的多播扩展而定义，RouterOS 不使用。
- ***type 7*** - Type 7 LSA 向 ABR 通告导入 NSSA 区域的外部路由。随后，区域边界路由器将这些 LSA 转换为 **type 5** 外部 LSA，并泛洪到 OSPF 网络的其余部分。
- ***type 8*** - External Attributes LSA（OSPFv2）/ link-local LSA（OSPFv3）。
- ***type 9*** - Link-Local Scope Opaque（OSPFv2）/ Intra Area Prefix LSA（OSPFv3）。此类型的 LSA 不会泛洪到本地（子）网络之外。
- ***type 10*** - Area Local Scope Opaque。此类型的 LSA 不会泛洪到其所属区域的范围之外。
- ***type 11*** - Opaque LSA，在整个 AS 内泛洪（作用域与 **type 5** 相同）。它不会在 Stub 区域和 NSSA 中泛洪。

:::note
如果没有任何 ASBR，网络中就没有 LSA Type 4 和 Type 5。
:::

## 标准区域 {#standard-area}

该区域支持 1、2、3、4 和 5 类 LSA。

![](/img/9645f9b3ee7f9728.jpg#gh-light-mode-only)
![](/img/40a928bda151d8ac.png#gh-dark-mode-only)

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

## 末梢区域 {#stub-area}

末梢区域的主要用途是防止此类区域承载外部路由。从这些区域到外部世界的路由基于[默认路由](#external-routing-information-and-default-route)。末梢区域可减小区域内的数据库规模，并降低区域内路由器的内存需求。

![](/img/cfd7aadcf0fea194.jpg#gh-light-mode-only)
![](/img/68d33098a30f4218.png#gh-dark-mode-only)

末梢区域有一些限制。ASBR 路由器不能位于该区域内部，并且末梢区域不能用作虚链路的传输区域。存在这些限制的原因是末梢区域被配置为不承载外部路由。

该区域支持 1、2 和 3 类 LSA。

参见上一示例。Area1 被配置为末梢区域，这意味着路由器 R2 和 R3 除了默认路由之外，不会从骨干区域收到任何路由信息。

R1:

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.0.0.1
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
add name=area1 area-id=1.1.1.1 type=stub instance=v2inst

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

如果未设置 [`default-cost`](/docs/cli-reference/routing/ospf/area#default-cost) 参数，则不会产生末梢区域的 type-3 默认 LSA。

## 完全末梢区域 {#totally-stubby-area}

完全末梢区域是末梢区域的扩展。完全末梢区域会阻止外部路由和汇总（区域间）路由进入该区域。只有区域内路由会被注入该区域。完全末梢区域通过附加 [`no-summaries`](/docs/cli-reference/routing/ospf/area#no-summaries) 标志配置为末梢区域。该区域支持 Type 1、Type 2 LSA，以及带默认路由的 Type 3 LSA。

```ros
/routing/ospf/area
add name=totally_stubby_area area-id=1.1.1.1 instance=v2inst type=stub no-summaries
```

## NSSA

非完全末梢区域（NSSA）适用于需要注入外部路由，但不需要注入 type 5 LSA 路由的情况。有关 NSSA 的 RFC 参考，另请参阅 [了解 OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/understanding-ospf#supported-standards)。

![](/img/2679895c4a889aa5.jpg#gh-light-mode-only)
![](/img/6550f8718446a2a6.png#gh-dark-mode-only)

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
add name=v2inst version=2 router-id=1.0.0.2
/routing/ospf/area
add name=area1 area-id=1.1.1.1 type=nssa instance=v2inst
/routing/ospf/interface-template
add networks=10.0.1.0/24 area=area1
```

:::info
虚拟链路不能跨越 NSSA 区域使用。使用 [`nssa-translator`](/docs/cli-reference/routing/ospf/area#nssa-translator) 参数来控制 type-7 到 type-5 LSA 的转换。
:::

## 外部路由信息和默认路由 {#external-routing-information-and-default-route}

在 OSPF 路由域的边缘，可以发现运行其他某种路由协议的路由器，称为 **AS 边界路由器（ASBR）**。这些路由器的职责是：将从其他路由协议学习到的路由信息导入 OSPF 路由域。外部路由可根据度量值类型分两个不同级别导入。

- Type1 - OSPF 度量值是内部 OSPF 开销与外部路由开销之和。
- Type2 - OSPF 度量值仅等于外部路由开销。

:::tip
Type 1 外部路径始终优先于 Type 2 外部路径。当所有路径均为 Type 2 外部路径时，始终优先选择所通告的 Type 2 度量值最小的路径。（RFC2328）
:::

外部路由可通过多种方式导入，并按下列顺序处理：

- Select routes that match the [`redistribute`](/docs/cli-reference/routing/ospf/instance#redistribute) or [`originate-default`](/docs/cli-reference/routing/ospf/instance#originate-default) instance parameter.
- If an output routing filter chain is specified:
  - If the [`redistribute`](/docs/cli-reference/routing/ospf/instance#redistribute) or [`originate-default`](/docs/cli-reference/routing/ospf/instance#originate-default) parameter was used, process only selected routes.
  - Otherwise, process all active routes.
- Process selected routes in the [`out-filter-select`](/docs/cli-reference/routing/ospf/instance#out-filter-select).

A [routing filter](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering) is still necessary to set route cost and type (when needed).

The configuration example picks and redistributes all static and RIP routes:

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.2.3.4 redistribute=static,rip
```

Redistribution of the default route is a special case where the `originate-default` parameter should be used:

```ros
/routing/ospf/instance
set v2inst originate-default=if-installed
```

When redistribution is controlled by the `originate-default` and `redistribute` parameters, it introduces some corner cases for default route filtering.

- If `redistribute` is enabled, pick all routes matching the redistribute parameters.
- If `originate-default=never`, a default route will be rejected.
- Run selected routes (or all routes if the redistribute parameter is not set) through [`out-filter-select`](/docs/cli-reference/routing/ospf/instance#out-filter-select) (if configured).
- Run selected routes through [`out-filter-chain`](/docs/cli-reference/routing/ospf/instance#out-filter-chain) (if configured). See [`/routing/filter`](/docs/cli-reference/routing/filter/chain) for the routing filter reference.
- If [`originate-default`](/docs/cli-reference/routing/ospf/instance#originate-default) is set to `always` or `if-installed`:
  - OSPF creates a fake default route without attributes.
  - Run this route through [`out-filter-chain`](/docs/cli-reference/routing/ospf/instance#out-filter-chain) where attributes can be applied, but the action is ignored (always accept).

For a complete list of redistribution values, see [`/routing/ospf/instance`](/docs/cli-reference/routing/ospf/instance).

## Route Summarization

Route summarization is a consolidation of multiple routes into one single advertisement. It is done at the area boundaries (Area Border Routers).

You should summarize in the direction of the backbone. That way, the backbone receives all the aggregated routes and injects them into other areas already summarized. Two types of summarization exist: inter-area and external route summarization.

Inter-area route summarization works on area boundaries (ABRs). It does not apply to external routes injected into OSPF by using redistribution. By default, the ABR creates a summary LSA for each route in a specific area and advertises it in adjacent areas.

Ranges allow creating only one summary LSA for multiple routes and sending only a single advertisement into adjacent areas, or suppressing advertisements altogether.

If a range is configured with the [`advertise`](/docs/cli-reference/routing/ospf/instance) parameter, a single summary LSA is advertised for each range if the specific area has any routes under the range. Otherwise (when the `advertise` parameter is disabled), no summary LSAs are created and advertised outside area boundaries.

Inter-area route summarization can be configured from the [`/routing/ospf/area/range`](/docs/cli-reference/routing/ospf/area/range) menu.

Consider two areas, backbone and area1. Area1 has several /24 routes from the 10.0.0.0/16 range, and you do not have to flood the backbone area with each /24 subnet when it can be summarized. On the router connecting area1 with the backbone, you can set up the area range:

```ros
/routing/ospf/area/range
add prefix=10.0.0.0/16 area=area1 advertise=yes cost=10
```

See [`/routing/ospf/area/range`](/docs/cli-reference/routing/ospf/area/range) for the [`advertise`](/docs/cli-reference/routing/ospf/instance) and [`cost`](/docs/cli-reference/routing/ospf/interface-template#cost) parameter references.

:::info
For an active range (i.e. one that has at least one OSPF route from the specified area falling under it), a route with the type 'blackhole' is created and installed in the routing table.
:::

External route summarization can be achieved by using [routing filters](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering). Consider the same example as the previous one, except area1 has redistributed /24 routes from other protocols. To send a single summarized LSA, add a [blackhole route](/docs/cli-reference/ip/route) and configure an appropriate [`/routing/filter/rule`](/docs/cli-reference/routing/filter/chain) to accept only the summarized route:

```ros
/ip/route/add dst-address=10.0.0.0/16 blackhole
/routing/ospf/instance
set v2inst out-filter-chain=ospf_out
/routing/filter/rule
add chain=ospf_out rule="if (dst == 10.0.0.0/16) {accept} else {reject}"
```

## Virtual Link

All OSPF areas must be attached to the backbone area, but sometimes the physical connection is not possible. To overcome this limitation, areas can be attached logically by using **virtual links**.

There are two common scenarios when virtual links can be used:

- To glue together the fragmented backbone area.
- To connect a remote area without a direct connection to the backbone.

### Partitioned Backbone

OSPF allows linking of discontinuous parts of the backbone area by using virtual links. This might be required when two separate OSPF networks are merged into one large network. Virtual links can be configured between separate ABRs touching the backbone area from each side and having a common area.

![](/img/ef8fd4be4ae15662.jpg#gh-light-mode-only)
![](/img/618a626465d2c05c.png#gh-dark-mode-only)

The additional area could be created to become a transit area when a common area does not exist. It is illustrated in the previous image.

Virtual links are not required for non-backbone areas when they get partitioned. OSPF does not actively attempt to repair area partitions. Each component simply becomes a separate area when an area becomes partitioned. The backbone performs routing between the new areas. Some destinations are reachable through **intra-area** routing. The area partition requires **inter-area** routing.

However, to maintain full routing after the partition, an address range must not be split across multiple components of the area partition. Consider using [BFD](/docs/user-guides/routing-and-networking-protocols/unicast/bfd) for faster failure detection on virtual links.

### No Physical Connection to a Backbone

An area might not have a physical connection to the backbone. A virtual link provides a logical path to the backbone for the disconnected area. A link must be established between two ABRs sharing a common area, with one ABR connected to the backbone.

![](/img/e642c0bd34f2b743.jpg#gh-light-mode-only)
![](/img/2a58e5cf11fcca93.png#gh-dark-mode-only)

Both R1 and R2 are ABRs, and R1 is connected to the backbone area. Area2 will be used as a **transit area**, and R1 is the **entry point** into the backbone area. A virtual link must be configured on both routers.

Add virtual link configuration in the [`/routing/ospf/interface`](/docs/cli-reference/routing/ospf/interface) menu. The [`vlink-transit-area`](/docs/cli-reference/routing/ospf/interface#vlink-transit-area) and [`vlink-neighbor-id`](/docs/cli-reference/routing/ospf/interface#vlink-neighbor-id) parameters must be configured on both routers. The configuration based on the diagram is as follows:

R1:

```ros
/routing/ospf/interface
add vlink-transit-area=area2 area=backbone_v2 type=virtual-link vlink-neighbor-id=2.2.2.2
```

R2:

```ros
/routing/ospf/interface
add vlink-transit-area=area2 area=backbone_v2 type=virtual-link vlink-neighbor-id=1.1.1.1
```
