---
title: "Layer2 misconfiguration"
description: 'This page addresses Layer2 misconfigurations in MikroTik RouterOS, focusing on issues like improper bridge setups with hardware offloading and port isolation. It explains symptoms such as low throughput, high CPU usage, and incorrect hardware offloading flags, along with solutions for devices that lack port isolation support.'
tags:
  - 'bridging'
  - 'hardware-offloading'
  - 'mac-learning'
source: https://manual.mikrotik.com/docs/7.25/bridging-and-switching/user-guides/layer2-misconfiguration
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T15:33:58.663Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

---

有些配置在设计上就存在已知的重大缺陷，应尽一切可能避免。Layer2 配置错误有时会导致难以排查的网络错误、随机的性能下降、网络中某些网段不可达、某些网络服务异常，甚至整个网络瘫痪。本页将收录一些常见以及不太常见的配置，这些配置会在网络中引发问题。

## 单个交换芯片上的网桥 {#bridges-on-a-single-switch-chip}

---

设想以下场景：有一台带内置交换芯片的设备，需要将某些端口彼此隔离。为此，创建了多个网桥，并在这些网桥上启用了硬件卸载。由于每个网桥位于不同的 Layer2 域，Layer2 帧不会在这些网桥之间转发。因此，每个网桥中的端口与其他网桥上的端口相互隔离。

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

经过一次简单的性能测试，你可能会发现：一个网桥能以线速转发流量，而第二个、第三个网桥却无法像第一个网桥那样转发同样多的数据。另一个症状可能是，需要路由的数据包会出现很大的延迟。快速检查后，你会发现 CPU 始终处于满载状态。这是因为硬件卸载并非在所有网桥上可用，而只在一个网桥上可用。检查硬件卸载状态时，你会发现只有一个网桥启用了该功能：

```ros
[admin@MikroTik] > /interface/bridge/port/print
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE                                 BRIDGE                                 HW
 0   H ether1                                    bridge1                                yes
 1   H ether2                                    bridge1                                yes
 2     ether3                                    bridge2                                yes
 3     ether4                                    bridge2                                yes
```

只有一个网桥具有硬件卸载标志的原因是设备不支持端口隔离。如果不支持端口隔离，那么只有一个网桥能将流量卸载到交换芯片。

### 症状 {#symptoms}

以下是可能由这类错误配置引起的一些症状：

- 网桥端口缺少“H”标志。
- 吞吐量低。
- CPU 占用率高。

### 解决方案 {#solution}

并非所有设备都支持端口隔离。目前只有 CRS1xx/CRS2xx 系列设备支持，并且同时仅支持 7 个隔离且硬件卸载的网桥。其他设备必须使用 CPU 在其他网桥上转发数据包。这通常是硬件限制，可能需要更换设备。Bridge 的 split-horizon 参数是一项软件功能，会禁用硬件卸载；使用网桥过滤规则时，需要启用将所有数据包转发到 CPU，这要求禁用硬件卸载。可以通过 `hw=yes` 标志控制哪个网桥进行硬件卸载，并为其他网桥设置 `hw=no`，例如：

```ros
/interface/bridge/port/set [find where bridge=bridge1] hw=no
/interface/bridge/port/set [find where bridge=bridge2] hw=yes
```

有时可以重构网络拓扑以使用 VLAN，这是隔离二层网络的正确方式。

## 硬件卸载与 MAC 学习的数据包流程 {#packet-flow-with-hardware-offloading-and-mac-learning}

---

考虑以下场景：配置网桥并启用硬件卸载以最大化设备吞吐量后，设备以交换机模式工作，但需使用 [Sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) 或 [Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch) 工具进行调试，或记录数据包日志。

### 配置 {#configuration-1}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 hw=yes interface=ether1 learn=yes
add bridge=bridge1 hw=yes interface=ether2 learn=yes
```

### 问题 {#problem-1}

使用 [Sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) 或 [Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch) 工具捕获数据包时，可能几乎看不到数据包，仅能看到少量单播数据包，大部分捕获到的是广播/多播数据包，但接口显示某些接口的流量远大于捕获到的流量。如果将两个或更多 Ethernet 接口添加到网桥并启用 [Hardware Offloading](/docs/user-guides#bridge-hardware-offloading)，数据包将通过交换芯片在端口之间转发。要了解为何只能捕获部分数据包，应先了解交换芯片与 CPU 的互连方式。以下以通用 5-Port Ethernet 路由器的框图为例：

![Switch Chip Block Diagram](/img/ec5a5a402792668a.webp)

对于此设备，每个以太网端口都连接到交换芯片，而交换芯片通过 CPU 端口（有时称为 **switch-cpu** 端口）连接到 CPU。要使数据包在 Sniffer 或 Torch 工具中可见，数据包必须从以太网端口发送到 CPU 端口；这意味着数据包必须发往 CPU 端口（数据包的目的 MAC 地址与网桥的 MAC 地址匹配），或者数据包的 MAC 地址尚未被学习（数据包被泛洪到所有端口）。这种行为是由 **MAC 学习** 决定的。

交换芯片维护着一个 MAC 地址与端口的列表，称为**主机表**。每当需要转发数据包时，交换芯片都会根据主机表检查数据包的目的 MAC 地址，以确定应使用哪个端口来转发该数据包。如果交换芯片找不到目的 MAC 地址，则数据包会被泛洪到所有端口（包括 CPU 端口）。在数据包本应从例如 ether1 转发到 ether2，并且 ether2 后设备的 MAC 地址位于主机表中的情况下，数据包永远不会发送到 CPU，因此对 Sniffer 或 Torch 工具不可见。

### 症状 {#symptoms-1}

以下是可能由这类错误配置引起的一些症状：

- Sniffer 或 Torch 工具无法看到数据包。
- 过滤规则不生效。

### 解决方案 {#solution-1}

目的 MAC 地址已被学习到的数据包不会被发送到 CPU，因为这些数据包不会被泛洪到所有端口。如果确实需要将某些数据包发送到 CPU 供数据包分析器或防火墙使用，则可以通过 ACL 规则将数据包复制或重定向到 CPU。以下示例演示如何发送一份发往 **4C:5E:0C:4D:12:4B** 的数据包副本：

```ros
/interface/ethernet/switch/rule
add copy-to-cpu=yes dst-mac-address=4C:5E:0C:4D:12:4B/FF:FF:FF:FF:FF:FF ports=ether1 switch=switch1
```

:::warning
如果数据包被发送到 CPU，则该数据包必须由 CPU 处理；这会增加 CPU 负载。
:::

## LAG 接口与负载均衡 {#lag-interfaces-and-load-balancing}

---

考虑以下场景：您创建了一个 LAG 接口，以提高 2 个网络节点之间的总带宽；通常这些节点是交换机。为测试并确认 LAG 接口工作正常，您接入了两台传输数据的服务器，测试此类配置时最常用的是广为人知的网络性能测量工具 [Iperf](https://en.wikipedia.org/wiki/Iperf)。例如，您可能用两个千兆以太网端口组成了一个 LAG 接口，从而得到一个虚拟接口，该接口可以在两个接口上对流量进行负载均衡，理论上可达到 2Gbps 吞吐量，而服务器则通过 10Gbps 接口连接，例如 SFP+。

![LACP Setup](/img/fa65c1f36095531a.webp)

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

初步测试后，你会立即发现网络吞吐量始终无法超过 1Gbps 的上限，尽管服务器和网络节点（此处为交换机）的 CPU 负载都很低，但吞吐量仍然只有 1Gbps。原因在于 LACP（802.ad）使用发送哈希策略来判断流量能否在多个 LAG 成员之间均衡，此处 LAG 接口并不会创建出一个 2Gbps 的接口，而是创建一个在可能的情况下可将流量均衡到多个从接口上的接口。每个数据包都会生成一个发送哈希，由它决定该数据包通过哪个 LAG 成员发送，这样做是为了避免数据包乱序。可以选择发送哈希策略，通常可在 Layer2（MAC）、Layer3（IP）和 Layer4（Port）之间选择；在 RouterOS 中，可通过 `transmit-hash-policy` 参数进行选择。此处由于数据包发往相同的目标 MAC 地址和相同的 IP 地址，且 Iperf 也使用相同的端口，因此发送哈希相同，所有数据包都会生成相同的发送哈希，无法在 LAG 成员之间实现负载均衡。请注意，即使目标不同，数据包也不一定总能在 LAG 成员之间均衡，这是因为标准化的发送哈希策略可能为不同的目标生成相同的发送哈希。例如，在使用 `layer2-and-3` 发送哈希策略且目标 MAC 地址相同的情况下，192.168.0.1/192.168.0.2 会得到均衡，而 192.168.0.2/192.168.0.4 则**不会**得到均衡。

### 症状 {#symptoms-2}

以下是可能由这类错误配置引起的一些症状：

- 流量仅通过一个 LAG 成员。

### 解决方案 {#solution-2}

选择适当的 transmit hash 策略，并正确测试网络吞吐量。测试此类配置的最简单方法是使用多个目标，例如，不要仅向一台服务器发送数据，而应向多台服务器发送数据。这样每个数据包都会生成不同的 transmit hash，从而可以在 LAG 成员之间实现负载均衡。对于某些配置，可能需要更改 bonding 接口模式以提高总吞吐量。对于 UDP 流量，`balance-rr` 模式可能已足够，但可能会对 TCP 流量造成问题。有关如何为配置选择正确模式的详细信息，请参阅[此处](/docs/high-availability-solutions/bonding#bonding-modes)。

## 从接口上的 VLAN 接口 {#vlan-interface-on-a-slave-interface}

---

请考虑以下场景：您已创建网桥，并希望 DHCP Server 仅向某些带标签的 VLAN 流量分配 IP 地址。为此，您创建了 VLAN 接口、指定了 VLAN ID，并在其上创建了 DHCP Server，但由于某种原因，它无法正常工作。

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

将接口添加到网桥后，网桥会成为主接口，所有网桥端口则成为从端口。这意味着，在网桥端口上接收到的所有流量都会被网桥接口捕获，并且所有流量都会通过网桥接口而不是物理接口转发到 CPU。因此，在从接口上创建的 VLAN 接口将完全无法捕获任何流量，因为在执行任何数据包处理之前，流量就已立即转发到主接口。常见副作用是：某些 DHCP Client 会获得 IP 地址，而另一些则不会。

### 症状 {#symptoms-3}

以下是可能由这类错误配置引起的一些症状：

- DHCP Client/Server 工作不正常。
- 设备不可达。
- 使用带标签流量时，网桥后的设备不可达。

### 解决方案 {#solution-3}

更改 VLAN 接口监听流量的接口，并将其改为主接口：

```ros
/interface/vlan/set VLAN99 interface=bridge1
```

## 网桥中的网桥上的 VLAN {#vlan-on-a-bridge-in-a-bridge}

---

考虑以下场景：你有一组接口（不必是物理接口），并希望它们全部处于同一个 Layer2 网段中。解决方案是将它们加入同一个网桥，但你要求来自某个端口的流量为所有流量打上特定 VLAN 标签。为此，可以在网桥接口之上创建 VLAN 接口，并创建一个单独的网桥，该网桥包含这个新建的 VLAN 接口以及一个用于为所有接收流量添加 VLAN 标签的接口。网络拓扑图如下所示：

![VLAN on Bridge in Bridge](/img/fdbfbd53e29c7dbf.webp)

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

为更好地理解底层问题，首先查看网桥主机表。

```ros
[admin@switch] /interface/bridge/host/print where !local 
Flags: X - disabled, I - invalid, D - dynamic, L - local, E - external 
 #       MAC-ADDRESS        VID ON-INTERFACE    BRIDGE
 0   D   CC:2D:E0:E4:B3:A1      ether1          bridge1
 1   D   CC:2D:E0:E4:B3:A2      ether2          bridge1
 2   D   CC:2D:E0:E4:B3:A1      VLAN            bridge2
 3   D   CC:2D:E0:E4:B3:A2      VLAN            bridge2
 4   D   CC:2D:E0:E4:B3:A3      ether3          bridge2
```

**ether1** 和 **ether2** 上的设备需要发送 VLAN-ID 为 99 的带标签数据包，才能到达 **ether3** 上的主机（其他数据包不会传递到 VLAN 接口，也不会进一步与 ether3 桥接）。从主机表可以看出，**bridge2** 已学习到这些主机。从 **ether3** 发往 **ether1** 的数据包会正确地以带标签方式发出，流量不会在 **bridge1** 中泛洪。但是，由于 MAC 学习只能在网桥端口之间进行，不能在网桥接口之上创建的接口上进行，因此从 **ether2** 发往 **ether3** 的数据包将在 **bridge1** 中泛洪。

此外，如果 **ether3** 后面的设备正在使用 (R)STP，那么 **ether1** 和 **ether2** 将发出带标签的 BPDUs，这会违反 IEEE 802.1W 标准。由于 MAC 学习功能失效且 (R)STP 工作异常，必须避免这种组网和配置。还需要注意，在某些组网中，此类配置会导致你无法通过 MAC telnet 连接到设备。

### 症状 {#symptoms-4}

以下是可能由这类错误配置引起的一些症状：

- 端口被 RSTP 阻塞。
- 网络中存在环路。
- 端口抖动。
- 流量被泛洪到所有端口。
- MAC telnet 无法连接。
- 设备无法访问。

### 解决方案 {#solution-4}

使用网桥 VLAN 过滤。为流量打标签的正确做法是：每当流量进入网桥时分配一个 VLAN ID。只需为网桥端口指定 **PVID** 值，并指定哪些端口是 **tagged**（trunk）端口、哪些是 **untagged**（access）端口，即可轻松实现此行为。以下示例展示了此类设置应如何配置：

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
启用 `vlan-filtering` 后，将过滤发往 CPU 的流量。在启用 VLAN 过滤之前，请确保已设置[管理端口](/docs/user-guides#management-access-configuration)。
:::

## 在带物理接口的网桥中使用 VLAN {#vlan-in-a-bridge-with-a-physical-interface}

---

该情形与 [嵌套网桥中的 VLAN](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#vlan-on-a-bridge-in-a-bridge) 非常相似。最常见的应用场景是需要将物理接口与 VLAN 桥接时（简化的 trunk/接入端口配置）。在该配置中，可能需要在一侧发送带标记流量，在另一侧发送不带标记流量。为实现该配置，在 trunk 端口（标记侧）创建 VLAN 接口，然后创建网桥，并将 VLAN 接口和物理接口（不带标记侧）添加为网桥端口。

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

该设置和配置在大多数情况下可以正常工作，但在使用 (R/M)STP 时违反了 IEEE 802.1W 标准。如果这是你的 Layer2 域中的唯一设备，则不应造成问题；但如果存在其他厂商的交换机，就可能出现问题。原因在于，网桥接口上的 RSTP 默认启用，允许从每个网桥端口发送网桥协议数据单元（BPDUs）。虽然 **ether2** 在不带标签的情况下正确发送 BPDUs，但作为网桥端口的 **VLAN99** 接口会通过 ether1 发送带标签的 BPDUs。并非所有交换机都能识别带标签的 BPDUs。在较复杂的网络中，如果某些（组）VLAN 存在多个网络拓扑，则采用此配置时应采取预防措施。这与混用不同厂商设备时的 MSTP 和 PVSTP(+) 相关。在针对某些 VLAN 存在多个网络拓扑的环状拓扑中，交换机的一个端口会被阻塞；但在 MSTP 和 PVSTP(+) 中，可以为特定 VLAN 打开一条路径。在这种情况下，不支持 PVSTP(+) 的设备可能会去除 BPDUs 的标签并转发 BPDU，结果交换机将收到自身的数据包，触发环路检测并阻塞一个端口。其他协议也可能出现这种情况，但 (R)STP 是最常见的情况。如果交换机使用了 BPDU guard 功能，则此类配置可能触发该功能，并导致端口被 STP 阻塞。据报告，在使用 6.41 或更高版本时，此类配置可能会随时间推移导致流量无法通过某些网桥端口转发。此类配置不仅会破坏 (R/M)STP，还可能引发环路警告。这可能由 MNDP 数据包或直接从接口发出的任何其他数据包引起。

### 症状 {#symptoms-5}

以下是可能由这类错误配置引起的一些症状：

- 端口被 RSTP 阻塞。
- 网络中出现环路。
- 端口抖动。
- 一段时间后流量停止转发。
- BPDUs 被其他启用了 RSTP 的设备忽略。

### 解决方案 {#solution-5}

为避免兼容性问题，应使用网桥 VLAN 过滤。下面的示例说明如何通过网桥 VLAN 过滤配置实现相同的流量标记效果：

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
By enabling `vlan-filtering` you will be filtering out traffic destined to the CPU. Before enabling VLAN filtering you should make sure that you set up a [Management port](/docs/user-guides#management-access-configuration).
:::

## Bridged VLAN on physical interfaces

---

A very similar case to [VLAN on a bridge in a bridge](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#vlan-on-a-bridge-in-a-bridge): consider the following scenario. You have a couple of switches in your network and you are using VLANs to isolate certain Layer2 domains and connect these switches to a router that assigns addresses and routes the traffic to the world. For redundancy, you connect all switches directly to the router and have enabled RSTP, but to be able to set up DHCP Server you decide that you can create a VLAN interface for each VLAN on each physical interface that is connected to a switch and add these VLAN interfaces in a bridge. A network diagram can be found below:

![Bridged VLANs](/img/3cff20b2aa3e5fb4.webp)

### Configuration {#configuration-6}

Only the router part is relevant to this case, switch configuration doesn't really matter as long as ports are switched. Router configuration can be found below:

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

### Problem {#problem-6}

You might notice that the network is having some weird delays or even the network is unresponsive. You might notice that there is a loop detected (packet received with own MAC address) and some traffic is being generated out of nowhere. The problem occurs because a broadcast packet that is coming from either one of the VLAN interfaces created on the **Router** will be sent out the physical interface, the packet will be forwarded through the physical interface, through a switch and will be received back on a different physical interface, in this case, broadcast packets sent out **ether1\_v10** will be received on **ether2**, the packet will be captured by **ether2\_v10**, which is bridged with **ether1\_v10** and will get forwarded again via the same path (loop). (R)STP might not always detect this loop since (R)STP is not aware of any VLANs. A loop does not exist with untagged traffic, but exists with tagged traffic. In this scenario, it is quite obvious to spot the loop, but in more complex setups it is not always easy to detect the network design flaw. Sometimes this network design flaw might go unnoticed for a very long time if your network does not use broadcast traffic, usually, [Neighbor Discovery Protocol](/docs/system-information-and-utilities/neighbor-discovery) is broadcasting packets from the VLAN interface and will usually trigger a loop detection in such a setup. Sometimes it is useful to capture the packet that triggered a loop detection, this can be done by using a sniffer and analyzing the packet capture file:

```ros
/tool/sniffer
set filter-mac-address=4C:5E:0C:4D:12:44/FF:FF:FF:FF:FF:FF \
filter-interface=ether1 filter-direction=rx file-name=loop_packet.pcap
```

Or a more convenient way using logging:

```ros
/interface/bridge/filter
add action=log chain=forward src-mac-address=4C:5E:0C:4D:12:44/FF:FF:FF:FF:FF:FF
add action=log chain=input src-mac-address=4C:5E:0C:4D:12:44/FF:FF:FF:FF:FF:FF
```

### Symptoms {#symptoms-6}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- Port blocked by (R)STP.
- Loops in the network.
- Low throughput.
- Port flapping.
- Network inaccessible.

### Solution {#solution-6}

A solution is to use bridge VLAN filtering in order to make all bridges compatible with IEEE 802.1W and IEEE 802.1Q.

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
By enabling `vlan-filtering` you will be filtering out traffic destined to the CPU. Before enabling VLAN filtering you should make sure that you set up a [Management port](/docs/user-guides#management-access-configuration).
:::

## Bridged VLAN

---

A more simplified scenario of [Bridged VLAN on physical interfaces](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#bridged-vlan-on-physical-interfaces), but in this case, you simply want to bridge two or more VLANs together that are created on different physical interfaces. This is a very common type of setup that deserves a separate article since misconfiguring this type of setup has caused multiple network failures. This type of setup is also used for VLAN translation.

### Configuration {#configuration-7}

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

### Problem {#problem-7}

You may notice that certain parts of the network are not accessible and/or certain links keep flapping. This is due to (R)STP. This type of configuration forces the device to send out tagged BPDUs that might not be supported by other devices, including RouterOS. Since a device receives a malformed packet (tagged BPDUs should not exist in your network when running (R)STP, which violates IEEE 802.1W and IEEE 802.1Q), the device will not interpret the packet correctly and can have unexpected behavior.

### Symptoms {#symptoms-7}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- Port blocked by (R)STP.
- Port flapping.
- Network inaccessible.

### Solution {#solution-7}

The easiest solution is to simply disable (R)STP on the bridge:

```ros
/interface/bridge
set bridge1 protocol-mode=none
```

Though it is still recommended to rewrite your configuration to use bridge VLAN filtering:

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
By enabling `vlan-filtering` you will be filtering out traffic destined to the CPU. Before enabling VLAN filtering you should make sure that you set up a [Management port](/docs/user-guides#management-access-configuration).
:::

## Bridge VLAN filtering without hardware offloading

---

Consider the following scenario: you found out about the new bridge VLAN filtering feature and you decided to change the configuration on your device. You have a very simple trunk/access port setup and you like the concept of bridge VLAN filtering.

### Configuration {#configuration-8}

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

### Problem {#problem-8}

For example, you use this configuration on a CRS1xx/CRS2xx series device and you start to notice that the CPU usage is very high and when running a performance test to check the network's throughput, you notice that the total throughput is only a fraction of the wire-speed performance that it should easily reach. The cause of the problem is that not all devices support bridge VLAN filtering on a hardware level. All devices are able to be configured with bridge VLAN filtering, but only a few of them will be able to offload the traffic to the switch chip. If an improper configuration method is used on a device with a built-in switch chip, then the CPU will be used to forward the traffic.

### Symptoms {#symptoms-8}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- Missing "H" flag on bridge ports.
- Low throughput.
- High CPU usage.

### Solution {#solution-8}

Before using bridge VLAN filtering, check if your device supports it at the hardware level. A table with compatibility can be found at the [Bridge Hardware Offloading](/docs/user-guides#bridge-hardware-offloading) section. Each type of device currently requires a different configuration method. Below is a list of which configuration should be used on a device in order to use the benefits of hardware offloading:

- [MikroTik devices with Marvell Prestera switch](/docs/bridging-and-switching#bridge-vlan-filtering)
- [CRS1xx/CRS2xx series devices](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples#vlan)
- [Other devices with a switch chip](/docs/bridging-and-switching/switch-chip-features#setup-examples)

## VLAN filtering with multiple switch chips

---

Consider the following scenario: you have a device with two or more switch chips and you have decided to use a single bridge and set up VLAN filtering (by using the `/interface/ethernet/switch` menu) on a hardware level to be able to reach wire-speed performance on your network. This is very relevant for RB2011 and RB3011 series devices. In this example, let's assume that you want to have a single trunk port and all other ports are access ports, for example, **ether10** is our trunk port and **ether1-ether9** are our access ports.

### Configuration {#configuration-9}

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
set ether1,ether2,ether3,ether4,ether5,ether6,ether7,ether8,ether9 default-vlan-id=10 vlan-header=always-strip vlan-mode=secure
set ether10 vlan-header=add-if-missing vlan-mode=secure
set switch1-cpu,switch2-cpu vlan-mode=secure
/interface/ethernet/switch/vlan
add ports=ether1,ether2,ether3,ether4,ether5,switch1-cpu switch=switch1 vlan-id=10
add ports=ether6,ether7,ether8,ether9,ether10,switch2-cpu switch=switch2 vlan-id=10
```

### Problem {#problem-9}

After running a few tests you might notice that packets from **ether6-ether10** are forwarded as expected, but packets from **ether1-ether5** are not always forwarded correctly (especially through the trunk port). The most noticeable issue would be that packets from **ether1-ether5** through **ether10** are simply dropped. This is because these ports are located on a different switch chip. This means that VLAN filtering is not possible on a hardware level since the switch chip is not aware of the VLAN table's contents on a different switch chip. Packets that are being forwarded between ports that are located on different switch chips are also processed by the CPU, which means you won't be able to achieve wire-speed performance.

### Symptoms {#symptoms-9}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- Packets being dropped.
- Low throughput.

### Solution {#solution-9}

The proper solution is to take into account this hardware design and plan your network topology accordingly. To solve this issue you must create two separate bridges and configure VLAN filtering on each switch chip. This limits the possibility to forward packets between switch chips, though it is possible to configure routing between both bridges (if devices that are connected on each switch chip are using different network subnets).

There is a way to configure the device to have all ports switch together and yet be able to use VLAN filtering on a hardware level, though this solution has some caveats. The idea is to sacrifice a single Ethernet port on each switch chip that will act as a trunk port to forward packets between switch chips, this can be done by plugging an Ethernet cable between both switch chips, for example, let's plug in an Ethernet cable between **ether5** and **ether6** then reconfigure your device assuming that these ports are trunk ports:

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
set ether1,ether2,ether3,ether4,ether7,ether8,ether9 default-vlan-id=10 vlan-header=always-strip vlan-mode=secure
set ether5,ether6,ether10 vlan-header=add-if-missing vlan-mode=secure default-vlan-id=auto
set switch1-cpu,switch2-cpu vlan-mode=secure
/interface/ethernet/switch/vlan
add ports=ether1,ether2,ether3,ether4,ether5,switch1-cpu switch=switch1 vlan-id=10
add ports=ether6,ether7,ether8,ether9,ether10,switch2-cpu switch=switch2 vlan-id=10
```

:::warning
For 100Mbps switch chips, use `default-vlan-id=0` instead of `default-vlan-id=auto`
:::

## VLAN filtering with simplified bridge VLAN table

---

:::info
This issue has been resolved since **RouterOS v7.15**. Dynamic VLANs are now always created as separate entries and no longer merge with statically configured ones.
:::

You need to create a network setup where multiple clients are connected to separate access ports and isolated by different VLANs. This traffic should be tagged and sent to the appropriate trunk port. Access ports are configured using a pvid property. As the trunk port is used on both VLANs, you decide to simplify configuration by adding a single bridge VLAN table entry and separating VLANs by a comma. This is especially useful when tagged trunk ports are used across large numbers of VLANs or even certain VLAN ranges (e.g. vlan-id=100-200). See the network diagram and configuration below.

![Switch Multiple Untagged](/img/3205c6726f791982.webp)

### Configuration {#configuration-10}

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

### Problem {#problem-10}

Traffic is correctly forwarded and tagged from access ports to trunk port, but you might notice that some broadcast or multicast packets are actually flooded between both untagged access ports, although they should be on different VLANs. Furthermore, broadcast and multicast traffic from the tagged port is also flooded to both access ports. This might raise some security concerns as traffic from different networks can be sniffed. When you look at the bridge VLAN table, you notice that a single entry has been created for VLANs 10 and 20, and both untagged ports are part of the same VLAN group.

```ros
[admin@SW1] /interface/bridge/vlan/print where tagged=ether2
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
# BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; port with pvid added to untagged group which might cause problems, consider adding a separate VLAN entry
0 bridge1        10  ether2          ether3          
                 20                  ether4     
```

### Symptoms {#symptoms-10}

- Traffic is flooded between different VLANs
- Red warning: `port with pvid added to untagged group which might cause problems, consider adding a separate VLAN entry`

### Solution {#solution-10}

When access ports have been configured using the pvid property, they get dynamically added to the appropriate VLAN entry. After creating a static VLAN entry with multiple VLANs or a VLAN range, the untagged access port with a matching pvid also gets included in the same VLAN group or range. It might be useful to define a large number of VLANs using a single configuration line, but extra caution should be taken when access ports are configured. For this example, separate VLAN entries should be created:

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 untagged=ether3 vlan-ids=10
add bridge=bridge1 tagged=ether2 untagged=ether4 vlan-ids=20
```

## MTU on the master interface

---

Consider the following scenario: you have created a bridge, added a few interfaces to it and created a VLAN interface on top of the bridge interface, but you need to increase the MTU size on the VLAN interface in order to receive larger packets.

### Configuration {#configuration-11}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
/interface/vlan
add interface=bridge1 name=VLAN99 vlan-id=99
```

### Problem {#problem-11}

As soon as you try to increase the MTU size on the VLAN interface, you receive an error that RouterOS **Could not set MTU**. This can happen when you are trying to set MTU larger than the L2MTU. In this case, you need to increase the L2MTU size on all slave interfaces, which will update the L2MTU size on the bridge interface. After this has been done, you will be able to set a larger MTU on the VLAN interface. The same principle applies to bond interfaces. You can increase the MTU on interfaces like VLAN, MPLS, VPLS, Bonding and other interfaces only when all physical slave interfaces have the proper L2MTU set.

### Symptoms {#symptoms-11}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- Cannot change MTU.

### Solution {#solution-11}

Increase the L2MTU on slave interfaces before changing the MTU on a master interface.

```ros
/interface/ethernet
set ether1,ether2 l2mtu=9018
/interface/vlan
set VLAN99 mtu=9000
```

## MTU inconsistency

---

Consider the following scenario: you have multiple devices in your network. Most of them are used as a switch/bridge in your network, and there are certain endpoints that are supposed to receive and process traffic. To decrease the overhead in your network, you have decided to increase the MTU size, so you set a larger MTU size on both endpoints, but you start to notice that some packets are being dropped.

![MTU Issues](/img/e87e9a6138906e63.webp)

### Configuration {#configuration-12}

In this case, both endpoints can be any type of device, we will assume that they are both Linux servers that are supposed to transfer a large amount of data. In such a scenario, you would have probably set interface MTU to 9000 on **ServerA** and **ServerB** and on your **Switch** you have probably set something similar to this:

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add interface=ether1 bridge=bridge1
add interface=ether2 bridge=bridge1
```

### Problem {#problem-12}

This is a very simple problem, but in larger networks, it can be hard to detect. For instance, ping might be working since a generic ping packet will be 70 bytes long (14 bytes for Ethernet header, 20 bytes for IPv4 header, 8 bytes for ICMP header, 28 bytes for ICMP payload), but data transfer might not work properly. The reason why some packets might not get forwarded is that MikroTik devices running RouterOS by default have the MTU set to 1500 and L2MTU set to something around 1580 bytes (depending on the device), but the Ethernet interface will silently drop anything that does not fit into the L2MTU size. Note that the L2MTU parameter is not relevant to x86 or CHR devices. For a device that is only supposed to forward packets, there is no need to increase the MTU size; it is only required to increase the L2MTU size. RouterOS will not allow you to increase the MTU size larger than the L2MTU size. If you require the packet to be received on the interface and the device needs to process this packet rather than just forwarding it, for example, in the case of routing, then it is required to increase the L2MTU and the MTU size, but you can leave the MTU size on the interface to the default value if you are using only IP traffic (that supports packet fragmentation) and don't mind that packets are being fragmented. You can use the ping utility to make sure that all devices are able to forward jumbo frames:

```ros
/ping 192.168.88.1 size=9000 do-not-fragment
```

Remember that the L2MTU and MTU size needs to be larger than or equal to the ping packet size on the device from which and to which you are sending a ping packet since ping (ICMP) is IP traffic that is sent out from an interface over Layer3.

### Symptoms {#symptoms-12}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- Web pages are not able to load up, but ping works properly.
- Tunnels dropping traffic.
- Specific protocols are broken.
- Large packet loss.

### Solution {#solution-12}

Increase the L2MTU size on your **Switch**:

```ros
/interface/ethernet
set ether1,ether2 l2mtu=9000
```

In case your traffic is encapsulated (VLAN, VPN, MPLS, VPLS, or other), then you might need to consider setting an even larger L2MTU size. In this scenario, it is not needed to increase the MTU size for the reason described above.

:::warning
Full frame MTU is not the same as L2MTU. L2MTU size does not include the Ethernet header (14 bytes) and the CRC checksum (FCS) field. The FCS field is stripped by the Ethernet driver and RouterOS will never show the extra 4 bytes to any packet. For example, if you set MTU and L2MTU to 9000, then the full-frame MTU is 9014 bytes long. This can also be observed when sniffing packets with "`/tool/sniffer/quick"` command.
:::

## Bridge and reserved MAC addresses

---

Consider the following scenario: you want to transparently bridge two network segments together, either those are tunnel interfaces like EoIP, Wireless interfaces, Ethernet interface, or any other kind of interfaces that can be added to a bridge. Such a setup allows you to seamlessly connect two devices together like there was only a physical cable between them. This is sometimes called a **transparent bridge** from **DeviceA** to **DeviceB**.

### Configuration {#configuration-13}

For both devices **DeviceA** and **DeviceB** there should be a very similar configuration.

```ros
/interface/bridge
add name=bridge1 protocol-mode=rstp
/interface/bridge/port
add interface=ether1 bridge=bridge1
add interface=eoip1 bridge=bridge1
```

### Problem {#problem-13}

Both devices are able to communicate with each other, but some protocols do not work properly. The reason is that as soon as you use any STP variant (STP, RSTP, MSTP), you make the bridge compliant with IEEE 802.1D and IEEE 802.1Q. These standards recommend that packets that are destined to **01:80:C2:00:00:0X** should **NOT** be forwarded. In cases where there are only 2 ports added to a bridge, (R/M)STP should not be used since a loop cannot occur from 2 interfaces and if a loop does occur, the cause is elsewhere and should be fixed on a different bridge. Since (R/M)STP is not needed in transparent bridge setups, it can be disabled. As soon as (R/M)STP is disabled, the RouterOS bridge is not compliant with IEEE 802.1D and IEEE 802.1Q and therefore will forward packets that are destined to **01:80:C2:00:00:0X**.

### Symptoms {#symptoms-13}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- LLDP neighbors not showing up.
- 802.1x authentication (dot1x) not working.
- LACP interface not passing traffic.

### Solution {#solution-13}

It is possible to partly disable compliance with IEEE 802.1D and IEEE 802.1Q; this can be done by changing the bridge protocol mode.

```ros
/interface/bridge
set bridge1 protocol-mode=none
```

:::danger
The IEEE 802.1x standard is meant to be used between a switch and a client directly. If it is possible to connect a device between the switch and the client, then this creates a security threat. For this reason, it is not recommended to disable compliance with IEEE 802.1D and IEEE 802.1Q, but rather to design a proper network topology.
:::

## Bonding between Wireless links

---

Consider the following scenario: you have set up multiple Wireless links and to achieve maximum throughput and yet to achieve redundancy you have decided to place Ethernet interfaces into a bond and depending on the traffic that is being forwarded you have chosen a certain bonding mode. This scenario can be applied to any case where a bonding interface is created between links that are not directly connected to each other.

![LACP over WLAN](/img/2de2fccfd3fb0dad.webp)

### Configuration {#configuration-14}

The following configuration is relevant to **R1** and **R2**:

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=ether1,ether2 transmit-hash-policy=layer-2-and-3
/ip/address
add address=192.168.1.X/24 interface=bond1
```

The following configuration is relevant to **AP1**, **AP2**, **ST1,** and **ST2**, where **X** corresponds to an IP address for each device.

```ros
/interface/bridge
add name=bridge1 protocol-mode=none
/interface/bridge/port
add interface=ether1 bridge=bridge1
add interface=wlan1 bridge=bridge1
/ip/address
add address=192.168.1.X/24 interface=bridge1
```

### Problem {#problem-14}

While traffic is being forwarded properly between **R1** and **R2**, load balancing, link failover are working properly as well, but devices between **R1** and **R2** are not always accessible or some of them are completely inaccessible (in most cases **AP2** and **ST2** are inaccessible). After examining the problem you might notice that packets do not always get forwarded over the required bonding slave and as a result, are never received by the device you are trying to access. This is a network design and bonding protocol limitation. As soon as a packet needs to be sent out through a bonding interface (in this case you might be trying to send ICMP packets to **AP2** or **ST2**), the bonding interface will create a hash based on the selected bonding mode and transmit-hash-policy and will select an interface, through which to send the packet out, regardless of whether the destination is only reachable through a certain interface. Some devices will be accessible because the generated hash matches the interface, on which the device is located, but it might not choose the needed interface as well, which will result in an inaccessible device. Only broadcast bonding mode does not have this kind of protocol limitation, but this bonding mode has a very limited use case.

### Symptoms {#symptoms-14}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- Limited connectivity
- Unstable links (in case of balance-rr)

### Solution {#solution-14}

Bonding interfaces are not supposed to be connected using indirect links, but it is still possible to create a workaround. The idea behind this workaround is to find a way to bypass packets being sent out using the bonding interface. There are multiple ways to force a packet not to be sent out using the bonding interface, but essentially the solution is to create new interfaces on top of physical interfaces and add these newly created interfaces to a bond instead of the physical interfaces. One way to achieve this is to create EoIP tunnels on each physical interface, but that creates a huge overhead and will reduce overall throughput. You should create a VLAN interface on top of each physical interface instead. This creates a much smaller overhead and will not impact overall performance noticeably. Here is an example of how **R1** and **R2** should be reconfigured:

```ros
/interface/vlan
add interface=ether1 name=VLAN_ether1 vlan-id=999
add interface=ether2 name=VLAN_ether2 vlan-id=999
/interface/bonding
add mode=balance-xor name=bond1 slaves=VLAN_ether1,VLAN_ether2 transmit-hash-policy=layer-2-and-3
/ip/address
add address=192.168.1.X/24 interface=bond1
add address=192.168.11.X/24 interface=ether1
add address=192.168.22.X/24 interface=ether2
```

**AP1** and **ST1** only need updated IP addresses to the correct subnet:

```ros
/ip/address
add address=192.168.11.X/24 interface=bridge1
```

The same changes must be applied to **AP2** and **ST2** (make sure to use the correct subnet):

```ros
/ip/address
add address=192.168.22.X/24 interface=bridge1
```

With this approach, you create the least overhead and the fewest configuration changes are required.

:::warning
LACP (802.3ad) is not meant to be used in setups, where devices' bonding slaves are not directly connected, in this case, it is not recommended to use LACP if there are Wireless links between both routers. LACP requires both bonding slaves to be at the same link speeds, Wireless links can change their rates at any time, which will decrease overall performance and stability. Other bonding modes should be used instead.
:::

## Bandwidth testing

---

Consider the following scenario: you set up a link between two devices. This can be any link, an Ethernet cable, a wireless link, a tunnel or any other connection. You decide that you want to test the link's bandwidth, but for convenience reasons, you decide to start testing the link with the same devices that are running the link.

![Bad Bandwidth Setup](/img/590e348e86dd552a.webp)

### Problem {#problem-15}

As soon as you start [Bandwidth test](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test) or [Traffic generator](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) you notice that the throughput is much smaller than expected. For very powerful routers, which should be able to forward many Gigabits per second (Gbps), you notice that only a few Gigabits per second get forwarded. The reason why this is happening is because of the testing method you are using. You should never test throughput on a router while using the same router for generating traffic because you are adding an additional load on the CPU that reduces the total throughput.

### Symptoms {#symptoms-15}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- Low throughput.
- High CPU usage.

### Solution {#solution-15}

Use a proper testing method. Don't use Bandwidth-test to test large capacity links and don't run any tool that generates traffic on the same device you are testing. Design your network properly so you can attach devices that will generate and receive traffic on both ends. If you are familiar with **Iperf**, then this concept should be clear. Remember that in the real world, a router or a switch does not generate large amounts of traffic (at least it shouldn't, otherwise, it might indicate an existing security issue), a server/client generates the traffic while a router/switch forwards the traffic (and does some manipulations to the traffic in appropriate cases).

![Good Bandwidth Setup](/img/94426a9891add21a.webp)

## Bridge split-horizon usage

---

Consider the following scenario: you have a bridge and you need to isolate certain bridge ports from each other. There are options to use a built-in switch chip to isolate certain ports on certain switch chips, you can use bridge firewall rules to prevent certain ports from being able to send any traffic to other ports, you can isolate ports in a PVLAN type of setup using port isolation, but there is also a software-based solution to use bridge split-horizon (which disables hardware offloading on all switch chips).

### Configuration {#configuration-15}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 horizon=1 hw=no interface=ether1
add bridge=bridge1 horizon=2 hw=no interface=ether2
add bridge=bridge1 horizon=3 hw=no interface=ether3
add bridge=bridge1 horizon=4 hw=no interface=ether4
```

### Problem {#problem-16}

After setting the bridge split-horizon on each port, you start to notice that ports are still able to send data to each other. The reason for this is the misuse of bridge split-horizon. A bridge port is only not able to communicate with ports that are in the same horizon, for example, horizon=1 is not able to communicate with horizon=1, but is able to communicate with horizon=2, horizon=3, and so on.

### Symptoms {#symptoms-16}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- Traffic is being forwarded on different bridge split-horizons.

### Solution {#solution-16}

Set a proper value as the bridge split-horizon. In case you want to isolate ports from each other (a common scenario for PPPoE setups) and each port is only able to communicate with the bridge itself, then all ports must be in the same bridge split-horizon.

```ros
/interface/bridge/port
set [f] horizon=1
```

:::warning
Setting all bridge ports in the same bridge split-horizon will result in traffic only being able to reach the bridge interface itself, then packets can only be routed. This is useful when you want other devices to filter out certain traffic. Similar behavior can be achieved using bridge filter rules.
:::

## Unsupported SFP modules

---

Consider the following scenario: you have decided to use optical fiber cables to connect your devices together by using SFP or SFP+ optical modules, but for convenience reasons, you have decided to use SFP optical modules that were available.

### Problem {#problem-17}

As soon as you configure your devices to have connectivity on the ports that are using these SFP optical modules, you might notice that the link is either working properly or experiencing random connectivity issues. There are many vendors that manufacture SFP optical modules, but not all vendors strictly follow SFP MSA, SFF, and IEEE 802.3 standards, which can lead to unpredictable compatibility issues, which is a very common issue when using not well-known or unsupported SFP optical modules in MikroTik devices.

### Symptoms {#symptoms-17}

Below is a list of possible symptoms that might be a result of this kind of misconfiguration:

- SFP interface does not link up.
- Random packet drop.
- Unstable link (flapping).
- SFP module is not running after a reboot.
- SFP module is not running after a power-cycle.
- SFP module is running only on one side.

### Solution {#solution-17}

You should only use supported SFP modules. Always check the [SFP compatibility table](/docs/wired-connections/mikrotik-wired-interface-compatibility) if you are intending to use SFP modules manufactured by MikroTik. There are other SFP modules that do work with MikroTik devices as well. Check the [Supported peripherals table](/docs/hardware/peripherals#sfp-modules) to find other SFP modules that have been confirmed to work with MikroTik devices. Some unsupported modules might not be working properly at certain speeds and with auto-negotiation. You might want to try to disable it and manually set a link speed.
