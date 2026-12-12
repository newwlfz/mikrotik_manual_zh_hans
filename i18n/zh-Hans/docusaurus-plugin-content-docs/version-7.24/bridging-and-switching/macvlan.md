---
title: "MACVLAN"
description: 'MACVLAN allows creating multiple virtual network interfaces with unique MAC addresses on a physical interface, enabling efficient IP address management and distinct PPPoE connections. It operates at the MAC level without VLAN tagging but has limitations like restricted packet reception and requires careful configuration for bridging scenarios.'
tags:
  - 'macvlan'
  - 'arp'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching/macvlan
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T11:49:33.698Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MACVLAN 提供了一种创建多个虚拟网络接口的方法，每个接口都有其唯一的媒体访问控制（MAC）地址，并连接到某个物理网络接口。该技术用于满足特定的网络需求，例如从单个物理以太网接口获取多个 IP 地址，或在使用不同 MAC 地址的情况下建立各自独立的 PPPoE 客户端连接。与依赖带有 VLAN 标识符的以太网帧的传统 [VLAN](/docs/bridging-and-switching/vlan)（虚拟局域网）接口不同，MACVLAN 在 MAC 地址层面工作，因此对于特定网络场景而言是一种通用且高效的解决方案。

:::info
MACVLAN 接口只能接收广播数据包、发往其自身 MAC 地址的数据包以及有限数量的组播地址。如果物理接口配置了 VLAN，则 MACVLAN 接口无法接收来自该 VLAN 的数据包。

对于涉及 VLAN 的网桥和更复杂的二层解决方案，应改用专用交换机。
:::

## 基本配置示例 {#basic-configuration-example}

设想这样一个场景：ether1 接口连接到你的 ISP，而你的路由器需要租用两个 IP 地址，每个地址都有不同的 MAC 地址。传统上，这需要使用两个物理以太网接口和一台额外的交换机。不过，更高效的解决方案是创建一个虚拟 MACVLAN 接口。

创建 MACVLAN 接口时，选择所需的以太网接口。如果未手动指定，将自动分配 MAC 地址：

```ros
/interface/macvlan
add interface=ether1 name=macvlan1

/interface/macvlan/print
Flags: R - RUNNING
Columns: NAME, MTU, INTERFACE, MAC-ADDRESS, MODE
#   NAME       MTU  INTERFACE  MAC-ADDRESS        MODE  
0 R macvlan1  1500  ether1     76:81:BF:68:69:83  bridge
```

现在，可以在 ether1 和 macvlan1 接口上创建 DHCP Client：

```ros
/ip/dhcp-client
add interface=ether1
add interface=macvlan1
```

## 属性参考 {#property-reference}

**子菜单：** `/interface/macvlan`

Configuration settings for the MACVLAN interface.

| Property | Description |
| :-- | :-- |
| **arp** (*disabled \| enabled \| local-proxy-arp \| proxy-arp \| reply-only*; Default: **enabled**) | Address Resolution Protocol setting<ul><li><span className="ros-icon-success"><code>disabled</code></span> - the interface will not use ARP</li><li><span className="ros-icon-success"><code>enabled</code></span> - the interface will use ARP</li><li><span className="ros-icon-success"><code>local-proxy-arp</code></span> - the router performs proxy ARP on the interface and sends replies to the same interface</li><li><span className="ros-icon-success"><code>proxy-arp</code></span> - the router performs proxy ARP on the interface and sends replies to other interfaces</li><li><span className="ros-icon-success"><code>reply-only</code></span> - the interface will only reply to requests originating from matching IP address/MAC address combinations, which are entered as static entries in the IP/ARP table. No dynamic entries will be automatically stored in the IP/ARP table. Therefore, for communications to be successful, a valid static entry must already exist.</li></ul> |
| **arp-timeout** (*auto \| integer*; Default: **auto**) | Sets how long the ARP record is kept in the ARP table after no packets are received from IP. Value `auto` equals the value of `arp-timeout` in `/ip/settings/`, default is 30s. |
| **comment** (*string*; Default: ) | Short description of the interface. |
| **disabled** (*yes \| no*; Default: **no**) | Changes whether the interface is disabled. |
| **interface** (*name*; Default: ) | The name of the underlying interface on which the MACVLAN will operate. MACVLAN interfaces can be created on any interface that has a MAC address. <br/><br/><strong>Warning:</strong><ul><li>Adding a VLAN interface on top of a MACVLAN interface is not supported.</li><li>Adding MACVLAN on an interface which is already bridged or bonded is not supported.</li></ul> |
| **loop-protect** (*on \| off \| default*; Default: **default**) | Enables or disables loop protect on the interface, the **default** works as turned off. |
| **loop-protect-disable-time** (*time interval \| 0*; Default: **5m**) | Sets how long the selected interface is disabled when a loop is detected. **0** - forever. |
| **loop-protect-send-interval** (*time interval*; Default: **5s**) | Sets how often loop protect packets are sent on the selected interface. |
| **mac-address** (*MAC*; Default: ) | Static MAC address of the interface. A randomly generated MAC address will be assigned when not specified. |
| **mode** (*private \| bridge*; Default: **bridge**) | Sets MACVLAN interface mode: <br/><ul><li><span className="ros-icon-success"><code>private</code></span> - does not allow communication between MACVLAN instances on the same parent <strong>interface</strong>.</li><li><span className="ros-icon-success"><code>bridge</code></span> - allows communication between MACVLAN instances on the same parent <strong>interface</strong>.</li></ul> |
| **mtu** (*integer*; Default: **1500**) | Sets Layer 3 Maximum Transmission Unit. For the MACVLAN interface, it cannot be higher than the parent **interface**. |
| **name** (*string*; Default: ) | Interface name. |
