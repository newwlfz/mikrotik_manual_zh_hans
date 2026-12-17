---
sidebar_key: "bridging-and-switching/vlan"
sidebar_position: 8
title: "VLAN"
description: "本页介绍 MikroTik RouterOS 中的 VLAN 功能，说明如何使用 IEEE 802.1Q 标准创建和管理虚拟局域网（VLAN），以实现高效的网络分段，并详细介绍 VLAN 接口、Trunk 链路、Q-in-Q 标记和接口属性。"
tags:
  - 'vlan'
  - 'ieee-802-1q'
  - 'arp'
source: https://manual.mikrotik.com/docs/bridging-and-switching/vlan
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T15:14:54.193Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "memory"
---

**Sub-menu:** `/interface/vlan`

**Standards:** `IEEE 802.1Q, IEEE 802.1ad`

虚拟局域网（VLAN）是一种二层方法，允许在单个物理接口（以太网、无线等）上运行多个虚拟局域网，从而高效地隔离各局域网。

你可以使用 MikroTik RouterOS（以及 Cisco IOS、Linux 和其他路由系统）标记这些数据包，并接收和路由已标记的数据包。

由于 VLAN 工作在 OSI 第 2 层，因此可以像任何其他网络接口一样使用，不受任何限制。VLAN 可以顺利通过普通的以太网网桥。

还可以通过无线链路传输 VLAN，并在单个无线接口上配置多个 VLAN 接口。请注意，由于 VLAN 并非完整的隧道协议（也就是说，它没有用于传输发送方和接收方 MAC 地址的附加字段），因此通过 VLAN 进行桥接时，会遇到与桥接普通无线接口相同的限制。换句话说，无线客户端可以加入配置在无线接口上的 VLAN，但无法将处于 station 模式的无线接口上所配置的 VLAN 与其他任何接口进行桥接。

## 802.1Q

虚拟局域网（VLAN）最常用的协议是 IEEE 802.1Q。它是一种标准化封装协议，定义了如何将四字节的 VLAN 标识符插入以太网帧头。

每个 VLAN 都被视为一个独立的子网。这意味着默认情况下，某个 VLAN 中的主机无法与属于另一个 VLAN 的主机通信，即使它们连接在同一台交换机上。因此，如果需要在 VLAN 之间通信，就需要使用路由器。在单个接口上，RouterOS 最多支持 4094 个 VLAN 接口，每个接口都具有唯一的 VLAN ID。VLAN 优先级也可以使用和调整。

当 VLAN 跨越多个交换机时，交换机之间的链路必须成为“trunk”，数据包在该链路上打上标签以指示所属的 VLAN。trunk 承载多个 VLAN 的流量；它类似于点对点链路，在交换机之间或交换机与路由器之间承载带标签的数据包。

:::info
IEEE 802.1Q 标准保留了具有特殊用途的 VLAN ID；在通用 VLAN 配置中不应使用以下 VLAN ID：0、1、4095
:::

## Q-in-Q

原始 802.1Q 仅允许一个 VLAN 报头；而 Q-in-Q 则允许两个或更多 VLAN 报头。在 RouterOS 中，可以通过在一个 VLAN 接口之上再添加一个 VLAN 接口来配置 Q-in-Q。示例：

```ros
/interface/vlan
add name=vlan1 vlan-id=11 interface=ether1
add name=vlan2 vlan-id=12 interface=vlan1
```

如果有数据包从“vlan2”接口发送，则以太网报头中会添加两个 VLAN 标签：“11”和“12”。

## 属性 {#properties}

**Sub-menu:** `/interface/vlan`

| 属性 | 说明 |
| :-- | :-- |
| **arp**（*disabled \| enabled \| local-proxy-arp \| proxy-arp \| reply-only*；默认值：**enabled**） | 地址解析协议设置<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 接口不使用 ARP</li><li><span className="ros-icon-success"><code>enabled</code></span> - 接口使用 ARP</li><li><span className="ros-icon-success"><code>local-proxy-arp</code></span> - 路由器在该接口上执行代理 ARP，并向同一接口发送应答</li><li><span className="ros-icon-success"><code>proxy-arp</code></span> - 路由器在该接口上执行代理 ARP，并向其他接口发送应答</li><li><span className="ros-icon-success"><code>reply-only</code></span> - 接口仅回复源自已输入 IP/ARP 表中的静态条目所对应的 IP 地址与 MAC 地址组合的请求。动态条目不会自动存入 IP/ARP 表。因此，要成功进行通信，必须已存在有效的静态条目。</li></ul> |
| **arp-timeout**（*auto \| integer*；默认值：**auto**） | ARP 记录在未从 IP 收到数据包后在 ARP 表中保留的时间。值 `auto` 等于 IP/Settings 中的 `arp-timeout` 值，默认为 30s。 |
| **arp-accept**（*yes \| no*；默认值：**no**） | 定义是否接受来自尚未存在于 ARP 表中的设备的免费 ARP（GARP）帧：<ul><li><span className="ros-icon-success"><code>no</code></span> - 不在 ARP 表中新建条目</li><li><span className="ros-icon-success"><code>yes</code></span> - 在 ARP 表中新建条目</li></ul> 该设置自 RouterOS 7.25.1 起可用。 |
| **disabled**（*yes \| no*；默认值：**no**） | 更改接口是否禁用。 |
| **interface**（*name*；默认值：） | VLAN 所依附的接口名称。<br/><br/><strong>重要</strong>：将 VLAN 接口添加到<a href="/docs/bridging-and-switching#bridge-vlan-filtering">启用了 vlan-filtering 的网桥</a>，系统会自动将网桥接口标记为成员端口。在 <code>/interface/bridge/vlan</code> 菜单下将出现一条带有注释 “added by vlan on bridge” 的动态条目。 <br/> |
| **l3-hw-offloading**（*yes \| no*；默认值：**yes**） | 在单个 VLAN 接口上启用或禁用 [L3HW](/docs/bridging-and-switching/l3-hardware-offloading)。该设置仅适用于支持 L3HW 卸载的设备，自 RouterOS v7.21 起可用。详情请参阅[按 VLAN 卸载](/docs/bridging-and-switching/l3-hardware-offloading#per-vlan-offloading)。 |
| **mvrp**（*yes \| no*；默认值：**no**） | 指定该 VLAN 是否应通过多 VLAN 注册协议（MVRP）以申请者身份声明其属性。其主要用例是下述 VLAN：该 VLAN 创建在以太网接口上，且该接口连接至支持 [MVRP](/docs/bridging-and-switching#mvrp) 的网桥（例如“router on a stick”组网）。在已属于启用了 MVRP 的网桥的 VLAN 接口上启用该选项无效，因为此时由网桥管理 MVRP。该属性仅在 `use-service-tag` 禁用时生效。 |
| **mtu**（*integer： 68..65535*；默认值：**1500**） | 三层最大传输单元 |
| **name**（*string*；默认值：） | 接口名称 |
| **use-service-tag**（*yes \| no*；默认值：） | 与 IEEE 802.1ad 兼容的 Service Tag |
| **vlan-id**（*integer： 1..4094*；默认值：**1**） | 用于区分各个 VLAN 的虚拟局域网标识符或标签。同一 VLAN 的所有计算机必须使用相同的值。 |

:::info
MTU 应设置为 1500 字节，与以太网接口上的设置相同。但某些以太网卡不支持接收/发送添加了 VLAN 头的全尺寸以太网数据包（1500 字节数据 + 4 字节 VLAN 头 + 14 字节以太网头），此时该设置可能无法正常工作。在这种情况下，可以使用 MTU 1496，但请注意，如果必须通过接口发送更大的数据包，这将导致数据包分片。同时请记住，如果源和目标之间的路径 MTU 发现工作不正常，MTU 1496 可能会导致问题。
:::

## 设置示例 {#setup-examples}

---

### 视频示例 {#video-examples}

[VLANs pt1](http://youtube.com/watch?v=US2EU6cgHQU), [VLANs pt2](http://youtube.com/watch?v=YMwOrc0LDP8), [VLANs pt3](http://youtube.com/watch?v=7a_z1jAdIME)

### Layer2 VLAN examples

有多种可行的配置可供使用，但每种配置类型都是为特定的一组设备而设计的，因为某些配置方法可以发挥内置交换芯片的优势并获得更高的吞吐量。请查看 [基本 VLAN 交换](/docs/bridging-and-switching/user-guides/basic-vlan-switching) 指南，了解针对每种设备类型应使用哪种配置，以获得最大可能的吞吐量和兼容性。该指南展示了如何设置非常基础的 VLAN Trunk/接入端口配置。

还有其他方法可以设置 VLAN 标记或 VLAN 交换，但推荐的方式是使用 [Bridge VLAN Filtering](/docs/bridging-and-switching#bridge-vlan-filtering)。确保未使用任何[已知的二层错误配置](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)。

### Layer3 VLAN examples

#### 简单 VLAN 路由 {#simple-vlan-routing}

假设有若干台 MikroTik 路由器连接到集线器。请注意，集线器是 OSI 物理层设备（如果路由器之间使用集线器，那么从 L3 的角度看，这等同于它们之间通过以太网线缆连接）。为简单起见，假设所有路由器都通过 ether1 接口连接到集线器，并已按下图所示分配了 IP 地址。然后在每台路由器上创建 VLAN 接口。

R2 和 R4 的配置如下所示：

R2:

```ros
[admin@MikroTik] /interface/vlan> add name=VLAN2 vlan-id=2 interface=ether1 disabled=no

[admin@MikroTik] /interface/vlan> print 
Flags: X - disabled, R - running, S - slave 
 #    NAME                  MTU   ARP        VLAN-ID INTERFACE                
0 R  VLAN2                 1500  enabled    2       ether1
```

R4:

```ros
[admin@MikroTik] /interface/vlan> add name=VLAN2 vlan-id=2 interface=ether1 disabled=no

[admin@MikroTik] /interface/vlan> print 
Flags: X - disabled, R - running, S - slave 
 #    NAME                  MTU   ARP        VLAN-ID INTERFACE                
0 R  VLAN2                 1500  enabled    2       ether1
```

下一步是为 VLAN 接口分配 IP 地址。

R2:

```ros
 [admin@MikroTik] /ip/address> add address=10.10.10.3/24 interface=VLAN2
 [admin@MikroTik] /ip/address> print
 Flags: X - disabled, I - invalid, D - dynamic
   #   ADDRESS            NETWORK         BROADCAST       INTERFACE
   0   10.0.1.4/24        10.0.1.0        10.0.1.255      ether1
   1   10.20.0.1/24       10.20.0.0       10.20.0.255     pc1
   2   10.10.10.3/24      10.10.10.0      10.10.10.255    vlan2

 [admin@MikroTik] /ip/address> 
```

R4:

```ros
 [admin@MikroTik] /ip/address> add address=10.10.10.5/24 interface=VLAN2
 [admin@MikroTik] /ip/address> print
 Flags: X - disabled, I - invalid, D - dynamic
   #   ADDRESS            NETWORK         BROADCAST       INTERFACE
   0   10.0.1.5/24        10.0.1.0        10.0.1.255      ether1
   1   10.30.0.1/24       10.30.0.0       10.30.0.255     pc2
   2   10.10.10.5/24      10.10.10.0      10.10.10.255    vlan2

[admin@MikroTik] /ip/address> 
```

此时，应该可以从路由器 R2 ping 路由器 R4，反之亦然：

```ros
 "Ping from R2 to R4:"

 [admin@MikroTik] /ip/address> /ping 10.10.10.5

 10.10.10.5 64 byte ping: ttl=255 time=4 ms

 10.10.10.5 64 byte ping: ttl=255 time=1 ms

 2 packets transmitted, 2 packets received, 0% packet loss

 round-trip min/avg/max = 1/2.5/4 ms

 "From R4 to R2:"
 
 [admin@MikroTik] /ip/address> /ping 10.10.10.3
 10.10.10.3 64 byte ping: ttl=255 time=6 ms
 10.10.10.3 64 byte ping: ttl=255 time=1 ms
 2 packets transmitted, 2 packets received, 0% packet loss
 round-trip min/avg/max = 1/3.5/6 ms 
```

为确保 VLAN 配置正常工作，请尝试从 R2 ping R1。如果 ping 超时，则说明 VLAN 已成功隔离。

```ros
 "From R2 to R1:"

 [admin@MikroTik] /ip/address> /ping 10.10.10.2
 10.10.10.2 ping timeout
 10.10.10.2 ping timeout
 3 packets transmitted, 0 packets received, 100% packet loss 
```

#### InterVLAN routing

如果在交换机上实施了独立的 VLAN，则需要路由器来提供 VLAN 之间的通信。交换机工作在 OSI 第 2 层，因此仅使用以太网头部进行转发，不检查 IP 头部。因此，必须使用为每个 VLAN 充当网关的路由器。没有路由器时，主机无法与自身 VLAN 之外通信。上文所述的 VLAN 间路由过程称为 VLAN 间通信。

为了说明 VLAN 间通信，我们将创建一条 trunk，让三个 VLAN（VLAN2、VLAN3 和 VLAN4）的流量经由 Mikrotik 路由器与支持 VLAN trunk 的可网管交换机之间的单条链路传输。

每个 VLAN 都有各自独立的子网（广播域），如上图所示：

- VLAN 2 – 10.10.20.0/24.
- VLAN 3 – 10.10.30.0/24.
- VLAN 4 – 10.10.40.0/24.

在大多数交换机上，VLAN 配置十分简单。我们需要定义哪些端口属于各个 VLAN，并定义一个“trunk”端口，用于在交换机与路由器之间承载带标签的帧。

创建 VLAN 接口：

```ros
/interface/vlan
add name=VLAN2 vlan-id=2 interface=ether1 disabled=no
add name=VLAN3 vlan-id=3 interface=ether1 disabled=no
add name=VLAN4 vlan-id=4 interface=ether1 disabled=no
```

为 VLAN 添加 IP 地址：

```ros
/ip/address 
add address=10.10.20.1/24 interface=VLAN2
add address=10.10.30.1/24 interface=VLAN3
add address=10.10.40.1/24 interface=VLAN4
```

#### RouterOS /32 与 IP 无编号地址 {#routeros-32-and-ip-unnumbered-addresses}

在 RouterOS 中，要创建带地址的点对点隧道，必须使用网络掩码为 '/32' 的地址；这实际上能实现与某些厂商的无编号 IP 地址相同的功能。

现有 2 台路由器 RouterA 和 RouterB，二者分别位于 10.22.0.0/24 和 10.23.0.0/24 网络中；要使用 VLAN 作为载体连接这两台路由器，配置如下：

RouterA:

```ros
 /ip/address/add address=10.22.0.1/24 interface=ether1
 /interface/vlan/add interface=ether2 vlan-id=1 name=vlan1
 /ip/address/add address=10.22.0.1/32 interface=vlan1 network=10.23.0.1
 /ip/route/add gateway=10.23.0.1 dst-address=10.23.0.0/24 
```

RouterB:

```ros
 /ip/address/add address=10.23.0.1/24 interface=ether1
 /interface/vlan/add interface=ether2 vlan-id=1 name=vlan1
 /ip/address/add address=10.23.0.1/32 interface=vlan1 network=10.22.0.1
 /ip/route/add gateway=10.22.0.1 dst-address=10.22.0.0/24 
```
