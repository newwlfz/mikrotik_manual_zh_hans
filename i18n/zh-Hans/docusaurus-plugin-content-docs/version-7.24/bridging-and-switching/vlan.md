---
title: "VLAN"
description: 'This page introduces VLAN functionality in MikroTik RouterOS, explaining how to create and manage Virtual LANs using IEEE 802.1Q standards for efficient network segmentation, with details on VLAN interfaces, trunking, Q-in-Q tagging, and interface properties.'
tags:
  - 'vlan'
  - 'ieee-802-1q'
  - 'arp'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching/vlan
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T14:41:38.524Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**子菜单：** `/interface/vlan`

**标准：** `IEEE 802.1Q, IEEE 802.1ad`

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

| Property | Description |
| :-- | :-- |
| **arp** (*disabled \| enabled \| local-proxy-arp \| proxy-arp \| reply-only*; Default: **enabled**) | Address Resolution Protocol setting<ul><li><span className="ros-icon-success"><code>disabled</code></span> - the interface will not use ARP</li><li><span className="ros-icon-success"><code>enabled</code></span> - the interface will use ARP</li><li><span className="ros-icon-success"><code>local-proxy-arp</code></span> - the router performs proxy ARP on the interface and sends replies to the same interface</li><li><span className="ros-icon-success"><code>proxy-arp</code></span> - the router performs proxy ARP on the interface and sends replies to other interfaces</li><li><span className="ros-icon-success"><code>reply-only</code></span> - the interface will only reply to requests originated from matching IP address/MAC address combinations which are entered as static entries in the IP/ARP table. No dynamic entries will be automatically stored in the IP/ARP table. Therefore for communications to be successful, a valid static entry must already exist.</li></ul> |
| **arp-timeout** (*auto \| integer*; Default: **auto**) | How long the ARP record is kept in the ARP table after no packets are received from IP. Value `auto` equals the value of `arp-timeout` in IP/Settings, default is 30s. |
| **disabled** (*yes \| no*; Default: **no**) | Changes whether the interface is disabled. |
| **interface** (*name*; Default: ) | Name of the interface on top of which VLAN will work. <br/><br/><strong>Important:</strong> Adding a VLAN interface to a <a href="/docs/bridging-and-switching#bridge-vlan-filtering">bridge with vlan-filtering</a> enabled will automatically tag the bridge interface as a member port. A dynamic entry with the comment "added by vlan on bridge" will appear under the <code>/interface/bridge/vlan</code> menu. <br/> |
| **l3-hw-offloading** (*yes \| no*; Default: **yes**) | Enables or disables [L3HW](/docs/bridging-and-switching/l3-hardware-offloading) on a per-VLAN interface. This setting is only applicable to devices that support L3HW offloading and is available starting from RouterOS v7.21. More details - [Per-VLAN offloading](/docs/bridging-and-switching/l3-hardware-offloading#per-vlan-offloading). |
| **mvrp** (*yes \| no*; Default: **no**) | Specifies whether this VLAN should declare its attributes through Multiple VLAN Registration Protocol (MVRP) as an applicant. Its main use case is for VLANs that are created on Ethernet interface (such as a "router on a stick" setup) that is connected to a bridge supporting [MVRP](/docs/bridging-and-switching/vlan#mvrp). Enabling this option on a VLAN interface that is already part of an MVRP-enabled bridge has no effect, as the bridge manages MVRP in that case. This property only has an effect when `use-service-tag` is disabled. |
| **mtu** (*integer: 68..65535*; Default: **1500**) | Layer3 Maximum transmission unit |
| **name** (*string*; Default: ) | Interface name |
| **use-service-tag** (*yes \| no*; Default: ) | IEEE 802.1ad compatible Service Tag |
| **vlan-id** (*integer: 1..4094*; Default: **1**) | Virtual LAN identifier or tag that is used to distinguish VLANs. Must be equal for all computers that belong to the same VLAN. |

:::info
MTU should be set to 1500 bytes, the same as on Ethernet interfaces. But this may not work with some Ethernet cards that do not support receiving/transmitting full-size Ethernet packets with VLAN header added (1500 bytes data + 4 bytes VLAN header + 14 bytes Ethernet header). In this situation, MTU 1496 can be used, but note that this will cause packet fragmentation if larger packets have to be sent over the interface. At the same time, remember that MTU 1496 may cause problems if path MTU discovery is not working properly between source and destination.
:::

## Setup examples

---

### Video examples

[VLANs pt1](http://youtube.com/watch?v=US2EU6cgHQU), [VLANs pt2](http://youtube.com/watch?v=YMwOrc0LDP8), [VLANs pt3](http://youtube.com/watch?v=7a_z1jAdIME)

### Layer2 VLAN examples

There are multiple possible configurations that you can use, but each configuration type is designed for a special set of devices since some configuration methods will give you the benefits of the built-in switch chip and gain larger throughput. Check the [Basic VLAN switching](/docs/bridging-and-switching/user-guides/basic-vlan-switching) guide to see which configuration to use for each type of device to gain maximum possible throughput and compatibility. The guide shows how to set up a very basic VLAN trunk/access port configuration.

There are some other ways to set up VLAN tagging or VLAN switching, but the recommended way is to use [Bridge VLAN Filtering](/docs/bridging-and-switching/vlan#bridge-vlan-filtering). Make sure you have not used any [known Layer2 misconfigurations](/docs/bridging-and-switching/user-guides/layer2-misconfiguration).

### Layer3 VLAN examples

#### Simple VLAN routing

Let us assume that we have several MikroTik routers connected to a hub. Remember that a hub is an OSI physical layer device (if there is a hub between routers, then from the L3 point of view it is the same as an Ethernet cable connection between them). For simplification, assume that all routers are connected to the hub using the ether1 interface and have been assigned IP addresses as illustrated in the figure below. Then on each of them the VLAN interface is created.

Configuration for R2 and R4 is shown below:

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

The next step is to assign IP addresses to the VLAN interfaces.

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

At this point, it should be possible to ping router R4 from router R2 and vice versa:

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

To make sure the VLAN setup is working properly, try to ping R1 from R2. If pings are timing out then VLANs are successfully isolated.

```ros
 "From R2 to R1:"

 [admin@MikroTik] /ip/address> /ping 10.10.10.2
 10.10.10.2 ping timeout
 10.10.10.2 ping timeout
 3 packets transmitted, 0 packets received, 100% packet loss 
```

#### InterVLAN routing

If separate VLANs are implemented on a switch, then a router is required to provide communication between VLANs. A switch works at OSI layer 2, so it uses only the Ethernet header to forward and does not check the IP header. For this reason, we must use the router that is working as a gateway for each VLAN. Without a router, a host is unable to communicate outside of its own VLAN. The routing process between VLANs described above is called inter-VLAN communication.

To illustrate inter-VLAN communication, we will create a trunk that will carry traffic from three VLANs (VLAN2, VLAN3, and VLAN4) across a single link between a Mikrotik router and a manageable switch that supports VLAN trunking.

Each VLAN has its own separate subnet (broadcast domain) as we see in the figure above:

- VLAN 2 – 10.10.20.0/24.
- VLAN 3 – 10.10.30.0/24.
- VLAN 4 – 10.10.40.0/24.

VLAN configuration on most switches is straightforward. We need to define which ports are members of the VLANs and define a 'trunk' port that can carry tagged frames between the switch and the router.

Create VLAN interfaces:

```ros
/interface/vlan
add name=VLAN2 vlan-id=2 interface=ether1 disabled=no
add name=VLAN3 vlan-id=3 interface=ether1 disabled=no
add name=VLAN4 vlan-id=4 interface=ether1 disabled=no
```

Add IP addresses to VLANs:

```ros
/ip/address 
add address=10.10.20.1/24 interface=VLAN2
add address=10.10.30.1/24 interface=VLAN3
add address=10.10.40.1/24 interface=VLAN4
```

#### RouterOS /32 and IP unnumbered addresses

In RouterOS, to create a point-to-point tunnel with addresses you have to use the address with a network mask of '/32' that effectively brings you the same features as some vendors' unnumbered IP address.

There are 2 routers, RouterA and RouterB, where each is part of networks 10.22.0.0/24 and 10.23.0.0/24 respectively, and to connect these routers using VLANs as a carrier with the following configuration:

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
