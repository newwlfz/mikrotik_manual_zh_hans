---
sidebar_key: "firewall-and-quality-of-service/packet-flow-in-routeros"
sidebar_position: 2
title: "RouterOS 中的数据包流程"
description: "RouterOS 各功能处理数据包的顺序：网桥、路由、MPLS、防火墙链、NAT、队列、IPsec、VRF、FastPath 和 FastTrack，并附数据包流程图。"
tags:
  - 'firewall'
  - 'packet-flow'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/packet-flow-in-routeros
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "RouterOS 中的数据包流程"
---

数据包在通过路由器时会经过多个 RouterOS 功能模块：网桥、路由、MPLS、防火墙、队列等。本页说明这些功能模块处理数据包的顺序。当配置组合了多个功能模块时（例如数据包标记与队列、NAT 与策略路由），请参阅本页。

数据包流图包含以下部分：

- 总体图。
- 网桥、路由和 MPLS 的详细图。
- 各链中的功能模块：prerouting、input、forward、output 和 postrouting。
- VRF 流量经过的链。
- 硬件卸载和 FastPath 的选择。

## 总体数据包流 {#overall-packet-flow}

![Overall packet flow diagram: physical and logical interfaces, the bridging, MPLS and routing areas, and the local processes of the router](/img/689a8eb69f241285.svg#gh-light-mode-only)![Overall packet flow diagram: physical and logical interfaces, the bridging, MPLS and routing areas, and the local processes of the router](/img/543356c8bcc1a05d.svg#gh-dark-mode-only)

图的中部包含四个区域：网桥、MPLS、路由以及路由器自身的处理流程。前三个区域各有一条 input、forward 和 output 路径。字母标记数据包进入和离开某个区域的位置。详细图使用相同的字母。

各区域外的方框：

- **Physical in-interface** - 路由器接收数据包的位置。
- **Logical in-interface** - 数据包在解封装后再次进入的位置，例如通过隧道到达的数据包。
- **Local in** - 发往路由器自身的数据包的最后一个位置。
- **Local out** - 路由器自身发出的数据包的第一个位置。
- **Logical out-interface** - 数据包在封装前（例如封装到隧道中）的最后一个位置。
- **Interface HTB (Hierarchical Token Bucket)** - 接口队列。
- **Physical out-interface** - 数据包在路由器发出前的最后一个位置。
- **Switch chip** - 由 switch chip 通过硬件转发的数据包不会到达 CPU，也不经过图中的任何其他方框。

路由器转发的数据包经过以下路径：

1. 路由器在物理 in-interface 上接收数据包。
2. in-interface 不是网桥端口，且数据包没有 MPLS 标签。它是 IP 数据包，因此从 **I** 进入路由区域。
3. 数据包沿路由区域的转发路径传输，并从 **L** 离开。
4. 数据包不需要 MPLS 标签，out-interface 不是网桥端口，也不需要封装。数据包通过接口队列，从物理 out-interface 发出。

发往路由器自身的数据包（例如 Ping）走以下路径：

1. 数据包从 **I** 进入路由区域，沿输入路径到达 **J**。
2. 数据包不需要解封装，因此进入 local in，由路由器处理。
3. 回复从 local out 开始。它是 IP 数据包，因此从 **K** 进入路由区域。
4. 回复沿输出路径传输，从 **L** 离开路由区域，然后发往物理 out-interface。

## 网桥、路由和 MPLS {#bridging-routing-and-mpls}

![Detailed diagram of the bridging, routing and MPLS areas with the firewall chains, the bridge chains, the IPsec steps and the MPLS label operations](/img/732a056895e8c87d.svg#gh-light-mode-only)![Detailed diagram of the bridging, routing and MPLS areas with the firewall chains, the bridge chains, the IPsec steps and the MPLS label operations](/img/fb79756a608f53e8.svg#gh-dark-mode-only)

带有双边框的灰色框表示 IP 防火墙的链。其余框的含义如下：

- **Routing decision**：路由器查找通往数据包目标地址的路由。如果没有匹配的路由，路由器将丢弃该数据包。
- **MPLS decision**：路由器根据 MPLS 转发表决定如何处理该数据包。
- **Bridging decision**：网桥在主机表中查找数据包的目标 MAC 地址。如果找到该地址，就将数据包发送到对应端口。如果找不到，则泛洪该数据包：从网桥的每个其他端口各发送一份副本。其中一份副本也会到达网桥 input 链，因为网桥接口本身也是目标之一。设置 `vlan-filtering=yes` 后，网桥会丢弃 `/interface/bridge/vlan` 表在此阶段不允许的数据包。
- **Use-ip-firewall**：网桥设置中是否启用了 `use-ip-firewall`。
- **IPsec policy**：数据包是否匹配 IPsec 策略。

### Chains

防火墙按以下链处理数据包：

- **Prerouting**：到达接口的数据包，在路由决策之前处理。*raw*、*mangle* 和 *nat* 表在此处有规则。此处的 *nat* 规则位于 `chain=dstnat`。
- **Input**：发往路由器自身的数据包。*mangle*、*filter* 和 *nat* 表包含此链。
- **Forward**：由路由器转发的数据包。*mangle* 和 *filter* 表包含此链。
- **Output**：由路由器自身发出的数据包。*raw*、*mangle*、*nat* 和 *filter* 表包含此链。
- **Postrouting**：离开路由器的数据包，在路由决策之后处理。*mangle* 和 *nat* 表在此处有规则。此处的 *nat* 规则位于 `chain=srcnat`。

每个链包含若干处理环节。下图展示了它们的顺序：

![Diagram of the facilities in the prerouting, routing decision, input, forward, output and postrouting stages, in processing order](/img/e9cd7ff4d3689c88.svg#gh-light-mode-only)![Diagram of the facilities in the prerouting, routing decision, input, forward, output and postrouting stages, in processing order](/img/89a2301156fd0802.svg#gh-dark-mode-only)

- **Hotspot-in**：允许 Hotspot 捕获原本会被连接跟踪丢弃的流量。这样，Hotspot 可以为网络设置错误的客户端提供服务。
- **RAW prerouting**、**RAW output**：[RAW](/docs/firewall-and-quality-of-service/firewall/raw) 表的链。
- **Connection tracking**：连接跟踪处理数据包。
- **Mangle prerouting**、**Mangle input**、**Mangle forward**、**Mangle output**、**Mangle postrouting**：Mangle 链。
- **Dst-NAT**：NAT 表的 `dstnat` 链。
- **Dst-NAT (NAT output)**：NAT 表的 `output` 链。`dstnat` 链的规则不处理路由器自身发送的数据包；`output` 链的规则会处理。
- **Filter input**、**Filter forward**、**Filter output**：filter 链。
- **Src-NAT**：NAT 表的 `srcnat` 链。
- **Src-NAT (NAT input)**：NAT 表的 `input` 链。
- **Traffic Flow**：数据包会计入 [Traffic Flow](/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow)。在此点之前被防火墙在 RAW 或 filter 规则中丢弃的数据包不会计入。
- **HTB global**：`parent=global` 的队列树。
- **Simple queues**：简单队列。
- **TTL**：路由数据包的生存时间（TTL）在此处减 1。TTL 变为 0 时，路由器丢弃该数据包。桥接数据包的 TTL 不会减少。
- **Routing adjustment**：在 output 链的 mangle 规则设置路由标记，或 output 链的 NAT 规则更改目的地址后，路由器自身发送的数据包会重新进行路由查找。output 链的规则看到的是首次查找的出接口。postrouting 规则看到的是新的出接口。
- **Hotspot-out**：对返回客户端的数据包撤销 hotspot-in 所做的更改。

路由决策按 `/routing/settings` 中 `policy-rules` 设置的顺序依次经过策略规则。下图展示默认顺序：mangle 规则设置的路由标记、VRF 查找、VRF 不可达规则、本地表、`/routing/rule` 的路由规则和主表。

## 路由数据包的流程 {#flow-of-a-routed-packet}

### Forward

路由器从某个接口转发到另一个接口的数据包会经过以下步骤：

1. 预路由：
   1. Hotspot-in。
   2. RAW prerouting 链。
   3. 连接跟踪。
   4. Mangle prerouting 链。
   5. NAT `dstnat` 链。
2. 路由决策。
3. 转发：
   1. TTL 减 1。
   2. Mangle forward 链。
   3. Filter forward 链。
   4. Traffic Flow。
4. 后路由：
   1. Mangle postrouting 链。
   2. NAT `srcnat` 链。
   3. Hotspot-out。
   4. Queue tree（HTB global）。
   5. Simple queues。
5. 路由器将数据包与 IPsec 策略进行匹配。

### Input

发往路由器自身的数据包会经过以下步骤：

1. 预路由，步骤与转发数据包相同。
2. 路由决策。
3. 输入：
   1. Mangle input 链。
   2. Filter input 链。
   3. Traffic Flow。
   4. NAT `input` 链。
   5. Queue tree（HTB global）。
   6. Simple queues。
4. 路由器将数据包与 IPsec 策略进行匹配。

### Output

路由器自身发送的数据包会经过以下步骤：

1. 路由决策。
2. 输出：
   1. 网桥决策。
   2. RAW output 链。
   3. 连接跟踪。
   4. Mangle output 链。
   5. NAT `output` 链。
   6. Filter output 链。
   7. Traffic Flow。
   8. 路由调整。
3. Postrouting，使用与转发数据包相同的步骤。
4. 路由器将数据包与 IPsec 策略进行匹配。

## 网桥数据包的流向 {#flow-of-a-bridged-packet}

本节介绍通用的网桥处理过程。某些配置（例如 VLAN 过滤、horizon、STP、DHCP snooping 或 IGMP snooping）会以不同方式处理部分数据包。详情请参阅[网桥手册](/docs/bridging-and-switching)。

以下步骤对应详细图中的网桥部分。

### 网桥转发 {#bridge-forward}

网桥将数据包从一个网桥端口转发到另一个网桥端口：

1. 数据包在 **A** 处进入网桥区域，并经过网桥 NAT 的 `dstnat` 链。该链中的规则可以更改目的 MAC 地址和优先级，也可以接受、丢弃或标记数据包。
2. 网桥转发决策。泛洪的数据包（广播、组播或未知单播）会为每个网桥端口复制一份，每个副本继续进入网桥转发链。
3. 网桥过滤器的 `forward` 链。该链中的规则可以更改优先级，也可以接受、丢弃或标记数据包。
4. 网桥 NAT 的 `srcnat` 链。该链中的规则可以更改源 MAC 地址和优先级，也可以接受、丢弃或标记数据包。
5. 数据包在 **D** 处离开网桥区域。

:::info
启用网桥的 `vlan-filtering` 后，网桥可在网桥决策时为接收到的未打标签数据包添加 VLAN 头。从此时起，`mac-protocol=vlan` 和 `vlan-encap` 匹配器将匹配该数据包。当出端口的 `frame-types` 设置为 `admit-all` 或 `admit-only-untagged-and-priority-tagged` 时，会出现此情况。

网桥可在网桥决策时移除已打标签数据包的 VLAN 头。从此时起，`mac-protocol=vlan` 和 `vlan-encap` 匹配器将不匹配该数据包。当数据包的 VLAN ID 与出端口的未打标签 VLAN 成员关系匹配时，会出现此情况。
:::

### 网桥输入 {#bridge-input}

数据包发往网桥接口本身，例如发往网桥上的 DHCP Server，或用于路由：

1. 数据包从 **A** 进入，并通过网桥 NAT 的 `dstnat` 链。
2. 网桥决策。目的 MAC 地址为网桥 MAC 地址的数据包进入网桥输入链。泛洪数据包也会到达网桥输入链。
3. 网桥过滤器的 `input` 链。
4. 数据包在 **B** 处离开网桥区域。

### 网桥输出 {#bridge-output}

来自路由器的数据包通过一个或多个网桥端口发出，例如网桥上 DHCP Server 的应答：

1. 数据包在 **C** 处进入网桥区域。
2. 网桥决策。泛洪的数据包会为每个网桥端口复制一份。
3. 网桥过滤器的 `output` 链。
4. 网桥 NAT 的 `srcnat` 链。
5. 数据包在 **D** 处离开网桥区域。

### 启用 IP 防火墙时的转发 {#forward-with-the-ip-firewall-enabled}

在网桥设置中启用 `use-ip-firewall` 后，被网桥转发的数据包也会经过 IP 防火墙链。这样便可以对网桥流量使用 IP 防火墙和简单队列。额外的处理会占用更多 CPU。

被网桥转发的数据包经过以下步骤：

1. 网桥 NAT `dstnat` 链。
2. Prerouting。
3. 网桥转发决策。
4. 网桥过滤器 `forward` 链。
5. Forward。
6. 网桥 NAT `srcnat` 链。
7. Postrouting。

启用 `use-ip-firewall` 后，还适用另外两种情况：

- 到达网桥端口且发往路由器、或被路由器路由的数据包，在桥接区域中经过一次 prerouting。路由区域不会再次处理 prerouting。
- 由路由器发送、或被路由器路由从网桥发出的数据包，在路由区域中经过一次 postrouting。在桥接区域中，该数据包会经过网桥的 output 链和网桥 NAT 的 `srcnat` 链。

## 硬件卸载数据包的流程 {#flow-of-hardware-offloaded-packet}

在上一主题中，仅讨论了软件网桥，这种网桥需要主 CPU 处理才能将数据包转发到正确的网桥端口。大多数 MikroTik 设备都配备了专用交换硬件，即所谓的交换芯片或交换 ASIC。这样可以将部分网桥功能（例如网桥端口之间的数据包转发或数据包过滤）卸载到该专用硬件芯片，而无需消耗任何 CPU 资源。在 RouterOS 中，此功能称为网桥硬件（HW）卸载。不同 MikroTik 设备的交换芯片可能不同，每款芯片支持的功能集也各异，因此请务必查阅本文以获取更多详情：[网桥硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)。

交换机芯片从一个硬件卸载端口转发到另一个端口的数据包不会到达 CPU。本页所述的防火墙、队列以及其他数据包流程都看不到该数据包：

```mermaid
graph LR
    pin(["Physical in-interface"]) --> hw{"In-interface<br />hardware offloaded?"}
    hw -->|"yes"| sw["Switching decision<br />in the switch chip"]
    sw -->|"to another port"| pout(["Physical out-interface"])
    sw -->|"to the CPU"| cpu["Packet flow in the CPU<br />(overall diagram)"]
    hw -->|"no"| cpu
    cpu --> pout
```

:::warning
当 out-interface 启用硬件卸载且网桥 Fast Path 未启用时，Interface HTB 将无法正常工作。
:::

![Switch diagram: a packet from the physical in-interface goes to the switching decision if the in-interface is hardware offloaded, and from there to the physical out-interface or to the switch-cpu port. A packet from the switch-cpu port goes to the switching decision if the out-interface is hardware offloaded](/img/30e77a8e69c037ef.svg#gh-light-mode-only)![Switch diagram: a packet from the physical in-interface goes to the switching decision if the in-interface is hardware offloaded, and from there to the physical out-interface or to the switch-cpu port. A packet from the switch-cpu port goes to the switching decision if the out-interface is hardware offloaded](/img/444ece629db16d19.svg#gh-dark-mode-only)

- **交换决策**：很大程度上取决于交换机型号。该模块控制所有与交换相关的任务，例如主机学习、数据包转发、过滤、VLAN 标记/取消标记等。某些交换机配置会改变数据包流向。
- **switch-cpu port**：用于主 CPU 与其他交换机端口之间通信的专用交换机端口。请注意，除交换机菜单外，switch-cpu port 不会在 RouterOS 的其他任何位置显示。任何与软件相关的配置（例如 interface-list）都无法应用于该端口。到达 CPU 的数据包会自动关联到物理 in-interface。

不过，硬件卸载并不会将设备限制为仅使用硬件受限功能；相反，可以同时利用硬件和软件处理。但这需要深入理解数据包如何经过交换芯片，以及数据包究竟在何时被传递给主 CPU。

:::info
`/interface/ethernet/switch` 菜单及其子菜单中的交换机功能（如 ACL 规则、镜像、入向/出向速率限制、QoS 和 L3HW，VLAN 间路由除外）可能并不依赖网桥硬件卸载。因此，这些功能**可能**会应用于未在硬件卸载网桥中配置的接口。
:::

### 交换机转发 {#switch-forward}

下面进一步讨论在启用网桥硬件卸载的情况下，数据包在单个交换机芯片上的两个交换端口之间转发的流程。这是最常见也最简单的示例：

1. 交换机检查入接口是否为硬件卸载接口。
2. 交换机让数据包经过交换机主机表，以做出转发决策。如果交换机找到与目标 MAC 地址匹配的表项，数据包便通过物理接口发出。最终被泛洪的数据包（例如广播、组播、未知单播流量）会被复制，并发送到每个硬件卸载的交换机端口。

![Switch diagram with the switch forward path: physical in-interface, hardware offload check, switching decision, physical out-interface](/img/aa472d79e72ad29e.svg#gh-light-mode-only)![Switch diagram with the switch forward path: physical in-interface, hardware offload check, switching decision, physical out-interface](/img/dc5d786e418208a2.svg#gh-dark-mode-only)

### 切换到 CPU 输入 {#switch-to-cpu-input}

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

![Switch diagram with the path to the CPU: physical in-interface, hardware offload check, switching decision, switch-cpu port](/img/5771f41391919072.svg#gh-light-mode-only)![Switch diagram with the path to the CPU: physical in-interface, hardware offload check, switching decision, switch-cpu port](/img/54ff6a7842547a4a.svg#gh-dark-mode-only)

:::warning
任何已由交换机芯片泛洪的接收数据包，都不会再由软件网桥泛洪到同一硬件卸载交换机组。这可防止形成重复数据包。
:::

### CPU 输出至交换机 {#cpu-output-to-switch}

当数据包离开 RouterOS 软件处理流程并在 switch-cpu 端口上收到时，会发生此过程。同样，数据包可能走两条路径。一条路径是完全不使用硬件卸载和交换功能（例如用于路由的独立接口，或已桥接但有意禁用硬件卸载的接口），此时数据包直接从物理 out-interface 发送出去。另一条路径是在 out-interface 上启用硬件卸载时采用的路径。这将使数据包经过交换决策。与任何其他交换机端口一样，交换机会从 switch-cpu 端口接收到的数据包中学习源 MAC 地址。当网桥同时包含硬件卸载和非硬件卸载接口时，这确实很有用，因为交换机可以学习哪些帧应转发到 CPU。请参阅 out-interface 为硬件卸载时的数据包处理流程：

1. 从 RouterOS 软件处理路径发出的数据包会在 switch-cpu 端口上被接收。
2. 交换机会检查 out-interface 是否为硬件卸载接口。
3. 交换机会让数据包经过交换机 host table 以做出转发决策。如果交换机找到与目的 MAC 地址匹配的表项，数据包就会通过物理接口发送出去。最终被泛洪的数据包（例如广播、组播、未知单播流量）会被复制并发送到每个 HW offloaded 交换机端口。

![Switch diagram with the path from the CPU: switch-cpu port, hardware offload check of the out-interface, switching decision, physical out-interface](/img/5782026a6e355d37.svg#gh-light-mode-only)![Switch diagram with the path from the CPU: switch-cpu port, hardware offload check of the out-interface, switching decision, physical out-interface](/img/48663e45d6091479.svg#gh-dark-mode-only)

:::warning
软件网桥通过 HW offloaded 接口发送泛洪数据包时，每个 HW offloaded 交换机组只会发送一份数据包副本，而不是每个 HW offloaded 接口各发一份。实际的泛洪由交换芯片完成；这样可以防止产生重复数据包。
:::

## MPLS 数据包的流程 {#flow-of-an-mpls-packet}

这些步骤对应详细示意图中的 MPLS 部分：

- **Push label**：路由器为数据包添加标签。由路由器自身发出的数据包会先经过 output 和 postrouting 链，然后才添加标签。
- **Switch label**：路由器根据标签转发数据包。IP 防火墙不会处理此类数据包：它不经过 prerouting、forward 和 postrouting 链。
- **Pop label**：路由器移除标签。如果倒数第二台路由器移除了标签（倒数第二跳弹出），最后一台路由器收到的数据包不带标签，并将其作为 IP 数据包处理。

## MPLS IP VPN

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

## 逻辑接口 {#logical-interfaces}

隧道数据包会两次经过防火墙：一次作为封装后的数据包，一次作为隧道内部的数据包。

例如，路由器收到一个 GRE 数据包，其中携带了发往另一个网络的数据包：

1. 该 GRE 数据包是发往路由器自身的数据包。它经过 prerouting 和 input，并到达 **J**。
2. 该数据包需要解封装。路由器移除 GRE 头部。
3. 内部数据包从逻辑 in-interface 进入，其 in-interface 为 GRE 接口。它经过 prerouting、forward 和 postrouting。

反方向上，内部数据包经过 forward 和 postrouting，并以 GRE 接口作为出接口。封装后，GRE 数据包作为路由器自身发送的数据包，经过 output 和 postrouting。

丢弃其他所有流量的防火墙必须同时接受隧道数据包和隧道内部的数据包。

:::info
启用 `vlan-filtering` 的网桥所添加或移除的 VLAN 头与逻辑接口无关。请参阅本页的网桥部分。
:::

## IPsec policies

IPsec 没有逻辑接口。路由器根据 IPsec 策略匹配数据包。

Encryption:

1. 明文数据包像其他任何数据包一样通过防火墙：经过 forward 和 postrouting 链；如果数据包由路由器自身发出，则经过 output 和 postrouting 链。
2. 在 postrouting 之后，路由器将数据包与 IPsec 策略进行匹配。如果策略匹配，路由器会加密该数据包。
3. 加密后的数据包作为路由器自身发出的数据包，经过 output 和 postrouting 链。

Decryption:

1. 加密后的数据包是发往路由器自身的数据包。它经过 prerouting 和 input 链。
2. 路由器将数据包与 IPsec 策略进行匹配并解密。
3. 解密后的数据包再次经过 prerouting 链，然后经过 input 或 forward 链。

如果防火墙丢弃其他所有流量，则必须同时接受加密数据包和明文数据包。要匹配明文数据包，请使用 `ipsec-policy` 匹配器。例如，forward 链中的 `ipsec-policy=in,ipsec` 匹配路由器解密后的数据包。prerouting 和 input 链不接受 `ipsec-policy=out`。

## VRF

![Diagram of the chains that a packet received on a VRF port and a packet sent by the router into a VRF pass, with the in-interface or out-interface of each pass](/img/fb9ab813f5631fcb.svg#gh-light-mode-only)![Diagram of the chains that a packet received on a VRF port and a packet sent by the router into a VRF pass, with the in-interface or out-interface of each pass](/img/825d02eb23aec496.svg#gh-dark-mode-only)

属于 VRF 的接口的流量会两次经过部分链：

- **从 VRF 端口接收** - 数据包经过 prerouting，并以该端口作为其 in-interface：依次经过 RAW 和 mangle 的 prerouting 链以及 NAT 的 `dstnat` 链。随后再次经过 RAW 和 mangle 的 prerouting 链，此时以 VRF 接口作为其 in-interface。input 和 forward 链看到的 in-interface 为 VRF 接口。
- **由路由器发送到 VRF 中** - 数据包经过 output 和 postrouting，并以 VRF 接口作为其 out-interface。随后再次经过 RAW、mangle 和 filter 的 output 链以及 mangle 的 postrouting 链，此时以该端口作为其 out-interface。NAT 链仅在第一次经过时处理该数据包。
- **被路由到 VRF 中** - 数据包经过一次 postrouting，并以该端口作为其 out-interface。

## Fast Path

根据目前所了解的内容，此类数据包处理显然会消耗大量 CPU 资源。FastPath 可提升处理速度。它跳过 Linux 内核中的处理，实质上是以牺牲部分 RouterOS 功能来换取性能。要使 FastPath 正常工作，需要接口驱动支持以及特定的配置条件。

### Fast Path 的工作原理 {#how-fast-path-works}

FastPath 是一种接口驱动扩展，使驱动能够直接与特定的 RouterOS 功能交互，并跳过其他所有处理。

![Diagram of the hardware offload, FastPath and slow path choices between the physical in-interface and the physical out-interface](/img/f89c29d624bb584b.svg#gh-light-mode-only)![Diagram of the hardware offload, FastPath and slow path choices between the physical in-interface and the physical out-interface](/img/97ea0a5fe481261d.svg#gh-dark-mode-only)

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
- 连接跟踪未启用。
- 未配置 VRF（`/ip/vrf` 为空）。
- 未使用 hotspot（`/ip/hotspot` 中没有接口）。
- 未配置 IPSec 策略。
- `/tool/mac-scan` 未处于活跃使用状态。
- `/tool/ip-scan` 未处于活跃使用状态。

:::warning
无论是否满足上述条件，只要使用了 FastTrack，数据包都会走 FastPath 路径。
:::

FastPath 对 IPv4 和 IPv6 流量（包括 FastTrack 连接）应用 ECMP 的 `l4` 哈希策略，因此发往同一目的地的流可以使用不同的 nexthop。FastPath 不读取内部报头，因此 `l3-inner` 策略不会为 FastPath 缓存的流量提供按流分发。

如果接口支持该功能，Traffic Generator 会自动使用 FastPath。

目前，MPLS fast-path 适用于 MPLS 交换流量（以 MPLS 进入路由器、又必须以 MPLS 离开路由器的帧），以及执行 VPLS 封装/解封装的 VPLS 端点。其他 MPLS 入口和出口仍按原有方式工作。

满足以下条件时使用网桥处理程序：

- 没有网桥 Calea、filter、NAT 规则。
- *use-ip-firewall* 已禁用。
- 未配置 mesh、MetaRouter 接口。
- sniffer、torch 和 traffic generator 未运行。

:::warning
vlan-filtering 网桥上的 FastPath 不支持 priority-tagged 数据包（带 VLAN 头但 VLAN ID = 0 的数据包）。这些数据包会改由慢速路径转发。
:::

支持 FastPath 的接口：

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
|  | VPLS |

EoIP、Gre、IPIP、VXLAN 和 L2TP 接口都有按接口设置的 *allow-fast-path* 参数。允许这些接口使用 FastPath 会产生副作用：经过 FastPath 的封装数据包将绕过防火墙、连接跟踪、简单队列、parent=global 的队列树、IPsec、热点通用客户端和 VRF 分配。此外，FastPath 中无法接收数据包分片。

:::info
是否正在使用 FastPath 可通过 `/interface/print stats-detail` 验证。
:::

唯一能保证 FastPath 的接口队列是 only-hardware-queue。如果需要 hardware 以外的接口队列，数据包将不会完全走 FastPath，但对性能影响不大，因为“接口队列”是数据包流中的最后一步。

数据包可能通过从 FastPath 切换到 SlowPath 而走 Half-FastPath，但反过来不行。例如，如果接收接口支持 FastPath，而出接口不支持，那么路由器会尽可能用 FastPath 处理程序处理数据包，然后再继续走 SlowPath。如果接收接口不支持 FastPath，而出接口支持，则数据包将在整个路由器处理过程中一直走 SlowPath。

![A packet can switch from FastPath to SlowPath, but not from SlowPath to FastPath](/img/4af1f73d77c10a2d.webp)

## FastTrack

Fasttrack 可以拆解为 Fast Path + Connection Tracking。它允许将连接标记为“fast-tracked”，标记属于 fast-tracked 连接的数据包将沿快速路径发送。此类连接的连接表条目现在将带有 fast-tracked 标志。

```mermaid
graph LR
    in(["In-interface"]) --> ct{"Connection tracking:<br />connection FastTracked?"}
    ct -->|"yes"| fp["<b>FastPath</b><br />skips the firewall, the queues<br />with parent=global and the simple queues"]
    ct -->|"no"| sp["Slow path<br />all the chains: mangle, NAT,<br />filter, queues"]
    fp --> out(["Out-interface"])
    sp --> out
```

:::warning
FastTrack 数据包会绕过防火墙、连接跟踪、简单队列、parent=global 的队列树、ip traffic-flow、IPSec、hotspot universal client、VRF assignment，因此管理员需要自行确保 FastTrack 不会干扰其他配置！
:::

要将连接标记为 FastTrack，防火墙过滤器和 Mangle 中可使用 `fasttrack-connection` 动作。目前只有 TCP 和 UDP 连接可以被 FastTrack，并且为了维护连接跟踪条目，仍会有部分随机数据包被发送到慢速路径。在启用“fasttrack”设计防火墙时，必须考虑这一点。

FastTrack 处理程序还支持源 NAT 和目的 NAT，因此不需要为经过 NAT 的连接设置特殊例外。

:::danger
属于快速跟踪连接的数据包在 FastPath 中传输，这意味着其他路由器 L3 功能（防火墙、队列、IPsec、VRF 分配等）无法看到这些数据包。Fasttrack 查找在路由标记设置之前进行路由，因此仅适用于主路由表。
:::

在家用路由器上开始使用此功能的最简单方法是为所有 *established, related* 连接启用“fasttrack”：

```ros
/ip/firewall/filter
add chain=forward action=fasttrack-connection \
    connection-state=established,related comment="fasttrack"
add chain=forward action=accept \
    connection-state=established,related,untracked \
    comment="accept established,related,untracked"
```

请注意，第一条规则将 established/related 连接标记为由 FastTrack 处理，但仍需要第二条规则来接受属于这些连接的数据包。原因是，如前所述，来自 FastTrack 连接的某些随机数据包仍会走慢速路径，并且只有 UDP 和 TCP 会由 FastTrack 处理，但仍需接受其他协议的数据包。

![WinBox Filter Rules list with the dynamic rule "special dummy rule to show fasttrack counters" above the fasttrack-connection rule and the accept rule](/img/e9cfa9e0b30cd5fc.webp)

![WinBox Mangle list with three dynamic dummy rules for fasttrack counters, in the prerouting, forward and postrouting chains](/img/e382321f73687254.webp)

添加“FastTrack”规则后，列表顶部出现了一条特殊的虚拟规则。这不是实际规则，而是用于直观提示：部分流量正通过 FastPath 传输，不会到达其他防火墙规则。

:::warning
FastTrack 只能在主路由表中处理数据包，因此系统管理员有责任不要对经过非主路由表的连接使用 FastTrack（即由 mangle action=mark-routing 规则处理的连接）。否则数据包可能会经主路由表发生错误路由。
:::

当路由器存在被 fast-track 处理的连接时，会出现 dummy 规则。

:::warning
在连接关闭、超时或路由器重启之前，该连接会一直处于 FastTracked 状态。
:::

### 从 FastTrack 中排除主机 {#exclude-a-host-from-fasttrack}

此示例将主机 192.168.88.111 从 FastTrack 中排除。前两条规则分别接受来自该主机和发往该主机的数据包，使其流量不会到达 `fasttrack-connection` 规则：

```ros
/ip/firewall/filter
add chain=forward action=accept \
    connection-state=established,related \
    src-address=192.168.88.111 comment="Not FastTracked"
add chain=forward action=accept \
    connection-state=established,related \
    dst-address=192.168.88.111 comment="Not FastTracked"
add chain=forward action=fasttrack-connection \
    connection-state=established,related comment="FastTrack"
add chain=forward action=accept \
    connection-state=established,related \
    comment="Accept established, related"
```

排除规则必须放在 `fasttrack-connection` 规则之前；顺序很重要。采用默认配置的路由器，或已包含上一示例规则的路由器，已经具备 FastTrack 规则和接受规则。在这类路由器上，只需添加这两条排除规则并将它们置于 FastTrack 规则之前；在默认配置下使用 `place-before=[find comment="defconf: fasttrack"]`。已处于快速跟踪状态的连接会保持快速跟踪，直到该连接关闭。

在连接表中检查结果。处于快速跟踪状态的连接带有 `F` 标记。被排除主机的连接则不带该标记：

```ros
[admin@MikroTik] > /ip/firewall/connection/print where dst-port=2000 and protocol=tcp
Flags: S - SEEN-REPLY; A - ASSURED; C - CONFIRMED; F - FASTTRACK
Columns: PROTOCOL, SRC-ADDRESS, SRC-PORT, DST-ADDRESS, DST-PORT, TCP-STATE, 
         TIMEOUT
#      PRO  SRC-ADDRESS     SRC-PORT  DST-ADDRESS  DST-  TCP-STATE    TIMEOUT
0 SAC  tcp  192.168.88.111     46484  10.2.0.13    2000  established  4m59s  
1 SACF tcp  192.168.88.102     54824  10.2.0.12    2000  established  4m59s  
```

### 要求 {#requirements}

如果满足以下条件，FastTrack 处于活动状态：

- 未配置 mesh、metarouter 接口。
- Sniffer、Torch 和流量生成器均未运行。
- 未主动使用 `/tool/mac-scan`。
- 未主动使用 `/tool/ip-scan`。
- 已在 `/ip/settings` 中启用 FastPath（`allow-fast-path`）。
- 当连接经过网桥接口时，将启用 Bridge FastPath。

## 面向视障人士的数据包流程 {#packet-flow-for-the-visually-impaired}

以下 DOCX 格式的文档以针对视障人士优化的方式描述了该图。这些描述由 Apex CoVantage 为 Benetech 提供。它们不再更新。

- [Packet flow, optimized document.](https://box.mikrotik.com/f/673207754e4d40638fae/?dl=1)
