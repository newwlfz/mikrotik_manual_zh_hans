---
title: "邻居关系"
description: "介绍邻居关系和邻接关系是如何形成的。"
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "邻居关系"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

OSPF 是一种链路状态协议，它将路由器接口视为一条 OSPF 链路。每当启动 OSPF 时，它都会将所有链路的状态添加到本地**链路状态数据库**中。

在 OSPF 网络完全可用之前，必须完成若干步骤：

- 邻居发现
- 数据库同步
- 路由计算

链路状态路由协议会分发并复制描述路由拓扑的数据库。链路状态协议的泛洪算法确保每台路由器都具有相同的链路状态数据库。路由表基于该数据库计算得出。

完成上述所有步骤后，每个邻居的链路状态数据库都包含完整的路由域拓扑（网络中有多少台其他路由器、路由器有多少个接口、路由器之间的链路连接哪些网络、每条链路的开销等）。

## 基本配置示例 {#basic-configuration-example}

要启动 OSPF v2 和 v3 实例，请添加实例和骨干区域：

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.2.3.4
add name=v3inst version=3 router-id=1.2.3.4
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
add name=backbone_v3 area-id=0.0.0.0 instance=v3inst
```

该模板匹配 OSPF 应发现邻居的接口。直接指定网络或接口。

```ros
/routing/ospf/interface-template
add networks=192.168.0.0/24 area=backbone_v2
add networks=2001:db8::/64 area=backbone_v3
add interfaces=ether1 area=backbone_v3
```

## OSPF 路由器之间的通信 {#communication-between-ospf-routers}

OSPF 在 IP 网络层上运行，协议号为 89。
目标 IP 地址设置为邻居的 IP 地址，或设置为 OSPF 组播地址之一：AllSPFRouters（224.0.0.5）或 AllDRouters（224.0.0.6）。这些地址将在本文后面介绍。
每个 OSPF 数据包均以标准的 24 字节头部开头。

<center>
```mermaid
flowchart LR

  subgraph OSPFH["<b>OSPF Header</b>"]
    OSPFHF["<b>Version</b>: 1byte<br/><b>Packet Type</b>: 1byte<br/><b>Packet Length</b>: 2bytes<br/><b>Router ID</b>: 4bytes<br/><b>Area ID</b>: 4bytes<br/><b>Checksum</b>: 2bytes<br/><b>AuthType</b>: 2bytes<br/><b>Authentication</b>: 8bytes"]
  end

  IPH["IP Header"] --> OSPFH --> DATA["Data"]
```
</center>

| 字段 | 说明 |
| :-- | :-- |
| **数据包类型** | OSPF 数据包有多种类型：Hello 数据包、数据库描述（DD）数据包、链路状态请求数据包、链路状态更新数据包和链路状态确认数据包。除 Hello 数据包外，所有这些数据包都用于链路状态数据库同步。 |
| **Router ID** | 除非手动配置，否则默认为路由器的某个 IP 地址。 |
| **Area ID** | 允许 OSPF 路由器将数据包关联到相应的 OSPF 区域。 |
| **校验和** | 允许接收路由器判断数据包在传输过程中是否损坏。 |
| **认证字段** | 这些字段允许接收路由器验证数据包内容未被修改，并确认数据包来自 OSPF 路由器，且该路由器的 Router ID 出现在该数据包中。 |

五种 OSPF 数据包类型可确保 LSA 在 OSPF 网络中正确泛洪：

- **Hello 数据包** - 发现 OSPF 邻居并建立邻接关系。
- **数据库描述（DD）** - 检查路由器之间的数据库同步。该数据包在建立邻接关系后进行交换。
- **链路状态请求（LSR）** - 请求邻居数据库中的最新部分。在 DD 交换后确定路由数据库中过期的部分。
- **链路状态更新（LSU）** - 携带一组按特定请求获取的链路状态记录。
- **链路状态确认（LSack）** - 确认其他数据包类型，以确保可靠通信。

## 邻居发现 {#neighbor-discovery}

OSPF 通过从已配置的接口定期发送 Hello 数据包来发现潜在的邻居。默认情况下，*Hello 数据包*每隔 10 秒发送一次。可以在 OSPF 接口设置中配置 [`hello-interval`](../../../../cli-reference/routing/ospf/interface-template.md#hello-interval) 来更改该间隔。当路由器收到邻居返回的、参数匹配的 Hello 数据包时，便得知存在一个邻居路由器。

Hello 数据包的发送和接收还使路由器能够检测邻居的故障。如果在 [`dead-interval`](../../../../cli-reference/routing/ospf/interface-template.md#dead-interval)（默认为 40 秒）内未收到 Hello 数据包，路由器会开始绕过该故障进行路由。“Hello”协议确保相邻路由器在 Hello interval 和 Dead interval 参数上保持一致，从而避免因未及时收到 Hello 数据包而误将链路断开的情况。

<center>
```mermaid
flowchart LR

  subgraph HDATA["<b>Hello Data</b>"]
  HDATAF["Netmask
    Hello Interval
    Options | Priority
    Dead Interval
    DR
    BDR
    1st neighbor ID"]
  end

  IPH["IP Header"] --> OSPFH["OSPF Header"] --> HDATA
```

</center>
| Field | Description |
| :-- | :-- |
| **Network mask** | The IP mask of the originating router's interface IP address. |
| **Hello interval** | The period between Hello packets (default 10s). |
| **Options** | OSPF options for neighbor information. |
| **Router priority** | An 8-bit value used to aid in the election of the DR and BDR (not set in point-to-point links). |
| **Router dead interval** | The time interval before the neighbor is considered down (by default, four times the Hello interval). |
| **DR** | The router ID of the current DR. |
| **BDR** | The router ID of the current BDR. |
| **Neighbor router IDs** | A list of router IDs for all the originating router's neighbors. |

在每种类型的网段上，Hello 协议的工作方式略有不同。在点对点网段上，只可能存在一个邻居，无需额外操作。但是，如果该网段上可能存在多个邻居，则会采取额外措施来提高 OSPF 的效率。

除非满足以下条件，否则两个路由器不会成为邻居：

- 路由器之间可以进行双向通信。这由 Hello 数据包的泛洪决定。
- 接口应属于同一区域。
- 接口应属于同一子网并具有相同的网络掩码，除非其网络类型配置为 **point-to-point**。
- 路由器应具有相同的认证选项，并交换相同的密码（如果有）。
- Hello 数据包中的 Hello 间隔和 Dead 间隔应相同。
- Hello 数据包中的外部路由和 NSSA 标志应相同。

:::info
**Network mask、Priority、DR 和 BDR** 字段仅在邻居通过广播或 **NBMA** 网段连接时使用。
:::

### 广播子网上的发现 {#discovery-on-broadcast-subnets}

连接到广播子网的节点可以发送单个数据包，该数据包会被所有其他连接的节点接收。这实现了自动配置和信息复制。广播子网的另一个重要能力是组播。借助该能力，可以发送单个数据包，并由配置为接收组播数据包的节点接收。OSPF 利用该能力查找 OSPF 邻居并检测双向连通性。

每个 OSPF 路由器都会加入 IP 组播组 **AllSPFRouters**（224.0.0.5）。随后，路由器会定期将其 Hello 数据包组播到 IP 地址 224.0.0.5。所有加入同一组的其他路由器都会收到组播的 Hello 数据包。这样，OSPF 路由器只需发送一个数据包，而无需向该网段上的每个邻居分别发送数据包，即可维护与所有其他 OSPF 路由器之间的关系。

这种方式具有以下几个优势：

- 通过组播或广播 Hello 数据包自动发现邻居。
- 与其他子网类型相比，占用的带宽更少。
- 在广播网段上，存在 n\*(n-1)/2 个邻居关系，但只需发送 n 个 Hello 即可维护这些关系。
- 如果广播网段具备组播能力，OSPF 运行时不会干扰广播网段上的非 OSPF 节点。
- 如果不支持组播能力，即使某个节点不是 OSPF 路由器，所有路由器也会收到广播的 Hello 数据包。

### NBMA 子网上的发现 {#discovery-on-nbma-subnets}

非广播多路访问（NBMA）网段与广播网段类似。它们支持多于两个路由器。唯一的区别是 NBMA 不支持数据链路广播能力。由于这一限制，OSPF 邻居必须首先通过配置来发现。在 RouterOS 中，静态邻居配置在 [`/routing/ospf/static-neighbor`](../../../../cli-reference/routing/ospf/static-neighbor.md) 菜单中进行设置。为减少 Hello 报文的数量，连接到 NBMA 子网的大多数路由器应将其路由器优先级设为 0（RouterOS 中默认即为 0）。有资格成为指定路由器（DR）的路由器应具有非 0 的优先级值。这可确保在 DR 和 BDR 选举期间，Hello 报文仅发送给有资格的路由器。

### PTMP 子网中的邻居发现 {#discovery-on-ptmp-subnets}

Point-to-MultiPoint 将网络视为点对点链路的集合。

按设计，PTMP 网络不具备广播能力，因此 OSPF 邻居必须首先通过配置来发现，这一点与 NBMA 网络相同。所有通信都通过在邻居之间直接发送单播数据包来完成。在 RouterOS 中，静态邻居配置在 [`/routing/ospf/static-neighbor`](../../../../cli-reference/routing/ospf/static-neighbor.md) 菜单中进行设置。点对多点子网上不选举指定路由器（DR）和备份指定路由器（BDR）。

对于支持广播的 PTMP 网络，可以使用名为“ptmp-broadcast”的混合类型。该网络类型使用组播 Hello 报文自动发现邻居，并检测邻居之间的双向通信。完成邻居检测后，“ptmp-broadcast”直接向已发现的邻居发送单播数据包。该模式与 RouterOS v6 的“ptmp”类型兼容。

## Master-Slave 关系 {#master-slave-relation}

在开始数据库同步之前，必须先建立用于交换信息的分层顺序，以确定哪台路由器先发送 **Database Descriptor**（**DD**）数据包（**Master**）。Master 路由器是 Router ID 较大的路由器。这是一种基于路由器 [`priority`](../../../../cli-reference/routing/ospf/interface-template.md#priority) 的关系，用于安排邻居之间的数据交换，不影响 DR/BDR 选举（**DR** 不必始终是 **Master**）。

## 数据库同步 {#database-synchronization}

OSPF 路由器之间的链路状态数据库同步非常重要。数据库不同步可能导致路由表计算错误，从而造成路由环路或黑洞。

OSPF 使用两种数据库同步方式：

- 初始数据库同步。
- 可靠泛洪。

当两个邻居之间的连接首次建立时，会发生*初始数据库同步*。OSPF 在邻居连接首次建立时使用显式数据库下载。此过程称为 **Database exchange**。OSPF 路由器不是发送整个数据库，而是在一系列 OSPF **Database Description (DD)** 数据包中仅发送其 LSA 头部。路由器只有在前一个数据包被确认后才会发送下一个 DD 数据包。当收到完整的 DD 数据包序列后，路由器便知道哪些 LSA 自己没有，哪些 LSA 较新。随后，路由器发送 **Link-State Request (LSR)** 数据包请求所需的 LSA，邻居则通过在 **Link-State Update (LSU)** 数据包中泛洪 LSA 来响应。收到所有更新后，邻居即被称为 **fully adjacent**。

可靠泛洪是另一种数据库同步方法。该方法用于邻接关系已建立，且 OSPF 路由器必须将 LSA 变更通知其他路由器的情况。当 OSPF 路由器收到这样的 Link State Update 时，会将新的 LSA 安装到链路状态数据库中，向发送方回送确认数据包，将 LSA 重新封装到新的 LSU 中，并发送到除接收接口外的所有接口。

OSPF 通过比较序列号来判断 LSA 是否为最新。序列号从 0x80000001 开始。数值越大，LSA 越新。每次泛洪该记录时，序列号都会递增，收到该更新的邻居会重置最大老化计时器。LSA 每 30 分钟刷新一次；若未刷新，LSA 将在数据库中保留至最大老化时间 60 分钟。

OSPF 邻居之间的数据库并不总是同步的。OSPF 根据网段决定数据库是否必须同步。例如，在点对点链路上，路由器之间的数据库始终同步。在以太网上，数据库仅在特定邻居对之间同步。

### 广播子网上的同步 {#synchronization-on-broadcast-subnets}

在广播网段上，存在 n\*(n-1)/2 个邻居关系。如果 OSPF 路由器尝试与子网上的每台 OSPF 路由器同步，则会有大量链路状态更新和确认通过该子网发送。

![](/img/008a6e7ffc3d37e4.jpg#gh-light-mode-only)
![](/img/dd4660348bc6d495.png#gh-dark-mode-only)

通过为每个广播子网选举一个 **指定路由器** 和一个 **备用指定路由器**，可解决此问题。所有其他路由器仅与这两个被选举出的路由器同步并建立邻接关系。此方法将邻接关系数量从 n\*(n-1)/2 减少到仅 2n-3。

右图展示了广播子网上的邻接关系形成过程。R1 是指定路由器，R2 是备用指定路由器。例如，如果 R3 要向 R1 和 R2 泛洪链路状态更新（LSU），该路由器会将 LSU 发送到 IP 组播地址 **AllDRouters**（224.0.0.6），而只有 DR 和 BDR 侦听此组播地址。随后，指定路由器发送发往 AllSPFRouters 的 LSU，以更新其余路由器。

#### DR 选举 {#dr-election}

DR 和 BDR 路由器根据 Hello 数据包中收到的数据进行选举。子网上的第一台 OSPF 路由器始终被选举为指定路由器（DR）。当加入第二台路由器时，它成为备份指定路由器（BDR）。当现有的 DR 或 BDR 失效时，将根据配置的路由器 [`priority`](../../../../cli-reference/routing/ospf/interface-template.md#priority) 选举新的 DR 或 BDR。优先级最高的路由器成为新的 DR 或 BDR。

担任指定路由器或备份指定路由器会消耗额外的资源。如果将 Router Priority 设置为 0，该路由器不参与选举过程。当某些较慢的路由器无法成为 DR 或 BDR 时，这一点很重要。

### NBMA 子网上的同步 {#synchronization-on-nbma-subnets}

NBMA 网络上的数据库同步与广播网络上的同步类似。会选举 DR 和 BDR。数据库最初仅与 DR 和 BDR 路由器交换，洪泛始终经过 DR。唯一的区别是，链路状态更新必须复制并分别发送到每台相邻路由器。
