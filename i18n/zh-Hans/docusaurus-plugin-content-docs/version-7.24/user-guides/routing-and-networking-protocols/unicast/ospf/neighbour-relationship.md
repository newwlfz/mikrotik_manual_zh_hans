---
title: "Neighbor Relationship"
description: 'Introduction on how neighbor relationships and adjacencies are formed.'
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T01:15:24.423Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

OSPF 通过从已配置的接口定期发送 Hello 数据包来发现潜在的邻居。默认情况下，*Hello 数据包*每隔 10 秒发送一次。可以在 OSPF 接口设置中配置 [`hello-interval`](/docs/cli-reference/routing/ospf/interface-template#hello-interval) 来更改该间隔。当路由器收到邻居返回的、参数匹配的 Hello 数据包时，便得知存在一个邻居路由器。

Hello 数据包的发送和接收还使路由器能够检测邻居的故障。如果在 [`dead-interval`](/docs/cli-reference/routing/ospf/interface-template#dead-interval)（默认为 40 秒）内未收到 Hello 数据包，路由器会开始绕过该故障进行路由。“Hello”协议确保相邻路由器在 Hello interval 和 Dead interval 参数上保持一致，从而避免因未及时收到 Hello 数据包而误将链路断开的情况。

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

非广播多路访问（NBMA）网段与广播网段类似。它们支持多于两个路由器。唯一的区别是 NBMA 不支持数据链路广播能力。由于这一限制，OSPF 邻居必须首先通过配置来发现。在 RouterOS 中，静态邻居配置在 [`/routing/ospf/static-neighbor`](/docs/cli-reference/routing/ospf/static-neighbor) 菜单中进行设置。为减少 Hello 报文的数量，连接到 NBMA 子网的大多数路由器应将其路由器优先级设为 0（RouterOS 中默认即为 0）。有资格成为指定路由器（DR）的路由器应具有非 0 的优先级值。这可确保在 DR 和 BDR 选举期间，Hello 报文仅发送给有资格的路由器。

### PTMP 子网中的邻居发现 {#discovery-on-ptmp-subnets}

Point-to-MultiPoint 将网络视为点对点链路的集合。

按设计，PTMP 网络不具备广播能力，因此 OSPF 邻居必须首先通过配置来发现，这一点与 NBMA 网络相同。所有通信都通过在邻居之间直接发送单播数据包来完成。在 RouterOS 中，静态邻居配置在 [`/routing/ospf/static-neighbor`](/docs/cli-reference/routing/ospf/static-neighbor) 菜单中进行设置。点对多点子网上不选举指定路由器（DR）和备份指定路由器（BDR）。

For PTMP networks with broadcast support, a hybrid type named "ptmp-broadcast" can be used. This network type uses multicast Hellos to discover neighbors automatically and detect bidirectional communication between neighbors. After neighbor detection, "ptmp-broadcast" sends unicast packets directly to the discovered neighbors. This mode is compatible with the RouterOS v6 "ptmp" type.

## Master-Slave Relation

Before database synchronization can begin, a hierarchical order for exchanging information must be established to determine which router sends **Database Descriptor** (**DD**) packets first (**Master**). The master router is the one with the higher Router ID. This is a router [`priority`](/docs/cli-reference/routing/ospf/interface-template#priority)-based relation for arranging the exchange of data between neighbors, and it does not affect DR/BDR election (the **DR** does not always have to be the **Master**).

## Database Synchronization

Link-state database synchronization between OSPF routers is very important. Unsynchronized databases can lead to incorrectly calculated routing tables which could cause routing loops or black holes.

OSPF uses two types of database synchronization:

- Initial database synchronization.
- Reliable flooding.

When the connection between two neighbors first comes up, *initial database synchronization* occurs. OSPF uses explicit database download when neighbor connections first come up. This procedure is called **Database exchange**. Instead of sending the entire database, the OSPF router sends only its LSA headers in a sequence of OSPF **Database Description (DD)** packets. The router will send the next DD packet only when the previous packet is acknowledged. When an entire sequence of DD packets has been received, the router knows which LSAs it does not have and which LSAs are more recent. The router then sends **Link-State Request (LSR)** packets requesting desired LSAs, and the neighbor responds by flooding LSAs in **Link-State Update (LSU)** packets. After all the updates are received, neighbors are said to be **fully adjacent**.

Reliable flooding is another database synchronization method. This method is used when adjacencies are already established and the OSPF router must inform other routers about LSA changes. When the OSPF router receives such a Link State Update, it installs a new LSA in the link-state database, sends an acknowledgment packet back to the sender, repackages the LSA in a new LSU, and sends it out to all interfaces except the receiving interface.

OSPF determines if LSAs are up to date by comparing sequence numbers. Sequence numbers start with 0x80000001. The larger the number, the more recent the LSA is. A sequence number is incremented each time the record is flooded, and the neighbor receiving the update resets the Maximum age timer. LSAs are refreshed every 30 minutes, but without a refresh, an LSA remains in the database for the maximum age of 60 minutes.

Databases are not always synchronized between all OSPF neighbors. OSPF decides whether databases must be synchronized depending on the network segment. For example, on point-to-point links, databases are always synchronized between routers. On Ethernet networks, databases are synchronized between certain neighbor pairs.

### Synchronization on Broadcast Subnets

On the broadcast segment, n\*(n-1)/2 neighbor relations exist. A huge amount of Link State Updates and Acknowledgments would be sent over the subnet if the OSPF router tries to synchronize with each OSPF router on the subnet.

![](/img/008a6e7ffc3d37e4.jpg#gh-light-mode-only)
![](/img/dd4660348bc6d495.png#gh-dark-mode-only)

This problem is solved by electing one **Designated Router** and one **Backup Designated Router** for each broadcast subnet. All other routers synchronize and form adjacencies only with those two elected routers. This approach reduces the number of adjacencies from n\*(n-1)/2 to only 2n-3.

The image on the right illustrates adjacency formations on broadcast subnets. R1 is the Designated Router and R2 is the Backup Designated Router. For example, if R3 wants to flood Link State Update (LSU) to both R1 and R2, the router sends LSU to the IP multicast address **AllDRouters** (224.0.0.6) and only DR and BDR listen to this multicast address. Then the Designated Router sends LSU addressed to AllSPFRouters, updating the rest of the routers.

#### DR Election

DR and BDR routers are elected from data received in the Hello packet. The first OSPF router on a subnet is always elected as the Designated Router. When a second router is added, it becomes the Backup Designated Router. When an existing DR or BDR fails, a new DR or BDR is elected based on the configured router [`priority`](/docs/cli-reference/routing/ospf/interface-template#priority). The router with the highest priority becomes the new DR or BDR.

Being a Designated Router or Backup Designated Router consumes additional resources. If Router Priority is set to 0, the router does not participate in the election process. This is important when certain slower routers cannot be DR or BDR.

### Synchronization on NBMA Subnets

Database synchronization on NBMA networks is similar to synchronization on broadcast networks. DR and BDR are elected. Databases are initially exchanged only with DR and BDR routers, and flooding always goes through the DR. The only difference is that Link State Updates must be replicated and sent to each adjacent router separately.
