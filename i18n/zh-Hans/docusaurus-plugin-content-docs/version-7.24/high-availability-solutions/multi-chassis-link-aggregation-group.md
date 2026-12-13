---
title: "多机箱链路聚合组"
description: "在 RouterOS 中，MLAG 通过在两台设备上配置 LACP 绑定来实现物理冗余，使客户端感知为单一连接，同时确保故障切换。它使用 ICCP 进行对等通信，支持 STP 协议，并需要在专用端口上谨慎配置 VLAN。对于大型网络，MLAG 会占用大量 CPU，并且与 L3 卸载或 MVRP 的兼容性有限。"
tags:
  - 'mlag'
  - 'bridge-configuration'
  - 'stp'
source: https://manual.mikrotik.com/docs/7.24/high-availability-solutions/multi-chassis-link-aggregation-group
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "多机箱链路聚合组"
translated_at: "2026-12-13T15:59:39.321Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 简介 {#introduction}

RouterOS 中的 MLAG（Multi-chassis Link Aggregation Group，多机箱链路聚合组）实现允许在两台独立设备上配置 LACP 聚合，而客户端设备仍认为自己连接的是同一台机器。这样在交换机发生故障时可提供物理冗余。

两个对等端建立 MLAG 接口，并使用 ICCP（Inter Chassis Control Protocol，机箱间控制协议）通过 `mlag-peer-port` 更新网桥主机表。RouterOS 的 ICCP 不需要 IP 配置；它发送未打标签的二层数据包，EtherType 为 0x88B5，目的 MAC 地址为 01:80:C2:00:00:0E。ICCP 数据包属于链路本地（link-local），即它们总是由 MLAG 设备自身接收和处理，绝不会转发到网络的其他部分。每台 MLAG 设备上的 peer 端口必须相互直连。另外建议将 peer 端口使用的未打标签 VLAN 与网络的其他部分隔离：可以分配一个专用的未打标签 VLAN（使用 `pvid`），也可以将 peer 端口设置为仅允许带 VLAN 标签的帧（使用 `frame-types=admit-only-vlan-tagged`）。peer 端口可以配置为单个以太网接口，也可以配置为聚合接口。不过建议使用聚合接口，因为这样有助于避免单个接口故障影响连通性，尤其是在两个 MLAG 节点都仍在正常运行的情况下。

当 mlag-peer-port 运行且 ICCP 建立后，就会进行主设备选举并选定 system-id。优先级最低的对等端将作为主设备。如果优先级相同，则网桥 MAC 地址最低的对等端成为主设备。该 system-id 用于 STP BPDU 的网桥标识符和 LACP 系统 ID。MLAG 支持 STP、RSTP 或 MSTP 协议。在两个节点上双连接的网桥端口上，使用相同的 STP 优先级和相同的 STP 配置。当 MLAG 网桥被选举为 STP 根桥时，在网桥监控下两台设备都会显示为根网桥。

:::info
从 **RouterOS 7.22 版**开始，MLAG 改为按网桥接口配置，而不再使用专用的 MLAG 子菜单。由于这一变化，任何 RouterOS 设备（包括虚拟 CHR 实例）都可以用作 MLAG 节点。

硬件卸载的 MLAG 仅在[支持 Marvell Prestera 交换芯片的 MikroTik 设备](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)上可用。其他所有设备仅支持软件实现的 MLAG。

配置语法和监控属性有哪些变化？

| RouterOS 7.22+（新）                    | RouterOS 7.21-（旧）                         |
|:--|:--|
| 配置菜单：`/interface/bridge` | 配置菜单：`/interface/bridge/mlag` |
| `mlag-heartbeat`                        | `heartbeat`                                  |
| `mlag-peer-port`                        | `peer-port`                                  |
| `mlag-priority`                         | `priority`                                   |
| `mlag-state`                            | `status`                                     |
| `mlag-active-role`                      | `active-role`                                |
| `bridge-id`                             | `system-id`                                  |

换句话说，就是增加了 mlag- 前缀，现在整个 MLAG 配置和监控都在普通网桥树下完成。

升级到 RouterOS 7.22（或任何更高版本）会自动将旧的 MLAG 配置转换为新格式，无需手动更改。  
降级到低于 7.22 的版本会清除 MLAG 配置，因为旧版固件无法识别新语法。建议：在降级之前备份当前配置，或导出 MLAG 设置，以便在降级后重新应用。
:::

:::info
MLAG 与 [L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading) 不兼容。使用 MLAG 时，必须禁用 L3 硬件卸载。

MLAG 与 [Multiple VLAN Registration protocol (MVRP)](/docs/bridging-and-switching#mvrp) 不兼容。双连接 bond 上已注册的 VLAN 不会同步到另一个 MLAG 节点。
:::

:::danger
在主机和 VLAN 数量众多的网络中，MLAG 主机同步可能会大量占用 CPU 和内存。对于配备单核 **MIPSBE CPU** 的交换机（例如 CRS326-24S+2Q+RM、CRS354-48P-4S+2Q+RM、CRS518-16XS-2XQ-RM），建议仅在最多 1,000 台主机的网络中使用 MLAG。

在主机数量更多的网络中，这些交换机上的 MLAG 可能导致意外行为。
:::

![](/img/7dac383ebfcf0a67.webp)

### 数据包转发与负载均衡 {#packet-forwarding-and-load-balancing}

BUM（广播、未知单播、组播）数据包转发分两个阶段进行。

#### 阶段 1 - 本地转发 {#stage-1---local-forwarding}

当节点收到 BUM 流量时，它会在本地将数据包泛洪到同一 VLAN 的所有成员端口 - 这与传统（非 MLAG）环境中的行为相同。此外，它还会通过 peer-port 将流量转发到另一个 MLAG 节点。

:::info
仅当 peer-port 也是该 VLAN 的成员时，才会通过 peer-port 进行转发。因此，文档强调应将 peer-port 包含在跨两个 MLAG 节点的所有 VLAN 中。
:::

#### 阶段 2 - 由对端远程转发 {#stage-2---remote-forwarding-by-peer}

当对端节点通过 peer-port 收到 BUM 流量时，会将该流量泛洪到属于同一 VLAN 的所有常规网桥端口。这些端口未指定 `mlag-id`（即独立的以太网或 bond 接口）。对于 `mlag-id` bond 接口，对端节点会根据链路状态做出决定：

- 如果两条链路（本地和远端）均处于活动状态，则不会将流量泛洪到自身的 MLAG bond 端口——这样可以避免发送重复数据包，因为第一个节点已处理该流量。
- 如果远端对等节点的链路处于非活动状态，而本地链路处于活动状态，则对端节点会将流量泛洪到 MLAG bond，以确保送达。

单播流量的行为类似，但在比较常规 LAG 与 MLAG 时有一个关键区别。在常规 LAG 设置中，发出的数据包会根据发送哈希策略在所有活动链路上进行负载均衡。在两条链路均处于活动状态的 MLAG 设置中，流量不会在两台交换机之间的 peer-port 上进行负载均衡。相反，流量仅通过 MLAG 的本地成员链路转发——始终走最短路径。仅当本地 MLAG 链路发生故障时才使用 peer-port。在这种情况下，流量会通过 peer-port 转发到另一节点以到达目的地。发生这种情况时，主机表还会更新在 MLAG bond 上学习到的 MAC 地址表项，以指示目的地现在可通过 peer-port 到达。在 MLAG bond 由 2 + 2 条活动链路（每个节点 2 条链路）组成的设置中，发送哈希仅在两条本地链路之间执行，而不是在全部四条链路之间执行。当 MLAG 对用于多个双连接 bond，且传入流量已分布在两个对上时，可实现负载均衡。

## 快速设置 {#quick-setup}

在本示例中，CRS317 和 CRS309 设备用作 MLAG 对等节点，任何具有两个 SFP+ 接口的设备都可以用作 LACP 客户端。SFP+1 接口在两个对等节点上都用于创建 `mlag-peer-port`，并且用于 ICCP，请参见下方的网络示意图。

![](/img/19c0854c81bd23fd.webp)Configure bonding interfaces for MLAG on **Peer1** and **Peer2** devices, use a matching `mlag-id` setting on both peer devices, and set the 1-second LACPDU transmission rate:

```ros
# Peer1
/interface/bonding
add mlag-id=10 mode=802.3ad name=client-bond slaves=sfp-sfpplus2 lacp-rate=1sec

# Peer2
/interface/bonding
add mlag-id=10 mode=802.3ad name=client-bond slaves=sfp-sfpplus2 lacp-rate=1sec
```

在启用 `vlan-filtering` 的情况下配置网桥接口。指定 `mlag-peer-port` 以启用 MLAG。要控制哪台设备成为主 MLAG 节点，请在首选设备上设置更低的 `mlag-priority` 值。在本示例中，我们希望 Peer1 成为主节点，因此将其设置为 `priority=50`。Peer2 保持默认优先级 128，从而成为次节点。

在本示例中，我们希望两个 MLAG 节点都充当根网桥，因此使用 `priority=0x1000` 分配更优（更低）的网桥优先级。请确保两个 MLAG 节点使用相同的优先级值。

此外，还可以在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，以禁用默认的未标记 VLAN 1（`pvid=1`）。

```routeros
# Peer1
/interface/bridge
add name=bridge1 vlan-filtering=yes mlag-peer-port=sfp-sfpplus1 mlag-priority=50 priority=0x1000 frame-types=admit-only-vlan-tagged

# Peer2
/interface/bridge
add name=bridge1 vlan-filtering=yes mlag-peer-port=sfp-sfpplus1 priority=0x1000 frame-types=admit-only-vlan-tagged
```

接下来，将所需的接口添加到网桥。在本示例中，只需添加对等端口（sfp-sfpplus1）和 client-bond 接口。

对于对端端口，将其配置为仅接受带 VLAN 标签的流量（`frame-types=admit-only-vlan-tagged`），从而禁用默认的未标记 VLAN 1（`pvid=1`）。

对于 client-bond 接口，需要让未标记流量归属于 VLAN 10，因此在该接口上设置 `pvid=10`。

```ros
# Peer1
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus1 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=client-bond pvid=10

# Peer2
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus1 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=client-bond pvid=10
```

:::danger
MLAG 支持 STP、RSTP 或 MSTP 协议。在两个节点上双连接的网桥端口上，请使用相同的 STP 优先级和相同的 STP 配置（例如 path-cost、priority、edge）。
:::

:::info
如果双连接 bond 接口未连接到任何其他 RSTP/MSTP 网桥或交换机，可以在两个 MLAG 节点的该接口上设置 `edge=yes`。

该设置可使 bond 端口快速进入转发状态，有助于在 MLAG 一侧重新可用时减少数据包丢失。
:::

在本示例中，client-bond 接口使用 VLAN 10 承载未标记流量（通过 `pvid=10` 设置），同时还需要允许带标记的 VLAN 20。为确保两个 VLAN 的流量都能在 MLAG 设备之间传输，需要在两个 MLAG 节点上将 peer 端口添加为 VLAN 10 和 VLAN 20 的带标记成员。务必将 peer 端口包含在其他网桥端口所使用的所有 VLAN 中，包括未标记和带标记的 VLAN。以下是两个对等设备的配置命令：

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
    current-mac-address: B8:69:F4:1B:B0:7C       
              bridge-id: 0x1000.B8:69:F4:1B:B0:7C
            root-bridge: yes                     
         root-bridge-id: 0x1000.B8:69:F4:1B:B0:7C
         root-path-cost: 0                       
              root-port: none                    
             port-count: 2                       
  designated-port-count: 2                       
           fast-forward: no                      
             mlag-state: connected               
       mlag-active-role: primary  

# Peer2
[admin@Peer2] > /interface/bridge/monitor [find name=bridge1]
                  state: enabled                 
    current-mac-address: B8:69:F4:1B:B0:7C       
              bridge-id: 0x1000.B8:69:F4:1B:B0:7C
            root-bridge: yes                     
         root-bridge-id: 0x1000.B8:69:F4:1B:B0:7C
         root-path-cost: 0                       
              root-port: none                    
             port-count: 2                       
  designated-port-count: 1                       
           fast-forward: no                      
             mlag-state: connected               
       mlag-active-role: secondary    

# Client
[admin@Client] > /interface/bonding/monitor bond1 
                    mode: 802.3ad
            active-ports: sfp-sfpplus1,sfp-sfpplus2
          inactive-ports: 
          lacp-system-id: 74:4D:28:7B:7F:96
    lacp-system-priority: 65535
  lacp-partner-system-id: B8:69:F4:1B:B0:7C

```

如果 **客户端**设备运行 RouterOS，以下是创建常规 [LACP bonding](/docs/high-availability-solutions/bonding#8023ad) 的配置命令。为加快 LACP 链路建立，请使用 1 秒的 LACPDU 发送速率：

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=sfp-sfpplus1,sfp-sfpplus2 lacp-rate=1sec 
```

## MLAG 设置与监控 {#mlag-settings-and-monitoring}

本节介绍可用的 MLAG 设置与监控选项。

**子菜单：** `/interface/bridge`

| **mlag-heartbeat**（*time: 1s..10s \| none*；默认值：**00:00:05**） | 该设置控制发送心跳消息以检查对端之间连接的频率。如果连续三个间隔未收到心跳消息，对端会记录一条警告，提示可能存在通信问题。如果设置为 `none`，则完全不发送心跳消息。 |
| **mlag-peer-port**（*interface \| bond*；默认值：**none**） | 用作对等端口的接口。两台对端设备通过这些对等端口进行跨机箱通信，以建立 MLAG 并更新主机表。 <br/> 对等端口可配置为单个以太网接口或 bonding 接口。不过，建议使用 bonding 接口，因为这有助于避免单个接口故障影响连通性，尤其是在两个 MLAG 节点仍正常运行的情况下。 <br/> 建议将对等端口使用的未标记 VLAN 与网络其余部分隔离：可以为其分配专用的未标记 VLAN（使用 <code>pvid</code>），也可以将对等端口设置为仅允许带 VLAN 标签的帧（使用 <code>frame-types=admit-only-vlan-tagged</code>）。 <br/> 网桥从端口使用的所有 VLAN 也必须在 peer-port 上配置为带标签的 VLAN（在 <code>/interface/bridge/vlan</code> 表中），以便 peer-port 成为这些 VLAN 的成员并能够转发数据。 |
| **mlag-priority**（*integer: 0..128*；默认值：**128**） | 该设置更改选择主 MLAG 节点时的优先级。数值越小，优先级越高。如果两个 MLAG 节点的优先级相同，则网桥 MAC 地址最低的节点将成为主设备。 |

使用 `/interface/bridge/monitor` 命令查看当前 MLAG 状态和活动角色。

```ros
 [admin@Peer1] > /interface/bridge/monitor [find name=bridge1]
                  state: enabled                 
    current-mac-address: B8:69:F4:1B:B0:7C       
              bridge-id: 0x1000.B8:69:F4:1B:B0:7C
            root-bridge: yes                     
         root-bridge-id: 0x1000.B8:69:F4:1B:B0:7C
         root-path-cost: 0                       
              root-port: none                    
             port-count: 2                       
  designated-port-count: 2                       
           fast-forward: no                      
             mlag-state: connected               
       mlag-active-role: primary   
```

| 属性 | 说明 |
| :-- | :-- |
| **mlag-state**（*connected \| connecting \| disabled*） | MLAG 状态。 |
| **mlag-active-role**（*primary \| secondary*） | `priority` 最低的对端将充当主设备。如果优先级相同，则网桥 MAC 地址最低的对端将成为主设备。主设备的 `system-id` 用于发送 (R/M)STP BPDU 网桥标识符和 LACP 系统 ID。 |

**子菜单：** `/interface/bonding`

| 属性 | 说明 |
| :-- | :-- |
| **mlag-id** (*integer: 0..4294967295*; Default: ) | 更改 bonding 接口的 MLAG ID。两台对端设备应使用相同的 MLAG ID，才能为客户端设备成功创建一个 LAG。`mlag-peer-port` 不应配置该 MLAG ID。 |

可以使用 `monitor` 和 `monitor-slaves` 命令监控 LACP bonding 接口和 bonding 从端口。详情请参阅 [Bonding monitoring](/docs/high-availability-solutions/bonding#bonding-monitoring)。
