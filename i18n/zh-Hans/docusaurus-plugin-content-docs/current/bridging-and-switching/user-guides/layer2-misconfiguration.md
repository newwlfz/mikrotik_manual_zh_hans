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
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T14:46:15.379Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "第 2 层配置错误"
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

设想以下场景：你配置了网桥并启用了硬件卸载，以最大化设备吞吐量；因此，设备会作为交换机运行，但你希望使用 [Sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) 或 [Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch) 工具进行调试，或者希望实现数据包日志记录。

### 配置 {#configuration-1}

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 hw=yes interface=ether1 learn=yes
add bridge=bridge1 hw=yes interface=ether2 learn=yes
```

### 问题 {#problem-1}

使用 [Sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) 或 [Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch) 工具抓取数据包时，你可能会发现几乎看不到任何数据包，只能看到少量单播数据包，而捕获到的主要是广播/组播数据包；同时接口却显示某些接口上流过的流量远大于已捕获的流量。如果将两个或更多以太网接口加入网桥并启用[硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)，那么将使用交换芯片在端口之间转发数据包。要理解为什么只捕获到部分数据包，必须先了解交换芯片如何与 CPU 互连。在本例中，我们可以使用一个通用 5 端口以太网路由器的框图：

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

选择合适的传输哈希策略，并正确测试网络吞吐量。测试此类配置最简单的方法是使用多个目标地址，例如，不要只向一台服务器发送数据，而是向多台服务器发送数据。这样会为每个数据包生成不同的传输哈希，并使跨 LAG 成员的负载均衡成为可能。对于某些配置，可能需要更改 bonding 接口模式以提高总吞吐量。对于 UDP 流量，`balance-rr` 模式可能已足够，但可能会给 TCP 流量带来问题。要为你的配置选择合适的模式，请参阅 [Bonding](/docs/high-availability-solutions/bonding)。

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

将接口添加到网桥后，网桥会成为主接口，所有网桥端口都会成为从端口。这意味着，在网桥端口上接收到的所有流量都会由网桥接口捕获，并且所有流量都会通过网桥接口而不是物理接口转发到 CPU。因此，在从接口上创建的 VLAN 接口上接收数据包的行为是未定义的。常见的副作用是，部分 DHCP Client 能获得 IP 地址，部分则不能。

RouterOS 会对此类 VLAN 接口加以警告标记，并保持该接口有效：

```ros
/interface/vlan/print
;;; VLAN interface can not be set on slave interface
0 R name="VLAN99" mtu=1500 l2mtu=1588 mac-address=18:FD:74:00:00:01
     vlan-id=99 interface=ether1
```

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
启用 `vlan-filtering` 后，发往 CPU 的流量将被过滤掉；在启用 VLAN 过滤之前，应确保已设置[管理端口](/docs/bridging-and-switching#management-access-configuration)。
:::

## 在带物理接口的网桥中使用 VLAN {#vlan-in-a-bridge-with-a-physical-interface}

---

此情形与 [网桥中的网桥上的 VLAN](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#vlan-on-a-bridge-in-a-bridge) 非常相似。最常见的用例是将物理接口与 VLAN 桥接（简化的 trunk/access 端口配置）。在这种配置中，你可能需要在一侧发送带标签的流量，在另一侧发送不带标签的流量。为此，请在 trunk 端口（带标签侧）上创建 VLAN 接口，然后创建网桥，并将 VLAN 接口和物理接口（不带标签侧）都添加为网桥端口。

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
启用 `vlan-filtering` 后，将过滤掉发往 CPU 的流量。启用 VLAN 过滤前，请确保已设置好[管理端口](/docs/bridging-and-switching#management-access-configuration)。
:::

## 物理接口上的桥接 VLAN {#bridged-vlan-on-physical-interfaces}

---

与[网桥中的网桥上的 VLAN](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#vlan-on-a-bridge-in-a-bridge)非常类似：设想以下场景。网络中有多台交换机，通过 VLAN 隔离特定的二层域，并将这些交换机连接到一台路由器，由该路由器分配地址并将流量路由到外部网络。为实现冗余，将所有交换机直接连接到路由器并启用 RSTP，但为了能够设置 DHCP Server，决定在每台连接到交换机的物理接口上为每个 VLAN 创建一个 VLAN 接口，再将这些 VLAN 接口加入同一个网桥。网络拓扑图如下：

![Bridged VLANs](/img/3cff20b2aa3e5fb4.webp)

### 配置 {#configuration-6}

本案例仅涉及路由器部分；只要端口已完成交换，交换机配置并不重要。路由器配置如下：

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

你可能会注意到网络出现异常延迟，甚至网络无响应。你可能会注意到检测到了环路（收到带有自身 MAC 地址的数据包），并且有流量在无明确来源的情况下产生。该问题之所以出现，是因为从 **路由器** 上创建的任一 VLAN 接口发出的广播数据包会从物理接口发送出去，该数据包会经物理接口和交换机转发，并从另一个物理接口返回；在这种情况下，从 **ether1\_v10** 发出的广播数据包会由 **ether2** 接收，该数据包会被 **ether2\_v10** 捕获，而 **ether2\_v10** 与 **ether1\_v10** 桥接，因此会再次沿同一路径转发（环路）。(R)STP 可能并不总能检测到此环路，因为 (R)STP 无法感知任何 VLAN。使用 untagged 流量时不存在环路，但使用 tagged 流量时存在环路。在此场景中，环路相当容易发现，但在更复杂的设置中，并不总是容易检测到网络设计缺陷。如果你的网络不使用广播流量，这种网络设计缺陷有时可能长时间不被察觉；通常，[Neighbor Discovery Protocol](/docs/system-information-and-utilities/neighbor-discovery) 会从 VLAN 接口广播数据包，并通常会在这种设置中触发环路检测。有时，捕获触发环路检测的数据包很有用；这可以通过使用 sniffer 并分析数据包捕获文件来完成：

```ros
/tool/sniffer
set filter-mac-address=4C:5E:0C:4D:12:44/FF:FF:FF:FF:FF:FF \
filter-interface=ether1 filter-direction=rx file-name=loop_packet.pcap
```

或者使用日志的一种更便捷方式：

```ros
/interface/bridge/filter
add action=log chain=forward src-mac-address=4C:5E:0C:4D:12:44/FF:FF:FF:FF:FF:FF
add action=log chain=input src-mac-address=4C:5E:0C:4D:12:44/FF:FF:FF:FF:FF:FF
```

### 症状 {#symptoms-6}

以下是可能由这类错误配置引起的一些症状：

- 端口被 (R)STP 阻塞。
- 网络中存在环路。
- 吞吐量低。
- 端口抖动。
- 网络不可达。

### 解决方案 {#solution-6}

一种解决方案是使用网桥 VLAN 过滤，使所有网桥兼容 IEEE 802.1W 和 IEEE 802.1Q。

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
启用 `vlan-filtering` 后，将过滤掉发往 CPU 的流量。启用 VLAN 过滤前，请确保已设置好[管理端口](/docs/bridging-and-switching#management-access-configuration)。
:::

## Bridged VLAN

---

这是[物理接口上的桥接 VLAN](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#bridged-vlan-on-physical-interfaces) 的更简化场景，但此处只需将创建于不同物理接口上的两个或多个 VLAN 桥接在一起。这是非常常见的配置类型，值得单独成文，因为此类配置错误已导致多起网络故障。这种配置也用于 VLAN 转换。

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

你可能会发现网络的某些部分无法访问，和/或某些链路持续抖动。这是由 (R)STP 导致的。此类配置会强制设备发送带标签的 BPDU，而其他设备（包括 RouterOS）可能不支持这些 BPDU。由于设备收到的是畸形数据包（运行 (R)STP 时，网络中不应存在带标签的 BPDU，这违反了 IEEE 802.1W 和 IEEE 802.1Q），设备将无法正确解析该数据包，并可能出现异常行为。

### 症状 {#symptoms-7}

以下是可能由这类错误配置引起的一些症状：

- 端口被 (R)STP 阻塞。
- 端口抖动。
- 网络无法访问。

### 解决方案 {#solution-7}

最简单的解决方案是直接在网桥上禁用 (R)STP：

```ros
/interface/bridge
set bridge1 protocol-mode=none
```

不过，仍建议重写配置，改用网桥 VLAN 过滤：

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
启用 `vlan-filtering` 后，将过滤掉发往 CPU 的流量。启用 VLAN 过滤前，请确保已设置好[管理端口](/docs/bridging-and-switching#management-access-configuration)。
:::

## 未启用硬件卸载的网桥 VLAN 过滤 {#bridge-vlan-filtering-without-hardware-offloading}

---

设想以下场景：你了解了新的网桥 VLAN 过滤功能，并决定更改设备上的配置。你的 trunk/access 端口设置非常简单，并且你认同网桥 VLAN 过滤这一理念。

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

例如，您在 CRS1xx/CRS2xx 系列设备上使用此配置，并开始注意到 CPU 占用率非常高；而在运行性能测试以检查网络吞吐量时，您会发现总吞吐量仅为线速性能的一小部分，而设备本应轻松达到线速性能。问题的原因在于，并非所有设备都在硬件层面支持网桥 VLAN 过滤。所有设备都可以配置网桥 VLAN 过滤，但只有少数设备能够将流量卸载到交换芯片。如果在带有内置交换芯片的设备上使用了不正确的配置方法，则 CPU 将用于转发流量。

### 症状 {#symptoms-8}

以下是可能由这类错误配置引起的一些症状：

- 网桥端口缺少 “H” 标志。
- 吞吐量低。
- CPU 占用率高。

### 解决方案 {#solution-8}

在使用网桥 VLAN 过滤前，请检查设备在硬件层面是否支持该功能。兼容性表格可在[网桥硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)章节中找到。目前每种设备都需要不同的配置方法。下面列出了为了利用硬件卸载的优势，设备上应使用哪种配置：

- [MikroTik devices with Marvell Prestera switch](/docs/bridging-and-switching#bridge-vlan-filtering)
- [CRS1xx/CRS2xx series devices](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples#vlan)
- [Other devices with a switch chip](/docs/bridging-and-switching/switch-chip-features#setup-examples)

## 具有多个交换芯片的设备上的交换芯片 VLAN {#switch-chip-vlans-on-devices-with-several-switch-chips}

---

本节在交换芯片菜单 `/interface/ethernet/switch` 中配置 VLAN，而不是使用网桥的 `vlan-filtering` 属性。请考虑以下场景：你的设备具有两个或更多交换芯片，并且你已决定使用单个网桥，并在硬件层面的交换芯片中配置 VLAN，以便网络能够达到线速性能。这对于 RB2011 和 RB3011 系列设备非常重要。在本示例中，假设你希望只使用一个 Trunk 端口，而其余所有端口均为 Access 端口，例如，**ether10** 是 Trunk 端口，**ether1-ether9** 是 Access 端口。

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
set ether1,ether2,ether3,ether4,ether5,ether6,ether7,ether8,ether9 default-vlan-id=10 vlan-header=always-strip vlan-mode=secure
set ether10 vlan-header=add-if-missing vlan-mode=secure
set switch1-cpu,switch2-cpu vlan-mode=secure
/interface/ethernet/switch/vlan
add ports=ether1,ether2,ether3,ether4,ether5,switch1-cpu switch=switch1 vlan-id=10
add ports=ether6,ether7,ether8,ether9,ether10,switch2-cpu switch=switch2 vlan-id=10
```

### 问题 {#problem-9}

运行几项测试后，您可能会发现，来自 **ether6-ether10** 的数据包会按预期转发，但来自 **ether1-ether5** 的数据包并不总能正确转发（尤其是通过 trunk 端口时）。最明显的问题是，来自 **ether1-ether5**、经过 **ether10** 的数据包会被直接丢弃。这是因为这些端口位于另一块交换芯片上。这意味着无法在硬件层面进行 VLAN 过滤，因为交换芯片无法感知另一块交换芯片上的 VLAN 表内容。位于不同交换芯片上的端口之间转发的数据包也会由 CPU 处理，这意味着您将无法获得线速性能。

### 症状 {#symptoms-9}

以下是可能由这类错误配置引起的一些症状：

- 数据包被丢弃。
- 吞吐量低。

### 解决方案 {#solution-9}

正确的解决方案是考虑这种硬件设计，并据此规划网络拓扑。要解决此问题，必须创建两个独立的网桥，并在每个交换芯片上配置 VLAN 过滤。这会限制在交换芯片之间转发数据包的能力，不过仍可在两个网桥之间配置路由（前提是连接在各交换芯片上的设备使用不同的网络子网）。

有一种方法可以将设备配置为所有端口都在同一个交换结构中转发，同时仍能在硬件层面使用 VLAN 过滤，不过该方案存在一些注意事项。其思路是在每个交换芯片上牺牲一个以太网端口，将其作为 trunk 端口，用于在交换芯片之间转发数据包；这可以通过在两个交换芯片之间连接以太网线来实现。例如，在 **ether5** 和 **ether6** 之间接入以太网线，然后假定这些端口为 trunk 端口，重新配置设备：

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
对于 100Mbps 交换芯片，请使用 `default-vlan-id=0`，而不是 `default-vlan-id=auto`
:::

## 使用简化网桥 VLAN 表进行 VLAN 过滤 {#vlan-filtering-with-simplified-bridge-vlan-table}

---

:::info
该问题自 **RouterOS v7.15** 起已解决。动态 VLAN 现在始终作为单独条目创建，不再与静态配置的条目合并。
:::

你需要创建这样一种网络配置：多个客户端连接到各自独立的接入端口，并通过不同的 VLAN 相互隔离。这些流量应打上标签，并发送到相应的干道端口。接入端口通过 pvid 属性进行配置。由于干道端口同时用于两个 VLAN，你决定简化配置：只添加一条网桥 VLAN 表项，并用逗号分隔 VLAN。当带标签的干道端口用于大量 VLAN 甚至特定 VLAN 范围（例如 vlan-id=100-200）时，这尤其有用。请参阅下面的网络拓扑图和配置。

![Switch Multiple Untagged](/img/3205c6726f791982.webp)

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

流量能够正确地从接入端口转发到干道端口并打上标签，但你可能会注意到，一些广播或多播数据包实际上会在两个未打标签的接入端口之间泛洪，尽管它们应属于不同的 VLAN。此外，来自带标签端口的广播和多播流量也会泛洪到两个接入端口。这可能会引发安全方面的担忧，因为不同网络的流量可能被嗅探。查看网桥 VLAN 表时，你会发现已为 VLAN 10 和 20 创建了一条表项，并且两个未打标签端口都属于同一个 VLAN 组。

```ros
[admin@SW1] /interface/bridge/vlan/print where tagged=ether2
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
# BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; port with pvid added to untagged group which might cause problems, consider adding a separate VLAN entry
0 bridge1        10  ether2          ether3          
                 20                  ether4     
```

### 症状 {#symptoms-10}

- 不同 VLAN 之间发生流量泛洪
- 红色警告：`port with pvid added to untagged group which might cause problems, consider adding a separate VLAN entry`

### 解决方案 {#solution-10}

使用 pvid 属性配置接入端口后，这些端口会被动态添加到相应的 VLAN 条目中。创建包含多个 VLAN 或 VLAN 范围的静态 VLAN 条目后，具有匹配 pvid 的未标记接入端口也会被包含在同一 VLAN 组或范围中。使用单行配置定义大量 VLAN 可能很有用，但在配置接入端口时应格外谨慎。在本示例中，应创建单独的 VLAN 条目：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 untagged=ether3 vlan-ids=10
add bridge=bridge1 tagged=ether2 untagged=ether4 vlan-ids=20
```

## MTU on the master interface

---

考虑以下场景：已创建网桥，向其中添加了若干接口，并在网桥接口上创建了 VLAN 接口，但需要增大 VLAN 接口的 MTU，以便接收更大的数据包。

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

一旦尝试增大 VLAN 接口的 MTU，就会收到 RouterOS 报错 **Could not set MTU**。当尝试设置的 MTU 大于 L2MTU 时，就可能出现此错误。此时，需要增大所有从接口的 L2MTU，这会更新网桥接口的 L2MTU。完成此操作后，即可在 VLAN 接口上设置更大的 MTU。同一原则也适用于 bond 接口。仅当所有物理从接口都设置了正确的 L2MTU 时，才能增大 VLAN、MPLS、VPLS、Bonding 及其他接口的 MTU。

### 症状 {#symptoms-11}

以下是可能由这类错误配置引起的一些症状：

- 无法更改 MTU。

### 解决方案 {#solution-11}

在更改主接口的 MTU 之前，先在从接口上增大 L2MTU。

```ros
/interface/ethernet
set ether1,ether2 l2mtu=9018
/interface/vlan
set VLAN99 mtu=9000
```

## MTU inconsistency

---

考虑以下场景：网络中有多台设备。其中大多数设备用作网络中的交换机/网桥，还有一些端点需要接收并处理流量。为了降低网络开销，你决定增大 MTU，于是在两个端点上设置了更大的 MTU，但开始注意到部分数据包被丢弃。

![MTU Issues](/img/e87e9a6138906e63.webp)

### 配置 {#configuration-12}

在这种情况下，两个端点可以是任意类型的设备；这里假设它们都是用于传输大量数据的 Linux 服务器。在这种场景下，你很可能已经在 **ServerA** 和 **ServerB** 上把接口 MTU 设置为 9000，并在 **Switch** 上设置了类似以下内容：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add interface=ether1 bridge=bridge1
add interface=ether2 bridge=bridge1
```

### 问题 {#problem-12}

这个问题看似简单，但在大型网络中却很难察觉。例如，ping 可能工作正常，因为一个普通的 ping 数据包长度为 70 字节（14 字节以太网帧头、20 字节 IPv4 帧头、8 字节 ICMP 帧头和 28 字节 ICMP 载荷），但数据传输却可能无法正常工作。某些数据包之所以无法被转发，是因为运行 RouterOS 的 MikroTik 设备默认将 MTU 设为 1500，将 L2MTU 设为 1580 字节左右（具体取决于设备），而以太网接口会静默丢弃任何超出 L2MTU 大小的内容。请注意，L2MTU 参数与 x86 或 CHR 设备无关。对于仅用于转发数据包的设备，无需增大 MTU，只需增大 L2MTU 即可。RouterOS 不允许将 MTU 设置为大于 L2MTU。如果接口需要接收数据包，并且设备需要处理该数据包而不是仅仅转发它，例如在路由的情况下，则必须同时增大 L2MTU 和 MTU，但如果仅使用 IP 流量（支持数据包分片）并且不介意数据包被分片，也可以将接口的 MTU 保留为默认值。可以使用 ping 工具确认所有设备都能转发巨型帧：

```ros
/ping 192.168.88.1 size=9000 do-not-fragment
```

请记住，发送和接收 ping 数据包的设备上的 L2MTU 和 MTU 必须大于或等于 ping 数据包的大小，因为 ping（ICMP）是通过三层从接口发出的 IP 流量。

### 症状 {#symptoms-12}

以下是可能由这类错误配置引起的一些症状：

- 网页无法打开，但 Ping 正常。
- 隧道丢弃流量。
- 特定协议出现故障。
- 大量丢包。

### 解决方案 {#solution-12}

在**交换机**上增加 L2MTU 大小：

```ros
/interface/ethernet
set ether1,ether2 l2mtu=9000
```

如果流量经过封装（VLAN、VPN、MPLS、VPLS 或其他），则可能需要考虑设置更大的 L2MTU 大小。在这种情况下，由于上述原因，不需要增加 MTU 大小。

:::warning
完整帧 MTU 与 L2MTU 并不相同。L2MTU 大小不包括以太网头部（14 字节）和 CRC 校验和（FCS）字段。FCS 字段由以太网驱动程序剥离，RouterOS 永远不会向任何数据包显示额外的 4 字节。例如，如果将 MTU 和 L2MTU 设置为 9000，则完整帧 MTU 长度为 9014 字节。使用 "`/tool/sniffer/quick"` 命令嗅探数据包时也可以观察到这一点。
:::

## 网桥和保留的 MAC 地址 {#bridge-and-reserved-mac-addresses}

---

设想以下场景：需要将两个网段透明地桥接在一起，这些网段可以是 EoIP 等隧道接口、无线接口、以太网接口，或任何其他可加入网桥的接口类型。这种设置可将两台设备无缝连接起来，就像它们之间只有一根物理网线。有时将从 **DeviceA** 到 **DeviceB** 的这种连接称为**透明网桥**。

### 配置 {#configuration-13}

**DeviceA** 和 **DeviceB** 两台设备应采用基本相同的配置。

```ros
/interface/bridge
add name=bridge1 protocol-mode=rstp
/interface/bridge/port
add interface=ether1 bridge=bridge1
add interface=eoip1 bridge=bridge1
```

### 问题 {#problem-13}

两台设备能够相互通信，但某些协议无法正常工作。原因是，一旦使用任意 STP 变体（STP、RSTP、MSTP），网桥就会符合 IEEE 802.1D 和 IEEE 802.1Q。这些标准建议，目的地址为 **01:80:C2:00:00:0X** 的数据包**不应**被转发。当网桥中只添加了 2 个端口时，不应使用 (R/M)STP，因为 2 个接口不会形成环路；如果确实出现环路，原因在别处，应在其他网桥上解决。由于透明网桥配置中不需要 (R/M)STP，因此可以将其禁用。一旦禁用 (R/M)STP，RouterOS 网桥就不再符合 IEEE 802.1D 和 IEEE 802.1Q，因此会转发目的地址为 **01:80:C2:00:00:0X** 的数据包。

### 症状 {#symptoms-13}

以下是可能由这类错误配置引起的一些症状：

- 未显示 LLDP 邻居。
- 802.1x 认证（dot1x）无法正常工作。
- LACP 接口不转发流量。

### 解决方案 {#solution-13}

可以部分禁用对 IEEE 802.1D 和 IEEE 802.1Q 的兼容性；可通过更改网桥协议模式来实现。

```ros
/interface/bridge
set bridge1 protocol-mode=none
```

:::danger
IEEE 802.1x 标准旨在直接用于交换机和客户端之间。如果可以在交换机和客户端之间接入设备，就会造成安全威胁。因此，不建议禁用对 IEEE 802.1D 和 IEEE 802.1Q 的兼容性，而应设计合理的网络拓扑。
:::

## 无线链路之间的绑定 {#bonding-between-wireless-links}

---

考虑以下场景：您已建立多条无线链路，为了在获得最大吞吐量的同时实现冗余，决定将 Ethernet 接口加入 bond，并根据转发的流量选择了特定的 bonding 模式。该场景适用于在彼此不直接相连的链路之间创建 bonding 接口的任何情况。

![LACP over WLAN](/img/2de2fccfd3fb0dad.webp)

### 配置 {#configuration-14}

以下配置适用于 **R1** 和 **R2**：

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=ether1,ether2 transmit-hash-policy=layer-2-and-3
/ip/address
add address=192.168.1.X/24 interface=bond1
```

以下配置适用于 **AP1**、**AP2**、**ST1** 和 **ST2**，其中 **X** 对应各设备的 IP 地址。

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

流量在 **R1** 和 **R2** 之间正常转发，负载均衡和链路故障切换也正常工作，但 **R1** 和 **R2** 之间的设备并非始终可访问，或者其中一些设备完全无法访问（大多数情况下 **AP2** 和 **ST2** 无法访问）。排查该问题后，你可能会发现数据包并不总是通过所需的 bonding slave 转发，因此你尝试访问的设备始终收不到这些数据包。这是网络设计和 bonding 协议的限制。一旦数据包需要通过 bonding 接口发出（此时你可能正在尝试向 **AP2** 或 **ST2** 发送 ICMP 数据包），bonding 接口就会根据所选的 bonding 模式和 transmit-hash-policy 生成哈希，并选择一个接口将数据包发出，而不管目标是否只能通过某个特定接口到达。有些设备可以访问，是因为生成的哈希与设备所在接口匹配，但也可能未选择所需接口，从而导致设备无法访问。只有 broadcast bonding 模式没有此类协议限制，但这种 bonding 模式的适用场景非常有限。

### 症状 {#symptoms-14}

以下是可能由这类错误配置引起的一些症状：

- 连接受限
- 链路不稳定（使用 balance-rr 时）

### 解决方案 {#solution-14}

不应使用间接链路连接 bonding 接口，但仍可以设法变通。该变通方案的核心思路是找到一种方法，绕过通过 bonding 接口发出的数据包。强制数据包不通过 bonding 接口发出有多种方式，但本质上解决方案都是在物理接口之上创建新的接口，并将这些新建接口而非物理接口加入 bond。实现这一点的一种方式是在每个物理接口上创建 EoIP 隧道，但这样做开销巨大，会降低整体吞吐量。你应当在每个物理接口之上创建 VLAN 接口。这样做开销小得多，并且不会明显影响整体性能。以下是 **R1** 和 **R2** 应如何重新配置的示例：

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

**AP1** 和 **ST1** 只需将 IP 地址更新为正确的子网：

```ros
/ip/address
add address=192.168.11.X/24 interface=bridge1
```

必须对 **AP2** 和 **ST2** 做同样的修改（确保使用正确的子网）：

```ros
/ip/address
add address=192.168.22.X/24 interface=bridge1
```

采用这种方法，开销最小，所需的配置修改也最少。

:::warning
LACP（802.3ad）不适用于设备的 bonding 从属接口并非直连的部署场景；在这种情况下，如果两台路由器之间存在无线链路，则不建议使用 LACP。LACP 要求两个 bonding 从属接口的链路速率相同，而无线链路的速率可能随时变化，这会降低整体性能和稳定性。应改用其他 bonding 模式。
:::

## 带宽测试 {#bandwidth-testing}

---

考虑以下场景：在两台设备之间建立链路。该链路可以是任意类型的链路，例如以太网线缆、无线链路、隧道或其他连接。你决定测试该链路的带宽，但为了方便，决定直接使用运行该链路的设备开始测试。

![Bad Bandwidth Setup](/img/590e348e86dd552a.webp)

### 问题 {#problem-15}

启动 [Bandwidth test](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test) 或 [Traffic generator](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) 后，你会发现吞吐量远低于预期。对于性能强劲、本应能够转发数 Gbps 的路由器，你却只看到几 Gbps 的转发量。出现这一现象的原因在于你所使用的测试方法。切勿在同一台路由器上既生成流量又测试吞吐量，因为这会额外增加 CPU 负载，从而降低总吞吐量。

### 症状 {#symptoms-15}

以下是可能由这类错误配置引起的一些症状：

- 吞吐量低。
- CPU 占用率高。

### 解决方案 {#solution-15}

采用合适的测试方法。不要使用 Bandwidth-test 测试大容量链路，也不要在被测设备上运行任何会产生流量的工具。合理设计网络，以便在两端接入能够产生和接收流量的设备。如果你熟悉 **Iperf**，那么这个概念应该很清晰。请记住，在实际环境中，路由器或交换机不会产生大量流量（至少不应如此，否则可能表明存在已有的安全问题），流量由服务器/客户端产生，而路由器/交换机负责转发流量（并在适当情况下对流量进行处理）。

![Good Bandwidth Setup](/img/94426a9891add21a.webp)

## 网桥 split-horizon 用法 {#bridge-split-horizon-usage}

---

设想以下场景：你有一个网桥，并且需要将某些网桥端口彼此隔离。可以选择使用内置交换芯片来隔离某些交换芯片上的特定端口；可以使用网桥防火墙规则阻止某些端口向其他端口发送任何流量；可以在 PVLAN 类型的设置中使用端口隔离来隔离端口；此外，还有一种基于软件的解决方案，即使用网桥 split-horizon（这会禁用所有交换芯片上的硬件卸载）。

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

在每个端口上设置 bridge split-horizon 后，你会发现端口之间仍然能够相互发送数据。原因在于 bridge split-horizon 使用不当。网桥端口仅无法与处于同一 horizon 的端口通信；例如，horizon=1 无法与 horizon=1 通信，但可以与 horizon=2、horizon=3 等通信。

### 症状 {#symptoms-16}

以下是可能由这类错误配置引起的一些症状：

流量正在不同的网桥 split-horizon 上转发。

### 解决方案 {#solution-16}

为 bridge split-horizon 设置合适的值。如果需要将各端口相互隔离（这是 PPPoE 场景中的常见需求），并且每个端口只能与网桥本身通信，那么所有端口必须处于同一个 bridge split-horizon。

```ros
/interface/bridge/port
set [f] horizon=1
```

:::warning
将同一网桥的所有网桥端口设置为相同的 split-horizon 值后，流量将只能到达网桥接口本身，随后数据包只能被路由。当您希望其他设备过滤掉特定流量时，此设置很有用。类似行为可通过网桥过滤规则实现。
:::

## 不支持的 SFP 模块 {#unsupported-sfp-modules}

---

考虑以下场景：你已决定使用光纤线缆，通过 SFP 或 SFP+ 光模块将设备连接在一起，但为了方便，你决定使用现有的 SFP 光模块。

### 问题 {#problem-17}

将设备配置为在使用这些 SFP 光模块的端口上具备连通性后，您可能会发现链路要么正常工作，要么出现随机的连接问题。生产 SFP 光模块的厂商很多，但并非所有厂商都严格遵循 SFP MSA、SFF 和 IEEE 802.3 标准，这可能导致不可预期的兼容性问题——在 MikroTik 设备中使用不知名或不受支持的 SFP 光模块时，这是非常常见的问题。

### 症状 {#symptoms-17}

以下是可能由这类错误配置引起的一些症状：

- SFP 接口无法建立链路。
- 随机丢包。
- 链路不稳定（振荡）。
- 重启后 SFP 模块不工作。
- 断电重启后 SFP 模块不工作。
- SFP 模块仅在单侧工作。

### 解决方案 {#solution-17}

请仅使用受支持的 SFP 模块。如果打算使用 MikroTik 制造的 SFP 模块，请务必查阅 [SFP 兼容性表](/docs/wired-connections/mikrotik-wired-interface-compatibility)。也有一些其他厂商的 SFP 模块可与 MikroTik 设备配合使用。请查阅 [受支持的外设表](/docs/hardware/peripherals#sfp-modules)，以找到其他已确认可与 MikroTik 设备配合使用的 SFP 模块。部分不受支持的模块在特定速率下以及启用自动协商时可能无法正常工作。可以尝试禁用自动协商并手动设置链路速率。
