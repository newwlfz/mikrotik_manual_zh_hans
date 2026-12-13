---
title: "RouterOS 中的数据包流程"
description: "本页说明数据包如何在 MikroTik RouterOS 中流转，并详细描述网桥、路由、MPLS 决策与防火墙链之间的交互。页面包含示意图，展示从入口到出口各阶段的数据包处理过程，同时说明路由表和防火墙链等关键组件。"
tags:
  - 'firewall'
  - 'packet-flow'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/packet-flow-in-routeros
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:12:36.587Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "RouterOS 中的数据包流程"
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

#### 切换到 CPU 输入 {#switch-to-cpu-input}

当在物理接口上收到数据包，且该数据包的目标是 switch-cpu 端口以进行进一步的软件处理时，就会执行此过程。通向 switch-cpu 的路径有两条。一条是甚至不使用硬件卸载和交换的情况（例如，用于路由的独立接口，或已桥接但有意禁用硬件卸载的接口），因此数据包只是被继续传递以进行软件处理。另一条路径是在入接口上启用了硬件卸载时采用的。这会使数据包经过交换决策，并且交换机会出于多种原因将数据包转发到 switch-cpu 端口：

- 数据包的目标 MAC 地址与本地 MAC 地址匹配，例如当数据包的目标是本地网桥接口时。
- 数据包可能被泛洪到所有交换机端口（包括 switch-cpu 端口），例如当收到广播、组播或未知单播流量时。
- 交换机可能已学习到某些主机只能通过 CPU 访问（switch-cpu 端口学习将在下一节讨论），例如当网桥包含硬件卸载和非硬件卸载接口（如无线、EoIP，甚至以太网接口）时。
- 数据包被有意复制到 switch-cpu，例如用于数据包检查。
- 数据包由交换机配置触发，并应在软件中处理，例如 DHCP 或 IGMP snooping。

当入接口启用硬件卸载时，请参阅数据包处理流程：

1. 交换机会检查 in-interface 是否为硬件卸载接口。
2. 让数据包经过交换机主机表以作出转发决策。如果上述任一情况成立，数据包会被转发到 switch-cpu 端口。
3. 数据包从 switch-cpu 端口发出，并将由 RouterOS 数据包流程进一步处理。

![](/img/aa47730474667b9a.webp)

:::warning
任何已由交换机芯片泛洪的接收数据包，都不会再由软件网桥泛洪到同一硬件卸载交换机组。这可防止形成重复数据包。
:::

#### CPU 输出到交换机 {#cpu-output-to-switch}

当数据包离开 RouterOS 软件处理流程并在 switch-cpu 端口上收到时，会发生此过程。同样，数据包可能走两条路径。一条路径是完全不使用硬件卸载和交换功能（例如用于路由的独立接口，或已桥接但有意禁用硬件卸载的接口），此时数据包直接从物理 out-interface 发送出去。另一条路径是在 out-interface 上启用硬件卸载时采用的路径。这将使数据包经过交换决策。与任何其他交换机端口一样，交换机会从 switch-cpu 端口接收到的数据包中学习源 MAC 地址。当网桥同时包含硬件卸载和非硬件卸载接口时，这确实很有用，因为交换机可以学习哪些帧应转发到 CPU。请参阅 out-interface 为硬件卸载时的数据包处理流程：

1. 从 RouterOS 软件处理路径发出的数据包会在 switch-cpu 端口上被接收。
2. 交换机会检查 out-interface 是否为硬件卸载接口。
3. 交换机会让数据包经过交换机 host table 以做出转发决策。如果交换机找到与目的 MAC 地址匹配的表项，数据包就会通过物理接口发送出去。最终被泛洪的数据包（例如广播、组播、未知单播流量）会被复制并发送到每个 HW offloaded 交换机端口。

![](/img/c2e413d83e995a03.webp)

:::warning
软件网桥通过 HW offloaded 接口发送泛洪数据包时，每个 HW offloaded 交换机组只会发送一份数据包副本，而不是每个 HW offloaded 接口各发一份。实际的泛洪由交换芯片完成；这样可以防止产生重复数据包。
:::

### MPLS 数据包流程 {#flow-of-mpls-packet}

![](/img/3dc66d654b4ce06e.webp)

#### Pop Label

![](/img/7a74ba782936be6d.webp)

#### 交换机标签 {#switch-label}

![](/img/ea6fa4d9db09d154.webp)

#### Push Label

![](/img/87c77c70ffb17ec1.webp)

### MPLS IP VPN

在 VPNv4 环境中，到达 PE 路由器且需要转发到 CE 路由器的数据包并不是典型的“forward”。

如果入站标签和目的地址绑定到 VRF，则在 MPLS 标签被弹出后：

- 目的地址为路由器本地地址，则将数据包移至 LOCAL\_IN。
- 目的地址位于 CE 网络，则将数据包移至 LOCAL\_OUT。

:::danger
从 MPLS 云转发到 CE 网络的数据包不会显示在 forward 中。
:::

例如，从 src:111.15.0.1 到 dst:111.13.0.1 的流量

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

该数据包将出现在 output 和 postrouting 链中，因为此时它已是本地产生的数据包，其源 MAC 地址等于 vrfInterface：

```text
08:10:55 firewall,info output: in:(unknown 0) out:sfp-sfpplus2, connection-state:established src-mac f2:b5:e9:17:18:3b, proto ICMP (type 8, code 0), 111.15.0.1->111.13.0.1, len 56
08:10:55 firewall,info postrouting: in:myVrf out:sfp-sfpplus2, connection-state:established src-mac f2:b5:e9:17:18:3b, proto ICMP (type 8, code 0), 111.15.0.1->111.13.0.1, len 56
```

另一方面，沿 CE→PE 方向路由的数据包在发往 MPLS 之前，会像其他任何被路由的 IP 流量一样出现在 “forward” 链中：

```text
 08:10:55 firewall,info prerouting: in:sfp-sfpplus2 out:(unknown 0), connection-state:established src-mac dc:2c:6e:46:f8:93, proto ICMP (type 0, code 0), 111.13.0.1->111.15.0.1, len 56
 08:10:55 firewall,info forward: in:sfp-sfpplus2 out:sfp-sfpplus1, connection-state:established src-mac dc:2c:6e:46:f8:93, proto ICMP (type 0, code 0), 111.13.0.1->111.15.0.1, len 56
 08:10:55 firewall,info postrouting: in:sfp-sfpplus2 out:sfp-sfpplus1, connection-state:established src-mac dc:2c:6e:46:f8:93, proto ICMP (type 0, code 0), 111.13.0.1->111.15.0.1, len 56
 
```

但也可能存在例外。如果回复数据包的目的 IP 属于路由器本地，且连接跟踪正在执行 NAT 转换，那么连接跟踪会“强制”该数据包经过防火墙的 prerouting/forward/postrouting 链。

### 逻辑接口 {#logical-interfaces}

前面介绍的示例中，in 或 out 接口都是实际的物理接口（以太网、无线）。但如果路由器收到隧道封装的数据包，数据包又会如何流转？

![](/img/91fe801fb891e2c4.webp)

假设有一个 IPIP 数据包进入路由器。由于它是普通的 IPv4 数据包，因此会经过所有与路由相关的处理流程（直到图中的 “J”）。随后路由器会检查该数据包是否需要解封装。此处它是 IPIP 数据包，因此回答是 “是”，将数据包送去解封装。之后数据包会再次循环经过所有处理流程，但这一次是作为解封装后的 IPv4 数据包。

这一点非常重要，因为数据包实际上会两次经过防火墙，所以如果防火墙规则较严格，就既要为 IPIP 封装的数据包设置 “accept” 规则，也要为解封装后的 IP 数据包设置 “accept” 规则。

:::info
使用启用了 `vlan-filtering` 的网桥进行数据包封装和解封装与逻辑接口无关。详情请参阅网桥章节。
:::

### IPSec 策略 {#ipsec-policies}

下面来看另一种隧道类型：IPSec。这类 VPN 没有逻辑接口，但处理方式类似。

数据包不经过逻辑接口，而是通过 IPSec 策略处理。在完成路由决策（2）和输入防火墙处理（3）之后，路由器会尝试将源地址和目的地址与 IPsec 策略匹配。当策略与数据包匹配时，数据包被送往解密（5）。解密完成后，数据包再次进入 PREROUTING 处理（6），并开始新一轮处理循环，但此时处理的是已解封装的数据包。

![](/img/4dea6a04e6bb6979.webp)

封装也遵循相同的过程，但顺序相反。第一个 IP 数据包先经过各项功能处理，然后与 IPsec 策略匹配（5），进行封装（6），随后送入第二个循环进行处理（7-10）。

![](/img/4b030c78a10265d8.webp)

## Fast Path

从目前了解到的情况来看，这类数据包处理显然会占用大量 CPU 资源。为提高处理速度，FastPath 在 RouterOS v6 的首个版本中引入。其做法是跳过 Linux 内核中的处理，本质上是用部分 RouterOS 功能换取性能。FastPath 要正常工作，需要接口驱动支持以及特定的配置条件。

### Fast Path 的工作原理 {#how-fast-path-works}

FastPath 是一种接口驱动扩展，使驱动能够直接与特定的 RouterOS 功能交互，并跳过其他所有处理。

![](/img/be678c125b183720.svg)

仅当至少源接口支持快速路径时，数据包才能由 FastPath 处理程序转发。要实现完整的快速转发，还需要目标接口支持。

目前，RouterOS 提供以下 FastPath 处理程序：

- IP 流量处理
- FastTrack
- Traffic Generator
- MPLS
- 网桥

满足以下条件时，将使用 FastPath 处理程序：

- 未配置防火墙规则。
- 未配置 *parent=global* 的简单队列或队列树。
- 未配置 Mesh 或 metarouter 接口。
- Sniffer 或 Torch 未运行。
- 连接跟踪未处于活动状态。
- IP accounting 已禁用。
- 未配置 VRF（`/ip/vrf` 为空）。
- 未使用 hotspot（`/ip/hotspot` 没有接口）。
- 未配置 IPSec 策略。
- 未主动使用 `/tool/mac-scan`。
- 未主动使用 `/tool/ip-scan`。

:::warning
无论是否满足上述条件，只要使用了 FastTrack，数据包都会走 FastPath 路径。
:::

FastPath 按目标地址缓存 IPv4 和 IPv6 路由，而不是按 L4 端口或内层头。因此，ECMP 的 `l4` 和 `l3-inner` 策略无法为 FastPath 缓存的流量提供按流分发。

如果接口支持该功能，Traffic Generator 会自动使用 FastPath。

目前，MPLS fast-path 适用于 MPLS 交换流量（以 MPLS 进入路由器、又必须以 MPLS 离开路由器的帧），以及执行 VPLS 封装/解封装的 VPLS 端点。其他 MPLS 入口和出口仍按原有方式工作。

满足以下条件时使用网桥处理程序：

- 没有网桥 Calea、filter、NAT 规则。
- *use-ip-firewall* 已禁用。
- 没有 mesh、MetaRouter 接口配置。
- sniffer、torch 和 traffic generator 未运行。
- bridge vlan-filtering 已禁用（自 RouterOS 7.2 版本起移除此条件）。
- bridge dhcp-snooping 已禁用。

:::warning
vlan-filtering 网桥上的 FastPath 不支持 priority-tagged 数据包（带 VLAN 头但 VLAN ID = 0 的数据包）。这些数据包会改由慢速路径转发。
:::

支持 FastPath 的接口：

| RouterBoard | 接口 |
| :-- | :-- |
| **RB6xx 系列** | ether1,2 |
| **RB800** | ether1,2 |
| **RB1100 系列** | ether1-11 |
| **所有设备** | 以太网接口 |
|  | 无线接口 |
|  | 网桥接口 |
|  | VLAN、VRRP 接口 |
|  | bonding 接口（仅 RX） |
|  | PPPoE、L2TP 接口 |
|  | EoIP、GRE、IPIP、VXLAN 接口。 |
|  | VPLS（从 v7.17 开始） |

EoIP、Gre、IPIP、VXLAN 和 L2TP 接口有一个按接口设置的 *allow-fast-path*。在这些接口上允许 fast path 会产生副作用：绕过防火墙、连接跟踪、简单队列、parent=global 的队列树、IP 流量统计、IPsec、hotspot 通用客户端，以及为经过 fast-path 的封装数据包分配 VRF。此外，FastPath 无法接收数据包分片。

:::info
是否正在使用 FastPath 可通过 `/interface/print stats-detail` 验证。
:::

唯一能保证 FastPath 的接口队列是 only-hardware-queue。如果需要 hardware 以外的接口队列，数据包将不会完全走 FastPath，但对性能影响不大，因为“接口队列”是数据包流中的最后一步。

数据包可能通过从 FastPath 切换到 SlowPath 而走 Half-FastPath，但反过来不行。例如，如果接收接口支持 FastPath，而出接口不支持，那么路由器会尽可能用 FastPath 处理程序处理数据包，然后再继续走 SlowPath。如果接收接口不支持 FastPath，而出接口支持，则数据包将在整个路由器处理过程中一直走 SlowPath。

![](/img/4af1f73d77c10a2d.webp)

## FastTrack

Fasttrack 可以拆解为 Fast Path + Connection Tracking。它允许将连接标记为“fast-tracked”，标记属于 fast-tracked 连接的数据包将沿快速路径发送。此类连接的连接表条目现在将带有 fast-tracked 标志。

![](/img/aa98e5eb14f84662.webp)

:::warning
FastTrack 数据包会绕过防火墙、连接跟踪、简单队列、parent=global 的队列树、ip traffic-flow、IP accounting、IPSec、hotspot universal client、VRF assignment，因此管理员需要确保 FastTrack 不会干扰其他配置！
:::

要将连接标记为 fast-tracked，为防火墙过滤器和 Mangle 实现了一个新动作“*fasttrack-connection*”。目前，只有 TCP 和 UDP 连接可以 fast-tracked，并且为了维护连接跟踪条目，一些随机数据包仍会被发送到慢速路径。在设计启用“fasttrack”的防火墙时，必须考虑这一点。

FastTrack 处理程序还支持源 NAT 和目的 NAT，因此不需要为经过 NAT 的连接设置特殊例外。

:::danger
属于 fast-tracked 连接的流量在 FastPath 中传输，这意味着其他路由器三层功能（防火墙、队列、IPsec、IP accounting、VRF 分配等）将无法看到它。Fasttrack 查找在设置路由标记之前进行，因此它仅适用于主路由表。
:::

在家用路由器上开始使用此功能的最简单方法是为所有 *established, related* 连接启用“fasttrack”：

```ros
/ip/firewall/filter 
add chain=forward action=fasttrack-connection connection-state=established,related \
  comment="fasttrack established/related"
add chain=forward action=accept connection-state=established,related \
  comment="accept established/related"
```

请注意，第一条规则将 established/related 连接标记为由 FastTrack 处理，但仍需要第二条规则来接受属于这些连接的数据包。原因是，如前所述，来自 FastTrack 连接的某些随机数据包仍会走慢速路径，并且只有 UDP 和 TCP 会由 FastTrack 处理，但仍需接受其他协议的数据包。

![](/img/eb9e99053f1967f1.webp)![](/img/6940cdf22b657bb5.webp)

添加“FastTrack”规则后，列表顶部出现了一条特殊的虚拟规则。这不是实际规则，而是用于直观提示：部分流量正通过 FastPath 传输，不会到达其他防火墙规则。

:::warning
FastTrack 只能在主路由表中处理数据包，因此系统管理员有责任不要对经过非主路由表的连接使用 FastTrack（即由 mangle action=mark-routing 规则处理的连接）。否则数据包可能会经主路由表发生错误路由。
:::

只要至少有一个由 FastTrack 处理的连接跟踪条目，这些规则就会出现，并在最后一个由 FastTrack 处理的连接于连接表中超时后消失。

:::warning
The connection is FastTracked until a connection is closed, timed out or the router is rebooted.
:::

#### 配置示例:将特定主机排除在 FastTrack 之外 {#configuration-example-excluding-specific-host-from-being-fast-tracked}

```ros
/ip/firewall/filter
add action=accept chain=forward connection-state=established,related src-address=192.168.88.111
add action=accept chain=forward connection-state=established,related dst-address=192.168.88.111
add action=fasttrack-connection chain=forward connection-state=established,related hw-offload=no
add action=accept chain=forward connection-state=established,related
```

在本示例中,我们通过防火墙规则先放行主机 192.168.88.111(同时针对源和目的),将其排除在 FastTrack 之外。其思路是:不让该流量到达 FastTrack 动作。

注意:“排除”规则必须放在 fasttrack 过滤规则之前;顺序很重要。

#### 要求 {#requirements}

如果满足以下条件，FastTrack 处于活动状态：

- 没有 mesh、metarouter 接口配置。
- Sniffer、Torch 和流量生成器未运行。
- 当前未使用 `/tool/mac-scan`。
- 当前未使用 `/tool/ip-scan`。
- 在 IP/Settings 下启用了 FastPath 和 Route cache（route cache 条件不适用于 RouterOS v7 或更高版本）。
- 如果连接经过网桥接口，则启用 Bridge FastPath。

## 面向视障人士的数据包流程 {#packet-flow-for-the-visually-impaired}

以下 DOCX 格式的文档以针对视障人士优化的方式描述了该图。这些描述由 Apex CoVantage 为 Benetech 提供。它们不再更新。

- [Packet flow, optimized document.](https://box.mikrotik.com/f/673207754e4d40638fae/?dl=1)
