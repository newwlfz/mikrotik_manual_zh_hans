---
sidebar_key: "firewall-and-quality-of-service/packet-flow-in-routeros"
sidebar_position: 2
title: "Packet Flow in RouterOS"
description: 'The order in which RouterOS facilities process a packet: bridging, routing, MPLS, the firewall chains, NAT, queues, IPsec, VRF, FastPath and FastTrack, with the packet flow diagrams.'
tags:
  - 'firewall'
  - 'packet-flow'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/packet-flow-in-routeros
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:45:58.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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

A packet that the router itself sends passes these steps:

1. Routing decision.
2. Output:
   1. Bridge decision.
   2. RAW output chain.
   3. Connection tracking.
   4. Mangle output chain.
   5. NAT `output` chain.
   6. Filter output chain.
   7. Traffic Flow.
   8. Routing adjustment.
3. Postrouting, with the same steps as for a forwarded packet.
4. The router matches the packet against the IPsec policies.

## Flow of a bridged packet

This section describes the general bridging process. Some configurations, for example VLAN filtering, horizon, STP, DHCP snooping or IGMP snooping, process some packets differently. See the [bridging manual](/docs/bridging-and-switching) for details.

The steps refer to the bridging part of the detailed diagram.

### Bridge forward

The bridge forwards a packet from one bridge port to another:

1. The packet enters the bridging area at **A** and passes the bridge NAT `dstnat` chain. Rules of this chain can change the destination MAC address and the priority, and can accept, drop or mark the packet.
2. The bridging decision. A flooded packet (broadcast, multicast or unknown unicast) is copied for every bridge port, and each copy continues in the bridge forward chain.
3. The bridge filter `forward` chain. Rules of this chain can change the priority, and can accept, drop or mark the packet.
4. The bridge NAT `srcnat` chain. Rules of this chain can change the source MAC address and the priority, and can accept, drop or mark the packet.
5. The packet leaves the bridging area at **D**.

:::info
When bridge `vlan-filtering` is enabled, the bridge can add a VLAN header to a received untagged packet at the bridging decision. From that point, the `mac-protocol=vlan` and `vlan-encap` matchers match the packet. This happens if the outgoing port has `frame-types` set to `admit-all` or `admit-only-untagged-and-priority-tagged`.

The bridge can remove the VLAN header of a tagged packet at the bridging decision. From that point, the `mac-protocol=vlan` and `vlan-encap` matchers do not match the packet. This happens if the VLAN ID of the packet matches the untagged VLAN membership of the outgoing port.
:::

### Bridge input

A packet goes to the bridge interface itself, for example to a DHCP server on the bridge, or to be routed:

1. The packet enters at **A** and passes the bridge NAT `dstnat` chain.
2. The bridging decision. A packet whose destination MAC address is the MAC address of the bridge goes to the bridge input chain. A flooded packet also reaches the bridge input chain.
3. The bridge filter `input` chain.
4. The packet leaves the bridging area at **B**.

### Bridge output

A packet from the router leaves through one or more bridge ports, for example a reply of a DHCP server on the bridge:

1. The packet enters the bridging area at **C**.
2. The bridging decision. A flooded packet is copied for every bridge port.
3. The bridge filter `output` chain.
4. The bridge NAT `srcnat` chain.
5. The packet leaves the bridging area at **D**.

### Forward with the IP firewall enabled

With `use-ip-firewall` enabled in the bridge settings, bridged packets also pass the IP firewall chains. This makes it possible to use the IP firewall and simple queues on bridged traffic. The extra processing uses more CPU.

A bridged packet passes these steps:

1. Bridge NAT `dstnat` chain.
2. Prerouting.
3. Bridging decision.
4. Bridge filter `forward` chain.
5. Forward.
6. Bridge NAT `srcnat` chain.
7. Postrouting.

Two more cases apply with `use-ip-firewall` enabled:

- A packet that arrives on a bridge port and is for the router, or is routed, passes prerouting one time, in the bridging area. The routing area does not process prerouting again.
- A packet that the router sends or routes out through a bridge passes postrouting one time, in the routing area. In the bridging area, it passes the bridge output chain and the bridge NAT `srcnat` chain.

## Flow of Hardware Offloaded Packet

On the previous topic, we solely discussed software bridging that requires the main CPU processing to forward packets through the correct bridge port. Most of the MikroTik devices are equipped with dedicated switching hardware, the so-called switch chip or switch ASIC. This allows us to offload some of the bridging functions, like packet forwarding between bridge ports or packet filtering, to this specialized hardware chip without consuming any CPU resources. In RouterOS, we have named this function Bridge Hardware (HW) Offloading. Different MikroTik devices might have different switch chips and each chip has a different set of features available, so make sure to visit this article to get more details - [Bridge Hardware Offloading](/docs/bridging-and-switching#bridge-hardware-offloading).

A packet that the switch chip forwards from one hardware offloaded port to another does not reach the CPU. The firewall, the queues and the rest of the packet flow on this page do not see it:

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
Interface HTB will not work correctly when the out-interface is hardware offloaded and the bridge Fast Path is not active.
:::

![Switch diagram: a packet from the physical in-interface goes to the switching decision if the in-interface is hardware offloaded, and from there to the physical out-interface or to the switch-cpu port. A packet from the switch-cpu port goes to the switching decision if the out-interface is hardware offloaded](/img/30e77a8e69c037ef.svg#gh-light-mode-only)![Switch diagram: a packet from the physical in-interface goes to the switching decision if the in-interface is hardware offloaded, and from there to the physical out-interface or to the switch-cpu port. A packet from the switch-cpu port goes to the switching decision if the out-interface is hardware offloaded](/img/444ece629db16d19.svg#gh-dark-mode-only)

- **Switching decision** - widely depends on the switch model. This block controls all the switching-related tasks, like host learning, packet forwarding, filtering, VLAN tagging/untagging, etc. Certain switch configurations can alter the packet flow.
- **switch-cpu port** - a special purpose switch port for communication between the main CPU and other switch ports. Note that the switch-cpu port does not show up anywhere on RouterOS except for the switch menu. None of the software-related configurations (e.g. interface-list) can be applied to this port. Packets that reach the CPU are automatically associated with the physical in-interface.

The hardware offloading, however, does not restrict a device to only hardware limited features; rather, it is possible to take advantage of the hardware and software processing at the same time. This does require a profound understanding of how packets travel through the switch chip and when exactly they are passed to the main CPU.

:::info
Switch features found in the `/interface/ethernet/switch` menu and its sub-menus, like ACL rules, mirroring, ingress/egress rate limiters, QoS, and L3HW (except inter-VLAN routing) may not rely on bridge hardware offloading. Therefore, they can **potentially** be applied to interfaces not configured within a hardware-offloaded bridge.
:::

### Switch Forward

We will further discuss a packet flow when bridge hardware offloading is enabled and a packet is forwarded between two switched ports on a single switch chip. This is the most common and also the simplest example:

1. The switch checks whether the in-interface is a hardware offloaded interface.
2. The switch runs a packet through the switch host table to make a forwarding decision. If the switch finds a match for the destination MAC address, the packet is sent out through the physical interface. A packet that ends up being flooded (e.g. broadcast, multicast, unknown unicast traffic) gets multiplied and sent out to every hardware offloaded switch port.

![Switch diagram with the switch forward path: physical in-interface, hardware offload check, switching decision, physical out-interface](/img/aa472d79e72ad29e.svg#gh-light-mode-only)![Switch diagram with the switch forward path: physical in-interface, hardware offload check, switching decision, physical out-interface](/img/dc5d786e418208a2.svg#gh-dark-mode-only)

### Switch to CPU Input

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

![Switch diagram with the path to the CPU: physical in-interface, hardware offload check, switching decision, switch-cpu port](/img/5771f41391919072.svg#gh-light-mode-only)![Switch diagram with the path to the CPU: physical in-interface, hardware offload check, switching decision, switch-cpu port](/img/54ff6a7842547a4a.svg#gh-dark-mode-only)

:::warning
Any received packet that was flooded by the switch chip will not get flooded again by the software bridge to the same HW offloaded switch group. This prevents the formation of duplicate packets.
:::

### CPU Output to Switch

This process takes place when a packet exits the RouterOS software processing and is received on the switch-cpu port. Again, there are two paths the packet can take. One path is where hardware offloading and switching are not even used (e.g. a standalone interface for routing or a bridged interface but with deliberately disabled HW offloading), so the packet is simply sent out through the physical out-interface. Another path is taken when hardware offloading is active on the out-interface. This will cause the packet to pass through the switching decision. Just like any other switch port, the switch will learn the source MAC addresses from packets that are received on the switch-cpu port. This does come in handy when a bridge contains HW and non-HW offloaded interfaces, so the switch can learn which frames should be forwarded to the CPU. See the packet walkthrough when an out-interface is hardware offloaded:

1. A packet that exits the RouterOS software processing is received on the switch-cpu port.
2. The switch checks whether the out-interface is a hardware offloaded interface.
3. The switch runs a packet through the switch host table to make a forwarding decision. If the switch finds a match for the destination MAC address, the packet is sent out through the physical interface. A packet that ends up being flooded (e.g. broadcast, multicast, unknown unicast traffic) gets multiplied and sent out to every hardware offloaded switch port.

![Switch diagram with the path from the CPU: switch-cpu port, hardware offload check of the out-interface, switching decision, physical out-interface](/img/5782026a6e355d37.svg#gh-light-mode-only)![Switch diagram with the path from the CPU: switch-cpu port, hardware offload check of the out-interface, switching decision, physical out-interface](/img/48663e45d6091479.svg#gh-dark-mode-only)

:::warning
A software bridge that sends a flooded packet through HW offloaded interfaces will only send a single packet copy per HW offloaded switch group rather than per HW offloaded interface. The actual flooding will be done by the switch chip; this prevents the formation of duplicate packets.
:::

## Flow of an MPLS packet

The steps refer to the MPLS part of the detailed diagram:

- **Push label** - the router adds a label to a packet. A packet that the router itself sends passes the output and postrouting chains before the label is added.
- **Switch label** - the router forwards a packet by its label. The IP firewall does not process such a packet: it does not pass the prerouting, forward and postrouting chains.
- **Pop label** - the router removes the label. If the router before the last one removed the label (penultimate hop popping), the last router receives a packet without a label and processes it as an IP packet.

## MPLS IP VPN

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

## Logical interfaces

A tunnel packet passes the firewall two times: as the encapsulated packet and as the packet inside the tunnel.

For example, the router receives a GRE packet that carries a packet for another network:

1. The GRE packet is a packet for the router itself. It passes prerouting and input, and reaches **J**.
2. The packet needs decapsulation. The router removes the GRE header.
3. The inner packet enters at the logical in-interface, with the GRE interface as its in-interface. It passes prerouting, forward and postrouting.

In the other direction, the inner packet passes forward and postrouting with the GRE interface as its out-interface. After encapsulation, the GRE packet passes output and postrouting as a packet that the router itself sends.

A firewall that drops everything else must accept both the tunnel packets and the packets inside the tunnel.

:::info
The VLAN header that a bridge with `vlan-filtering` enabled adds or removes is not related to logical interfaces. See the bridging section of this page.
:::

## IPsec policies

IPsec has no logical interface. The router matches packets against the IPsec policies.

Encryption:

1. The plain packet passes the firewall like any other packet: forward and postrouting, or output and postrouting if the router itself sends it.
2. After postrouting, the router matches the packet against the IPsec policies. If a policy matches, the router encrypts the packet.
3. The encrypted packet passes output and postrouting as a packet that the router itself sends.

Decryption:

1. The encrypted packet is a packet for the router itself. It passes prerouting and input.
2. The router matches the packet against the IPsec policies and decrypts it.
3. The decrypted packet passes prerouting again, and then input or forward.

A firewall that drops everything else must accept both the encrypted and the plain packets. To match the plain packets, use the `ipsec-policy` matcher. For example, `ipsec-policy=in,ipsec` in the forward chain matches the packets that the router decrypted. The prerouting and input chains do not accept `ipsec-policy=out`.

## VRF

![Diagram of the chains that a packet received on a VRF port and a packet sent by the router into a VRF pass, with the in-interface or out-interface of each pass](/img/fb9ab813f5631fcb.svg#gh-light-mode-only)![Diagram of the chains that a packet received on a VRF port and a packet sent by the router into a VRF pass, with the in-interface or out-interface of each pass](/img/825d02eb23aec496.svg#gh-dark-mode-only)

Traffic of an interface that belongs to a VRF passes some chains two times:

- **Received on a VRF port** - the packet passes prerouting with the port as its in-interface: the RAW and mangle prerouting chains and the NAT `dstnat` chain. Then it passes the RAW and mangle prerouting chains again, with the VRF interface as its in-interface. The input and forward chains see the VRF interface as the in-interface.
- **Sent by the router into a VRF** - the packet passes output and postrouting with the VRF interface as its out-interface. Then it passes the RAW, mangle and filter output chains and the mangle postrouting chain again, with the port as its out-interface. The NAT chains process the packet only in the first pass.
- **Routed into a VRF** - the packet passes postrouting one time, with the port as its out-interface.

## Fast Path

From what we learned so far, it is quite obvious that such packet processing takes a lot of CPU resources. FastPath speeds things up. It skips processing in the Linux kernel, basically trading some RouterOS functionality for performance. For FastPath to work, interface driver support and specific configuration conditions are required.

### How Fast Path Works

FastPath is an interface driver extension that allows a driver to talk directly to specific RouterOS facilities and skip all others.

![Diagram of the hardware offload, FastPath and slow path choices between the physical in-interface and the physical out-interface](/img/f89c29d624bb584b.svg#gh-light-mode-only)![Diagram of the hardware offload, FastPath and slow path choices between the physical in-interface and the physical out-interface](/img/97ea0a5fe481261d.svg#gh-dark-mode-only)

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
- VRFs are not configured (`/ip/vrf` is empty).
- A hotspot is not used (`/ip/hotspot` has no interfaces).
- IPSec policies are not configured.
- `/tool/mac-scan` is not actively used.
- `/tool/ip-scan` is not actively used.

:::warning
Packets will travel the FastPath way if FastTrack is used no matter whether the above conditions are met.
:::

FastPath applies the ECMP `l4` hash policy to IPv4 and IPv6 traffic, including FastTracked connections, so flows to the same destination can use different nexthops. FastPath does not read inner headers, so the `l3-inner` policy does not provide per-flow distribution for FastPath-cached traffic.

Traffic Generator automatically uses FastPath if the interface supports this feature.

Currently, MPLS fast-path applies to MPLS switched traffic (frames that enter the router as MPLS and must leave the router as MPLS) and VPLS endpoints that do VPLS encap/decap. Other MPLS ingress and egress will operate as before.

A Bridge handler is used if the following conditions are met:

- There are no bridge Calea, filter, NAT rules.
- *use-ip-firewall* is disabled.
- No mesh, MetaRouter interface configuration.
- sniffer, torch, and traffic generator are not running.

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
|  | VPLS |

EoIP, Gre, IPIP, VXLAN and L2TP interfaces have a per-interface setting *allow-fast-path.* Allowing a fast path on these interfaces has a side effect of bypassing firewall, connection tracking, simple queues, queue tree with parent=global, IPsec, hotspot universal client, vrf assignment for encapsulated packets that go through a fast-path. Also, packet fragments cannot be received in FastPath.

:::info
Whether FastPath is being used can be verified with `/interface/print stats-detail`
:::

The only interface queue that guarantees FastPath is only-hardware-queue. If you need an interface queue other than hardware then the packet will not go fully FastPath, but there is not a big impact on performance, as "interface queue" is the last step in the packet flow.

The packet may go Half-FastPath by switching from FastPath to SlowPath, but not the other way around. So, for example, if the receiving interface has FastPath support, but the out interface does not, then the router will process the packet by FastPath handlers as far as it can and then proceed with SlowPath. If the receiving interface does not support FastPath but the out interface does, the packet will be processed by SlowPath all the way through the router.

![A packet can switch from FastPath to SlowPath, but not from SlowPath to FastPath](/img/4af1f73d77c10a2d.webp)

## FastTrack

Fasttrack can be decoded as Fast Path + Connection Tracking. It allows marking connections as "fast-tracked", marking packets that belong to a fast-tracked connection will be sent the fast-path way. The connection table entry for such a connection now will have a fast-tracked flag.

```mermaid
graph LR
    in(["In-interface"]) --> ct{"Connection tracking:<br />connection FastTracked?"}
    ct -->|"yes"| fp["<b>FastPath</b><br />skips the firewall, the queues<br />with parent=global and the simple queues"]
    ct -->|"no"| sp["Slow path<br />all the chains: mangle, NAT,<br />filter, queues"]
    fp --> out(["Out-interface"])
    sp --> out
```

:::warning
FastTrack packets bypass firewall, connection tracking, simple queues, queue tree with parent=global, ip traffic-flow, IPSec, hotspot universal client, VRF assignment, so it is up to the administrator to make sure FastTrack does not interfere with other configuration!
:::

To mark a connection as fast-tracked, the firewall filter and mangle have the action `fasttrack-connection`. Currently, only TCP and UDP connections can be fast-tracked and to maintain connection tracking entries, some random packets will still be sent to a slow path. This must be taken into consideration when designing firewalls with "fasttrack" enabled.

The FastTrack handler also supports source and destination NAT, so special exceptions for NATed connections are not required.

:::danger
Traffic that belongs to a fast-tracked connection travels in FastPath, which means that it will not be visible by other router L3 facilities (firewall, queues, IPsec, VRF assignment, etc). Fasttrack lookups route before routing marks have been set, so it works only with the main routing table.
:::

The easiest way to start using this feature on home routers is to enable "fasttrack" for all *established, related* connections:

```ros
/ip/firewall/filter
add chain=forward action=fasttrack-connection \
    connection-state=established,related comment="fasttrack"
add chain=forward action=accept \
    connection-state=established,related,untracked \
    comment="accept established,related,untracked"
```

Notice that the first rule marks established/related connections as fast-tracked, the second rule is still required to accept packets belonging to those connections. The reason for this is that, as was mentioned earlier, some random packets from fast-tracked connections are still sent through the slow pathway and only UDP and TCP are fast-tracked, but we still want to accept packets for other protocols.

![WinBox Filter Rules list with the dynamic rule "special dummy rule to show fasttrack counters" above the fasttrack-connection rule and the accept rule](/img/e9cfa9e0b30cd5fc.webp)

![WinBox Mangle list with three dynamic dummy rules for fasttrack counters, in the prerouting, forward and postrouting chains](/img/e382321f73687254.webp)

After adding the "FastTrack" rule, a special dummy rule appeared at the top of the list. This is not an actual rule, it is for visual information showing that some of the traffic is traveling FastPath and will not reach other firewall rules.

:::warning
FastTrack can process packets only in the main routing table so it is the system administrator's duty to not FastTrack connections that are going through a non-main routing table (thus connections that are processed with mangle action=mark-routing rules). Otherwise packets might be misrouted through the main routing table.
:::

The dummy rules appear when the router has fast-tracked connections.

:::warning
The connection is FastTracked until a connection is closed, timed out or the router is rebooted.
:::

### Exclude a host from FastTrack

This example excludes the host 192.168.88.111 from FastTrack. The first two rules accept the packets from and to the host, so that its traffic does not reach the `fasttrack-connection` rule:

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

The exclusion rules must be placed before the `fasttrack-connection` rule; the order is important. A router with the default configuration, or with the rules of the previous example, already has the FastTrack rule and the accept rule. On such a router, add only the two exclusion rules and place them before the FastTrack rule, on the default configuration with `place-before=[find comment="defconf: fasttrack"]`. A connection that is already fast-tracked stays fast-tracked until it is closed.

Check the result in the connection table. A fast-tracked connection has the `F` flag. The connection of the excluded host does not have it:

```ros
[admin@MikroTik] > /ip/firewall/connection/print where dst-port=2000 and protocol=tcp
Flags: S - SEEN-REPLY; A - ASSURED; C - CONFIRMED; F - FASTTRACK
Columns: PROTOCOL, SRC-ADDRESS, SRC-PORT, DST-ADDRESS, DST-PORT, TCP-STATE, 
         TIMEOUT
#      PRO  SRC-ADDRESS     SRC-PORT  DST-ADDRESS  DST-  TCP-STATE    TIMEOUT
0 SAC  tcp  192.168.88.111     46484  10.2.0.13    2000  established  4m59s  
1 SACF tcp  192.168.88.102     54824  10.2.0.12    2000  established  4m59s  
```

### Requirements

FastTrack is active if the following conditions are met:

- No mesh, metarouter interface configuration.
- Sniffer, torch, and traffic generator are not running.
- `/tool/mac-scan` is not actively used.
- `/tool/ip-scan` is not actively used.
- FastPath is enabled in `/ip/settings` (`allow-fast-path`).
- Bridge FastPath is enabled if a connection is going over the bridge interface.

## Packet flow for the visually impaired

The following document in DOCX format describes the diagram in a way optimized for visually impaired people. The descriptions are by Apex CoVantage care of Benetech. They are not being updated.

- [Packet flow, optimized document.](https://box.mikrotik.com/f/673207754e4d40638fae/?dl=1)
