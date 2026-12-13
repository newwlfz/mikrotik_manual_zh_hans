---
title: "Bonding（链路聚合）"
description: "绑定可将多个以太网接口组合为一条虚拟链路，以实现更高带宽和故障转移；MikroTik RouterOS 支持多种模式，包括 LACP，并支持针对特定芯片的硬件卸载。"
tags:
  - 'bonding'
  - 'link-aggregation'
  - 'arp-monitoring'
source: https://manual.mikrotik.com/docs/7.24/high-availability-solutions/bonding
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T17:29:37.943Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "Bonding（链路聚合）"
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

本节介绍可用的 bonding 设置。

| 属性 | 说明 |
| :-- | :-- |
| **arp**（*disabled \| enabled \| proxy-arp \| reply-only*；默认值：**enabled**） | 接口的地址解析协议（ARP）。<ul class="bullets"><li><code>disabled</code> - 接口不使用 ARP</li><li><code>enabled</code> - 接口使用 ARP</li><li><code>proxy-arp</code> - 接口使用 ARP 代理功能</li><li><code>reply-only</code> - 接口仅应答来自与 <code>/ip/arp</code> 表中静态条目相匹配的 IP 地址/MAC 地址组合的请求。不会在 <code>/ip/arp</code> 表中自动保存动态条目。因此，通信要成功，必须已存在有效的静态条目。</li></ul> |
| **arp-interval**（*time*；默认值：**00:00:00.100**） | 以毫秒为单位的时间，定义监控 ARP 请求的频率 |
| **arp-ip-targets**（*IP address*；默认值：） | 当 link-monitoring 设置为 arp 时要监控的目标 IP 地址。可指定多个 IP 地址，以逗号分隔 |
| **comment**（*string*；默认值：） | 接口的简短说明 |
| **disabled**（*yes \| no*；默认值：**no**） | 更改 bonding 接口是否被禁用 |
| **down-delay**（*time*；默认值：**00:00:00**） | 如果检测到链路故障，bonding 接口将在 down-delay 时间内保持禁用，之后重新启用。该值应为 mii-interval 的整数倍，否则会向下取整到最接近的值。仅当 `link-monitoring` 设置为 `mii` 时，该属性才生效。 |
| **forced-mac-address**（*MAC address*；默认值：**none**） | 默认情况下，bonding 接口使用第一个选定的 slave 接口的 MAC 地址。该属性允许为 bond 接口配置静态 MAC 地址（全零、广播或多播地址无效）。RouterOS 会自动更改 slave 接口的 MAC 地址，并可在 `/interface/ethernet` 配置导出中看到 |
| **lacp-mode**（*active \| passive*；默认值：**active**） | 指定端口是主动还是被动参与 LACP：<br/><ul><li><code>active</code> - 端口主动发起 LACP 通信，而不考虑对端的 LACP 模式（即，即使对端静默也会“发言”），</li><li><code>passive</code> - 端口仅响应 LACP 报文，除非对端处于 active 模式，否则不会主动发起（即，它“监听”，只有被呼叫时才响应）。</li></ul> |
| **lacp-rate**（*1sec \| 30secs*；默认值：**30secs**） | 链路聚合控制协议速率，指定 bonding 对等体之间交换 LACPDU 的频率。用于确定链路是否处于 up 状态或网络中是否发生了其他变化。LACP 会尝试适应这些变化以提供故障切换。 |
| **lacp-user-key**（*integer: 0..1023*；默认值：**0**） | 指定端口键的高 10 位。低 6 位根据各个端口的链路速率和双工模式自动分配。该设置仅从 RouterOS v7.3 起可用。 |
| **link-monitoring**（*arp \| mii \| none*；默认值：**mii**） | 用于监控链路（是否 up 或 down）的方法<ul class="bullets"><li><code>arp</code> - 使用地址解析协议确定远程接口是否可达</li><li><code>mii</code> - 使用媒体独立接口（MII）确定链路状态。链路状态的判定依赖设备驱动程序。</li><li><code>none</code> - 不使用任何链路监控方法。</li></ul><br/><strong>警告：</strong>某些 bonding 模式需要特定的链路监控才能正常工作。 <br/> |
| **min-links**（*integer: 0..4294967295*；默认值：**0**） | bonding 要变为活动状态所需的活跃 slave 链路数量 |
| **mii-interval**（*time*；默认值：**00:00:00.100**） | 监控链路故障的频率（仅当 link-monitoring 为 mii 时使用该参数） |
| **mlag-id**（*integer: 0..4294967295*；默认值：） | 更改 bonding 接口的 MLAG ID。两个对等设备上应使用相同的 MLAG ID，才能成功创建单个 MLAG。详情请参阅 [MLAG](/docs/high-availability-solutions/multi-chassis-link-aggregation-group)。 |
| **mode**（*802.3ad \| active-backup \| balance-alb \| balance-rr \| balance-tlb \| balance-xor \| broadcast*；默认值：**balance-rr**） | 指定 bonding 策略之一<ul class="bullets"><li><code>802.3ad</code> - LACP，IEEE 802.3ad 动态链路聚合。在该模式下，接口聚合为一个组，其中每个 slave 共享相同的速率。它提供容错和负载均衡。出站流量的 slave 选择依据 transmit-hash-policy 进行。</li><li><code>active-backup</code> - 提供链路备份。同一时刻只有一个 slave 处于活动状态。仅当第一个 slave 故障时，另一个 slave 才会变为活动状态。</li><li><code>balance-alb</code> - 自适应负载均衡。与 balance-tlb 相同，但接收流量也会均衡。设备驱动程序应支持更改其 MAC 地址。</li><li><code>balance-rr</code> - 轮询负载均衡。bonding 接口中的 slave 按顺序发送和接收数据。它提供负载均衡和容错。</li><li><code>balance-tlb</code> - 出站流量根据每个 slave 的当前负载进行分配。入站流量不做均衡，由当前 slave 接收。如果接收 slave 故障，则另一个 slave 接管故障 slave 的 MAC 地址。</li><li><code>balance-xor</code> - 静态 LAG，基于选定的 transmit-hash-policy 进行发送。该模式提供负载均衡和容错。</li><li><code>broadcast</code> - 在所有接口上同时广播相同的数据。这提供容错，但在某些较慢的机器上会降低流量吞吐量。</li></ul><br/><strong>重要：</strong>配备 Marvell Prestera 交换芯片以及 88E6393X、88E6191X、88E6190 交换芯片的 MikroTik 设备支持 bonding 接口的网桥硬件卸载。 <br/> 只有 <code>802.3ad</code>（LACP）、<code>balance-xor</code>（静态 LAG）和 <code>active-backup</code> bonding 模式支持硬件卸载，其他 bonding 模式将占用 CPU 资源。 <br/> |
| **mtu**（*integer*；默认值：**1500**） | 最大传输单元，以字节为单位。必须小于或等于 bonding slave 中最小的 L2MTU 值。bonding 接口的 L2MTU 由其 slave 接口中最低的 L2MTU 值决定 |
| **name**（*string*；默认值：） | bonding 接口的名称 |
| **primary**（*string*；默认值：**none**） | 在活动 slave 端口之间控制主接口，仅适用于 active-backup、balance-tlb 和 balance-alb 模式。对于 active-backup 模式，它控制由哪个运行中的接口发送和接收流量。对于 balance-tlb 模式，它控制由哪个运行中的接口接收所有流量；而对于 balance-alb 模式，它控制由哪个接口接收非均衡流量（非 IPv4 流量）。当未选择任何接口作为 primary 时，设备会自动选择配置为第一个的接口。 |
| **slaves**（*string*；默认值：**none**） | 至少两个以逗号分隔的类以太网接口，用于 bonding |
| **up-delay**（*time*；默认值：**00:00:00**） | 如果链路已 up，bonding 接口将在 up-delay 时间内保持禁用，该时间过后再启用。该值应为 mii-interval 的整数倍，否则会向下取整到最接近的值。仅当 `link-monitoring` 设置为 `mii` 时，该属性才生效。 |
| **transmit-hash-policy**（*encap-2-and-3 \| encap-3-and-4 \| layer-2 \| layer-2-and-3 \| layer-3-and-4*；默认值：**layer-2**） | 选择在 balance-xor 和 802.3ad 模式下用于 slave 选择的发送哈希策略 <br/><ul class="bullets"><li><code>encap-2-and-3</code> - 该策略的流量分配方式与 layer-2-and-3 方法类似，但还会通过一个过程分析封装后的数据包头。如果使用了封装协议（如隧道），它可能会选择内层头部而非外层头部。当 6to4、GRE、GRE6、IPIP、IPIP6、PPPoE 或 PPTP 等隧道运行在 bonding 接口之上时，RouterOS 可使用此功能。</li><li><code>encap-3-and-4</code> - 该策略的流量分配方式与 layer-3-and-4 方法类似，但还会通过一个过程分析封装后的数据包头。如果使用了封装协议（如隧道），它可能会选择内层头部而非外层头部。当 6to4、GRE、GRE6、IPIP、IPIP6、PPPoE 或 PPTP 等隧道运行在 bonding 接口之上时，RouterOS 可使用此功能。</li><li><code>layer-2</code> - 使用硬件 MAC 地址的 XOR 运算生成哈希。该算法会将发往特定网络对等的所有流量放在同一个 slave 上。该算法符合 802.3ad 标准。</li><li><code>layer-2-and-3</code> - 该策略结合 layer2 和 layer3 协议信息生成哈希。使用硬件 MAC 地址和 IP 地址的 XOR 运算生成哈希。该算法会将发往特定网络对等的所有流量放在同一个 slave 上。对于非 IP 流量，其计算公式与 layer2 发送哈希策略相同。该策略旨在提供比仅使用 layer2 更均衡的流量分布，尤其是在需要 layer3 网关设备才能到达大多数目的地的环境中。该算法符合 802.3ad 标准。</li><li><code>layer-3-and-4</code> - 该策略在可用时使用上层协议信息生成哈希。这允许发往特定网络对等的流量跨越多个 slave，尽管单个连接不会跨越多个 slave。对于分片的 TCP 或 UDP 数据包以及所有其他 IP 协议流量，将省略源端口和目的端口信息。对于非 IP 流量，其计算公式与 layer2 发送哈希策略相同。该算法不完全符合 802.3ad 标准。</li></ul><br/><strong>重要：</strong>配备 Marvell Prestera 交换芯片的 MikroTik 设备始终使用 Layer2+Layer3+Layer4 作为发送哈希策略，而 88E6393X、88E6191X、88E6190 交换芯片仅限使用 Layer2 发送哈希。在启用硬件卸载时手动更改发送哈希策略不会生效。 <br/> |

## 另请参阅 {#see-also}

- [Configuration example - VLANs with bonds](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#configuration-example---vlans-with-bonds)
