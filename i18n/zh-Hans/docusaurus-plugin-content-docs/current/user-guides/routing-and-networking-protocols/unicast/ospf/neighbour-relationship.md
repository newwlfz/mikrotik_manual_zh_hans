---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship"
sidebar_position: 2
title: "邻居关系"
description: "介绍邻居关系和邻接关系是如何形成的。"
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "邻居关系"
---

OSPF 是一种链路状态协议，它将路由器接口视为一条 OSPF 链路。每当启动 OSPF 时，它都会将所有链路的状态添加到本地**链路状态数据库**中。

在 OSPF 网络完全可用之前，必须完成若干步骤：

- 邻居发现
- 数据库同步
- 路由计算

链路状态路由协议会分发并复制描述路由拓扑的数据库。链路状态协议的泛洪算法确保每台路由器都具有相同的链路状态数据库。路由表基于该数据库计算得出。

完成上述所有步骤后，每个邻居的链路状态数据库都包含完整的路由域拓扑（网络中有多少台其他路由器、路由器有多少个接口、路由器之间的链路连接哪些网络、每条链路的开销等）。

## OSPF 中的接口 {#interfaces-in-ospf}

接口模板决定 OSPF 在哪些接口上发送 Hello 数据包并发现邻居。模板可以按名称或网络匹配接口。以下任一个模板都会把同一条链路加入区域 1（名为 `area1` 的区域）：第一个模板按接口名称匹配，第二个模板按接口上某个地址所在的网络匹配：

```ros
/routing/ospf/interface-template
add area=area1 interfaces=ether4
```

```ros
/routing/ospf/interface-template
add area=area1 networks=10.0.12.0/30
```

[OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) 包含 OSPFv2 和 OSPFv3 在三台路由器上的完整配置。

## OSPF 路由器之间的通信 {#communication-between-ospf-routers}

OSPF 在 IP 网络层上运行，协议号为 89。
目标 IP 地址设置为邻居的 IP 地址，或设置为 OSPF 组播地址之一：AllSPFRouters（224.0.0.5）或 AllDRouters（224.0.0.6）。这些地址将在本文后面介绍。
每个 OSPF 数据包均以标准的 24 字节头部开头。

```mermaid
flowchart LR

  subgraph OSPFH["<b>OSPF Header</b>"]
    OSPFHF["<b>Version</b>: 1byte<br/><b>Packet Type</b>: 1byte<br/><b>Packet Length</b>: 2bytes<br/><b>Router ID</b>: 4bytes<br/><b>Area ID</b>: 4bytes<br/><b>Checksum</b>: 2bytes<br/><b>AuthType</b>: 2bytes<br/><b>Authentication</b>: 8bytes"]
  end

  IPH["IP Header"] --> OSPFH --> DATA["Data"]
```

| 字段 | 描述 |
| :-- | :-- |
| **数据包类型** | 存在多种 OSPF 数据包类型：Hello 数据包、Database Description (DD) 数据包、Link-State Request 数据包、Link-State Update 数据包和 Link-State Acknowledgment 数据包。除 Hello 数据包外，其余数据包均用于链路状态数据库同步。 |
| **Router ID** | 发送该数据包的路由器的 Router ID。 |
| **Area ID** | 使 OSPF 路由器能够将该数据包关联到相应的 OSPF 区域。 |
| **校验和** | 使接收方路由器能够判断数据包在传输过程中是否损坏。 |
| **认证字段** | 这些字段使接收方路由器能够验证数据包的内容未被修改，并且该数据包来自数据包中所含 Router ID 对应的 OSPF 路由器。 |

五种 OSPF 数据包类型可确保 LSA 在 OSPF 网络中正确泛洪：

- **Hello packet** - 发现 OSPF 邻居并建立邻接关系。
- **Database Description (DD)** - 描述链路状态数据库的内容。邻居在建立邻接关系时会交换 DD 数据包（`ExStart` 和 `Exchange` 状态）。
- **Link-State Request (LSR)** - 请求邻居数据库中最新的一部分内容。过时的路由数据库部分在 DD 交换之后确定。
- **Link-State Update (LSU)** - 携带一组专门请求的链路状态记录。
- **Link-State Acknowledgment (LSack)** - 确认其他类型的数据包，以确保通信可靠。

## 邻居发现 {#neighbor-discovery}

OSPF 通过从已配置的接口定期发送 Hello 数据包来发现潜在的邻居。默认情况下，*Hello 数据包*每隔 10 秒发送一次。可以在 OSPF 接口设置中配置 [`hello-interval`](/docs/cli-reference/routing/ospf/interface-template#hello-interval) 来更改该间隔。当路由器收到邻居返回的、参数匹配的 Hello 数据包时，便得知存在一个邻居路由器。

Hello 数据包的发送和接收还使路由器能够检测邻居的故障。如果在 [`dead-interval`](/docs/cli-reference/routing/ospf/interface-template#dead-interval)（默认为 40 秒）内未收到 Hello 数据包，路由器会开始绕过该故障进行路由。“Hello”协议确保相邻路由器在 Hello interval 和 Dead interval 参数上保持一致，从而避免因未及时收到 Hello 数据包而误将链路断开的情况。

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

| Field | Description |
| :-- | :-- |
| **Network mask** | 发起方路由器接口 IP 地址的 IP 掩码。 |
| **Hello interval** | Hello 数据包之间的间隔（默认 10s）。 |
| **Options** | 用于邻居信息的 OSPF 选项。 |
| **Router priority** | 一个 8 位值，用于协助选举 DR 和 BDR（在点对点链路中不设置）。 |
| **Router dead interval** | 在邻居被视为失效之前的时间间隔（默认为 Hello 间隔的四倍）。 |
| **DR** | 当前 DR 的路由器 ID。 |
| **BDR** | 当前 BDR 的路由器 ID。 |
| **Neighbor router IDs** | 发起方路由器所有邻居的路由器 ID 列表。 |

在每种类型的网段上，Hello 协议的工作方式略有不同。在点对点网段上，只可能存在一个邻居，无需额外操作。但是，如果该网段上可能存在多个邻居，则会采取额外措施来提高 OSPF 的效率。

除非满足以下条件，否则两个路由器不会成为邻居：

- 路由器之间可以双向通信。当路由器在邻居的 Hello 数据包的邻居列表中看到自己的 Router ID 时，即表明它已确认这一点。在此之前，邻居保持在 `Init` 状态。
- 接口应属于同一区域。
- 接口应属于同一子网并具有相同的网络掩码，除非其 network-type 配置为 **point-to-point**。
- 路由器应具有相同的认证选项并交换相同的密码（若有）。
- Hello 数据包中的 Hello 和 Dead 间隔应相同。
- Hello 数据包中的外部路由和 NSSA 标志应相同。

:::info
**Priority、DR 和 BDR** 字段仅在选举 DR 的网络、广播网络和 **NBMA** 网络上才有意义。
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

非广播多路访问（NBMA）网段与广播网段类似。它们支持两个以上的路由器。唯一的区别在于 NBMA 不支持数据链路层的广播能力。由于这一限制，OSPF 邻居必须最初通过配置来发现。在 RouterOS 中，静态邻居配置在 [`/routing/ospf/static-neighbor`](/docs/cli-reference/routing/ospf/static-neighbor) 菜单中设置。对连接到 NBMA 子网且不应成为 DR 或 BDR 的路由器，将 Router Priority 设置为 0，仅在应成为 DR 或 BDR 的路由器上保留非 0 的优先级。NBMA 接口的默认优先级同样为 128。优先级为 0 时，路由器永远不会成为 DR 或 BDR。

### PTMP 子网上的发现 {#discovery-on-ptmp-subnets}

Point-to-MultiPoint 将网络视为点对点链路的集合。

按设计，PTMP 网络不具备广播能力，因此 OSPF 邻居必须首先通过配置来发现，这一点与 NBMA 网络相同。所有通信都通过在邻居之间直接发送单播数据包来完成。在 RouterOS 中，静态邻居配置在 [`/routing/ospf/static-neighbor`](/docs/cli-reference/routing/ospf/static-neighbor) 菜单中进行设置。点对多点子网上不选举指定路由器（DR）和备份指定路由器（BDR）。

对于支持广播的 PTMP 网络，可以使用名为“ptmp-broadcast”的混合类型。该网络类型使用组播 Hello 自动发现邻居，并检测邻居之间的双向通信。邻居发现完成后，“ptmp-broadcast”直接向已发现的邻居发送单播数据包。

## 主从关系 {#master-slave-relation}

在数据库同步开始之前，两个邻居决定由哪一方控制**数据库描述**（**DD**）数据包的交换（即**主**（**Master**））。双方一开始都声称自己是主角色。Router ID 较高的路由器成为主，另一台路由器则以主的 DD 序列号继续作为从（slave）。接口 [`priority`](/docs/cli-reference/routing/ospf/interface-template#priority) 与此无关，主从关系不影响 DR/BDR 选举（**DR** 不必是 **Master**）。

## 数据库同步 {#database-synchronization}

OSPF 路由器之间的链路状态数据库同步非常重要。数据库不同步可能导致路由表计算错误，从而造成路由环路或黑洞。

OSPF 使用两种数据库同步方式：

- 初始数据库同步。
- 可靠泛洪。

当两个邻居之间的连接首次建立时，会发生*初始数据库同步*。OSPF 在邻居连接首次建立时使用显式数据库下载。此过程称为 **Database exchange**。OSPF 路由器不是发送整个数据库，而是在一系列 OSPF **Database Description (DD)** 数据包中仅发送其 LSA 头部。路由器只有在前一个数据包被确认后才会发送下一个 DD 数据包。当收到完整的 DD 数据包序列后，路由器便知道哪些 LSA 自己没有，哪些 LSA 较新。随后，路由器发送 **Link-State Request (LSR)** 数据包请求所需的 LSA，邻居则通过在 **Link-State Update (LSU)** 数据包中泛洪 LSA 来响应。收到所有更新后，邻居即被称为 **fully adjacent**。

可靠泛洪是另一种数据库同步方法。该方法用于邻接关系已建立，且 OSPF 路由器必须将 LSA 变更通知其他路由器的情况。当 OSPF 路由器收到这样的 Link State Update 时，会将新的 LSA 安装到链路状态数据库中，向发送方回送确认数据包，将 LSA 重新封装到新的 LSU 中，并发送到除接收接口外的所有接口。

OSPF 通过比较序列号判断 LSA 是否为最新。序列号从 0x80000001 开始。数值越大，LSA 越新。始发路由器每次生成新版本的 LSA 时都会递增序列号。LSA 在数据库中的存留时间会不断增加。始发路由器大约每 30 分钟使用新的序列号刷新其每条 LSA，未刷新的 LSA 在达到 60 分钟的最大老化时间时会被删除。

OSPF 邻居之间的数据库并不总是同步的。OSPF 根据网段决定数据库是否必须同步。例如，在点对点链路上，路由器之间的数据库始终同步。在以太网上，数据库仅在特定邻居对之间同步。

### 广播子网上的同步 {#synchronization-on-broadcast-subnets}

在广播网段上，存在 n\*(n-1)/2 个邻居关系。如果 OSPF 路由器尝试与子网上的每台 OSPF 路由器同步，则会有大量链路状态更新和确认通过该子网发送。

![Six routers on a broadcast segment: R1 is the DR and R2 the BDR, every other router has an adjacency with both](/img/008a6e7ffc3d37e4.jpg#gh-light-mode-only)
![Six routers on a broadcast segment: R1 is the DR and R2 the BDR, every other router has an adjacency with both](/img/dd4660348bc6d495.png#gh-dark-mode-only)

该问题通过为每个广播子网选举一个**指定路由器**和一个**备份指定路由器**来解决。所有其他路由器仅与这两个选举出的路由器同步并建立邻接关系。此方法将邻接关系数量从 n\*(n-1)/2 减少到仅 2n-3。既不是 DR 也不是 BDR 的两台路由器（`dr-other`）彼此保持在 `TwoWay` 邻居状态，仅与 DR 和 BDR 达到 `Full`。

上图说明了广播子网上的邻接关系形成过程。R1 是指定路由器，R2 是备份指定路由器。例如，如果 R3 要将链路状态更新（LSU）泛洪到 R1 和 R2，则该路由器会将 LSU 发送到 IP 组播地址 **AllDRouters**（224.0.0.6），并且只有 DR 和 BDR 侦听此组播地址。然后，指定路由器发送以 AllSPFRouters 为目的地址的 LSU，更新其余路由器。

#### DR 选举 {#dr-election}

DR 和 BDR 路由器根据 Hello 数据包中接收到的数据进行选举。当 OSPF 在广播或 NBMA 接口上启动时，该接口会在 dead interval 时间内保持 `waiting` 状态，并在参与选举前侦听现有的 DR。同时启动的路由器会选举具有最高 [`priority`](/docs/cli-reference/routing/ospf/interface-template#priority) 的路由器作为 DR，选举下一个作为 BDR。优先级相同时，Router ID 较高的路由器胜出。在子网上单独启动的路由器成为 DR，下一个路由器成为 BDR。选举不是抢占式的：优先级较高的路由器不会从正在工作的 DR 或 BDR 手中接管角色。当 DR 发生故障或退出选举时，BDR 成为 DR，其余路由器中优先级最高者成为新的 BDR。默认优先级为 128。

担任指定路由器或备份指定路由器会消耗额外资源。优先级为 0 的路由器不参与选举，也永远不会成为 DR 或 BDR。对于不应承担该角色的路由器（例如，邻居较多的网段上速度较慢的路由器），请将其优先级设置为 0。

### NBMA 子网上的同步 {#synchronization-on-nbma-subnets}

NBMA 网络上的数据库同步与广播网络上的同步类似。会选举 DR 和 BDR。数据库最初仅与 DR 和 BDR 路由器交换，洪泛始终经过 DR。唯一的区别是，链路状态更新必须复制并分别发送到每台相邻路由器。
