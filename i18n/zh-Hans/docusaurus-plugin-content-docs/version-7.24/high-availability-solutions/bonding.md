---
title: "Bonding"
description: 'Bonding allows combining multiple ethernet interfaces into a single virtual link for higher bandwidth and failover, with MikroTik RouterOS supporting various modes including LACP and hardware offloading for specific chips.'
tags:
  - 'bonding'
  - 'link-aggregation'
  - 'arp-monitoring'
source: https://manual.mikrotik.com/docs/7.24/high-availability-solutions/bonding
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T15:59:39.321Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

---

绑定（Bonding）是一种技术，可将多个类以太网接口聚合为一条虚拟链路，从而提高数据速率并提供故障转移。

:::warning
接口绑定不会创建具有更高链路速率的接口。接口绑定会创建一个虚拟接口，可在多个接口之间对流量进行负载均衡。详情请参阅 [LAG 接口与负载均衡](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#lag-interfaces-and-load-balancing) 页面。
:::

:::info
配备 Marvell Prestera 交换机以及 88E6393X、88E6191X、88E6190 交换芯片的 MikroTik 设备，支持在绑定接口上进行网桥硬件卸载。

仅 `802.3ad`（LACP）、`balance-xor`（静态 LAG）和 `active-backup` 绑定模式支持硬件卸载；其他绑定模式将占用 CPU 资源。

配备 Marvell Prestera 交换机的 MikroTik 设备始终使用 Layer2+Layer3+Layer4 作为发送哈希策略，而 88E6393X、88E6191X、88E6190 交换芯片则仅限于 Layer2 发送哈希。在使用硬件卸载时手动更改发送哈希策略将不起作用。

详情请参阅 [Marvell Prestera 交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)。
:::

## 快速设置指南 {#quick-setup-guide}

---

假设每台路由器（Router1 和 Router2）上都有两个以太网接口，并且希望在这两台路由器之间获得最大数据速率。为此，请按以下步骤操作：

1. 确保从属于 bonding 接口的接口上没有 IP 地址。
2. 在 Router1 上添加 bonding 接口并配置 IP 地址：

   ```ros
   /interface/bonding/add slaves=ether1,ether2 name=bond1
   /ip/address/add address=172.16.0.1/24 interface=bond1
   ```

3. 在 Router2 上执行相同操作：

   ```ros
   /interface/bonding/add slaves=ether1,ether2 name=bond1
   /ip/address/add address=172.16.0.2/24 interface=bond1
   ```

4. 从 Router1 测试链路：

   ```ros
   [admin@Router1] > ping 172.16.0.2
     SEQ HOST                                 SIZE TTL TIME  STATUS                   
       0 172.16.0.2                             56  64 0ms  
       1 172.16.0.2                             56  64 0ms  
       2 172.16.0.2                             56  64 0ms  
       sent=3 received=3 packet-loss=0% min-rtt=0ms avg-rtt=0ms max-rtt=0ms
   ```

:::warning
bonding 接口需要几秒钟才能与其对端建立连接。
:::

## 链路监控 {#link-monitoring}

---

必须启用一种可用的链路监控选项。在上面的示例中，如果其中一条 bonding 链路发生故障，bonding 驱动程序会继续通过故障链路发送数据包，从而导致网络性能下降。RouterOS bonding 目前支持两种监控从设备链路状态的方法：MII 监控和 ARP 监控。由于 bonding 驱动程序的限制，无法同时使用这两种方法。

### ARP 监控 {#arp-monitoring}

ARP 监控通过发送 ARP 查询，并以响应作为链路正常工作的依据，从而判断链路状态。系统不会校验 ARP 应答：从接口收到的任何数据包都会将该接口标记为活动状态。该方法可确保流量确实在链路上传输。

使用 balance-rr 或 balance-xor 模式时，所连接的交换机必须配置为在所有链路路径上均匀分发数据包。否则，来自目标的所有 ARP 应答都会在同一个从接口上收到，这可能导致其他绑定链路显示为故障。

通过配置三个属性可启用 ARP 监控：link-monitoring、arp-ip-targets 和 arp-interval。可指定多个 ARP 目标地址，这在高可用性部署中尤其有用。仅依赖单个目标会形成潜在故障点，而配置更多目标可提高 ARP 监控机制的可靠性。

在 Router1 上启用 ARP 监控：

```ros
/interface/bonding/set [find name=bond1] link-monitoring=arp arp-ip-targets=172.16.0.2
```

在 Router2 上：

```ros
/interface/bonding/set [find name=bond1] link-monitoring=arp arp-ip-targets=172.16.0.1
```

在 RouterOS 中，arp-interval 的值默认为 100ms，本示例中无需修改。要验证链路监控是否正常工作，请断开其中一条线缆链路。在 ARP 监控检测到链路故障之前，可能会观察到一些 ping 超时。

```text
[admin@MikroTik] > /ping 172.16.0.2
  SEQ HOST                                     SIZE TTL TIME  STATUS                                 
    0 172.16.0.2                                 56  64 0ms  
    1 172.16.0.2                                 56  64 0ms  
    2 172.16.0.2                                 56  64 0ms  
    3 172.16.0.2                                 56  64 0ms  
    4 172.16.0.2                                              timeout                                
    5 172.16.0.2                                 56  64 0ms  
    6 172.16.0.2                                 56  64 0ms  
    sent=7 received=6 packet-loss=14% min-rtt=0ms avg-rtt=0ms max-rtt=0ms
```

:::note
ARP 监控不要求在设备上配置 IP 地址——无论接口上设置的是什么 IP 地址，它都能正常工作。
:::

:::danger
当 ARP 监控处于活动状态时，即使在与 arp-ip-targets 地址相同的子网内的 VLAN 接口上配置了 IP 地址，bonding slave 也仍会发送不带 VLAN 标签的 ARP 请求。
:::

### MII 监控 {#mii-monitoring}

MII 监控仅监测本地接口的状态。MII Type 1 是一种由设备驱动程序判断链路处于 up 还是 down 的方法。如果设备驱动程序不支持该选项，链路将始终显示为 up。MII 监控的主要缺点是，即使链路被检测为 up，也无法确定链路是否真的能够传输数据包流量。通过设置 link-monitoring 和 mii-interval 参数来配置 MII 监控。

在 Router1 和 Router2 上启用 MII Type1 监控：

```ros
/interface/bonding/set [find name=bond1] link-monitoring=mii
```

将 mii-interval 保留为默认值（100ms）。与 ARP 链路监控相比，拔掉其中一根网线时，故障几乎会立即被检测到。

## 绑定模式 {#bonding-modes}

---

### 802.3ad

802.3ad 模式是一种 IEEE 标准，也称为 LACP（Link Aggregation Control Protocol）。它可自动配置聚合组，所需交换机配置极少。该标准还要求帧按顺序交付，因此连接不应出现数据包乱序。此外，聚合组中的所有设备必须以相同的速率和双工模式运行。

LACP 根据经过哈希的协议头信息，在活动端口之间均衡出站流量，并可从任意活动端口接收入站流量。哈希包括以太网源地址和目的地址、VLAN 标签（如可用）以及 IPv4/IPv6 源地址和目的地址。计算方法取决于 transmit-hash-policy 参数。不建议使用 ARP 链路监控，因为在 LACP 对端设备上使用发送哈希策略时，ARP 应答数据包可能仅到达一个从端口。这可能导致发送流量不均衡，因此推荐使用 MII 链路监控。

:::warning
第 3 层和第 4 层发送哈希模式与 LACP 不完全兼容。详情请参阅 https://www.kernel.org/doc/Documentation/networking/bonding.txt
:::

### balance-xor

此模式使用经过哈希的协议头在活动端口之间均衡出站流量，并接受来自任何活动端口的入站流量。该模式与 LACP 非常相似，只是未标准化。此模式可与所连接交换机上的静态链路聚合组（LAG）接口配置一起使用。

### balance-rr

设置此模式后，数据包会按顺序从第一个可用从接口发送到最后一个从接口。balance-rr 模式是唯一能够通过属于同一 TCP/IP 连接的多个接口发送数据包的绑定模式。使用多条发送链路和多条接收链路时，数据包经常会乱序到达，从而导致报文段重传。对于 UDP 等其他协议，如果客户端软件能够容忍乱序数据包，则不会成为问题。如果使用交换机将链路聚合在一起，则需要进行适当的交换机端口配置；但是，许多交换机不支持 balance-rr。[快速设置指南](#quick-setup-guide) 演示了 balance-rr 绑定模式的用法。可以看出，设置起来非常简单。balance-rr 还可用于绑定多条无线链路；但是，它要求所有绑定链路的带宽相等。如果一条绑定链路的带宽下降，则绑定接口的总带宽将等于最慢绑定链路的带宽。

### active-backup

此模式仅使用一个活动从接口发送数据包。仅当主从接口发生故障时，备用从接口才会变为活动状态。绑定接口的 MAC 地址会显示在活动端口上，以防止交换机混淆。Active-backup 是使用多台互连交换机的高可用性部署的最佳选择。

:::warning
当两台路由器设备直接连接时，ARP 监控无法正常工作。在此类设置中，必须使用 MII 监控，或者在路由器设备与其对端之间放置一台交换机。
:::

### broadcast

当端口配置为 broadcast 模式时，所有从端口都会向目的端发送相同的数据。该模式提供容错能力，但不提供负载均衡。

### balance-tlb

该模式按对端均衡出站流量。每条绑定链路都可运行于不同的速率和双工设置，并且与其他 bonding 模式不同，无需特定的交换机配置。该模式的局限在于仅支持 MII 链路监控（即使配置了 ARP 监控也会被忽略），且入站流量不会进行负载均衡。入站流量将使用指定为 “primary” 接口的链路。

#### 配置示例 {#configuration-example}

假设路由器有两条链路：**ether1** 的最大带宽为 10Mbps，**ether2** 的最大带宽为 5Mbps。第一条链路带宽更大，因此将其设为主链路：

```ros
/interface/bonding/add mode=balance-tlb slaves=ether1,ether2 primary=ether1
```

![](/img/b5887323292b3cec.webp)

交换机无需额外配置。上图说明了 balance-tlb 模式的工作原理。可以看到，路由器可以与连接到交换机的所有客户端通信，总带宽为两条链路之和（15Mbps）。但需注意，balance-tlb 不会对入站流量进行负载均衡。在本示例中，客户端与路由器通信的总带宽为主链路的带宽，在本配置中为 10Mbps。

### balance-alb

该模式与 balance-tlb 基本相同，但还会对入站 IPv4 流量进行负载均衡。接收负载均衡通过 ARP 协商实现。bonding 驱动程序会在本地生成的 ARP 消息发出时将其截获，并用 bond 中某个 slave 接口的唯一地址覆盖源硬件地址，从而使不同对端使用不同的硬件地址。仅支持 MII 链路监控（配置后 ARP 链路监控会被忽略）。该模式的另一个缺点是，需要设备驱动程序具备更改 MAC 地址的能力。该模式与 local-proxy-arp 设置不兼容。

![](/img/177dba8c86cfc7f2.webp)  
The image above illustrates how balance-alb mode works. Compared to balance-tlb mode, traffic from clients can also use the secondary link to communicate with the router.

## Bonding 监控 {#bonding-monitoring}

---

自 RouterOS 6.48 版本起，可以监控 bonding 接口和 bonding 端口。对于 `802.3ad` bonding 模式，还提供更详细的监控选项。

```text
/interface/bonding/monitor [find] 
                      mode: 802.3ad           active-backup
              active-ports: ether4            ether6
                            ether5            
            inactive-ports:                   ether7
            lacp-system-id: CC:2D:E0:11:22:33 
      lacp-system-priority: 65535             
    lacp-partner-system-id: B8:69:F4:44:55:66
```

| 属性 | 说明 |
| :-- | :-- |
| **mode** (*802.3ad \| active-backup \| balance-alb \| balance-rr \| balance-tlb \| balance-xor \| broadcast*) | 使用的 bonding 模式 |
| **active-ports** (*interface*) | 显示活动的 bonding 端口 |
| **inactive-ports**(*interface*) | 显示非活动的 bonding 端口（例如已禁用或备份的接口） |
| **lacp-system-id** (*MAC address*) | 显示本地 LACP 系统 ID |
| **lacp-system-priority** (*integer*) | 显示本地 LACP 优先级 |
| **lacp-partner-system-id** (*MAC address*) | 显示对端 LACP 系统 ID |

要监控单个 bonding 端口，请使用 `monitor-slaves` 命令。

```text
/interface/bonding/monitor-slaves bond1
Flags: A - active, P - partner 
 AP port=ether4 key=17 flags="A-GSCD--" partner-sys-id=D4:CA:6D:12:06:65 partner-sys-priority=65535 partner-key=9 partner-flags="A-GSCD--" 

 AP port=ether5 key=17 flags="A-GSCD--" partner-sys-id=D4:CA:6D:12:06:65 partner-sys-priority=65535 partner-key=9 partner-flags="A-GSCD--" 
```

| 属性 | 说明 |
| :-- | :-- |
| **port** (*interface*) | 使用的 bonding 端口 |
| **key** (*integer*) | 显示本地 LACP 聚合键。低 6 位根据单个端口的链路速率和双工模式自动分配。高 10 位可通过 `lacp-user-key` 设置手动指定（仅自 RouterOS v7.3 起可用）。 |
| **flags** (*string*) | 显示本地 LACP 标志：<br/> A - activity（链路处于活动状态，否则为被动） T - timeout（链路使用 1 秒短超时，否则使用 30 秒超时） G - aggregation（链路可聚合） S - synchronization（链路已同步） C - collecting（链路能够收集传入帧） D - distributing（链路能够分发传出帧） F - defaulted（链路正在使用默认的对端信息，表示尚未从对端收到 LACPDU） E - expired（链路处于过期状态） |
| **partner-sys-id** (*MAC address*) | 显示对端 LACP 系统 ID |
| **partner-sys-priority** (*integer*) | 显示对端 LACP 优先级 |
| **partner-key** (*integer*) | 显示对端 LACP 聚合键 |
| **partner-flags** (*string*) | 显示对端 LACP 标志 |

## 属性说明 {#property-description}

---

This section describes the available bonding settings.

| Property | Description |
| :-- | :-- |
| **arp** (*disabled \| enabled \| proxy-arp \| reply-only*; Default: **enabled**) | Address Resolution Protocol for the interface.<ul class="bullets"><li><code>disabled</code> - the interface will not use ARP</li><li><code>enabled</code> - the interface will use ARP</li><li><code>proxy-arp</code> - the interface will use the ARP proxy feature</li><li><code>reply-only</code> - the interface will only reply to requests originated from matching IP address/MAC address combinations which are entered as static entries in the <code>/ip/arp</code> table. No dynamic entries will be automatically stored in the <code>/ip/arp</code> table. Therefore for communications to be successful, a valid static entry must already exist.</li></ul> |
| **arp-interval** (*time*; Default: **00:00:00.100**) | Time in milliseconds defines how often to monitor ARP requests |
| **arp-ip-targets** (*IP address*; Default: ) | IP target address which will be monitored if link-monitoring is set to arp. You can specify multiple IP addresses, separated by a comma |
| **comment** (*string*; Default: ) | Short description of the interface |
| **disabled** (*yes \| no*; Default: **no**) | Changes whether the bonding interface is disabled |
| **down-delay** (*time*; Default: **00:00:00**) | If a link failure has been detected, the bonding interface is disabled for a down-delay time. The value should be a multiple of mii-interval, otherwise, it will be rounded down to the nearest value. This property only has an effect when `link-monitoring` is set to `mii`. |
| **forced-mac-address** (*MAC address*; Default: **none**) | By default, the bonding interface will use the MAC address of the first selected slave interface. This property allows to configure static MAC address for the bond interface (all zeros, broadcast or multicast addresses will not apply). RouterOS will automatically change the MAC address for slave interfaces and it will be visible in `/interface/ethernet` configuration export |
| **lacp-mode** (*active \| passive*; Default: **active**) | Specifies whether ports actively or passively participates in the LACP: <br/><ul><li><code>active</code> - ports actively initiate LACP communication, regardless of the partner's LACP mode (i.e, it "speaks" even if the partner is silent),</li><li><code>passive</code> - ports only respond to LACP messages and do not initiate them unless the partner is in active mode (i.e., it "listens" and responds only if spoken to).</li></ul> |
| **lacp-rate** (*1sec \| 30secs*; Default: **30secs**) | Link Aggregation Control Protocol rate specifies how often to exchange with LACPDUs between bonding peers. Used to determine whether a link is up or other changes have occurred in the network. LACP tries to adapt to these changes providing failover. |
| **lacp-user-key**(*integer: 0..1023*; Default: **0**) | Specifies the upper 10 bits of the port key. The lower 6 bits are automatically assigned based on individual port link speed and duplex. The setting is available only since RouterOS v7.3. |
| **link-monitoring** (*arp \| mii \| none*; Default: **mii**) | Method to use for monitoring the link (whether it is up or down)<ul class="bullets"><li><code>arp</code> - uses Address Resolution Protocol to determine whether the remote interface is reachable</li><li><code>mii</code> - uses Media Independent Interface to determine link status. Link status determination relies on the device driver.</li><li><code>none</code> - no method for link monitoring is used.</li></ul><br/><strong>Warning:</strong> Some bonding modes require specific link monitoring to work properly. <br/> |
| **min-links** (*integer: 0..4294967295*; Default: **0**) | How many active slave links needed for bonding to become active |
| **mii-interval** (*time*; Default: **00:00:00.100**) | How often to monitor the link for failures (the parameter used only if link-monitoring is mii) |
| **mlag-id** (*integer: 0..4294967295*; Default: ) | Changes MLAG ID for bonding interface. The same MLAG ID should be used on both peer devices to successfully create a single MLAG. See more details on [MLAG](/docs/high-availability-solutions/multi-chassis-link-aggregation-group). |
| **mode** (*802.3ad \| active-backup \| balance-alb \| balance-rr \| balance-tlb \| balance-xor \| broadcast*; Default: **balance-rr**) | Specifies one of the bonding policies<ul class="bullets"><li><code>802.3ad</code> - LACP, IEEE 802.3ad dynamic link aggregation. In this mode, the interfaces are aggregated in a group where each slave shares the same speed. It provides fault tolerance and load balancing. Slave selection for outgoing traffic is done according to the transmit-hash-policy.</li><li><code>active-backup</code> - provides link backup. Only one slave can be active at a time. Another slave only becomes active, if the first one fails.</li><li><code>balance-alb</code> - adaptive load balancing. The same as balance-tlb but received traffic is also balanced. The device driver should have support for changing its MAC address.</li><li><code>balance-rr</code> - round-robin load balancing. Slaves in a bonding interface will transmit and receive data in sequential order. It provides load balancing and fault tolerance.</li><li><code>balance-tlb</code> - Outgoing traffic is distributed according to the current load on each slave. Incoming traffic is not balanced and is received by the current slave. If receiving slave fails, then another slave takes the MAC address of the failed slave.</li><li><code>balance-xor</code> - static LAG, transmit based on the selected transmit-hash-policy. This mode provides load balancing and fault tolerance.</li><li><code>broadcast</code> - Broadcasts the same data on all interfaces at once. This provides fault tolerance but slows down traffic throughput on some slow machines.</li></ul><br/><strong>Important:</strong> MikroTik devices with Marvell Prestera switch and 88E6393X, 88E6191X, 88E6190 switch chips support bridge hardware offloading with bonding interfaces. <br/> Only <code>802.3ad</code> (LACP), <code>balance-xor</code> (static LAG) and <code>active-backup</code> bonding modes are hardware offloaded, other bonding modes will use the CPU's resources. <br/> |
| **mtu** (*integer*; Default: **1500**) | Maximum Transmit Unit in bytes. Must be smaller or equal to the smallest L2MTU value of a bonding slave. L2MTU of a bonding interface is determined by the lowest L2MTU value among its slave interfaces |
| **name** (*string*; Default: ) | Name of the bonding interface |
| **primary** (*string*; Default: **none**) | Controls the primary interface between active slave ports, works only for active-backup, balance-tlb and balance-alb modes. For active-backup mode, it controls which running interface is supposed to send and receive the traffic. For balance-tlb mode, it controls which running interface is supposed to receive all the traffic, but for balance-alb mode, it controls which interface is supposed to receive the unbalanced traffic (the non-IPv4 traffic). When none of the interfaces are selected as primary, device will automatically select the interface that is configured as the first one. |
| **slaves** (*string*; Default: **none**) | At least two ethernet-like interfaces separated by a comma, which will be used for bonding |
| **up-delay** (*time*; Default: **00:00:00**) | If a link has been brought up, the bonding interface is disabled for up-delay time and after this time it is enabled. The value should be a multiple of mii-interval, otherwise, it will be rounded down to the nearest value. This property only has an effect when `link-monitoring` is set to `mii`. |
| **transmit-hash-policy** (*encap-2-and-3 \| encap-3-and-4 \| layer-2 \| layer-2-and-3 \| layer-3-and-4*; Default: **layer-2**) | Selects the transmit hash policy to use for slave selection in balance-xor and 802.3ad modes <br/><ul class="bullets"><li><code>encap-2-and-3</code> - This policy works like the layer-2-and-3 method for distributing traffic, but uses a process to also analyze the encapsulated packet headers. If an encapsulation protocol (like tunneling) is used, it may select the inner headers instead of the outer ones. RouterOS can use this feature when tunnels like 6to4, GRE, GRE6, IPIP, IPIP6, PPPoE, or PPTP are run over a bonding interface.</li><li><code>encap-3-and-4</code> - This policy works like the layer-3-and-4 method for distributing traffic, but uses a process to also analyze the encapsulated packet headers. If an encapsulation protocol (like tunneling) is used, it may select the inner headers instead of the outer ones. RouterOS can use this feature when tunnels like 6to4, GRE, GRE6, IPIP, IPIP6, PPPoE, or PPTP are run over a bonding interface.</li><li><code>layer-2</code> - Uses XOR of hardware MAC addresses to generate the hash. This algorithm will place all traffic to a particular network peer on the same slave. This algorithm is 802.3ad compliant.</li><li><code>layer-2-and-3</code> - This policy uses a combination of layer2 and layer3 protocol information to generate the hash. Uses XOR of hardware MAC addresses and IP addresses to generate the hash. This algorithm will place all traffic to a particular network peer on the same slave. For non-IP traffic, the formula is the same as for the layer2 transmit hash policy. This policy is intended to provide a more balanced distribution of traffic than layer2 alone, especially in environments where a layer3 gateway device is required to reach most destinations. This algorithm is 802.3ad compliant.</li><li><code>layer-3-and-4</code> - This policy uses upper layer protocol information, when available, to generate the hash. This allows for traffic to a particular network peer to span multiple slaves, although a single connection will not span multiple slaves. For fragmented TCP or UDP packets and all other IP protocol traffic, the source and destination port information is omitted. For non-IP traffic, the formula is the same as for the layer2 transmit hash policy. This algorithm is not fully 802.3ad compliant.</li></ul><br/><strong>Important:</strong> MikroTik devices with Marvell Prestera switch will always use Layer2+Layer3+Layer4 for a transmit hash policy, while 88E6393X, 88E6191X, 88E6190 switch chips are limited to Layer2 transmit hash. Changing the transmit hash policy manually while HW offloading is used will have no effect. <br/> |

## See also

- [Configuration example - VLANs with bonds](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#configuration-example---vlans-with-bonds)
