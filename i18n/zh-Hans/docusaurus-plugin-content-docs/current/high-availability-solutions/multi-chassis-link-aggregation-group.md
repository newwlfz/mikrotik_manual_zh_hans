---
sidebar_key: "high-availability-solutions/multi-chassis-link-aggregation-group"
sidebar_position: 3
title: "多机箱链路聚合组"
description: "RouterOS 中的 MLAG 通过在两台设备上配置 LACP bond 来实现物理冗余，使客户端只感知到一条连接，同时确保故障切换。它使用 ICCP 进行对等通信，支持 STP 协议，并且需要在专用端口上仔细配置 VLAN。对于大型网络，MLAG 会大量占用 CPU，且与 L3 hardware offloading 不兼容。"
tags:
  - 'mlag'
  - 'bridge-configuration'
  - 'stp'
source: https://manual.mikrotik.com/docs/high-availability-solutions/multi-chassis-link-aggregation-group
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "多机箱链路聚合组"
---

## 简介 {#introduction}

RouterOS 中的 MLAG（Multi-chassis Link Aggregation Group，多机箱链路聚合组）实现允许在两台独立设备上配置 LACP 聚合，而客户端设备仍认为自己连接的是同一台机器。这样在交换机发生故障时可提供物理冗余。

两个对等端建立 MLAG 接口，并使用 ICCP（Inter Chassis Control Protocol，机箱间控制协议）通过 `mlag-peer-port` 更新网桥主机表。RouterOS 的 ICCP 不需要 IP 配置；它发送未打标签的二层数据包，EtherType 为 0x88B5，目的 MAC 地址为 01:80:C2:00:00:0E。ICCP 数据包属于链路本地（link-local），即它们总是由 MLAG 设备自身接收和处理，绝不会转发到网络的其他部分。每台 MLAG 设备上的 peer 端口必须相互直连。另外建议将 peer 端口使用的未打标签 VLAN 与网络的其他部分隔离：可以分配一个专用的未打标签 VLAN（使用 `pvid`），也可以将 peer 端口设置为仅允许带 VLAN 标签的帧（使用 `frame-types=admit-only-vlan-tagged`）。peer 端口可以配置为单个以太网接口，也可以配置为聚合接口。不过建议使用聚合接口，因为这样有助于避免单个接口故障影响连通性，尤其是在两个 MLAG 节点都仍在正常运行的情况下。

当 `mlag-peer-port` 正在运行且 ICCP 已建立时，对等节点选举主设备。`mlag-priority` 较低的对等节点成为主设备。如果优先级相同，则网桥 MAC 地址较低的对等节点成为主设备。随后，两个对等节点在各自的 STP BPDU 中使用主设备的网桥标识符，并为其双连接 bond 使用主设备的 LACP system ID。更改 `mlag-priority` 会重启 MLAG 会话，对等节点会重新选举主设备。MLAG 支持 STP、RSTP 或 MSTP 协议。在两个节点的双连接网桥端口上使用相同的 STP 优先级和相同的 STP 配置。当 MLAG 网桥被选举为 STP 根时，在 bridge monitor 下两台设备都将显示为根网桥。

:::info
MLAG 按网桥接口进行配置。任何 RouterOS 设备（包括虚拟 CHR 实例）均可用作 MLAG 节点。

网桥硬件卸载的 MLAG 仅在[配备 Marvell Prestera 交换芯片的 MikroTik 设备](../bridging-and-switching/marvell-prestera-switch-chip-features.md)上可用。其他所有设备仅在软件中支持 MLAG。
:::

:::info
MLAG 与 [L3 硬件卸载](../bridging-and-switching/l3-hardware-offloading.md) 不兼容。使用 MLAG 时，必须在整个交换机上禁用 L3 硬件卸载（`/interface/ethernet/switch/set 0 l3-hw-offloading=no`）。仅在单个交换机端口上设置 `l3-hw-offloading=no` 是不够的。
:::

:::danger
在主机和 VLAN 数量众多的网络中，MLAG 主机同步可能会大量占用 CPU 和内存。对于配备单核 **MIPSBE CPU** 的交换机（例如 CRS326-24S+2Q+RM、CRS354-48P-4S+2Q+RM、CRS518-16XS-2XQ-RM），建议仅在最多 1,000 台主机的网络中使用 MLAG。

在主机数量更多的网络中，这些交换机上的 MLAG 可能导致意外行为。
:::

![Two MLAG peer switches connected with a peer port, and a client connected to both with one LACP bond](/img/5b5134db602c21b1.png)

### 数据包转发与负载均衡 {#packet-forwarding-and-load-balancing}

BUM（广播、未知单播、组播）数据包转发分两个阶段进行。

#### 阶段 1 - 本地转发 {#stage-1---local-forwarding}

当节点收到 BUM 流量时，会像传统（非 MLAG）设置中一样，在本地将数据包泛洪到同一 VLAN 的所有成员端口。此外，它还会通过 peer-port 将流量转发到另一个 MLAG 节点。

:::info
仅当 peer-port 也是该 VLAN 的成员时，才会通过 peer-port 进行转发。因此，文档强调应将 peer-port 包含在跨两个 MLAG 节点的所有 VLAN 中。
:::

#### 阶段 2 - 由对端远程转发 {#stage-2---remote-forwarding-by-peer}

当对等节点通过 peer-port 收到 BUM 流量时，会将该流量泛洪到同一 VLAN 的所有常规网桥端口。这些端口未指定 `mlag-id`（独立的 Ethernet 或 bond 接口）。对于 `mlag-id` bond 接口，对等节点根据链路状态做出决策：

- 如果两条链路（本地和远端）均处于活动状态，则不会将流量泛洪到自身的 MLAG bond 端口——这样可以避免发送重复数据包，因为第一个节点已处理该流量。
- 如果远端对等节点的链路处于非活动状态，而本地链路处于活动状态，则对端节点会将流量泛洪到 MLAG bond，以确保送达。

单播流量的行为类似，但与常规 LAG 相比有一个关键区别。在常规 LAG 设置中，出站数据包会根据发送哈希策略在所有活动链路上进行负载均衡。在两条链路均处于活动状态的 MLAG 设置中，流量不会在两台交换机之间的 peer-port 上进行负载均衡。相反，流量仅通过 MLAG 的本地成员链路转发，始终走最短路径。仅当本地 MLAG 链路发生故障时，才会使用 peer-port。在这种情况下，流量会通过 peer-port 转发到另一个节点以到达目的地。发生这种情况时，主机表还会更新在 MLAG bond 上学习到的 MAC 地址条目，以表明现在可以通过 peer-port 到达该目的地。在 MLAG bond 由 2 + 2 条活动链路（每个节点 2 条链路）组成的设置中，发送哈希仅在两条本地链路之间执行，而不是在全部四条链路之间执行。当 MLAG 对用于多个双连接 bond，且入站流量已经分布在两个对等节点上时，可以实现负载均衡。

## 快速设置 {#quick-setup}

在本示例中，CRS317 和 CRS309 设备用作 MLAG 对等节点，任何具有两个 SFP+ 接口的设备都可以用作 LACP 客户端。SFP+1 接口在两个对等节点上都用于创建 `mlag-peer-port`，并且用于 ICCP，请参见下方的网络示意图。

![Peer1 and Peer2 connected through sfp-sfpplus1, and a client connected to sfp-sfpplus2 of each peer](/img/bd07685ca17e6836.png)

在 **Peer1** 和 **Peer2** 设备上为 MLAG 配置 bonding 接口，在两台对等设备上使用相同的 `mlag-id` 设置，并将 LACPDU 传输速率设为 1 秒：

```ros
# Peer1
/interface/bonding
add mlag-id=10 mode=802.3ad name=client-bond slaves=sfp-sfpplus2 \
    lacp-rate=1sec

# Peer2
/interface/bonding
add mlag-id=10 mode=802.3ad name=client-bond slaves=sfp-sfpplus2 \
    lacp-rate=1sec
```

启用 `vlan-filtering` 配置网桥接口。指定 `mlag-peer-port` 以启用 MLAG。要控制哪台设备成为主 MLAG 节点，请在首选设备上设置较低的 `mlag-priority` 值。在本示例中，Peer1 是主节点，因此为其设置 `mlag-priority=50`。Peer2 保留默认的 `mlag-priority` 值 128，成为从节点。

在本示例中，两个 MLAG 节点都充当根网桥，因此都通过 `priority=0x1000` 获得更优（更低）的网桥优先级。确保两个 MLAG 节点使用相同的优先级值。

此外，还可以在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，以禁用默认的未标记 VLAN 1（`pvid=1`）。

```ros
# Peer1
/interface/bridge
add name=bridge1 vlan-filtering=yes mlag-peer-port=sfp-sfpplus1 \
    mlag-priority=50 priority=0x1000 frame-types=admit-only-vlan-tagged

# Peer2
/interface/bridge
add name=bridge1 vlan-filtering=yes mlag-peer-port=sfp-sfpplus1 \
    priority=0x1000 frame-types=admit-only-vlan-tagged
```

接下来，将所需的接口添加到网桥。在本示例中，只需添加对等端口（sfp-sfpplus1）和 client-bond 接口。

对等端口仅接受带 VLAN 标签的流量（`frame-types=admit-only-vlan-tagged`），这会禁用其上的默认无标签 VLAN 1（`pvid=1`）。

在客户端绑定接口上，无标签流量属于 VLAN 10（`pvid=10`）。

```ros
# Peer1
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus1 \
    frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=client-bond pvid=10

# Peer2
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus1 \
    frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=client-bond pvid=10
```

:::danger
MLAG 支持 STP、RSTP 或 MSTP 协议。在两端节点上双连接的网桥端口使用相同的 STP 优先级和相同的 STP 配置（例如 `path-cost`、`priority`、`edge`）。
:::

:::info
如果双连接 bond 接口未连接到任何其他 RSTP/MSTP 网桥或交换机，可以在两个 MLAG 节点的该接口上设置 `edge=yes`。

该设置可使 bond 端口快速进入转发状态，有助于在 MLAG 一侧重新可用时减少数据包丢失。
:::

在本示例中，client-bond 接口使用 VLAN 10 传输不带标签的流量（通过 `pvid=10` 设置），同时允许带标签的 VLAN 20。要允许这两个 VLAN 的流量在 MLAG 设备之间通过，请在两个 MLAG 节点上将对等端口添加为 VLAN 10 和 VLAN 20 的带标签成员。请务必将对等端口包含在其他网桥端口所使用的所有 VLAN 中，包括不带标签和带标签的 VLAN。两个对等设备的配置命令如下：

```ros
# Peer1
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1,client-bond vlan-ids=20

# Peer2
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1,client-bond vlan-ids=20
```

:::danger
用于网桥从端口的所有 VLAN 也必须在 peer-port 上配置为带标记 VLAN，这样 peer-port 才是这些 VLAN 的成员并能转发数据。
:::

最后，在 peer 设备上检查 MLAG 状态，并确认 Client LACP 的两个接口均处于活动状态。

```ros
# Peer1
[admin@Peer1] > /interface/bridge/monitor [find name=bridge1]
                  state: enabled                 
    current-mac-address: 64:D1:54:D8:DB:1C       
              bridge-id: 0x1000.64:D1:54:D8:DB:1C
            root-bridge: yes                     
         root-bridge-id: 0x1000.64:D1:54:D8:DB:1C
         root-path-cost: 0                       
              root-port: none                    
             port-count: 2                       
  designated-port-count: 2                       
       topology-changes: 1                       
   last-topology-change: 51s                     
                max-age: 20s                     
             hello-time: 2s                      
          forward-delay: 15s                     
           fast-forward: no                      
             mlag-state: connected               
       mlag-active-role: primary                 

# Peer2
[admin@Peer2] > /interface/bridge/monitor [find name=bridge1]
                  state: enabled                 
    current-mac-address: 64:D1:54:D8:DB:1C       
              bridge-id: 0x1000.64:D1:54:D8:DB:1C
            root-bridge: yes                     
         root-bridge-id: 0x1000.64:D1:54:D8:DB:1C
         root-path-cost: 0                       
              root-port: none                    
             port-count: 2                       
  designated-port-count: 2                       
       topology-changes: 5                       
   last-topology-change: 50s                     
                max-age: 20s                     
             hello-time: 2s                      
          forward-delay: 15s                     
           fast-forward: no                      
             mlag-state: connected               
       mlag-active-role: secondary               

# Client
[admin@Client] > /interface/bonding/monitor bond1
                    mode: 802.3ad          
            active-ports: sfp-sfpplus1     
                          sfp-sfpplus2     
          inactive-ports:                  
          lacp-system-id: CC:2D:E0:9E:9C:84
    lacp-system-priority: 65535            
  lacp-partner-system-id: 64:D1:54:D8:DB:1C
```

如果 **客户端**设备运行 RouterOS，以下是创建常规 [绑定](./bonding.md) 的配置命令。为加快 LACP 链路建立，请使用 1 秒的 LACPDU 发送速率：

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=sfp-sfpplus1,sfp-sfpplus2 \
    lacp-rate=1sec
```

## MLAG 设置与监控 {#mlag-settings-and-monitoring}

MLAG 相关的设置和监控选项有多个：来自 `interface/bridge` 菜单的 [`mlag-heartbeat`](../cli-reference/interface/bridge.md#mlag-heartbeat)、[`mlag-init-delay`](../cli-reference/interface/bridge.md#mlag-init-delay)、[`mlag-lacp-fallback`](../cli-reference/interface/bridge.md#mlag-lacp-fallback)、[`mlag-peer-port`](../cli-reference/interface/bridge.md#mlag-peer-port)、[`mlag-priority`](../cli-reference/interface/bridge.md#mlag-priority)，以及来自 `interface/bonding` 菜单的 [`mlag-id`](./bonding.md#mlag-id)。

默认情况下，MLAG 使用当选主节点的 ID 作为共享 ID：RSTP 使用其网桥 ID，双连接 bond 使用其 LACP 系统 ID。如果主节点重启，剩余从节点会保留共享的 MLAG 系统 ID，因此 LACP 对端无需重新协商 bond。将 [`mlag-lacp-fallback`](../cli-reference/interface/bridge.md#mlag-lacp-fallback) 设置为 `yes`，可让从节点将其 bond 恢复为自身的 LACP 系统 ID，从而使 LACP 对端重新协商 bond。主节点必须重新加入集群才能恢复共享系统 ID。同一设置还决定 MLAG 会话中断时从节点为 STP 使用哪个网桥 ID：设置为 `yes` 时使用自身网桥 ID，设置为 `no` 时使用共享网桥 ID。

在默认的 `mlag-lacp-fallback=no` 下，peer-link 故障会让主机继续向主节点发送流量，尽管该节点已无法通过 peer 访问网络的其余部分。`mlag-lacp-fallback=yes` 可避免这种情况，代价是 LACP 需要重新协商。

当节点加入或重新加入集群时，其双连接的 bond 从属接口不会加入 802.3ad bond，直到 MLAG 系统 ID 与对端同步。[`mlag-init-delay`](../cli-reference/interface/bridge.md#mlag-init-delay) 控制重启后从属接口保持排除状态的时长，从而避免 bond 以本地系统 ID 短暂激活。

使用 `/interface/bridge/monitor` 命令查看当前 MLAG 状态和活动角色。ICCP 建立后，`mlag-state` 字段显示 `connected`；对等端正在建立或重新建立连接时显示 `connecting`；配置的对等端口不可用时，显示错误（如 `peer port not running`）。

当对端即将重启、关机或升级时，会在其接口断开之前通过 ICCP 宣告这一情况。接收节点会立即结束 MLAG 会话，而不是等待 `mlag-heartbeat` 超时，并记录 `"bridge1" peer disconnected - reboot`。断电时无法发送该宣告：此时对端端口会断开，从而结束会话，并将 `mlag-state` 设置为 `peer port not running`。

```ros
[admin@Peer1] > /interface/bridge/monitor [find name=bridge1]
                  state: enabled                 
    current-mac-address: 64:D1:54:D8:DB:1C       
              bridge-id: 0x1000.64:D1:54:D8:DB:1C
            root-bridge: yes                     
         root-bridge-id: 0x1000.64:D1:54:D8:DB:1C
         root-path-cost: 0                       
              root-port: none                    
             port-count: 2                       
  designated-port-count: 2                       
       topology-changes: 1                       
   last-topology-change: 51s                     
                max-age: 20s                     
             hello-time: 2s                      
          forward-delay: 15s                     
           fast-forward: no                      
             mlag-state: connected               
       mlag-active-role: primary                 
```

可以使用 `monitor` 和 `monitor-slaves` 命令监控 LACP bonding 接口和 bonding 从端口。详情请参阅 [绑定](./bonding.md)。
