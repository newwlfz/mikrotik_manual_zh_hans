---
sidebar_key: "bridging-and-switching/user-guides/layer2-misconfiguration"
sidebar_position: 5
title: "第 2 层配置错误"
description: "本页介绍 MikroTik RouterOS 中二层（Layer2）配置错误，重点讨论硬件卸载下网桥配置不当以及端口隔离等问题。文中说明吞吐量低、CPU 占用率高、硬件卸载标志不正确等症状，并针对不支持端口隔离的设备给出解决方案。"
tags:
  - 'bridging'
  - 'hardware-offloading'
  - 'mac-learning'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/layer2-misconfiguration
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "第 2 层配置错误"
---

有些配置在设计上存在重大缺陷，应当避免。配置错误的二层网络可能导致难以检测的错误、随机的性能下降、无法访问的网络段、网络服务异常或整个网络故障。本页列出会导致网络出现问题的常见和不常见配置，并说明其症状和正确配置。

## 单个交换芯片上的网桥 {#bridges-on-a-single-switch-chip}

考虑以下场景：设备带有内置交换芯片，需要将某些端口彼此隔离。为此，你创建了多个网桥并在其上启用了硬件卸载。每个网桥都是独立的二层域，因此二层帧不会在网桥之间转发，并且每个网桥的端口与其他网桥的端口相互隔离。

### 配置 {#configuration}

```ros
/interface/bridge
add name=bridge1
add name=bridge2
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
add bridge=bridge2 interface=ether3
add bridge=bridge2 interface=ether4
```

### 问题 {#problem}

简单的性能测试表明，一个网桥以线速转发流量，而第二个、第三个及后续网桥的转发量少得多。需要路由的数据包也可能具有较高延迟，并且 CPU 始终处于满负载。原因是只有一个网桥可以使用硬件卸载。硬件卸载状态显示只有一个网桥启用了该功能：

```ros
[admin@MikroTik] > /interface/bridge/port/print
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE                                 BRIDGE                                 HW
 0   H ether1                                    bridge1                                yes
 1   H ether2                                    bridge1                                yes
 2     ether3                                    bridge2                                yes
 3     ether4                                    bridge2                                yes
```

只有一个网桥带有硬件卸载标志，因为设备不支持端口隔离。没有端口隔离时，只有一个网桥可以将流量卸载到交换芯片。

### 症状 {#symptoms}

此错误配置的可能症状：

- 网桥端口缺少 “H” 标志。
- 吞吐量低。
- CPU 占用率高。

### 解决方案 {#solution}

并非所有设备都支持端口隔离。只有 CRS1xx/CRS2xx 系列设备支持端口隔离，最多可同时拥有 7 个相互隔离且启用硬件卸载的网桥。其他设备会由 CPU 转发其他网桥的数据包。这是硬件限制，可能需要改用其他设备。网桥 split horizon 是一项会禁用硬件卸载的软件功能，而网桥过滤规则要求将所有数据包转发到 CPU，这同样需要禁用硬件卸载。使用 `hw=yes` 选择哪个网桥进行硬件卸载，并在其他网桥的端口上设置 `hw=no`，例如：

```ros
/interface/bridge/port/set [find where bridge=bridge1] hw=no
/interface/bridge/port/set [find where bridge=bridge2] hw=yes
```

有时可以重构网络拓扑以使用 VLAN，这是隔离二层网络的正确方式。

## 硬件卸载与 MAC 学习的数据包流程 {#packet-flow-with-hardware-offloading-and-mac-learning}

考虑以下场景：你设置了网桥并启用硬件卸载，以最大化设备吞吐量，使设备作为交换机工作。现在你想使用[数据包嗅探器](../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)或 [Torch](../../diagnostics-monitoring-and-troubleshooting/torch.md) 工具进行调试，或记录数据包日志。

### 配置 {#configuration-1}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 hw=yes interface=ether1 learn=yes
add bridge=bridge1 hw=yes interface=ether2 learn=yes
```

### 问题 {#problem-1}

当[数据包嗅探器](../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)或 [Torch](../../diagnostics-monitoring-and-troubleshooting/torch.md) 工具捕获数据包时，几乎看不到任何数据包：只有少量单播数据包，而且大多是广播和组播数据包，而接口计数器显示的流量远多于捕获到的流量。当两个或更多以太网接口位于启用了[硬件卸载](../../bridging-and-switching.md#bridge-hardware-offloading)的网桥中时，交换芯片会在端口之间转发数据包。要理解为何只能捕获到部分数据包，请查看通用 5 端口以太网路由器的框图，了解交换芯片如何连接到 CPU：

![Block diagram of a 5-port router: each Ethernet port connects to the switch chip, and the switch chip connects to the CPU through the CPU port](/img/ec5a5a402792668a.webp)

在此设备上，每个以太网端口都连接到交换芯片，交换芯片通过 CPU 端口（有时称为 **switch-cpu** 端口）连接到 CPU。只有当数据包从以太网端口发送到 CPU 端口时，才能在 Sniffer 或 Torch 工具中看到它：该数据包的目标是 CPU 端口（其目标 MAC 地址为网桥的 MAC 地址），或者其目标 MAC 地址尚未学习到（数据包被泛洪到所有端口）。此行为源于 **MAC 学习**。

交换芯片维护一个 MAC 地址与端口的列表，称为**主机表**。交换芯片转发数据包时，会在主机表中查找该数据包的目标 MAC 地址，以找到要使用的端口。如果交换芯片找不到目标 MAC 地址，就会将该数据包泛洪到所有端口（包括 CPU 端口）。当数据包被转发时，例如从 ether1 转发到 ether2，且 ether2 后方设备的 MAC 地址在主机表中，则该数据包永远不会被发送到 CPU，因此 Sniffer 和 Torch 工具看不到它。

### 症状 {#symptoms-1}

此错误配置的可能症状：

- Sniffer 或 Torch 工具无法看到数据包。
- 过滤规则不生效。

### 解决方案 {#solution-1}

已学习到目标 MAC 地址的数据包不会被泛洪，因此不会发送到 CPU。如需将特定数据包发送到 CPU 供数据包分析器或防火墙使用，请使用 ACL 规则将其复制或重定向到 CPU。此示例将发往 **4C:5E:0C:4D:12:4B** 的数据包副本发送到 CPU：

```ros
/interface/ethernet/switch/rule
add copy-to-cpu=yes \
    dst-mac-address=4C:5E:0C:4D:12:4B/FF:FF:FF:FF:FF:FF ports=ether1 \
    switch=switch1
```

:::warning
发送到 CPU 的数据包由 CPU 处理，这会增加 CPU 负载。
:::

## LAG 接口与负载均衡 {#lag-interfaces-and-load-balancing}

考虑以下场景：已创建 LAG 接口以增加两个网络节点（通常为交换机）之间的总带宽。为验证 LAG 接口是否正常工作，连接了两台传输数据的服务器，通常使用网络性能测量工具 [Iperf](https://en.wikipedia.org/wiki/Iperf)。例如，LAG 接口由两个千兆以太网端口组成，形成一个可在两个端口之间平衡流量的虚拟接口，理论上可达 2 Gbps，而服务器通过 10 Gbps 接口（例如 SFP+）连接。

![ServerA on SW1 and ServerB on SW2, with SW1 and SW2 connected by a LAG of two links](/img/fa65c1f36095531a.webp)

### 配置 {#configuration-2}

以下配置适用于 **SW1** 和 **SW2**：

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=ether1,ether2
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=bond1
add bridge=bridge1 interface=sfp-sfpplus1
```

### 问题 {#problem-2}

初步测试显示，吞吐量从未超过 1 Gbps，尽管服务器和网络节点（交换机）上的 CPU 负载很低。原因是 LACP（802.3ad）使用传输哈希策略来决定流量是否可以在多个 LAG 成员之间平衡：LAG 接口并不是一个 2 Gbps 接口，而是一个尽可能在其从接口之间平衡流量的接口。对于每个数据包，传输哈希决定通过哪个 LAG 成员发送该数据包，从而保持同一流中数据包的顺序。通常，传输哈希策略可以使用第 2 层（MAC）、第 3 层（IP）或第 4 层（端口）信息；在 RouterOS 中，通过 `transmit-hash-policy` 属性选择。在这种情况下，所有数据包具有相同的目标 MAC 地址和 IP 地址，并且 Iperf 也使用相同的端口，因此所有数据包获得相同的传输哈希，流量无法在 LAG 成员之间平衡。发往不同目标的数据包也不总是能够平衡，因为标准传输哈希策略可能为不同目标生成相同的哈希：例如，当使用 `layer2-and-3` 传输哈希策略且目标 MAC 地址相同时，192.168.0.1 和 192.168.0.2 可以平衡，但 192.168.0.2 和 192.168.0.4 **不能**平衡。

### 症状 {#symptoms-2}

此错误配置可能出现的症状：

- 流量仅通过一个 LAG 成员。

### 解决方案 {#solution-2}

选择合适的传输哈希策略并正确测试吞吐量。最简单的测试使用多个目标：将数据发送到多台服务器，而不是一台。这样，数据包会获得不同的传输哈希，流量可以在各 LAG 成员之间均衡。在某些设置中，不同的 bonding 模式可以提高总吞吐量。对于 UDP 流量，`balance-rr` 模式可能就足够了，但可能给 TCP 流量带来问题。要为你的设置选择合适的模式，请参阅[绑定](../../high-availability-solutions/bonding.md)。

## 从接口上的 VLAN 接口 {#vlan-interface-on-a-slave-interface}

考虑以下场景：你创建了一个网桥，并希望 DHCP Server 仅向带有特定 VLAN 标记的流量分配 IP 地址。为此，你在网桥端口上创建了 VLAN 接口，并在该 VLAN 接口上创建了 DHCP Server，但无法正常工作。

### 配置 {#configuration-3}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add interface=ether1 bridge=bridge1
add interface=ether2 bridge=bridge1
/interface/vlan
add name=VLAN99 interface=ether1 vlan-id=99
/ip/pool
add name=VLAN99_POOL range=192.168.99.100-192.168.99.200
/ip/address/add address=192.168.99.1/24 interface=VLAN99
/ip/dhcp-server
add interface=VLAN99 address-pool=VLAN99_POOL disabled=no
/ip/dhcp-server/network
add address=192.168.99.0/24 gateway=192.168.99.1 dns-server=192.168.99.1
```

### 问题 {#problem-3}

将接口添加到网桥后，网桥成为主接口，所有网桥端口成为从端口。网桥接口会捕获在网桥端口上接收的所有流量，流量通过网桥接口而不是物理接口到达 CPU。因此，在从接口的 VLAN 接口上接收数据包的行为未定义。常见的副作用是部分 DHCP Client 能收到 IP 地址，部分则不能。

RouterOS 会为此类 VLAN 接口标记警告，但接口仍然有效：

```text
[admin@MikroTik] > /interface/vlan/print
Flags: R - RUNNING
Columns: NAME, MTU, ARP, VLAN-ID, INTERFACE, MAC-ADDRESS
#   NAME     MTU  ARP      VLAN-ID  INTERFACE  MAC-ADDRESS
;;; VLAN interface can not be set on slave interface
0 R VLAN99  1500  enabled       99  ether1     3E:79:FC:EC:5C:F9
```

### 症状 {#symptoms-3}

此错误配置可能出现的症状：

- DHCP 客户端或服务器无法正常工作。
- 设备无法访问。
- 网桥后面的设备无法通过带标签的流量访问。

### 解决方案 {#solution-3}

在主接口（网桥）上创建 VLAN 接口：

```ros
/interface/vlan/set VLAN99 interface=bridge1
```

## 网桥中的网桥上的 VLAN {#vlan-on-a-bridge-in-a-bridge}

设想如下场景：有一组接口（不一定是物理接口），希望它们全部位于同一个二层网段中。解决办法是把它们添加到一个网桥中，但还需要把来自某个端口的所有流量打上特定 VLAN 标签。一种实现方式是在网桥接口之上创建 VLAN 接口，并使用另一个独立的网桥，其中包含该 VLAN 接口以及接收到的流量需要打标签的接口：

![bridge2 contains ether3 and a VLAN interface on bridge1, which contains ether1 and ether2: R1 on ether1 and R2 on ether2 use VLAN 99, R3 on ether3 is untagged](/img/fdbfbd53e29c7dbf.webp)

### 配置 {#configuration-4}

```ros
/interface/bridge
add name=bridge1
add name=bridge2
/interface/vlan
add interface=bridge1 name=VLAN vlan-id=99
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
add bridge=bridge2 interface=VLAN
add bridge=bridge2 interface=ether3
```

### 问题 {#problem-4}

要理解其中的问题，请查看网桥主机表：

```text
[admin@MikroTik] > /interface/bridge/host/print where !local
Flags: D - DYNAMIC
Columns: MAC-ADDRESS, ON-INTERFACE, BRIDGE
#   MAC-ADDRESS        ON-INTERFACE  BRIDGE
0 D AE:5D:05:4C:15:B1  ether2        bridge1
1 D F6:D0:BA:63:57:BC  ether1        bridge1
2 D 36:7E:53:64:0E:61  ether3        bridge2
3 D AE:5D:05:4C:15:B1  VLAN          bridge2
4 D F6:D0:BA:63:57:BC  VLAN          bridge2
```

**ether1** 和 **ether2** 上的设备必须发送带 VLAN 99 标签的数据包才能到达 **ether3** 上的主机（其他数据包无法到达 VLAN 接口，因此不会与 **ether3** 桥接）。主机表显示 **bridge2** 已通过 VLAN 接口学习到这些主机。从 **ether3** 发往 **ether1** 的数据包会带标签发出，并且不会在 **bridge1** 中泛洪。MAC 学习只在网桥端口之间进行，在网桥接口之上创建的接口上不进行，因此从 **ether2** 发往 **ether3** 的数据包会在 **bridge1** 中泛洪：它们也会从 **ether1** 发出。

此外，**bridge2** 的 BPDU 会带 VLAN 99 标签从 **ether1** 和 **ether2** 发出，这违反了 IEEE 802.1w 标准。由于 MAC 学习和 (R)STP 均存在故障，请避免这种设置。在某些设置中，此配置还可能导致无法通过 MAC-Telnet 连接到设备。

### 症状 {#symptoms-4}

该错误配置可能出现的症状：

- 端口被 RSTP 阻塞。
- 网络中出现环路。
- 端口振荡。
- 流量被泛洪到所有端口。
- MAC-Telnet 无法连接。
- 设备无法访问。

### 解决方案 {#solution-4}

使用网桥 VLAN 过滤。为流量打标签的正确方式是在流量进入网桥时分配 VLAN ID：设置网桥端口的 **PVID**，并指定哪些端口是 **tagged**（trunk）端口、哪些是 **untagged**（access）端口。使用网桥 VLAN 过滤的相同配置：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3 pvid=99
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1,ether2 untagged=ether3 vlan-ids=99
```

:::danger
启用 `vlan-filtering` 会过滤发往 CPU 的流量。在启用 VLAN 过滤之前，请先配置[管理访问](../../bridging-and-switching.md#management-access-configuration)。
:::

## 在带物理接口的网桥中使用 VLAN {#vlan-in-a-bridge-with-a-physical-interface}

此情况与在网桥内配置 VLAN 的情况非常相似。最常见的用例是将物理接口与 VLAN 进行桥接（简化的 trunk/access 端口设置）：一侧流量带标签，另一侧不带标签。为此，在 trunk 端口（带标签侧）上创建 VLAN 接口，然后创建网桥，并将 VLAN 接口和物理接口（不带标签侧）都添加为网桥端口。

### 配置 {#configuration-5}

```ros
/interface/vlan
add interface=ether1 name=VLAN99 vlan-id=99
/interface/bridge
add name=bridge1
/interface/bridge/port
add interface=ether2 bridge=bridge1
add interface=VLAN99 bridge=bridge1
```

### 问题 {#problem-5}

此配置在大多数情况下可行，但在使用 (R/M)STP 时违反 IEEE 802.1w 标准。如果这是二层域中的唯一设备，通常不会造成问题，但与来自其他厂商的交换机配合时可能出问题。网桥默认启用 RSTP，因此每个网桥端口都会发送桥协议数据单元（BPDU）。**ether2** 正确发送不带标签的 BPDU，但作为网桥端口的 **VLAN99** 接口会通过 **ether1** 发送带 VLAN 99 标签的 BPDU。并非所有交换机都能识别带标签的 BPDU。在更复杂的网络中，如果某些 VLAN 或 VLAN 组使用独立拓扑，请谨慎使用此配置。这适用于混用不同厂商设备的 MSTP 和 PVSTP(+) 场景。在具有针对某些 VLAN 的独立拓扑的环形拓扑中，交换机会阻塞一个端口，但 MSTP 和 PVSTP(+) 可以为某个 VLAN 打开路径。不支持 PVSTP(+) 的设备随后可以去掉标签并转发这些 BPDU，因此交换机会收到自己的数据包，检测到环路并阻塞端口。其他协议也可能发生这种情况，但 (R)STP 是最常见的情况。如果交换机使用 BPDU guard 功能，此配置可能触发该功能并导致端口被 STP 阻塞。有报告称，此配置会随着时间的推移停止某些网桥端口上的流量转发。除了破坏 (R/M)STP 外，它还可能引发环路警告，这些警告由 MNDP 数据包或直接从接口发出的任何其他数据包触发。

### 症状 {#symptoms-5}

此错误配置的可能症状：

- 端口被 RSTP 阻塞。
- 网络中出现环路。
- 端口抖动。
- 流量转发随时间推移而停止。
- 其他启用了 RSTP 的设备忽略 BPDU。

### 解决方案 {#solution-5}

为避免兼容性问题，请使用网桥 VLAN 过滤。以下配置通过网桥 VLAN 过滤以相同方式为流量添加标签：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2 pvid=99
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 untagged=ether2 vlan-ids=99
```

:::danger
启用 `vlan-filtering` 会过滤发往 CPU 的流量。在启用 VLAN 过滤之前，请先设置[管理访问](../../bridging-and-switching.md#management-access-configuration)。
:::

## 物理接口上的桥接 VLAN {#bridged-vlan-on-physical-interfaces}

此情况类似于网桥中的网桥上的 VLAN。考虑以下场景：网络中有几台交换机，使用 VLAN 隔离特定的二层域，并将这些交换机连接到一台路由器，由路由器分配地址并将流量路由到互联网。为实现冗余，将所有交换机直接连接到路由器并启用 RSTP。要设置 DHCP Server，请为每台连接到交换机的物理接口上的每个 VLAN 创建一个 VLAN 接口，并将这些 VLAN 接口添加到网桥中：

![The router connects to SW1 on ether1 and to SW2 on ether2, and SW1 and SW2 are connected to each other. On the router, VLAN 10 and VLAN 20 of ether1 and ether2 are bridged per VLAN](/img/3cff20b2aa3e5fb4.webp)

### 配置 {#configuration-6}

本情况仅路由器配置相关。交换机配置无关紧要，只要端口处于交换状态即可。路由器配置：

```ros
/interface/bridge
add name=bridge10
add name=bridge20
/interface/vlan
add interface=ether1 name=ether1_v10 vlan-id=10
add interface=ether1 name=ether1_v20 vlan-id=20
add interface=ether2 name=ether2_v10 vlan-id=10
add interface=ether2 name=ether2_v20 vlan-id=20
/interface/bridge/port
add bridge=bridge10 interface=ether1_v10
add bridge=bridge10 interface=ether2_v10
add bridge=bridge20 interface=ether1_v20
add bridge=bridge20 interface=ether2_v20
```

### 问题 {#problem-6}

网络出现异常延迟，甚至无响应。路由器日志记录检测到环路（收到带有自身 MAC 地址的数据包），且流量似乎凭空出现。**Router** 上某个 VLAN 接口发出的广播数据包从物理接口发出，经交换机转发后从另一个物理接口返回。例如，从 **ether1\_v10** 发出的广播数据包在 **ether2** 上被接收，由 **ether2\_v10** 捕获。**ether2\_v10** 与 **ether1\_v10** 桥接，因此数据包又沿同一路径转发（形成环路）。(R)STP 并不总能检测到该环路，因为 (R)STP 不感知 VLAN：对于未标记流量不存在环路，只有标记流量才存在环路。在此场景中环路很容易发现，但在更复杂的部署中，设计缺陷并不总是容易找到。如果网络不使用广播流量，该缺陷可能长时间不被察觉。通常，[邻居发现](../../system-information-and-utilities/neighbor-discovery.md)会从 VLAN 接口广播数据包，从而在此类部署中触发环路检测。要找到触发环路检测的数据包，请使用 sniffer 捕获并分析捕获文件：

```ros
/tool/sniffer
set filter-mac-address=4C:5E:0C:4D:12:44/FF:FF:FF:FF:FF:FF \
    filter-interface=ether1 filter-direction=rx \
    file-name=loop_packet.pcap
```

更便捷的方式是记录日志：

```ros
/interface/bridge/filter
add chain=forward action=log \
    src-mac-address=4C:5E:0C:4D:12:44/FF:FF:FF:FF:FF:FF
add chain=input action=log \
    src-mac-address=4C:5E:0C:4D:12:44/FF:FF:FF:FF:FF:FF
```

### 症状 {#symptoms-6}

此错误配置可能出现的症状：

- 端口被 (R)STP 阻塞。
- 网络中出现环路。
- 吞吐量低。
- 端口抖动。
- 网络无法访问。

### 解决方案 {#solution-6}

使用网桥 VLAN 过滤，可使网桥兼容 IEEE 802.1w 和 IEEE 802.1Q：

```ros
/interface/bridge
add name=bridge vlan-filtering=yes
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2,bridge vlan-ids=10
add bridge=bridge tagged=ether1,ether2,bridge vlan-ids=20
/interface/vlan
add name=vlan10 interface=bridge vlan-id=10
add name=vlan20 interface=bridge vlan-id=20
```

:::danger
启用 `vlan-filtering` 会过滤发往 CPU 的流量。启用 VLAN 过滤前，请先配置[管理访问](../../bridging-and-switching.md#management-access-configuration)。
:::

## 桥接 VLAN {#bridged-vlan}

物理接口上网桥 VLAN 的简化版本：需要桥接在不同物理接口上创建的两个或多个 VLAN。该配置非常常见，因此单独设为一节，因为配置错误曾导致许多网络故障。同一类型的配置也用于 VLAN 转换。

### 配置 {#configuration-7}

```ros
/interface/vlan
add interface=ether1 name=ether1_v10 vlan-id=10
add interface=ether2 name=ether2_v10 vlan-id=10
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1_v10
add bridge=bridge1 interface=ether2_v10
```

### 问题 {#problem-7}

网络中的某些部分无法访问，或某些链路持续震荡。原因是 (R)STP：该配置会使设备发送带标签的 BPDU，而其他设备（包括 RouterOS）可能不支持。在运行 (R)STP 的网络中不应存在带标签的 BPDU，因为它们违反 IEEE 802.1w 和 IEEE 802.1Q，因此接收到此类 BPDU 的设备无法正确解析，并可能出现异常行为。

### 症状 {#symptoms-7}

此错误配置的可能症状：

- 端口被 (R)STP 阻塞。
- 端口震荡。
- 网络无法访问。

### 解决方案 {#solution-7}

最简单的解决方案是在网桥上禁用 (R)STP。此时网桥不再发送 BPDU：

```ros
/interface/bridge
set bridge1 protocol-mode=none
```

更好的解决方案是使用网桥 VLAN 过滤。此时 RSTP 发送的 BPDU 不带标签：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1,ether2 vlan-ids=10
```

:::danger
启用 `vlan-filtering` 会过滤发往 CPU 的流量。启用 VLAN 过滤前，请先设置[管理访问](../../bridging-and-switching.md#management-access-configuration)。
:::

## 未启用硬件卸载的网桥 VLAN 过滤 {#bridge-vlan-filtering-without-hardware-offloading}

考虑以下场景：您有一个非常简单的 trunk/access 端口设置，并决定使用网桥 VLAN 过滤进行配置。

### 配置 {#configuration-8}

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2 pvid=20
add bridge=bridge1 interface=ether3 pvid=30
add bridge=bridge1 interface=ether4 pvid=40
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 untagged=ether2 vlan-ids=20
add bridge=bridge1 tagged=ether1 untagged=ether3 vlan-ids=30
add bridge=bridge1 tagged=ether1 untagged=ether4 vlan-ids=40
```

### 问题 {#problem-8}

例如，您在 CRS1xx/CRS2xx 系列设备上使用此配置，并发现 CPU 使用率非常高，性能测试显示总吞吐量仅为设备应能轻松达到的线速的一小部分。并非所有设备都在硬件层面支持网桥 VLAN 过滤。所有设备都可以配置网桥 VLAN 过滤，但只有部分设备能将流量卸载到交换芯片。如果内置交换芯片的设备使用了不合适的配置方法，则由 CPU 转发流量。

### 症状 {#symptoms-8}

此错误配置的可能症状：

- 网桥端口缺少 “H” 标志。
- 吞吐量低。
- CPU 占用率高。

### 解决方案 {#solution-8}

使用网桥 VLAN 过滤之前，请先检查设备是否在硬件层面支持该功能：请参阅 [Bridge Hardware Offloading](../../bridging-and-switching.md#bridge-hardware-offloading) 一节中的兼容性表。每种类型的设备需要采用不同的配置方法。要获得硬件卸载带来的优势，请在每种类型的设备上使用相应的配置（另请参阅 [基础 VLAN 交换](./basic-vlan-switching.md)）：

- [MikroTik devices with Marvell Prestera switch](../../bridging-and-switching.md#bridge-vlan-filtering)
- [CRS1xx/CRS2xx series devices](./crs1xx-2xx-series-switches-examples.md#vlan)
- [Other devices with a switch chip](../switch-chip-features.md#setup-examples)

## 具有多个交换芯片的设备上的交换芯片 VLAN {#switch-chip-vlans-on-devices-with-several-switch-chips}

本节在交换机芯片菜单 `/interface/ethernet/switch` 中配置 VLAN，而不是使用网桥的 `vlan-filtering` 属性。请考虑以下场景：您有一台带有两个或更多交换机芯片的设备，并且决定使用单个网桥，同时在交换机芯片中设置 VLAN 以达到线速性能。这与 RB2011 和 RB3011 系列设备非常相关。在本示例中，有一个 trunk 端口 **ether10**，而所有其他端口 **ether1-ether9** 都是 access 端口。

### 配置 {#configuration-9}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
add bridge=bridge1 interface=ether6
add bridge=bridge1 interface=ether7
add bridge=bridge1 interface=ether8
add bridge=bridge1 interface=ether9
add bridge=bridge1 interface=ether10
/interface/vlan
add interface=bridge1 name=VLAN10 vlan-id=10
/interface/ethernet/switch/port
set ether1,ether2,ether3,ether4,ether5,ether6,ether7,ether8,ether9 \
    default-vlan-id=10 vlan-header=always-strip vlan-mode=secure
set ether10 vlan-header=add-if-missing vlan-mode=secure
set switch1-cpu,switch2-cpu vlan-mode=secure
/interface/ethernet/switch/vlan
add ports=ether1,ether2,ether3,ether4,ether5,switch1-cpu \
    switch=switch1 vlan-id=10
add ports=ether6,ether7,ether8,ether9,ether10,switch2-cpu \
    switch=switch2 vlan-id=10
```

### 问题 {#problem-9}

经过几次测试后，来自 **ether6-ether10** 的数据包按预期转发，但来自 **ether1-ether5** 的数据包并不总是能正确转发（尤其是通过 trunk 端口时）。最明显的问题是，来自 **ether1-ether5** 并通过 **ether10** 的数据包会被丢弃，因为这些端口位于不同的交换机芯片上。此处无法在硬件层面进行 VLAN 过滤，因为一个交换机芯片并不知道另一个交换机芯片的 VLAN 表。在不同交换机芯片的端口之间转发的数据包同样由 CPU 处理，因此设备无法达到线速性能。

### 症状 {#symptoms-9}

此错误配置可能出现的症状：

- 数据包被丢弃。
- 吞吐量低。

### 解决方案 {#solution-9}

正确的解决方案是围绕此硬件设计来规划网络拓扑：创建两个独立的网桥，并在每个 switch chip 上配置 VLAN filtering。这样数据包不会在 switch chip 之间交换，但可以在网桥之间进行路由（前提是每个 switch chip 上的设备使用不同的子网）。

另一种配置将所有端口交换在一起，并且仍然在硬件中过滤 VLAN，但它有一些注意事项。它需要牺牲每个 switch chip 上的一个以太网端口作为 trunk 端口，并用一根以太网线缆连接，以便在 switch chip 之间转发数据包。例如，用线缆连接 **ether5** 和 **ether6**，并将这些端口配置为 trunk 端口：

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
add bridge=bridge2 interface=ether6
add bridge=bridge2 interface=ether7
add bridge=bridge2 interface=ether8
add bridge=bridge2 interface=ether9
add bridge=bridge2 interface=ether10
/interface/ethernet/switch/port
set ether1,ether2,ether3,ether4,ether7,ether8,ether9 \
    default-vlan-id=10 vlan-header=always-strip vlan-mode=secure
set ether5,ether6,ether10 vlan-header=add-if-missing vlan-mode=secure \
    default-vlan-id=auto
set switch1-cpu,switch2-cpu vlan-mode=secure
/interface/ethernet/switch/vlan
add ports=ether1,ether2,ether3,ether4,ether5,switch1-cpu \
    switch=switch1 vlan-id=10
add ports=ether6,ether7,ether8,ether9,ether10,switch2-cpu \
    switch=switch2 vlan-id=10
```

:::warning
对于 100 Mbps 的 switch chip，请使用 `default-vlan-id=0` 而不是 `default-vlan-id=auto`。
:::

## 使用简化网桥 VLAN 表进行 VLAN 过滤 {#vlan-filtering-with-simplified-bridge-vlan-table}

:::info
RouterOS 始终将接入端口的动态 untagged 条目作为单独的条目添加，因此本节中的配置不会在接入端口之间泄漏流量。本节介绍如何检查结果以及如何显式配置接入端口。
:::

需要一个网络设置，其中多个客户端连接到独立的接入端口，并隔离在不同的 VLAN 中。其流量会被标记并从 trunk 端口发出。接入端口使用 `pvid` 属性配置。trunk 端口承载两个 VLAN，因此可以通过一个列出以逗号分隔的 VLAN 的单个网桥 VLAN 表条目来简化配置。当带标记的 trunk 端口承载许多 VLAN 或 VLAN 范围（例如 `vlan-ids=100-200`）时，这尤其有用。

![SW1 with a server on the trunk port ether2 (tagged VLAN 10 and VLAN 20), and clients on the access ports ether3 (untagged VLAN 10) and ether4 (untagged VLAN 20)](/img/3205c6726f791982.webp)

### 配置 {#configuration-10}

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3 pvid=10
add bridge=bridge1 interface=ether4 pvid=20
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 vlan-ids=10,20
```

### 问题 {#problem-10}

如果未标记的接入端口与 VLAN 10 和 VLAN 20 属于同一条目，那么广播和多播数据包将在两个接入端口之间泛洪，尽管它们位于不同的 VLAN 中，并且来自带标记端口的广播和多播流量也会泛洪到两个接入端口。这是一个安全问题，因为可以嗅探来自不同网络的流量。当您将两个接入端口作为 `untagged` 添加到具有多个 VLAN ID 的静态条目时，也会发生同样的情况（请参阅[网桥 VLAN 表](./bridge-vlan-table.md)指南）。

检查网桥 VLAN 表。VLAN 10 和 VLAN 20 的静态条目仅包含 trunk 端口：

```text
[admin@MikroTik] > /interface/bridge/vlan/print where tagged=ether2
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED
# BRIDGE   VLAN-IDS  CURRENT-TAGGED
0 bridge1        10  ether2
                 20
```

接入端口位于单独的动态条目中，注释为 `added by pvid`：

```text
[admin@MikroTik] > /interface/bridge/vlan/print
Flags: D - DYNAMIC
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
#   BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; added by pvid
0 D bridge1         1                  bridge1
                                       ether2
;;; added by pvid
1 D bridge1        10                  ether3
;;; added by pvid
2 D bridge1        20                  ether4
3   bridge1        10  ether2
                   20
```

### 症状 {#symptoms-10}

- 流量在不同 VLAN 之间泛洪。
- 接入端口在包含多个 VLAN ID 的条目中列为 `untagged`。

### 解决方案 {#solution-10}

使用 `pvid` 属性配置的接入端口会动态添加为其 VLAN 的 untagged 端口。一个包含多个 VLAN 或 VLAN 范围的条目适用于 Trunk 端口，但切勿在其中将接入端口列为 `untagged`。为使配置明确，请为每个接入 VLAN 创建单独的条目：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 untagged=ether3 vlan-ids=10
add bridge=bridge1 tagged=ether2 untagged=ether4 vlan-ids=20
```

## MTU on the master interface

考虑以下场景：已创建网桥，向其中添加了几个接口，并在网桥接口之上创建了 VLAN 接口。现在需要增加 VLAN 接口的 MTU 以接收更大的数据包。

### 配置 {#configuration-11}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
/interface/vlan
add interface=bridge1 name=VLAN99 vlan-id=99
```

### 问题 {#problem-11}

当将 VLAN 接口的 MTU 增大到超过其 L2MTU 时，RouterOS 会返回错误 `cannot set mtu bigger than l2mtu`。VLAN 接口的 L2MTU 为网桥的 L2MTU 减去 4 字节，而网桥的 L2MTU 跟随其从属接口。请增大所有从属接口的 L2MTU，这会更新网桥接口的 L2MTU，然后在 VLAN 接口上设置更大的 MTU。同样的原则适用于 bonding 接口。只有当所有物理从属接口都具有足够的 L2MTU 时，才能增大 VLAN、MPLS、VPLS、bonding 及其他接口的 MTU。

### 症状 {#symptoms-11}

此错误配置可能出现的症状：

- 无法更改 MTU。

### 解决方案 {#solution-11}

在更改 VLAN 接口的 MTU 之前，先增大从属接口的 L2MTU：

```ros
/interface/ethernet
set ether1,ether2 l2mtu=9018
/interface/vlan
set VLAN99 mtu=9000
```

## MTU inconsistency

考虑以下场景：网络中有若干设备。其中大多数用作交换机或网桥，某些端点负责接收并处理流量。为降低网络开销，你提高了两个端点的 MTU，但现在部分数据包被丢弃。

![ServerA and ServerB with MTU and L2MTU 9000 connected through a switch](/img/e87e9a6138906e63.webp)

### 配置 {#configuration-12}

两个端点可以是任意类型的设备。在本例中，它们是传输大量数据的 Linux 服务器。**ServerA** 和 **ServerB** 的接口 MTU 为 9000，**Switch** 的配置与此类似：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add interface=ether1 bridge=bridge1
add interface=ether2 bridge=bridge1
```

### 问题 {#problem-12}

该问题本身很简单，但在较大的网络中可能难以发现。例如，Ping 可以正常工作，因为普通的 Ping 数据包长度为 70 字节（14 字节以太网头、20 字节 IPv4 头、8 字节 ICMP 头和 28 字节 ICMP 载荷），而数据传输却无法正常工作。部分数据包未被转发，是因为运行 RouterOS 的 MikroTik 设备默认将 MTU 设为 1500、L2MTU 设为约 1580 字节（取决于设备），而以太网接口会静默丢弃任何超出 L2MTU 的数据。L2MTU 属性与 x86 或 CHR 设备无关。仅转发数据包的设备不需要更大的 MTU，只需要更大的 L2MTU。RouterOS 不允许 MTU 大于 L2MTU。如果设备必须接收并处理数据包，而不仅仅是转发，例如对数据包进行路由时，则需同时增大 L2MTU 和 MTU。如果仅使用 IP 流量（支持分片）并接受分片数据包，可以保留接口的默认 MTU。使用 ping 工具检查所有设备是否转发巨型帧：

```ros
/ping 192.168.88.1 size=9000 do-not-fragment
```

在发送和接收 Ping 的设备上，L2MTU 和 MTU 必须大于或等于 Ping 数据包的大小，因为 ping（ICMP）是在第 3 层从接口发出的 IP 流量。

### 症状 {#symptoms-12}

此错误配置的可能症状：

- 网页无法加载，但 Ping 正常。
- 隧道丢弃流量。
- 特定协议无法正常工作。
- 大量数据包丢失。

### 解决方案 {#solution-12}

增大 **Switch** 上的 L2MTU：

```ros
/interface/ethernet
set ether1,ether2 l2mtu=9000
```

如果流量经过封装（VLAN、VPN、MPLS、VPLS 或其他），则可能需要更大的 L2MTU。在这种情况下，无需增大 MTU，原因如上所述。

:::warning
完整帧 MTU 与 L2MTU 并不相同。L2MTU 不包含以太网头部（14 字节）和 CRC 校验（FCS）字段。以太网驱动会剥离 FCS 字段，RouterOS 在任何数据包中都不会显示这额外的 4 字节。例如，如果将 MTU 和 L2MTU 设置为 9000，则完整帧长度为 9014 字节。使用 `/tool/sniffer/quick` 命令嗅探数据包时可以看到这一点。
:::

## 网桥和保留的 MAC 地址 {#bridge-and-reserved-mac-addresses}

考虑以下场景：希望通过 EoIP、无线接口、以太网接口或任何其他可添加到网桥的接口等隧道接口，透明地桥接两个网段。此类设置将两台设备连接起来，就好像它们之间只有一根物理网线。这有时被称为从 **DeviceA** 到 **DeviceB** 的**透明网桥**。

### 配置 {#configuration-13}

**DeviceA** 和 **DeviceB** 的配置非常相似：

```ros
/interface/bridge
add name=bridge1 protocol-mode=rstp
/interface/bridge/port
add interface=ether1 bridge=bridge1
add interface=eoip1 bridge=bridge1
```

### 问题 {#problem-13}

两台设备可以相互通信，但某些协议无法正常工作。IEEE 802.1D 和 IEEE 802.1Q 建议**不**转发目的地址为 **01:80:C2:00:00:0X** 的数据包，RouterOS 网桥默认也不转发它们。当网桥只有 2 个端口时，不需要 (R/M)STP：通过 2 个接口不会产生环路，如果确实出现环路，原因在别处，必须在其他网桥上修复。仅禁用 (R/M)STP 并不会转发这些数据包。要转发它们，请禁用 (R/M)STP 并启用 `forward-reserved-addresses`。

### 症状 {#symptoms-13}

此错误配置可能出现的症状：

- 未显示 LLDP 邻居。
- 802.1x 认证（dot1x）无法正常工作。
- LACP 接口不转发流量。

### 解决方案 {#solution-13}

禁用 (R/M)STP 并转发保留地址，这会部分取消对 IEEE 802.1D 和 IEEE 802.1Q 的符合性：

```ros
/interface/bridge
set bridge1 protocol-mode=none forward-reserved-addresses=yes
```

:::danger
IEEE 802.1X 标准旨在用于交换机与客户端之间的直接连接。任何能够接入交换机与客户端之间的设备都是安全威胁。因此，应设计合理的网络拓扑，而不是禁用对 IEEE 802.1D 和 IEEE 802.1Q 的符合性。
:::

## 无线链路之间的绑定 {#bonding-between-wireless-links}

考虑以下场景：你建立了多条无线链路，为了获得最大吞吐量并实现冗余，将以太网接口加入 bond，并选用适合所转发流量的 bonding mode。对于建立在并非直接互连的链路之上的任何 bonding 接口，情况同样如此。

![R1 and R2 connected by two wireless links, AP1 to ST1 and AP2 to ST2, with the links bonded on R1 and R2](/img/2de2fccfd3fb0dad.webp)

### 配置 {#configuration-14}

**R1** 和 **R2** 上的配置：

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=ether1,ether2 \
    transmit-hash-policy=layer-2-and-3
/ip/address
add address=192.168.1.X/24 interface=bond1
```

**AP1**、**AP2**、**ST1** 和 **ST2** 上的配置，其中 **X** 是各设备的地址：

```ros
/interface/bridge
add name=bridge1 protocol-mode=none
/interface/bridge/port
add interface=ether1 bridge=bridge1
add interface=wlan1 bridge=bridge1
/ip/address
add address=192.168.1.X/24 interface=bridge1
```

### 问题 {#problem-14}

**R1** 与 **R2** 之间的流量转发正常，负载均衡和链路故障切换均正常工作，但 **R1** 与 **R2** 之间的设备并不总是可访问，有些甚至完全无法访问（大多数情况下是 **AP2** 和 **ST2**）。数据包并不总是通过通往该设备的 bonding slave 发送，因此该设备永远收不到这些数据包。这是网络设计和 bonding 协议本身的局限性。当数据包通过 bonding 接口发出时（例如发往 **AP2** 或 **ST2** 的 ICMP 数据包），bonding 接口会根据 bonding mode 和 `transmit-hash-policy` 计算哈希值，并依据该哈希值选择 slave 接口，即使目的地址只能通过某个特定接口到达也是如此。当哈希值选中通往该设备的接口时，设备可访问；选中另一个接口时，设备不可访问。只有 broadcast bonding mode 不存在此限制，但其适用场景非常有限。

### 症状 {#symptoms-14}

此错误配置的可能症状：

- 连接受限。
- 链路不稳定（使用 balance-rr 时）。

### 解决方案 {#solution-14}

绑定接口不适用于间接链路，但存在一种变通方法：从物理接口上直接发送发往链路设备的数据包，而不经过绑定接口。为此，在物理接口之上创建新接口，并将这些新接口而不是物理接口添加到绑定中。在每个物理接口上使用 EoIP 隧道可以奏效，但会带来较大的开销并降低整体吞吐量。改为在每个物理接口之上创建 VLAN 接口：其开销小得多，不会明显影响性能。按如下方式重新配置 **R1** 和 **R2**：

```ros
/interface/vlan
add interface=ether1 name=VLAN_ether1 vlan-id=999
add interface=ether2 name=VLAN_ether2 vlan-id=999
/interface/bonding
add mode=balance-xor name=bond1 slaves=VLAN_ether1,VLAN_ether2 \
    transmit-hash-policy=layer-2-and-3
/ip/address
add address=192.168.1.X/24 interface=bond1
add address=192.168.11.X/24 interface=ether1
add address=192.168.22.X/24 interface=ether2
```

**AP1** 和 **ST1** 只需在新子网中拥有一个地址：

```ros
/ip/address
add address=192.168.11.X/24 interface=bridge1
```

在 **AP2** 和 **ST2** 上应用相同的更改，并使用它们各自的子网：

```ros
/ip/address
add address=192.168.22.X/24 interface=bridge1
```

这种方法开销最小，所需的配置更改也最少。

:::warning
LACP（802.3ad）不适用于设备间的绑定从属接口并非直连的场景，因此不要在路由器之间使用无线链路时使用 LACP。LACP 要求所有绑定从属接口具有相同的链路速率，而无线链路的速率随时可能变化，这会降低整体性能和稳定性。请改用其他绑定模式。
:::

## 带宽测试 {#bandwidth-testing}

考虑以下场景：在两台设备之间建立一条链路。它可以是任意类型的链路：以太网线缆、无线链路、隧道或其他任何连接。你想测试该链路的带宽，为方便起见，就在运行该链路的同一批设备上执行测试。

![The test traffic runs from RouterA to RouterB, the two routers that form the link](/img/590e348e86dd552a.webp)

### 问题 {#problem-15}

运行[带宽测试](../../diagnostics-monitoring-and-troubleshooting/bandwidth-test.md)或[流量生成器](../../diagnostics-monitoring-and-troubleshooting/traffic-generator.md)时，吞吐量远低于预期。本应转发数 Gbps 的强大路由器却只能转发几 Gbps。原因在于测试方法。切勿在同一台路由器生成流量的同时测试其吞吐量：生成流量会增加 CPU 负载，从而降低总吞吐量。

### 症状 {#symptoms-15}

此错误配置的可能症状：

- 吞吐量低。
- CPU 占用率高。

### 解决方案 {#solution-15}

使用正确的测试方法。对于高容量链路，不要使用带宽测试，也不要在被测设备上运行任何流量生成工具。在链路两端连接生成和接收流量的设备，例如 **Iperf**。在实际网络中，路由器或交换机不会生成大量流量（如果会，可能表明存在安全问题）：服务器和客户端生成流量，路由器和交换机转发流量（并在需要时修改流量）。

![The test traffic runs from a server behind RouterA to a client behind RouterB](/img/94426a9891add21a.webp)

## 网桥 split-horizon 用法 {#bridge-split-horizon-usage}

考虑以下场景：有一个网桥，需要将某些网桥端口彼此隔离。内置交换芯片可以在某些交换芯片上隔离端口，网桥防火墙规则可以阻止端口之间的流量，端口隔离可以在 PVLAN 设置中隔离端口。软件解决方案是网桥水平分割，它会禁用所有交换芯片上的硬件卸载。

### 配置 {#configuration-15}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 horizon=1 hw=no interface=ether1
add bridge=bridge1 horizon=2 hw=no interface=ether2
add bridge=bridge1 horizon=3 hw=no interface=ether3
add bridge=bridge1 horizon=4 hw=no interface=ether4
```

### 问题 {#problem-16}

在每个端口上设置水平分割后，端口之间仍然可以相互发送数据，因为网桥水平分割被误用了。网桥端口只能与不在同一水平分割中的端口通信：`horizon=1` 的端口无法与另一个 `horizon=1` 的端口通信，但可以与 `horizon=2`、`horizon=3` 等端口通信。

### 症状 {#symptoms-16}

此错误配置可能出现的症状：

- 流量在不同水平分割的端口之间转发。

### 解决方案 {#solution-16}

请设置正确的水平分割。若要将各端口相互隔离（PPPoE 配置中的常见场景），使每个端口只能与网桥本身通信，请将所有端口置于同一水平分割中：

```ros
/interface/bridge/port
set [find] horizon=1
```

:::warning
当所有网桥端口处于同一 split horizon 时，流量只能到达网桥接口本身，数据包只能被路由。当其他设备必须过滤某些流量时使用此设置。网桥防火墙规则也能实现相同效果。
:::

## 不支持的 SFP 模块 {#unsupported-sfp-modules}

考虑以下场景：通过 SFP 或 SFP+ 光模块用光纤线缆连接设备，为方便起见，使用了手头现有的 SFP 光模块。

### 问题 {#problem-17}

在使用这些 SFP 光模块的端口上配置好连通性后，链路要么正常工作，要么出现随机连通性问题。许多厂商生产 SFP 光模块，但并非所有厂商都严格遵循 SFP MSA、SFF 和 IEEE 802.3 标准，从而导致不可预测的兼容性问题。这种情况在 MikroTik 设备中使用不知名或不受支持的 SFP 光模块时非常常见。

### 症状 {#symptoms-17}

此错误配置可能出现的症状：

- SFP 接口无法建立链路。
- 随机丢包。
- 链路不稳定（振荡）。
- 重启后 SFP 模块不工作。
- 断电重启后 SFP 模块不工作。
- SFP 模块仅在单侧工作。

### 解决方案 {#solution-17}

仅使用受支持的 SFP 模块。如果使用 MikroTik 生产的 SFP 模块，请查阅 [SFP 兼容性表](../../wired-connections/mikrotik-wired-interface-compatibility.md)。其他 SFP 模块也可与 MikroTik 设备配合使用：[支持的外设表](../../hardware/peripherals.md#sfp-modules) 列出了已确认可用的模块。某些不受支持的模块在特定速率下或启用自动协商时无法正常工作。请尝试禁用自动协商并手动设置链路速率。
