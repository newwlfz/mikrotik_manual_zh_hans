---
sidebar_key: "high-availability-solutions/bonding"
sidebar_position: 1
title: "绑定"
description: "RouterOS 中的 Bonding：将多个类以太网接口合并为一个链路，以获得更高容量和故障切换能力；使用 MII 或 ARP 监控链路，选择模式（LACP、balance-xor、balance-rr、active-backup 等）并检查状态。"
tags:
  - 'bonding'
  - 'link-aggregation'
  - 'arp-monitoring'
source: https://manual.mikrotik.com/docs/high-availability-solutions/bonding
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "绑定"
---

bonding 将多个类以太网接口合并为一个虚拟接口。流量会分散到各条链路上，当某条链路发生故障时，其余链路会承载流量。

:::warning
bonding 接口本身并不具有更高的链路速率。它会将流量均衡到各条链路上，因此在大多数模式下，单个连接的速度不会超过单条链路。详情请参阅 [LAG 接口和负载均衡](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)。
:::

## 在两台路由器之间绑定两条链路 {#join-two-links-between-two-routers}

bond 中的接口不能拥有自己的 IP 地址。添加一个 bonding 接口，将这两个接口作为 `slaves`，并在该接口上添加一个地址。在 Router1 上：

```ros
/interface/bonding/add name=bond1 slaves=ether1,ether2
/ip/address/add address=172.16.0.1/24 interface=bond1
```

在 Router2 上：

```ros
/interface/bonding/add name=bond1 slaves=ether1,ether2
/ip/address/add address=172.16.0.2/24 interface=bond1
```

网桥需要几秒钟才能开始转发流量。随后在 Router1 上使用 `/ping 172.16.0.2` 测试。`/interface/bonding/monitor bond1` 会显示模式，以及 `active-ports` 和 `inactive-ports` 中的链路。

如果未指定 `mode`，bond 将使用 `balance-rr`。要连接到支持 LACP 的交换机，请使用 `mode=802.3ad`。

## 监控链路 {#monitor-the-links}

bond 必须知道链路何时发生故障，否则它会继续向故障链路上发送数据包，导致数据包丢失。共有两种检查方式，bond 使用其中一种（`link-monitoring=none` 会关闭这两种检查）。

### MII 监控 {#mii-monitoring}

`link-monitoring=mii` 是默认值。它检查本地接口的状态：当接口没有链路时，bond 会停止使用该接口（`mii-interval`，默认为 100 ms）。

如果接口的驱动程序不报告链路状态，链路就会一直显示为 up。MII 监控发现的故障几乎会立即被发现，比 ARP 监控更快。

MII 监控无法判断链路是否真正传输流量。如果链路保持 up 而路径中断，例如经过媒体转换器、交换机或隧道，MII 监控不会发现该故障。

### ARP 监控 {#arp-monitoring}

`link-monitoring=arp` 通过每条链路向一个或多个地址发送 ARP 请求，并以应答作为链路正常工作的依据。它能发现 MII 监控发现不了的故障。在 Router1 上：

```ros
/interface/bonding/set [find name=bond1] link-monitoring=arp \
    arp-ip-targets=172.16.0.2
```

在 Router2 上：

```ros
/interface/bonding/set [find name=bond1] link-monitoring=arp \
    arp-ip-targets=172.16.0.1
```

链路故障时，在检查发现之前可能会丢失少量数据包。随后，故障链路会出现在 `/interface/bonding/monitor bond1` 的 `inactive-ports` 中。

- `arp-interval` 默认为 100 ms。
- 尽可能在 `arp-ip-targets` 中提供多个地址。若只有一个目标，该目标故障会看起来像所有链路都故障。
- 不校验应答内容：任何到达接口的数据包都会将该接口标记为活动状态。
- 通过交换机使用 `balance-rr` 或 `balance-xor` 时，交换机必须将数据包均匀分发到各链路上。如果所有 ARP 应答都从同一条链路到达，其他链路会看起来已故障。
- 即使设备上没有 IP 地址，ARP 监控也能工作。
- bond 的 ARP 请求不带 VLAN 标签，即使目标网络的地址位于 VLAN 接口上也是如此。

## 绑定模式 {#bonding-modes}

### 802.3ad

IEEE 802.3ad 是链路聚合的标准，也称为 LACP（Link Aggregation Control Protocol）。两台设备会自动就组内的链路达成一致，因此交换机几乎不需要配置。该标准要求帧按顺序到达，因此连接不会出现数据包乱序。组内所有链路必须具有相同的速率和双工模式。

```ros
/interface/bonding/add name=bond1 slaves=ether1,ether2 mode=802.3ad
```

另一端的设备（通常是交换机）必须在相同链路上运行 LACP。使用 `monitor` 检查绑定：当 LACP 正常工作时，所有端口都位于 `active-ports` 中，且 `lacp-partner-system-id` 显示对端设备。如果另一端未运行 LACP，则没有 `lacp-partner-system-id`，只有一个端口处于活动状态，链路可能会丢失流量。

- LACP 通过对数据包头部进行哈希，在活动端口之间均衡出站流量，并在任一活动端口上接收入站流量。`transmit-hash-policy` 选择哈希所包含的字段：Ethernet 地址、VLAN 标记，以及使用三层策略时的 IP 地址。
- 不要将 ARP 监控与 LACP 一起使用：由于对端设备自身的哈希，它可能通过一个端口发送所有 ARP 应答。
- `lacp-rate=1sec` 让设备每秒交换一次 LACP 数据包，而不是每 30 秒一次。
- `lacp-strict=yes` 使 `min-links` 只计入处于活动聚合器 collecting 和 distributing 状态的从属端口，因此对于未运行 LACP 的对端，绑定不会报告为运行中。请将其与 `min-links` 一起使用。
- 当绑定作为网桥端口时，绑定处于 down 状态的时长很重要。在默认的 `lacp-strict=no` 且 `min-links` 为 1 的情况下，只要有一个从属端口的链路 up，绑定就会报告为运行中，而此时 LACP 尚未协商，因此网桥端口可能在对端的 LACP 和 BPDU 状态就绪之前就转发。`lacp-strict=yes` 会使绑定保持 down，直到有 `min-links` 个从属端口完成协商。
- `layer-3-and-4` 哈希策略与 LACP 并非完全兼容：请参阅 [Linux bonding 文档](https://www.kernel.org/doc/Documentation/networking/bonding.txt)。

### balance-xor

此模式通过对数据包头部进行哈希，在活动端口之间均衡出站流量，并在任一活动端口上接收入站流量。它类似于不带协议的 LACP。请在交换机上配合静态链路聚合组（LAG）使用。

### balance-rr

数据包依次通过每条链路，从第一条到最后一条。这是唯一能将单个连接的数据包通过多条链路发送的模式。当两侧都有多条链路时，数据包经常乱序到达，随后 TCP 会重新发送分段。对于 UDP 等其他协议，如果应用程序接受乱序到达的数据包，则不成问题。该模式可聚合多条无线链路，但各链路需要相等的带宽：若其中一条链路较慢，则 bond 的每条链路带宽都等于最慢链路的带宽。如果由交换机连接这些链路，其端口需要相匹配的配置，而且许多交换机不支持该模式。

### active-backup

只有一条链路进行发送和接收。活动链路故障时，另一条链路接管。`primary` 用于选择链路正常工作时使用的链路：

```ros
/interface/bonding/add name=bond1 slaves=ether1,ether2 \
    mode=active-backup primary=ether1
```

bond 的 MAC 地址仅在活动端口上可见，因此交换机不会混淆。该模式是通过多台相互连接的交换机实现高可用性的最佳选择。

:::warning
当两台路由器直接连接时，ARP 监控在该模式下无法正常工作。请使用 MII 监控，或在路由器之间放置一台交换机。
:::

### broadcast

所有链路发送相同数据。这样可以提供容错，但不进行负载均衡。

### balance-tlb

此模式为每个对端均衡出站流量。各链路可以有不同的速率和双工设置，交换机无需配置。此模式下只有 MII 监控有效（ARP 监控被忽略），入站流量不做均衡：它使用 `primary` 链路。

在此示例中，`ether1` 可承载 10 Mbps，`ether2` 可承载 5 Mbps。第一条链路容量更大，因此它是主链路：

```ros
/interface/bonding/add mode=balance-tlb slaves=ether1,ether2 \
    primary=ether1
```

![A router connected to a switch with two links, with balance-tlb: outgoing traffic uses both links, incoming traffic uses the primary link](/img/b5887323292b3cec.webp)

路由器可以以两条链路的合计容量（15 Mbps）向交换机后面的客户端发送数据。客户端可以以主链路的容量（10 Mbps）向路由器发送数据。

### balance-alb

该模式类似于 `balance-tlb`，并且还会对入站 IPv4 流量进行负载均衡。它通过 ARP 实现这一点：bond 会修改路由器发出的 ARP 报文中的源 MAC 地址，使不同对端使用不同链路的 MAC 地址。只有 MII 监控有效（ARP 监控会被忽略）。接口的驱动程序必须能够修改 MAC 地址，并且该模式不能与 `local-proxy-arp` 一起使用。

![A router connected to a switch with two links, with balance-alb: outgoing and incoming traffic use both links](/img/177dba8c86cfc7f2.webp)

## 检查 bond 的状态 {#check-the-state-of-a-bond}

`monitor` 显示每个 bond 的活动端口和非活动端口。对于 `802.3ad`，它还会显示 LACP 系统 ID：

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

`monitor-slaves` 显示 bond 中每个端口的 LACP 状态：

```text
/interface/bonding/monitor-slaves bond1
Flags: A - active, P - partner 
 AP port=ether4 key=17 flags="A-GSCD--" partner-sys-id=D4:CA:6D:12:06:65 partner-sys-priority=65535 partner-key=9 partner-flags="A-GSCD--" 

 AP port=ether5 key=17 flags="A-GSCD--" partner-sys-id=D4:CA:6D:12:06:65 partner-sys-priority=65535 partner-key=9 partner-flags="A-GSCD--" 
```

## 硬件卸载 {#hardware-offloading}

配备 Marvell Prestera 交换芯片以及 88E6393X、88E6191X 和 88E6190 交换芯片的 MikroTik 设备支持绑定接口的网桥硬件卸载。

- 仅 `802.3ad`、`balance-xor` 和 `active-backup` 模式使用硬件卸载。其他模式使用 CPU。
- 配备 Marvell Prestera 交换芯片的设备始终使用第 2、3、4 层字段计算发送哈希。88E6393X、88E6191X 和 88E6190 芯片仅使用第 2 层。使用硬件卸载时，更改 `transmit-hash-policy` 不会生效。

请参阅 [Marvell Prestera 交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)，其中还包含结合使用 VLAN 和绑定接口的示例。

## 阅读更多 {#read-more}

- [`/interface/bonding`](/docs/high-availability-solutions/bonding)
- [Bonding Examples](/docs/high-availability-solutions/user-guides/bonding-examples)
- [Multi-chassis Link Aggregation Group](/docs/high-availability-solutions/multi-chassis-link-aggregation-group)
- [Layer 2 misconfiguration](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)
