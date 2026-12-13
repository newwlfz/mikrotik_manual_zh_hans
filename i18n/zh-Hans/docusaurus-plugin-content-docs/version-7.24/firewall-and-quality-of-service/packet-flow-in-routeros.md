---
title: "Packet Flow in RouterOS"
description: 'This page explains how data packets flow through MikroTik RouterOS, detailing the interaction between bridging, routing, MPLS decisions, and firewall chains. It includes diagrams illustrating packet processing stages from entry to exit points, along with descriptions of key components like routing tables and firewall chains.'
tags:
  - 'firewall'
  - 'packet-flow'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/packet-flow-in-routeros
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T07:42:56.286Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

更复杂的防火墙配置，或诸如流量优先级、路由策略这类需要借助多个 RouterOS 功能完成的复杂任务，都要求先弄清：这些功能如何协同工作？在什么时机、因何而发生什么？

RouterOS 数据包流程图和流程示例将尝试回答这些问题。

在单个图表中表示数据包的处理过程会非常复杂；因此，数据包流程图分为三个部分：

- 总体图。
- 详细的网桥、路由和 MPLS 流程图。
- 显示 prerouting、input、forward、output 和 postrouting 中各包含哪些功能、以及按何种顺序排列的图表。

### 整体数据包流程示意图 {#overall-packetflow-diagram}

先看整体示意图。它乍看之下较为复杂，但结合示例逐步梳理后就会清晰得多。

![](/img/54a08457cdf41791.svg)

示意图中央有 4 个框：桥接、路由、MPLS 决策和本地路由器进程。例如，如果数据包需要经路由器路由，其流向如下图所示。无需深入每个处理环节：数据包进入 in-interface，路由器判断其为 IP 流量且需要路由，数据包经过所有路由处理流程后从 out-interface 离开。

![](/img/47875864c1d4173f.webp)Let's take a look at another example that will illustrate what happens if the packet's destination is a router. For example, the in-interface receives an ICMP (ping) packet, its destination is the router itself, so the packet will go for *local-in* processing. After the packet is processed, an ICMP (ping) reply is generated inside the router *(local-out* processing) and will be sent out over the out-interface.

![](/img/c6b18c0d99ad79af.webp)A simple explanation of each box before we go further with examples:

- **物理 in-interface**：路由器接收数据包的起点。
- **逻辑 in-interface**：解封装后数据包的起点（来自隧道、IPsec 等）。
- **本地输入**：以路由器自身为目的地的数据包的终点。
- **接口 HTB (Hierarchical Token Bucket)**：接口队列。
- **物理 out-interface**：数据包真正发出前的最后一个节点。
- **逻辑 out-interface**：数据包封装前的最后一个节点（发往隧道、IPsec 等）。
- **本地输出**：路由器生成的数据包的起点。

现在深入查看网桥、MPLS 和路由流程内部发生的事情。

![](/img/3d82c42594228f6f.webp)

在继续举例之前，先简单说明每个方框的含义：

- **路由决策**：遍历路由表中的路由，查找与数据包目的 IP 地址匹配的条目。找到匹配项时，数据包会继续处理；未找到匹配项时，数据包会被丢弃。
- **MPLS 决策**：根据 MPLS 转发表决定如何处理数据包。
- **网桥决策**：网桥遍历 MAC 地址表，查找与数据包目的 MAC 地址匹配的条目。找到匹配项时，数据包会继续处理；未找到匹配项时，会创建数据包的多个副本并进行泛洪（从所有网桥端口发出）。单个数据包副本还会到达网桥 input 链，因为网桥接口本身就是众多目的地之一。使用 `vlan-filtering=yes` 时，由于 `/interface/bridge/vlan` 表而不被允许的数据包会在此阶段被丢弃。
- **use-ip-firewall**：网桥设置中的 '*use-ip-firewall'* 选项是否启用。
- **ipsec-policy**：数据包是否匹配任何已配置的 IPsec 策略。

#### Chains

RouterOS 由几个默认链组成。这些链可用于在不同环节过滤数据包：

- **PREROUTING** 链：此链中的规则适用于刚到达网络接口的数据包。此链存在于 *nat*、*mangle* 和 *raw* 表中。
- **INPUT** 链：此链中的规则适用于即将交给本地进程的数据包。此链存在于 *mangle* 和 *filter* 表中。
- **OUTPUT** 链：此处的规则适用于进程刚生成的数据包。此链存在于 *raw*、*mangle*、nat 和 *filter* 表中。
- **FORWARD** 链：此处的规则适用于通过当前主机路由的任何数据包。此链仅存在于 *mangle* 和 *filter* 表中。
- **POSTROUTING** 链：此链中的规则适用于刚离开网络接口的数据包。此链存在于 *nat* 和 *mangle* 表中。

prerouting、input、forward、output 和 postrouting 各块都包含更多功能，这些功能在数据包流程图的第三部分中说明：

![](/img/0724b7c10ff614e8.webp)

在进一步举例前，简单说明每个框：

- **Hotspot-in**：允许捕获原本会被连接跟踪丢弃的流量，这样即使网络设置混乱不全，Hotspot 功能也能提供连接。
- **RAW Prerouting**：RAW 表的 prerouting 链。
- **Connection tracking**：数据包由连接跟踪处理。
- **Mangle Prerouting**：Mangle prerouting 链。
- **Mangle Input**：Mangle input 链。
- **Filter Input**：防火墙的 filter input 链。
- **HTB Global**：Queue tree。
- **Simple Queues**：此功能可用于限制特定目标的流量。
- **TTL**：表示路由数据包的生存时间（TTL）在此处恰好减 1。若 TTL 变为 0，则丢弃该数据包。
- **Mangle Forward**：Mangle forward 链。
- **Filter Forward**：filter forward 链。
- **Accounting**：处理认证、授权和计费功能。
- **RAW Output**：RAW 表的 output 链。
- **Mangle Output**：Mangle output 链。
- **Filter Output**：防火墙的 filter output 链。
- **Routing Adjustment**：这是一种变通方法，可在 mangle 的 output 链中设置策略路由（routing-mark）。
- **Mangle Postrouting**：Mangle postrouting 链。
- **Src Nat**：网络地址转换的 srcnat 链。
- **Dst Nat**：网络地址转换的 dstnat 链。
- **Hotspot-out**：对返回客户端的数据包，撤销 hotspot-in 所做的全部处理。

### 路由数据包的流程 {#flow-of-routed-packet}

#### Forward

现在，以第一个示例为例，数据包经由路由器进行路由，下面进一步查看数据包会经过哪些处理环节：

前面已经了解到，数据包进入 in-interface，路由器判断它是 IP 数据包并需要进行路由，复杂的过程由此开始：

1. 数据包进入 prerouting 处理：
   1. 检查是否存在 hotspot，并按 hotspot 用途修改数据包。
   2. 让数据包经过 RAW prerouting 链处理。
   3. 将数据包送入连接跟踪处理。
   4. 让数据包经过 Mangle prerouting 链处理。
   5. 让数据包经过 NAT 的 dst-nat 链处理。
2. 让数据包经过路由表，以做出路由决策。
3. 数据包进入 forward 处理：
   1. 检查 TTL 值。
   2. 让数据包经过 Mangle forward 链处理。
   3. 让数据包经过 Filter forward 链处理。
   4. 将数据包送入 accounting 处理。
4. 数据包进入 postrouting 处理：
   1. 让数据包经过 Mangle postrouting 链处理。
   2. 让数据包经过 NAT 的 src-nat 链处理。
   3. 如果存在 hotspot，则撤销在 hotspot-in 中所做的任何修改。
   4. 让数据包经过 queue tree（HTB Global）处理。
   5. 让数据包经过 simple queues 处理。
5. 检查是否存在 IPsec，然后经过 IPsec 策略处理。

![](/img/8dac7fe74227e99a.webp)

![](/img/d45ef1f88a92f873.webp)

#### Input

前面已经了解到，数据包进入 in-interface，路由器判断它是 IP 数据包并需要进行路由，而复杂的处理流程就从这里开始：

1. 当数据包的目的地是路由器本身时（routing input），会经历非常类似的流程：数据包进入 prerouting 处理：
   1. - 检查是否存在 hotspot，并为 hotspot 使用而修改数据包。
   2. - 通过 RAW prerouting chain 处理数据包。
   3. - 让数据包经过 connection tracking。
   4. - 通过 Mangle prerouting chain 处理数据包。
   5. - 通过 NAT 的 dst-nat chain 处理数据包。
2. 让数据包经过路由表以做出路由决策。
3. 数据包进入 input 处理：
   1. - 通过 Mangle input chain 处理数据包。
   2. - 通过 Filter input chain 处理数据包。
   3. - 通过 queue tree（HTB Global）处理数据包。
   4. - 通过 simple queues 处理数据包。
4. 检查是否存在 IPsec，然后通过 IPsec policies 处理。

![](/img/8d210a14ee931fdf.webp)

![](/img/e4c27a683fe133ca.webp)

#### Output

或者当数据包由路由器自身产生时（routing output）：

1. 数据包由路由器自身产生。
   1. 数据包经过路由表以做出路由决策。
2. 数据包进入 output 处理。
   1. 通过 Bridge decision 处理数据包。
   2. 让数据包经过 connection tracking。
   3. 通过 Mangle output chain 处理数据包。
   4. 通过 Filter output chain 处理数据包。
   5. 将数据包送往 routing adjustment（policy routing）。
3. 数据包进入 postrouting 处理。
   1. - 通过 Mangle postrouting chain 处理数据包。
   2. - 通过 NAT 的 src-nat chain 处理数据包。
   3. - 如果存在 hotspot，则撤销在 hotspot-in 中所做的修改。
   4. - 通过 queue tree（HTB Global）处理数据包。
   5. - 通过 simple queues 处理数据包。
4. 检查是否存在 IPsec，然后通过 IPsec policies 处理。

![](/img/d7ee665d35fc59eb.webp)![](/img/bbe918f99502e362.webp)

### 桥接数据包流程 {#flow-of-bridged-packet}

下面讨论 RouterOS 中的一般桥接过程。大多数数据包始终遵循相同的处理路径，但在某些配置下（例如启用 VLAN filtering、horizon、STP、DHCP 或 IGMP snooping 时），部分数据包可能被以不同方式处理。更具体的信息请参阅桥接手册。

#### ![](/img/936d1582966e9a76.webp)

#### 网桥转发 {#bridge-forward}

网桥转发是指数据包从一个网桥端口转发到另一个网桥端口时发生的过程，本质上是在同一网络上连接多台设备。设备在 in-interface 上收到数据包后，会判定该 in-interface 是网桥端口，因此数据包会进入桥接处理过程：

1. 数据包经过网桥 NAT dst-nat 链，在此可以更改 MAC 目的地址和优先级；除此之外，数据包也可以被直接接受、丢弃或标记。
2. 检查网桥设置中的 use-ip-firewall 选项是否已启用。
3. 让数据包经过网桥主机表以做出转发决策。最终被泛洪的数据包（例如广播、组播、未知单播流量）会按每个网桥端口复制，然后在网桥 forward 链中进一步处理。当使用 `vlan-filtering=yes` 时，因 `/interface/bridge/vlan` 表而不被允许的数据包将在此阶段被丢弃。
4. 数据包经过网桥 filter forward 链，在此可以更改优先级，或直接将数据包接受、丢弃或标记。
5. 检查网桥设置中的 use-ip-firewall 选项是否已启用。
6. 数据包经过网桥 NAT src-nat 链，在此可以更改 MAC 源地址和优先级；除此之外，数据包也可以被直接接受、丢弃或标记。
7. 检查网桥设置中的 use-ip-firewall 选项是否已启用。

![](/img/19c0854c81bd23fd.webp)

:::info
**对于 RouterOS v6：**  
启用网桥 `vlan-filtering` 时，收到的未标记数据包可能会在“DST-NAT”块之前被封送到 VLAN 头中，这意味着可以使用 `mac-protocol=vlan` 和 `vlan-encap` 设置来过滤这些数据包。如果出接口的 `frame-types` 设置为 `admit-all` 或 `admit-only-untagged-and-priority-tagged`，则可能发生封送。

已标记的数据包可能会在“BRIDGING DECISION”块上被解封送，这意味着这些数据包将不再匹配 `mac-protocol=vlan` 和 `vlan-encap` 设置。如果数据包的 VLAN ID 与出端口的未标记 VLAN 成员关系匹配，则可能发生解封送。
  
**对于 RouterOS v7 及更高版本：**

启用网桥 `vlan-filtering` 时，收到的未标记数据包可能会在“BRIDGING-DECISION”块上被封送到 VLAN 头中，这意味着可以使用 `mac-protocol=vlan` 和 `vlan-encap` 设置来过滤这些数据包。如果出接口的 `frame-types` 设置为 `admit-all` 或 `admit-only-untagged-and-priority-tagged`，则可能发生封送。

已标记的数据包可能会在“BRIDGING DECISION”块上被解封送，这意味着这些数据包将不再匹配 `mac-protocol=vlan` 和 `vlan-encap` 设置。如果数据包的 VLAN ID 与出端口的未标记 VLAN 成员关系匹配，则可能发生解封送。
:::

#### 网桥输入 {#bridge-input}

网桥输入是指数据包的目的地为网桥接口时发生的过程。最常见的情况是，您需要访问运行在网桥接口上的某些服务（例如 DHCP Server），或者需要将流量路由到其他网络。最初的步骤与网桥转发过程类似：在 in-interface 上收到数据包后，设备判定 in-interface 是网桥端口，因此数据包会进入网桥处理流程：

1. 数据包经过网桥 NAT 的 dst-nat 链，在此可以修改 MAC 目的地址和优先级；除此之外，数据包也可以被直接接受、丢弃或标记。
2. 检查网桥设置中是否启用了 use-ip-firewall 选项。
3. 将数据包送入网桥主机表以做出转发决策。目的 MAC 地址与网桥 MAC 地址匹配的数据包将被送到网桥的 input 链。最终被泛洪的数据包（例如广播、组播、未知单播流量）也会到达网桥的 input 链，因为网桥接口本身就是众多目的地之一。
4. 数据包经过网桥 filter 的 input 链，在此可以修改优先级，也可以直接接受、丢弃或标记数据包。

![](/img/c086efd5882264c9.webp)

#### 网桥输出 {#bridge-output}

网桥输出是指数据包需要通过一个或多个网桥端口离开设备时所发生的过程。最常见的情况是网桥接口本身尝试访问连接到某个网桥端口的设备（例如运行在网桥接口上的 DHCP Server 响应 DHCP Client 时）。在数据包被 RouterOS 更高层的其他进程处理完毕，且设备最终确定输出接口是网桥之后，数据包便会进入网桥处理流程：

1. 将数据包送入网桥主机表以做出转发决策。最终被泛洪的数据包（例如广播、组播、未知单播流量）会按网桥端口复制，然后在网桥的 output 链中进一步处理。
2. 数据包经过网桥 filter 的 output 链，在此可以修改优先级，也可以直接接受、丢弃或标记数据包。
3. 数据包经过网桥 NAT 的 src-nat 链，在此可以修改 MAC 源地址和优先级；除此之外，数据包也可以被直接接受、丢弃或标记。
4. 检查网桥设置中是否启用了 use-ip-firewall 选项。

![](/img/c29c9ee3aa3a635e.webp)

#### 启用防火墙时的转发 {#forward-with-firewall-enabled}

在某些网络配置中，你可能需要为桥接流量在路由链上启用额外的处理，例如使用简单队列或 IP 防火墙。在网桥设置中启用 use-ip-firewall 即可完成此操作。请注意，额外的处理会占用更多 CPU 资源来处理这些数据包。所有步骤已在前面的要点中说明；下面是一个回顾：

1. 数据包经过网桥 NAT 的 dst-nat 链。
2. 启用 use-ip-firewall 选项后，数据包将在 prerouting 链中进一步处理。
3. 数据包进入 prerouting 处理。
4. 让数据包经过网桥主机表，以做出转发决策。
5. 数据包经过网桥过滤器 forward 链。
6. 启用 use-ip-firewall 选项后，数据包将在路由 forward 链中进一步处理。
7. 数据包进入路由 forward 处理。
8. 数据包经过网桥 NAT 的 src-nat 链。
9. 启用 use-ip-firewall 选项后，数据包将在 postrouting 链中进一步处理。
10. 数据包进入 postrouting 处理。

![](/img/ca8f80b20d2e4d28.webp)![](/img/f1ae5b79a33340c3.webp)

### 硬件卸载数据包的流程 {#flow-of-hardware-offloaded-packet}

在上一主题中，仅讨论了软件网桥，这种网桥需要主 CPU 处理才能将数据包转发到正确的网桥端口。大多数 MikroTik 设备都配备了专用交换硬件，即所谓的交换芯片或交换 ASIC。这样可以将部分网桥功能（例如网桥端口之间的数据包转发或数据包过滤）卸载到该专用硬件芯片，而无需消耗任何 CPU 资源。在 RouterOS 中，此功能称为网桥硬件（HW）卸载。不同 MikroTik 设备的交换芯片可能不同，每款芯片支持的功能集也各异，因此请务必查阅本文以获取更多详情：[网桥硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)。

![](/img/ea5afd533506de95.webp)

:::warning
当 out-interface 启用硬件卸载且网桥 Fast Path 未启用时，Interface HTB 将无法正常工作。
:::

![](/img/3fcb32a3b81fe833.webp)

- **交换决策**：很大程度上取决于交换机型号。该模块控制所有与交换相关的任务，例如主机学习、数据包转发、过滤、VLAN 标记/取消标记等。某些交换机配置会改变数据包流向。
- **switch-cpu port**：用于主 CPU 与其他交换机端口之间通信的专用交换机端口。请注意，除交换机菜单外，switch-cpu port 不会在 RouterOS 的其他任何位置显示。任何与软件相关的配置（例如 interface-list）都无法应用于该端口。到达 CPU 的数据包会自动关联到物理 in-interface。

不过，硬件卸载并不会将设备限制为仅使用硬件受限功能；相反，可以同时利用硬件和软件处理。但这需要深入理解数据包如何经过交换芯片，以及数据包究竟在何时被传递给主 CPU。

:::info
`/interface/ethernet/switch` 菜单及其子菜单中的交换机功能（如 ACL 规则、镜像、入向/出向速率限制、QoS 和 L3HW，VLAN 间路由除外）可能并不依赖网桥硬件卸载。因此，这些功能**可能**会应用于未在硬件卸载网桥中配置的接口。
:::

#### 交换机转发 {#switch-forward}

下面进一步讨论在启用网桥硬件卸载的情况下，数据包在单个交换机芯片上的两个交换端口之间转发的流程。这是最常见也最简单的示例：

1. 交换机检查入接口是否为硬件卸载接口。
2. 交换机让数据包经过交换机主机表，以做出转发决策。如果交换机找到与目标 MAC 地址匹配的表项，数据包便通过物理接口发出。最终被泛洪的数据包（例如广播、组播、未知单播流量）会被复制，并发送到每个硬件卸载的交换机端口。

![](/img/dddbd2a9528c75c7.webp)

#### Switch to CPU Input

This process takes place when a packet is received on a physical interface and it is destined for the switch-cpu port for further software processing. There are two paths to the switch-cpu. One is where hardware offloading and switching are not even used (e.g. a standalone interface for routing or a bridged interface but with deliberately disabled HW offloading), so the packet is simply passed further for software processing. Another path is taken when hardware offloading is active on the in-interface. This will cause the packet to pass through the switching decision and there are various reasons why the switch might forward the packet to the switch-cpu port:

- A packet's destination MAC address matches a local MAC address, e.g. when a packet is destined to a local bridge interface.
- A packet might get flooded to all switch ports including the switch-cpu port, e.g. when broadcast, multicast, or unknown unicast traffic is received.
- A switch might have learned that some hosts can only be reached through the CPU (switch-cpu port learning is discussed in the next section), e.g. when a bridge contains HW and non-HW offloaded interfaces, such as wireless, EoIP, and even Ethernet interfaces.
- A packet is intentionally copied to the switch-cpu, e.g. for a packet inspection.
- A packet is triggered by the switch configuration and should be processed in software, e.g. DHCP or IGMP snooping.

See the packet walkthrough when an in-interface is hardware offloaded:

1. The switch checks whether the in-interface is a hardware offloaded interface.
2. Runs a packet through the switch host table to make a forwarding decision. In case any of the above-mentioned points are true, the packet gets forwarded to the switch-cpu port.
3. The packet exits through the switch-cpu port and it will be further processed by the RouterOS packet flow.

![](/img/aa47730474667b9a.webp)

:::warning
Any received packet that was flooded by the switch chip will not get flooded again by the software bridge to the same HW offloaded switch group. This prevents the formation of duplicate packets.
:::

#### CPU Output to Switch

This process takes place when a packet exits the RouterOS software processing and is received on the switch-cpu port. Again, there are two paths the packet can take. One path is where hardware offloading and switching are not even used (e.g. a standalone interface for routing or a bridged interface but with deliberately disabled HW offloading), so the packet is simply sent out through the physical out-interface. Another path is taken when hardware offloading is active on the out-interface. This will cause the packet to pass through the switching decision. Just like any other switch port, the switch will learn the source MAC addresses from packets that are received on the switch-cpu port. This does come in handy when a bridge contains HW and non-HW offloaded interfaces, so the switch can learn which frames should be forwarded to the CPU. See the packet walkthrough when an out-interface is hardware offloaded:

1. A packet that exits the RouterOS software processing is received on the switch-cpu port.
2. The switch checks whether the out-interface is a hardware offloaded interface.
3. The switch runs a packet through the switch host table to make a forwarding decision. If the switch finds a match for the destination MAC address, the packet is sent out through the physical interface. A packet that ends up being flooded (e.g. broadcast, multicast, unknown unicast traffic) gets multiplied and sent out to every hardware offloaded switch port.

![](/img/c2e413d83e995a03.webp)

:::warning
A software bridge that sends a flooded packet through HW offloaded interfaces will only send a single packet copy per HW offloaded switch group rather than per HW offloaded interface. The actual flooding will be done by the switch chip; this prevents the formation of duplicate packets.
:::

### Flow of MPLS Packet

![](/img/3dc66d654b4ce06e.webp)

#### Pop Label

![](/img/7a74ba782936be6d.webp)

#### Switch Label

![](/img/ea6fa4d9db09d154.webp)

#### Push Label

![](/img/87c77c70ffb17ec1.webp)

### MPLS IP VPN

In VPNv4 setups a packet arriving at the PE router that needs to be forwarded to the CE router is not a typical "forward".

If incoming label and destination are bound to the VRF Then after MPLS label is popped and:

- The Destination address is local to the router, then the packet is moved to LOCAL\_IN.
- The Destination address is in the CE network, then the packet is moved to LOCAL\_OUT.

:::danger
Forwarded packets from MPLS cloud to the CE network will not show up in forward.
:::

For example, traffic from src:111.15.0.1 to dst:111.13.0.1

```text
[admin@CCR2004_2XS] /mpls/forwarding-table> print 
Flags: L - LDP, P - VPN
Columns: LABEL, VRF, PREFIX, NEXTHOPS
#   LABEL  VRF      PREFIX         NEXTHOPS                                                                                                           
0 P    17  myVrf    111.13.0.0/24  
4 L    20  main     203.0.113.2    { label=impl-null; nh=111.11.0.1; interface=sfp-sfpplus1 }
[admin@CCR2004_2XS] /mpls/forwarding-table>                                                           
...

[admin@CCR2004_2XS] /ip/route> print detail 
Flags: D - dynamic; X - disabled, I - inactive, A - active; c - connect, s - static, r - rip, b - bgp, o - ospf, i - is-is, d - dhcp, v - vpn, m - modem, y - bgp-mpls-vpn; 
H - hw-offloaded; + - ecmp 

   DAc   dst-address=111.11.0.0/24 routing-table=main gateway=sfp-sfpplus1 immediate-gw=sfp-sfpplus1 distance=0 scope=10 suppress-hw-offload=no 
         local-address=111.11.0.2%sfp-sfpplus1 
   DAc   dst-address=203.0.113.1/32 routing-table=main gateway=lo immediate-gw=lo distance=0 scope=10 suppress-hw-offload=no local-address=203.0.113.1%lo 
   DAo   dst-address=203.0.113.2/32 routing-table=main gateway=111.11.0.1%sfp-sfpplus1 immediate-gw=111.11.0.1%sfp-sfpplus1 distance=110 scope=20 target-scope=10 
         suppress-hw-offload=no 
   DAc   dst-address=111.13.0.0/24 routing-table=myVrf gateway=sfp-sfpplus2@myVrf immediate-gw=sfp-sfpplus2 distance=0 scope=10 suppress-hw-offload=no 
         local-address=111.13.0.2%sfp-sfpplus2@myVrf 
   DAy   dst-address=111.15.0.0/24 routing-table=myVrf gateway=203.0.113.2 immediate-gw=111.11.0.1%sfp-sfpplus1 distance=200 scope=40 target-scope=30 suppress-hw-offload=no [admin@CCR2004_2XS] /ip/route>              
```

The packet will be seen in the output and postrouting chains, because now it is a locally originated packet with source MAC address equal to vrfInterface:

```text
08:10:55 firewall,info output: in:(unknown 0) out:sfp-sfpplus2, connection-state:established src-mac f2:b5:e9:17:18:3b, proto ICMP (type 8, code 0), 111.15.0.1->111.13.0.1, len 56
08:10:55 firewall,info postrouting: in:myVrf out:sfp-sfpplus2, connection-state:established src-mac f2:b5:e9:17:18:3b, proto ICMP (type 8, code 0), 111.15.0.1->111.13.0.1, len 56
```

On the other hand, packets routed in the direction CE→PE will be seen in the "forward" as any other routed IP traffic before being sent to the MPLS:

```text
 08:10:55 firewall,info prerouting: in:sfp-sfpplus2 out:(unknown 0), connection-state:established src-mac dc:2c:6e:46:f8:93, proto ICMP (type 0, code 0), 111.13.0.1->111.15.0.1, len 56
 08:10:55 firewall,info forward: in:sfp-sfpplus2 out:sfp-sfpplus1, connection-state:established src-mac dc:2c:6e:46:f8:93, proto ICMP (type 0, code 0), 111.13.0.1->111.15.0.1, len 56
 08:10:55 firewall,info postrouting: in:sfp-sfpplus2 out:sfp-sfpplus1, connection-state:established src-mac dc:2c:6e:46:f8:93, proto ICMP (type 0, code 0), 111.13.0.1->111.15.0.1, len 56
 
```

But there can be an exception. If the destination IP of the reply packet is local to the router and connection tracking is performing NAT translation then connection tracking will "force" the packet to move through the firewall prerouting/forward/postrouting chains.

### Logical Interfaces

So far we have looked at examples when in or out interfaces are actual physical interfaces (Ethernet, wireless), but how will packets flow if the router receives tunnel encapsulated packets?

![](/img/91fe801fb891e2c4.webp)

Let's assume that there is an IPIP packet coming into the router. Since it is a regular IPv4 packet it will be processed through all routing-related facilities ( until "J" in the diagram). Then the router will look if the packet needs to be decapsulated. In this case, it is an IPIP packet so "yes" send the packet to decapsulation. After that the packet will go another loop through all the facilities but this time as a decapsulated IPv4 packet.

It is very important because the packet actually travels through the firewall twice, so if there is a strict firewall, then there should be "accept" rules for IPIP encapsulated packets as well as decapsulated IP packets.

:::info
Packet encapsulation and decapsulation using a bridge with enabled `vlan-filtering` do not relate to logical interfaces. See more details in the bridging section.
:::

### IPSec Policies

Let's take a look at another tunnel type - IPSec. This type of VPN does not have logical interfaces but is processed in a similar manner.

Instead of logical interfaces, packets are processed through IPSec policies. After routing decision (2) and input firewall processing (3), the router tries to match the source and destination to the IPsec policy. When policy matches the packet, it is sent to decryption (5). After the decryption, the packet enters PREROUTING processing again (6) and starts another processing loop, but now with the decapsulated packet.

![](/img/4dea6a04e6bb6979.webp)

The same process applies to encapsulation but in reverse order. The first IP packet gets processed through facilities, then matched against IPsec policies (5), encapsulated (6), and then sent to processing on the second loop (7-10).

![](/img/4b030c78a10265d8.webp)

## Fast Path

From what we learned so far, it is quite obvious that such packet processing takes a lot of CPU resources. To speed things up FastPath was introduced in the first RouterOS v6. What it does is it skips processing in the Linux kernel, basically trading some RouterOS functionality for performance. For FastPath to work, interface driver support and specific configuration conditions are required.

### How Fast Path Works

FastPath is an interface driver extension that allows a driver to talk directly to specific RouterOS facilities and skip all others.

![](/img/be678c125b183720.svg)

The packet can be forwarded by a fast path handler only if at least the source interface supports a fast path. For complete fast-forwarding, destination interface support is also required.

Currently, RouterOS has the following FastPath handlers:

- IP traffic processing
- FastTrack
- Traffic Generator
- MPLS
- Bridge

FastPath handler is used if the following conditions are met:

- Firewall rules are not configured.
- Simple queue or queue trees with *parent=global* are not configured.
- Mesh or metarouter interface is not configured.
- Sniffer or torch is not running.
- Connection tracking is not active.
- IP accounting is disabled.
- VRFs are not configured (`/ip/vrf` is empty).
- A hotspot is not used (`/ip/hotspot` has no interfaces).
- IPSec policies are not configured.
- `/tool/mac-scan` is not actively used.
- `/tool/ip-scan` is not actively used.

:::warning
Packets will travel the FastPath way if FastTrack is used no matter whether the above conditions are met.
:::

FastPath caches IPv4 and IPv6 routes by destination address, not by L4 ports or inner headers. Therefore the ECMP `l4` and `l3-inner` policies do not provide per-flow distribution for FastPath-cached traffic.

Traffic Generator automatically uses FastPath if the interface supports this feature.

Currently, MPLS fast-path applies to MPLS switched traffic (frames that enter the router as MPLS and must leave the router as MPLS) and VPLS endpoints that do VPLS encap/decap. Other MPLS ingress and egress will operate as before.

A Bridge handler is used if the following conditions are met:

- There are no bridge Calea, filter, NAT rules.
- *use-ip-firewall* is disabled.
- No mesh, MetaRouter interface configuration.
- sniffer, torch, and traffic generator are not running.
- bridge vlan-filtering is disabled (condition is removed since RouterOS version 7.2).
- bridge dhcp-snooping is disabled.

:::warning
FastPath on the vlan-filtering bridge does NOT support priority-tagged packets (packets with VLAN header but VLAN ID = 0). Those packets are redirected via a slow path.
:::

Interfaces that support FastPath:

| RouterBoard | Interfaces |
| :-- | :-- |
| **RB6xx series** | ether1,2 |
| **RB800** | ether1,2 |
| **RB1100 series** | ether1-11 |
| **All devices** | Ethernet interfaces |
|  | wireless interfaces |
|  | bridge interfaces |
|  | VLAN, VRRP interfaces |
|  | bonding interfaces (RX only) |
|  | PPPoE, L2TP interfaces |
|  | EoIP, GRE, IPIP, VXLAN interfaces. |
|  | VPLS (starting from v7.17) |

EoIP, Gre, IPIP, VXLAN and L2TP interfaces have a per-interface setting *allow-fast-path.* Allowing a fast path on these interfaces has a side effect of bypassing firewall, connection tracking, simple queues, queue tree with parent=global, IP accounting, IPsec, hotspot universal client, vrf assignment for encapsulated packets that go through a fast-path. Also, packet fragments cannot be received in FastPath.

:::info
Whether FastPath is being used can be verified with `/interface/print stats-detail`
:::

The only interface queue that guarantees FastPath is only-hardware-queue. If you need an interface queue other than hardware then the packet will not go fully FastPath, but there is not a big impact on performance, as "interface queue" is the last step in the packet flow.

The packet may go Half-FastPath by switching from FastPath to SlowPath, but not the other way around. So, for example, if the receiving interface has FastPath support, but the out interface does not, then the router will process the packet by FastPath handlers as far as it can and then proceed with SlowPath. If the receiving interface does not support FastPath but the out interface does, the packet will be processed by SlowPath all the way through the router.

![](/img/4af1f73d77c10a2d.webp)

## FastTrack

Fasttrack can be decoded as Fast Path + Connection Tracking. It allows marking connections as "fast-tracked", marking packets that belong to a fast-tracked connection will be sent the fast-path way. The connection table entry for such a connection now will have a fast-tracked flag.

![](/img/aa98e5eb14f84662.webp)

:::warning
FastTrack packets bypass firewall, connection tracking, simple queues, queue tree with parent=global, ip traffic-flow, IP accounting, IPSec, hotspot universal client, VRF assignment, so it is up to the administrator to make sure FastTrack does not interfere with other configuration!
:::

To mark a connection as fast-tracked, a new action was implemented "*fasttrack-connection"* for firewall filter and mangle. Currently, only TCP and UDP connections can be fast-tracked and to maintain connection tracking entries, some random packets will still be sent to a slow path. This must be taken into consideration when designing firewalls with "fasttrack" enabled.

The FastTrack handler also supports source and destination NAT, so special exceptions for NATed connections are not required.

:::danger
Traffic that belongs to a fast-tracked connection travels in FastPath, which means that it will not be visible by other router L3 facilities (firewall, queues, IPsec, IP accounting, VRF assignment, etc). Fasttrack lookups route before routing marks have been set, so it works only with the main routing table.
:::

The easiest way to start using this feature on home routers is to enable "fasttrack" for all *established, related* connections:

```ros
/ip/firewall/filter 
add chain=forward action=fasttrack-connection connection-state=established,related \
  comment="fasttrack established/related"
add chain=forward action=accept connection-state=established,related \
  comment="accept established/related"
```

Notice that the first rule marks established/related connections as fast-tracked, the second rule is still required to accept packets belonging to those connections. The reason for this is that, as was mentioned earlier, some random packets from fast-tracked connections are still sent through the slow pathway and only UDP and TCP are fast-tracked, but we still want to accept packets for other protocols.

![](/img/eb9e99053f1967f1.webp)![](/img/6940cdf22b657bb5.webp)

After adding the "FastTrack" rule, a special dummy rule appeared at the top of the list. This is not an actual rule, it is for visual information showing that some of the traffic is traveling FastPath and will not reach other firewall rules.

:::warning
FastTrack can process packets only in the main routing table so it is the system administrator's duty to not FastTrack connections that are going through a non-main routing table (thus connections that are processed with mangle action=mark-routing rules). Otherwise packets might be misrouted through the main routing table.
:::

These rules appear as soon as there is at least one fast-tracked connection tracking entry and will disappear after the last fast-tracked connection times out in the connection table.

:::warning
The connection is FastTracked until a connection is closed, timed out or the router is rebooted.
:::

#### Configuration example: excluding specific host, from being Fast-Tracked

```ros
/ip/firewall/filter
add action=accept chain=forward connection-state=established,related src-address=192.168.88.111
add action=accept chain=forward connection-state=established,related dst-address=192.168.88.111
add action=fasttrack-connection chain=forward connection-state=established,related hw-offload=no
add action=accept chain=forward connection-state=established,related
```

In this example, we exclude host 192.168.88.111 from being Fast-tracked, by first accepting it with the firewall rule, both for source and destination. The idea is - not allowing the traffic to reach the FastTrack action.

Note: the "exclusion" rules must be placed before fasttrack filters; order is important.

#### Requirements

FastTrack is active if the following conditions are met:

- No mesh, metarouter interface configuration.
- Sniffer, torch, and traffic generator are not running.
- `/tool/mac-scan` is not actively used.
- `/tool/ip-scan` is not actively used.
- FastPath and Route cache are enabled under IP/Settings (route cache condition does not apply to RouterOS v7 or newer).
- Bridge FastPath is enabled if a connection is going over the bridge interface.

## Packet flow for the visually impaired

The following document in DOCX format describes the diagram in a way optimized for visually impaired people. The descriptions are by Apex CoVantage care of Benetech. They are not being updated.

- [Packet flow, optimized document.](https://box.mikrotik.com/f/673207754e4d40638fae/?dl=1)
