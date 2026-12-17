---
sidebar_key: "bridging-and-switching/marvell-prestera-switch-chip-features"
sidebar_position: 1
title: "Marvell Prestera switch chip features"
description: 'MikroTik devices with Marvell Prestera switch chip offer high-performance Layer 2 and Layer 3 features including advanced forwarding, routing offloading, VLAN support, QoS, mirroring, and PTP synchronization for precise timekeeping.'
tags:
  - 'crs3xx'
  - 'crs5xx'
  - 'crs4xx'
  - 'crs8xx'
  - 'prestera'
source: https://manual.mikrotik.com/docs/bridging-and-switching/marvell-prestera-switch-chip-features
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T13:42:36.384Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

---

部分 MikroTik 设备采用高性能、功能丰富的 Marvell Prestera 以太网交换机。这些设备可应用于多种以太网场景，包括非网管交换机、二层网管交换机、运营商交换机、VLAN 间路由器和有线统一数据包处理器。

:::warning
本文仅适用于配备 Marvell Prestera 交换机的 MikroTik 设备，不适用于 [CRS1xx/CRS2xx 系列交换机](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)。
:::

## 功能 {#features}

<WideTable>

| Features | Description |
| :-- | :-- |
| **Forwarding** | <ul class="bullets"><li>Configurable ports for switching or routing</li><li>Full non-blocking wire-speed switching</li><li>Large Unicast FDB for Layer 2 unicast forwarding</li><li>Forwarding Databases work based on IVL</li><li>Jumbo frame support</li><li>IGMP/MLD Snooping support</li><li>DHCP Snooping support with custom Option 82 (Circuit ID, Remote ID)</li><li>DHCPv6 Snooping support with custom Option 18 (Interface ID) and Option 37 (Remote ID)</li><li>RA Guard support</li></ul> |
| **Routing** | <ul><li>Layer 3 Hardware Offloading:<ul><li>IPv4, IPv6 Unicast Routing</li><li>Supported on Ethernet, Bridge, Bonding, and VLAN interfaces</li><li>ECMP</li><li>Blackholes</li><li>Offloaded Fasttrack connections <sup>1</sup></li><li>Offloaded NAT for Fasttrack connections <sup>1</sup></li><li>Hardware-offloaded VRF <sup>1</sup></li><li>VRRP <sup>1</sup></li><li>Multiple MTU profiles</li></ul></li></ul><br/><strong>Important:</strong> 1. Applies only to <a href="/docs/bridging-and-switching/l3-hardware-offloading#l3hw-device-support">certain switch models</a><br/> |
| **Spanning Tree Protocol** | <ul class="bullets"><li>STP</li><li>RSTP</li><li>MSTP</li><li>Edge port, BPDU Guard, Root Guard</li></ul> |
| **Mirroring** | <ul class="bullets"><li>Various types of mirroring:<ul class="bullets"><li>Port based mirroring</li><li>VLAN based mirroring</li><li>MAC based mirroring</li><li>Remote Switch Port Analyzer (RSPAN)</li></ul></li></ul> |
| **VLAN** | <ul class="bullets"><li>Fully compatible with IEEE802.1Q and IEEE802.1ad VLAN</li><li>4k active VLANs</li><li>Flexible VLAN assignment:<ul class="bullets"><li>Port based VLAN</li><li>Protocol based VLAN</li><li>MAC based VLAN</li></ul></li><li>VLAN filtering</li><li>Ingress VLAN translation</li><li>Multiple VLAN Registration protocol (MVRP)</li></ul> |
| **Bonding** | <ul class="bullets"><li>Supports 802.3ad (LACP), balance-xor and active-backup modes</li><li>Up to 8 member ports per bonding interface</li><li>Hardware automatic failover and load balancing</li><li>MLAG</li></ul> |
| **Quality of Service (QoS)** | <ul class="bullets"><li>Eight output queues per port</li><li>DSCP and 802.1p PCP mapping</li><li>Port based Layer2 and Layer3 trust settings</li><li>Port and Queue based egress rate limiter</li><li>Policy based QoS via ACL rules</li><li>Strict Priority (SP) and Shaped Deficit Weighted Round Robin (SDWRR) queuing</li><li>Enhanced Transmission Selection (ETS) scheduling</li><li>Weighted Random Early Detection (WRED) <sup>1</sup></li><li>Explicit Congestion Notification (ECN) <sup>1</sup></li><li>Priority-based Flow Control (PFC) <sup>1</sup></li><li>Resource allocation control (queue, shared-pool and multicast based) with extensive monitoring capabilities</li><li>Compatible with Dante environments</li><li>Compatible with RDMA over Converged Ethernet (RoCE) environment <sup>1</sup></li><li>Ingress traffic limiting (port based or via ACL rules)</li><li>Traffic storm control</li></ul><br/><strong>Important:</strong> 1. Applies only to <a href="/docs/bridging-and-switching/quality-of-service#qos-device-support">certain switch models</a><br/> |
| **Port isolation** | <ul class="bullets"><li>Applicable for Private VLAN implementation</li></ul> |
| **Access Control List** | <ul class="bullets"><li>Ingress ACL tables</li><li>Classification based on ports, L2, L3, L4 protocol header fields</li><li>ACL actions include filtering, forwarding and modifying of the protocol header fields</li></ul> |
| **PTP** | <ul class="alternate"><li>Two-step Ordinary Clock and Boundary Clock.</li><li>Hardware timestamping, ensuring clock synchronization in the nanosecond(ns) range.</li><li>IPv4 and Layer 2 (L2) multicast transport modes.</li><li>End-to-End (E2E) and Peer-to-Peer (P2P) delay mechanisms.</li><li>IEEE 1588-2008 (PTPv2).</li><li>Profile Support for:<ul><li>802.1AS: Timing and synchronization for Audio Video Bridging (AVB) and Time-Sensitive Networking (TSN).</li><li>AES67: High-performance audio-over-IP interoperability.</li><li>G.8275.1: Frequency and phase synchronization in PTP-aware networks.</li><li>SMPTE: Audio/video synchronization in professional broadcast environments.</li></ul></li></ul><br/><strong>Important:</strong> PTP support is hardware-dependent, please refer to the list of <a href="/docs/system-information-and-utilities/precision-time-protocol#supported-devices">supported devices.</a><br/> |

:::info
有关 L3 硬件卸载的功能支持及硬件限制，请参阅[功能支持](/docs/bridging-and-switching/l3-hardware-offloading#l3hw-device-support)用户手册。
:::

:::note
有关 QoS 硬件卸载的功能支持及硬件限制，请参阅[服务质量（QoS）](/docs/bridging-and-switching/quality-of-service)用户手册。
:::

</WideTable>

## Models

下表说明了 Cloud Router Switch 型号与 CCR 路由器之间的主要区别。

<WideTable>

|  |  |  |  |  |  |  |  |  |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **Model** | **Switch Chip** | **CPU** | **Size of RAM** | **Ethernet** | **[PoE out](/docs/hardware/poe-out)** | **ACL rules** | **Unicast FDB entries** | **Jumbo Frame (Bytes)** |
| **CRS318-1Fi-15Fr-2S-OUT (netPower 15FR)** | Marvell-98DX224S | ARM 2-core 800MHz | 256 MB | 16x 10/100M Ethernet <br/> 2x 1G SFP | 1x passive | 128 | up to 16K | 10218 |
| **CRS318-16P-2S+OUT (netPower 16P)** | Marvell-98DX226S | ARM 2-core 800MHz | 256 MB | 16x 10/100/1000M Ethernet <br/> 2x 10G SFP+ | 16x 802.3af/at | 128 | up to 16K | 10218 |
| **CRS310-1G-5S-4S+ (netFiber 9/IN)** | Marvell-98DX226S | ARM 2-core 800MHz | 256 MB | 1x 10/100/1000M Ethernet <br/> 5x 1G SFP <br/> 4x 10G SFP+ |  | 128 | up to 16K | 10218 |
| **CRS310-8G+2S+IN** | Marvell-98DX226S | ARM 2-core 800MHz | 256 MB | 8x 2.5G Ethernet <br/> 2x 10G SFP+ |  | 128 | up to 16K | 10218 |
| **CRS320-8P-8B-4S+RM** | Marvell-98DX226S | ARM 2-core 800MHz | 256 MB | 16x 10/100/1000M Ethernet <br/> 4x 10G SFP+ | 8x 802.3af/at <br/> 8x 802.3bt | 128 | up to 16K | 10218 |
| **CRS304-4XG-IN** | Marvell-98DX2528 | ARM64 2-core 1200MHz | 512 MB | 4x 1/2.5/5/10G Ethernet |  | 128 | up to 16K | 10218 |
| **CRS326-24G-2S+ (RM/IN)** | Marvell-98DX3236 | ARM 2-core 800MHz | 512 MB | 24x 10/100/1000M Ethernet <br/> 2x 10G SFP+ |  | 128 | up to 16K | 10218 |
| **CRS328-24P-4S+RM** | Marvell-98DX3236 | ARM 1-core 800MHz | 512 MB | 24x 10/100/1000M Ethernet <br/> 4x 10G SFP+ | 24x 802.3af/at | 128 | up to 16K | 10218 |
| **CRS328-4C-20S-4S+RM** | Marvell-98DX3236 | ARM 2-core 800MHz | 512 MB | 20x 1G SFP <br/> 4x 1G combo <br/> 4x 10G SFP+ |  | 128 | up to 16K | 10218 |
| **CRS305-1G-4S+IN** | Marvell-98DX3236 | ARM 2-core 800MHz | 512 MB | 1x 10/100/1000M Ethernet <br/> 4x 10G SFP+ |  | 128 | up to 16K | 10218 |
| **CRS305-1G-4S+OUT (FiberBox Plus)** | Marvell-98DX226S | ARM 2-core 800MHz | 256 MB | 1x 10/100/1000M Ethernet <br/> 4x 10G SFP+ |  | 128 | up to 16K | 10218 |
| **CRS309-1G-8S+IN** | Marvell-98DX8208 | ARM 2-core 800MHz | 512 MB | 1x 10/100/1000M Ethernet <br/> 8x 10G SFP+ |  | 1024 | up to 32K | 10218 |
| **CRS317-1G-16S+RM** | Marvell-98DX8216 | ARM 2-core 800MHz | 1 GB | 1x 10/100/1000M Ethernet <br/> 16x 10G SFP+ |  | 1024 | up to 128K | 10218 |
| **CRS312-4C+8XG-RM** | Marvell-98DX8212 | MIPSBE 1-core 650MHz | 64 MB | 4x 10G combo <br/> 8x 1/2.5/5/10G Ethernet |  | 512 | up to 32K | 10218 |
| **CRS326-24S+2Q+RM** | Marvell-98DX8332 | MIPSBE 1-core 650MHz | 128 MB | 24x 10G SFP+ <br/> 2x 40G QSFP+ |  | 256 | up to 32K | 10218 |
| **CRS326-4C+20G+2Q+RM** | Marvell-98DX8332 | MIPSBE 1-core 650MHz | 128 MB | 4x 2.5G Ethernet/10G SFP+ combo <br/> 20x 2.5G Ethernet <br/> 2x 40G QSFP+ |  | 256 | up to 32K | 10218 |
| **CRS354-48G-4S+2Q+RM** | Marvell-98DX3257 | MIPSBE 1-core 650MHz | 128 MB | 48x 10/100/1000M Ethernet <br/> 4x 10G SFP+ <br/> 2x 40G QSFP+ |  | 170 | up to 32K | 10218 |
| **CRS354-48P-4S+2Q+RM** | Marvell-98DX3257 | MIPSBE 1-core 650MHz | 128 MB | 48x 10/100/1000M Ethernet <br/> 4x 10G SFP+ <br/> 2x 40G QSFP+ | 48x 802.3af/at | 170 | up to 32K | 10218 |
| <strong>CRS418-8P-8G-2S+RM</strong><br/><strong>CRS418-8P-8G-2S+5axQ2axQ-RM</strong> | Marvell-98DX226S | ARM64 4-core 2208MHz | 1 GB | 16x 10/100/1000M Ethernet <br/> 2x 10G SFP+ | 8x 802.3af/at | 128 | up to 16K | 10218 |
| **CRS504-4XQ (IN/OUT)** | Marvell-98DX4310 | MIPSBE 1-core 650MHz | 64 MB | 4x 100G QSFP28 |  | 1024 | up to 128K | 10218 |
| **CRS510-8XS-2XQ-IN** | Marvell-98DX4310 | MIPSBE 1-core 650MHz | 128 MB | 8x 25G SFP28 <br/> 2x 100G QSFP28 |  | 1024 | up to 128K | 10218 |
| **CRS518-16XS-2XQ-RM** | Marvell-98DX8525 | MIPSBE 1-core 650MHz | 64 MB | 16x 25G SFP28 <br/> 2x 100G QSFP28 |  | 1024 | up to 128K | 10218 |
| **CRS520-4XS-16XQ-RM** | Marvell-98CX8410 | ARM64 4-core 2000MHz | 4 GB | 4x 25G SFP28 <br/> 16x 100G QSFP28 |  | 682 | up to 256K | 9570 |
| **CRS812-8DS-2DQ-2DDQ-RM** | Marvell-98DX7335 | ARM64 4-core 2000MHz | 4 GB | 8x 50G SFP56 <br/> 2x 200G QSFP56 <br/> 2x 400G QSFP56-DD |  | 1365 | up to 128K | 9570 |
| **CRS804-4DDQ-hRM** | Marvell-98DX7335 | ARM64 4-core 2000MHz | 4 GB | 4x 400G QSFP56-DD |  | 1365 | up to 128K | 9570 |
| **CCR2116-12G-4S+** | Marvell-98DX3255 | ARM64 16-core 2000MHz | 16 GB | 12x 10/100/1000M Ethernet <br/> 4x 10G SFP+ |  | 512 | up to 32K | 9570 |
| **CCR2216-1G-12XS-2XQ** | Marvell-98DX8525 | ARM64 16-core 2000MHz | 16 GB | 12x 25G SFP28 <br/> 2x 100G QSFP28 |  | 1024 | up to 128K | 9570 |
| **RDS2216-2XG-4S+4XS-2XQ** | Marvell-98DX4310 | ARM64 16-core 2000MHz | 32 GB | 2x 1/2.5/5/10G Ethernet <br/> 4x 10G SFP+ <br/> 4x 25G SFP28 <br/> 2x 100G QSFP28 |  | 1024 | up to 128K | 9570 |

</WideTable>

## Abbreviations

- FDB - 转发数据库。
- MDB - 组播数据库。
- SVL - 共享 VLAN 学习。
- IVL - 独立 VLAN 学习。
- PVID - 端口 VLAN ID。
- ACL - 访问控制列表。
- CVID - 客户 VLAN ID。
- SVID - 服务 VLAN ID。

## 端口交换 {#port-switching}

---

要设置端口交换，请参阅[网桥硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)页面。

:::danger
目前，只能创建一个启用硬件卸载的网桥。使用 `hw=yes/no` 参数选择哪个网桥将启用硬件卸载。
:::

:::warning
网桥的 STP/RSTP/MSTP、IGMP Snooping 和 VLAN Filtering 设置不影响硬件卸载。自 RouterOS v6.42 起，Bonding 接口同样支持硬件卸载。
:::

## VLAN

---

自 RouterOS 6.41 版本起，网桥可在桥内提供 VLAN 感知的二层转发和 VLAN 标签修改。这组特性使网桥的运行方式更接近传统以太网交换机，并且与桥接类隧道 VLAN 接口时的配置相比，能够克服生成树兼容性问题。强烈建议配置 Bridge VLAN Filtering 以符合 STP（802.1D）和 RSTP（802.1w）标准；在 RouterOS 中启用 MSTP（802.1s）支持是必需的。

### VLAN Filtering

详细的架构概念和配置步骤请参阅 [Bridge VLAN Filtering](/docs/bridging-and-switching#bridge-vlan-filtering) 主章节。

#### 支持的 VLAN 实现 {#supported-vlan-implementations}

根据网络设计，您可以实现多种硬件卸载的 VLAN 拓扑：

- **基于端口的 VLAN：** 请参阅[网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering)部分中的分步配置指南。
- **基于协议的 VLAN：** 通过交换机规则表进行配置，以映射特定的网络协议。
- **基于 MAC 的 VLAN：** 将特定的源 MAC 地址映射到指定的 VLAN ID。

---

### MAC-Based VLAN Configuration

:::warning 硬件与转发限制

- **规则容量：** 此功能使用硬件 Switch Rule 表。请参阅 [Switch Chip Model Capacity Table](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#models)，以确认您的设备支持多少条规则。
- **CPU 转发限制：** 基于 MAC 的 VLAN 仅适用于在硬件端口之间交换的流量。如果数据包被路由或转发到 CPU，则强制执行网桥端口的默认 `pvid`，而不是 ACL 规则中定义的 `new-vlan-id` 操作。
- **DHCP 冲突：** 如果在网桥上启用了 `dhcp-snooping=yes`，基于 MAC 的 VLAN 匹配将无法处理 DHCP 数据包。
:::

#### 配置示例 {#configuration-example}

通过创建启用了 hw-offloading 的网桥，在端口上启用交换功能：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
```

在 Bridge VLAN 表中添加 VLAN 并指定端口：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 untagged=ether7 vlan-ids=200,300,400
```

添加 Switch rules，根据 MAC 地址分配 VLAN id：

```ros
/interface/ethernet/switch/rule
add switch=switch1 ports=ether7 src-mac-address=A4:12:6D:77:94:43/FF:FF:FF:FF:FF:FF new-vlan-id=200
add switch=switch1 ports=ether7 src-mac-address=84:37:62:DF:04:20/FF:FF:FF:FF:FF:FF new-vlan-id=300
add switch=switch1 ports=ether7 src-mac-address=E7:16:34:A1:CD:18/FF:FF:FF:FF:FF:FF new-vlan-id=400
```

#### 基于协议的 VLAN {#protocol-based-vlan}

:::warning

- Switch Rule 表用于基于协议的 VLAN 功能；有关每台设备支持多少条规则，请参阅[此表](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#models)。
- 基于协议的 VLAN 仅在交换机端口之间才能正常工作，在交换机端口与 CPU 之间则无法正常工作。当数据包转发到 CPU 时，将始终使用网桥端口的 `pvid` 属性，而不是 ACL 规则中的 `new-vlan-id`。
- 启用 DHCP snooping 时，基于协议的 VLAN 将无法处理 DHCP 数据包。
:::

通过创建启用了 hw-offloading 的网桥，在端口上启用交换功能：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
```

在 Bridge VLAN 表中添加 VLAN 并指定端口：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 untagged=ether6 vlan-ids=200
add bridge=bridge1 tagged=ether2 untagged=ether7 vlan-ids=300
add bridge=bridge1 tagged=ether2 untagged=ether8 vlan-ids=400
```

添加 Switch 规则，按 MAC 协议分配 VLAN ID：

```ros
/interface/ethernet/switch/rule
add mac-protocol=ip new-vlan-id=200 ports=ether6 switch=switch1
add mac-protocol=ipx new-vlan-id=300 ports=ether7 switch=switch1
add mac-protocol=0x80F3 new-vlan-id=400 ports=ether8 switch=switch1
```

#### VLAN Tunneling (Q-in-Q)

自 RouterOS v6.43 起，可以同时使用提供商网桥（IEEE 802.1ad）、Tag Stacking VLAN 过滤和硬件卸载。相关配置请参阅 [Bridge VLAN 隧道（Q-in-Q）](/docs/bridging-and-switching/vlan#q-in-q) 一节。

:::danger
配备 Marvell-98DX3257 交换芯片的设备（例如 CRS354 系列）不支持在 1Gbps 以太网接口上对其他 VLAN 类型（`0x88a8` 和 `0x9100`）进行 VLAN 过滤。
:::

### 入口 VLAN 转换 {#ingress-vlan-translation}

可以借助入口端口上的 ACL 规则，将特定 VLAN ID 转换为另一个 VLAN ID。本示例创建两条 ACL 规则，以允许双向通信。可通过以下操作完成。

创建新网桥，并在启用硬件卸载的情况下向其中添加端口：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
/interface/bridge/port
add interface=ether1 bridge=bridge1 hw=yes
add interface=ether2 bridge=bridge1 hw=yes
```

为每个方向添加 ACL 规则以转换 VLAN ID：

```ros
/interface/ethernet/switch/rule
add new-dst-ports=ether2 new-vlan-id=20 ports=ether1 switch=switch1 vlan-id=10
add new-dst-ports=ether1 new-vlan-id=10 ports=ether2 switch=switch1 vlan-id=20
```

将两个 VLAN ID 都添加到网桥 VLAN 表：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1 vlan-ids=10
add bridge=bridge1 tagged=ether2 vlan-ids=20
```

启用网桥 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::warning
双向通信仅限于两个交换机端口之间。在更多端口之间转换 VLAN ID 可能导致流量泛洪或同一 VLAN 内端口之间的错误转发。

**注意：**启用 `vlan-filtering` 后将过滤发往 CPU 的流量。启用 VLAN 过滤前，请确保已配置[管理端口](/docs/bridging-and-switching#management-access-configuration)。
:::

## (R/M)STP

---

配备 Marvell Prestera 交换芯片的 MikroTik 设备能够在硬件层面运行 STP、RSTP 和 MSTP。详细信息请参阅 [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol) 手册页，相关配置和监控选项请参阅[网桥与交换](/docs/bridging-and-switching)页面。

## Bonding

---

配备 Marvell Prestera 交换芯片的 MikroTik 设备支持 bonding 接口的硬件卸载。只有 `802.3ad`（LACP）、`balance-xor`（静态 LAG）和 `active-backup` 这几种 bonding 模式支持硬件卸载；其他 bonding 模式将占用 CPU 资源。有关 bonding 接口的更多信息，请参阅 [Bonding Interface](/docs/high-availability-solutions/bonding) 章节。

要创建硬件卸载的 bonding 接口，必须使用受支持的 bonding 模式创建 bonding 接口：

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=ether1,ether2
```

该接口可以与其他接口一起添加到网桥中：

```ros
/interface/bridge
add name=bridge
/interface/bridge/port
add bridge=bridge interface=bond1 hw=yes
add bridge=bridge interface=ether3 hw=yes
add bridge=bridge interface=ether4 hw=yes
```

:::warning
不要将已在 bond 中的接口添加到网桥，RouterOS 不允许将已经是 bonding 从端口的接口添加到网桥。
:::

检查“H”标志，确认 bonding 接口已启用硬件卸载：

```text
/interface/bridge/port/print 
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE                                 BRIDGE                                 HW
 0   H bond1                                     bridge                                 yes
 1   H ether3                                    bridge                                 yes
 2   H ether4                                    bridge                                 yes
```

:::warning
对于硬件卸载的 bonding 接口，内置交换芯片将始终使用 Layer2+Layer3+Layer4 作为传输哈希策略；手动更改传输哈希策略将不会生效。
:::

### 配置示例 - 带 bond 的 VLAN {#configuration-example---vlans-with-bonds}

本节介绍如何配置多台交换机以使用 bonding 接口和基于端口的 VLAN，并给出一个可用的示例，其中包含 DHCP-Server、VLAN 间路由、管理 IP 以及无效的 VLAN 过滤配置。

此网络拓扑使用两台 CRS326-24G-2S+、一台 CRS317-1G-16S+ 和一台 CCR1072-1G-8S+。

![CRS3xx VLANs with Bonds](/img/4664a0d68abb9987.webp)

在此设置中，SwitchA 和 SwitchC 会将来自端口 ether1-ether8 的所有流量标记为 VLAN ID 10，将 ether9-ether16 标记为 VLAN ID 20，并将 ether17-ether24 标记为 VLAN ID 30。仅当用户从 SwitchA 或 SwitchB 的 ether1 使用带 VLAN ID 99 标记的流量进行连接时，才能进行管理。也可以从路由器使用带 VLAN ID 99 标记的流量连接到所有设备。此设置中的 SFP+ 端口将在 bond 中用作 VLAN trunk 端口，以创建 LAG 接口。

#### 配置 bonding {#configure-bonding}

当需要更大的带宽时，可使用 bonding 接口。其做法是创建链路聚合组，该聚合组还能为交换机提供硬件自动故障切换和负载均衡。将两个 10Gbps 接口加入 bonding，即可把理论带宽上限提升到 20Gbps。请确保所有加入 bonding 的接口都连接到相同的速率。

:::info
使用硬件卸载的网桥时，交换机会通过内置交换芯片聚合流量，而不消耗 CPU 资源。
:::

要在 SwitchA 与 SwitchB 之间、SwitchC 与 SwitchB 之间，使用 sfp-sfpplus1 和 sfp-sfpplus2 创建 20Gbps 的 bonding 接口，请在 **SwitchA** 和 **SwitchC** 上执行以下命令：

```ros
/interface/bonding
add mode=802.3ad name=bond_1-2 slaves=sfp-sfpplus1,sfp-sfpplus2
```

要在 SwitchB 与 Router 之间创建 40Gbps 的 bonding 接口，并在 SwitchA 与 SwitchC 之间创建 20Gbps 的 bonding 接口，请在 **SwitchB** 上执行以下命令：

```ros
/interface/bonding
add mode=802.3ad name=bond_1-2 slaves=sfp-sfpplus1,sfp-sfpplus2
add mode=802.3ad name=bond_3-4 slaves=sfp-sfpplus3,sfp-sfpplus4
add mode=802.3ad name=bond_5-6-7-8 slaves=sfp-sfpplus5,sfp-sfpplus6,sfp-sfpplus7,sfp-sfpplus8
```

在本例中，Router 需要一个基于软件的 bonding 接口。在 **Router** 上使用以下命令：

```ros
/interface/bonding
add mode=802.3ad name=bond_1-2-3-4 slaves=sfp-sfpplus1,sfp-sfpplus2,sfp-sfpplus3,sfp-sfpplus4
```

:::info
接口 bonding 不会创建链路速率更高的接口。接口 bonding 会创建一个虚拟接口，该接口可在多个接口之间对流量进行负载均衡。更多详情请参阅 [LAG 接口和负载均衡](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#lag-interfaces-and-load-balancing) 页面。
:::

#### 配置端口交换 {#configure-port-switching}

此方案中的所有交换机均要求将所用端口一起交换。进行 bonding 时，应将 bonding 接口作为网桥端口添加，而不是添加各个 bonding 端口。在 **SwitchA** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bridge
add name=bridge vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=ether1 pvid=10
add bridge=bridge interface=ether2 pvid=10
add bridge=bridge interface=ether3 pvid=10
add bridge=bridge interface=ether4 pvid=10
add bridge=bridge interface=ether5 pvid=10
add bridge=bridge interface=ether6 pvid=10
add bridge=bridge interface=ether7 pvid=10
add bridge=bridge interface=ether8 pvid=10
add bridge=bridge interface=ether9 pvid=20
add bridge=bridge interface=ether10 pvid=20
add bridge=bridge interface=ether11 pvid=20
add bridge=bridge interface=ether12 pvid=20
add bridge=bridge interface=ether13 pvid=20
add bridge=bridge interface=ether14 pvid=20
add bridge=bridge interface=ether15 pvid=20
add bridge=bridge interface=ether16 pvid=20
add bridge=bridge interface=ether17 pvid=30
add bridge=bridge interface=ether18 pvid=30
add bridge=bridge interface=ether19 pvid=30
add bridge=bridge interface=ether20 pvid=30
add bridge=bridge interface=ether21 pvid=30
add bridge=bridge interface=ether22 pvid=30
add bridge=bridge interface=ether23 pvid=30
add bridge=bridge interface=ether24 pvid=30
add bridge=bridge interface=bond_1-2
```

在 SwitchB 上使用以下命令，将所有 bonding 接口添加到 **SwitchB** 上的同一个网桥中：

```ros
/interface/bridge
add name=bridge vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=bond_1-2
add bridge=bridge interface=bond_3-4
add bridge=bridge interface=bond_5-6-7-8
```

#### 配置管理 IP {#configure-management-ip}

创建管理接口并为其分配 IP 地址以保留对交换机的访问权限，这非常有用。更新交换机时这同样非常有用，因为启用无效的 VLAN 过滤后，发往交换机的此类流量将被阻断。

在 **SwitchA**、**SwitchB** 和 **SwitchC** 上创建可路由的 VLAN 接口：

```ros
/interface/vlan
add interface=bridge name=MGMT vlan-id=99
```

需要在 bonding 接口上为 Router 创建可路由的 VLAN 接口。使用以下命令在 **Router** 上创建 VLAN 接口：

```ros
/interface/vlan
add interface=bond_1-2-3-4 name=MGMT vlan-id=99
```

本指南中，各设备使用以下地址：

| Device | Address |
| :-- | :-- |
| Router | 192.168.99.1 |
| SwitchA | 192.168.99.2 |
| SwitchB | 192.168.99.3 |
| SwitchC | 192.168.99.4 |

在 VLAN 接口上为每台交换机设备添加 IP 地址（将 X 替换为相应数字）：

```ros
/ip/address
add address=192.168.99.X/24 interface=MGMT
```

不要忘记在交换机设备上添加默认网关并指定 DNS 服务器：

```ros
/ip/route
add gateway=192.168.99.1
/ip/dns
set servers=192.168.99.1
```

在 **Router** 上添加 IP 地址：

```ros
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

#### 配置无效 VLAN 过滤 {#configure-invalid-vlan-filtering}

由于 SwitchA 和 SwitchC 上的大多数端口都将用作接入端口，因此可以将所有端口设置为仅接受特定类型的数据包；在本例中，我们希望 SwitchA 和 SwitchC 仅接受未标记的数据包。在 **SwitchA** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bridge/port
set [ find ] frame-types=admit-only-untagged-and-priority-tagged
```

SwitchA 和 SwitchC 上的帧类型有一个例外。在此设置中，需要从 ether1 和 bonding 接口进行管理访问。这些接口要求能够转发带标签的流量。在 **SwitchA** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bridge/port
set [find where interface=ether1] frame-types=admit-all
set [find where interface=bond_1-2] frame-types=admit-only-vlan-tagged
```

在 SwitchB 上只应转发带标签的数据包，请在 **SwitchB** 上使用以下命令：

```ros
/interface/bridge/port
set [ find ] frame-types=admit-only-vlan-tagged
```

可选步骤：在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，以禁用默认的未标记 VLAN 1（`pvid=1`）。由于在网桥上使用带标签的 VLAN 进行管理访问，因此网桥上无需接受未标记的流量。在 **SwitchA**、**SwitchB** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bridge/set [find name=bridge] frame-types=admit-only-vlan-tagged
```

需要设置网桥 VLAN 表。在此网络设置中，需要在 ether1-ether8 上允许 VLAN 10，在 ether9-ether16 上允许 VLAN 20，在 ether17-ether24 上允许 VLAN 30，在 bond\_1-2 上允许 VLAN 10、20、30、99，并对 ether1 做特殊处理，以在 SwitchA 和 SwitchC 上允许转发 VLAN 99。在 **SwitchA** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=bond_1-2 vlan-ids=10
add bridge=bridge tagged=bond_1-2 vlan-ids=20
add bridge=bridge tagged=bond_1-2 vlan-ids=30
add bridge=bridge tagged=bridge,bond_1-2,ether1 vlan-ids=99
```

:::warning
当 `frame-types` 设置为 `admit-all` 或 `admit-only-untagged-and-priority-tagged` 时，网桥端口将自动作为 `pvid` VLAN 的未标记端口添加。
:::

同样，需要为 SwitchB 设置网桥 VLAN 表。在 **SwitchB** 上使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=bond_1-2,bond_3-4,bond_5-6-7-8 vlan-ids=10,20,30
add bridge=bridge tagged=bond_1-2,bond_3-4,bond_5-6-7-8,bridge vlan-ids=99
```

全部配置完成后，即可启用 VLAN 过滤。在 **SwitchA**、**SwitchB,** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bridge
set bridge vlan-filtering=yes
```

:::danger
请仔细检查基于端口的 VLAN 是否已正确设置。如果出现错误，可能会失去对交换机的访问权限，此时只能通过重置配置或使用串口控制台来恢复连接。
:::

:::note
VLAN 过滤在[网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering)一节中有更详细的说明。
:::

#### 配置 InterVLAN 路由 {#configure-intervlan-routing}

要创建 InterVLAN 路由，必须在路由器上为每个客户 VLAN ID 创建 VLAN 接口，并为其分配 IP 地址。VLAN 接口必须创建在之前创建的 bonding 接口上。

在 **路由器** 上使用以下命令：

```ros
/interface/vlan
add interface=bond_1-2-3-4 name=VLAN10 vlan-id=10
add interface=bond_1-2-3-4 name=VLAN20 vlan-id=20
add interface=bond_1-2-3-4 name=VLAN30 vlan-id=30
/ip/address
add address=192.168.10.1/24 interface=VLAN10
add address=192.168.20.1/24 interface=VLAN20
add address=192.168.30.1/24 interface=VLAN30
```

:::info
这些命令是 DHCP Server 配置所必需的。如果不需要 VLAN 间路由，但需要在单台路由器上运行 DHCP Server，请使用[防火墙过滤器](/docs/firewall-and-quality-of-service/firewall/filter)规则阻止不同子网之间的通信。
:::

:::note
自 RouterOS v7 起，可在支持的硬件上使用 L3 硬件卸载来路由流量。详情请参阅 [L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading) 部分。
:::

#### 配置 DHCP Server {#configure-dhcp-server}

要使 DHCP Server 对每个 VLAN ID 正常工作，必须在先前创建的 VLAN 接口上配置该服务器（每个 VLAN ID 对应一个服务器）。最好让每个 VLAN ID 都有独立的子网和独立的 IP 地址池。对于特定 VLAN ID，可以将 DNS 服务器指定为路由器的 IP 地址，也可以使用全局 DNS 服务器，但该地址必须可达。

要设置 DHCP 服务器，请在**路由器**上使用以下命令：

```ros
/ip/pool
add name=VLAN10_POOL ranges=192.168.10.100-192.168.10.200
add name=VLAN20_POOL ranges=192.168.20.100-192.168.20.200
add name=VLAN30_POOL ranges=192.168.30.100-192.168.30.200
/ip/dhcp-server
add address-pool=VLAN10_POOL disabled=no interface=VLAN10 name=VLAN10_DHCP
add address-pool=VLAN20_POOL disabled=no interface=VLAN20 name=VLAN20_DHCP
add address-pool=VLAN30_POOL disabled=no interface=VLAN30 name=VLAN30_DHCP
/ip/dhcp-server/network
add address=192.168.10.0/24 dns-server=192.168.10.1 gateway=192.168.10.1
add address=192.168.20.0/24 dns-server=192.168.20.1 gateway=192.168.20.1
add address=192.168.30.0/24 dns-server=192.168.30.1 gateway=192.168.30.1
```

如果正在使用路由器的 DNS 服务器，请不要忘记允许远程请求，并确保已在路由器上配置 DNS 服务器。请在**路由器**上使用以下命令：

```ros
/ip/dns
set allow-remote-requests=yes servers=8.8.8.8
```

:::danger
当 `allow-remote-requests` 设置为 `yes` 时，请务必使用防火墙保护本地 DNS 服务器免受外部访问，因为如果任何人都能从互联网访问你的 DNS 服务器，它就可能被用于 DDoS 攻击。
:::

不要忘记创建 NAT；假设 sfp-sfpplus8 用作 WAN 端口，请在**路由器**上使用以下命令：

```ros
/ip/firewall/nat
add action=masquerade chain=srcnat out-interface=sfp-sfpplus8
```

#### 配置巨型帧 {#configure-jumbo-frames}

在此类部署中，启用巨型帧可以提高总吞吐量。它通过增大最大传输单元（MTU）来减少数据包开销。如果网络中的某台设备不支持巨型帧，那么它将无法从更大的 MTU 中获益。通常，并非整个网络都支持巨型帧，但在支持巨型帧的设备之间发送数据时仍可获益，包括路径中的所有交换机。

在这种情况下，如果位于 SwitchA 后方的客户端和位于 SwitchC 后方的客户端支持巨型帧，则启用巨型帧会有益。启用巨型帧之前，请使用以下命令确定 MAX-L2MTU：

```ros
[admin@SwitchA] > interface print 
Flags: R - RUNNING
Columns: NAME, TYPE, ACTUAL-MTU, L2MTU, MAX-L2MTU, MAC-ADDRESS
 #   NAME           TYPE   ACTUAL-MTU  L2MTU  MAX-L2MTU  MAC-ADDRESS      
 1 R sfp-sfpplus1   ether        1500   1584      10218  64:D1:54:FF:E3:7F

```

:::info
更多信息请参阅 [MTU 手册](/docs/hardware/mtu-in-routeros) 页面。
:::

确定 MAX-L2MTU 后，请根据网络流量选择 MTU 大小，并在 **SwitchA**、**SwitchB** 和 **SwitchC** 上使用以下命令：

```ros
/interface/ethernet
set [ find ] l2mtu=10218 mtu=10218
```

:::info
请勿忘记同时修改客户端设备上的 MTU，否则上述设置将不会生效。
:::

## 多机箱链路聚合组 {#multi-chassis-link-aggregation-group}

---

RouterOS 中的 MLAG（多机箱链路聚合组）实现允许在两台独立设备上配置 LACP 绑定，而客户端设备仍认为连接的是同一台设备。这样可在交换机发生故障时提供物理冗余。配备 Marvell Prestera 交换机的 MikroTik 设备可配置硬件卸载的 MLAG。详情请参阅[多机箱链路聚合组](/docs/high-availability-solutions/multi-chassis-link-aggregation-group)。

## L3 硬件卸载 {#l3-hardware-offloading}

---

三层硬件卸载（也称为 IP 交换或硬件路由）可将部分路由器功能卸载到交换芯片，从而在路由数据包时达到线速，而仅靠 CPU 无法实现这一点。

卸载功能集取决于所用的芯片组。详情请参阅 [L3 Hardware Offloading](/docs/bridging-and-switching/l3-hardware-offloading)。

## 端口隔离 {#port-isolation}

---

自 RouterOS v6.43 起，可以创建 Private VLAN 配置，示例请参阅[交换机芯片端口隔离](/docs/bridging-and-switching/switch-chip-features#port-isolation)手册页。硬件卸载的 bonding 接口不会包含在 switch port-isolation 菜单中，但仍可在 bonding 的每个从接口上单独配置 port-isolation。

:::warning
端口隔离可与启用 vlan-filtering 的网桥配合使用，并可隔离属于同一 VLAN 的端口。隔离按端口生效；无法按 VLAN 隔离端口。
:::

## IGMP/MLD Snooping

---

配备 Marvell Prestera 交换机的 MikroTik 设备能够在硬件层面使用 IGMP/MLD Snooping。如需了解更详细的信息，请参阅 [IGMP/MLD snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping) 手册页。

## DHCP Snooping 和 DHCP Option 82 {#dhcp-snooping-and-dhcp-option-82}

---

MikroTik 设备如果配备 Marvell Prestera 交换机，则能够在硬件层面使用带自定义 Option 82（Circuit ID、Remote ID）的 DHCP Snooping。交换机会创建动态 ACL 规则来捕获 DHCP 数据包，并将其重定向到主 CPU 进行进一步处理。如需查看更详细的信息，请参阅 [DHCP Snooping 和 DHCP Option 82](/docs/bridging-and-switching#dhcp-snooping-and-dhcp-option-82) 手册页。

:::info
从 RouterOS v7.17 开始，支持在启用硬件卸载的 bonding 接口上使用 DHCP snooping。
:::

## DHCPv6 Snooping 和 DHCP Option 18、Option 37 {#dhcpv6-snooping-and-dhcp-option-18-option-37}

---

自 RouterOS v7.23 起，配备 Marvell Prestera 交换机的 MikroTik 设备能够在硬件层面使用带自定义 Option 18（Interface ID）和 Option 37（Remote ID）的 DHCPv6 Snooping。交换机会创建动态 ACL 规则来捕获 DHCPv6 数据包，并将其重定向到主 CPU 进行进一步处理。如需查看更详细的信息，请参阅 [DHCPv6 Snooping / DHCPv6 Shield](/docs/bridging-and-switching#dhcpv6-snooping--dhcpv6-shield) 手册页。

## RA Guard

---

自 RouterOS v7.22 起，配备 Marvell Prestera 交换机的 MikroTik 设备可在硬件层面使用 RA Guard。交换机会创建一条动态 ACL 规则，捕获相关的 IPv6 数据包，并将其重定向到主 CPU 以便进一步处理。如需查看更详细的信息，请访问 [RA Guard](/docs/bridging-and-switching#ra-guard) 手册页。

## Mirroring

---

镜像是一项功能，允许网络交换机复制流经它的所有数据，并将副本发送到另一个指定端口，即 `mirror-target`。该功能在配置 tap 设备时很有用，可借助单独的设备分析网络流量。您可以通过指定源端口来简单地配置镜像（参见 `/interface/ethernet/switch/port` 中的 `mirror-egress` 和 `mirror-ingress`），也可以根据不同条件配置更高级的镜像（参见 `/interface/ethernet/switch/rule` 中的 `mirror`）。

需要注意的是，`mirror-target` 端口必须位于同一台交换机上。您可以查看设备框图，或进入 `/interface/ethernet` 菜单，确认各接口的连接位置。配置时，不必将 `mirror-target` 接口添加到源端口所在的同一硬件卸载网桥中。`mirror-target` 端口可以是独立接口（未配置为网桥端口），也可以位于网桥配置中。在网桥中使用 `mirror-target` 时，请注意数据和镜像流量可能在同一 LAN 上传输。此时，可考虑使用 RSPAN（Remote Switch Port Analyzer），将镜像流量封装到单独的 VLAN 中，再通过网络传输。

此外，还可以将 `mirror-target` 端口设置为特殊值“cpu”，表示复制的数据包将被发送到交换芯片的 CPU 端口。

### 配置示例 {#configuration-examples}

---

#### 基于端口的镜像 {#port-based-mirroring}

从 RouterOS 7.15 版本开始，可以配置多个源端口，并有选择地决定是镜像入站流量、出站流量，还是两者都镜像。在本示例中，**ether2** 接口的入站和出站流量都会被复制并发送到 **ether3** 接口，以便进行监控或分析。

```ros
# Since RouterOS v7.15
/interface/ethernet/switch/port
set ether2 mirror-egress=yes mirror-ingress=yes
/interface/ethernet/switch
set switch1 mirror-target=ether3

# Older RouterOS:
/interface/ethernet/switch
set switch1 mirror-source=ether2 mirror-target=ether3
```

#### 基于 VLAN 的镜像 {#vlan-based-mirroring}

使用 ACL 规则，可以通过 `ports` 设置镜像来自多个接口的数据包。此外，还可以指定更详细的条件，例如 VLAN ID、MAC/IP 地址或 TCP/UDP 端口。仅 **ingress** 数据包会被镜像到 `mirror-target` 接口。本示例将镜像来自 **ether2** 接口的传入 VLAN 11 流量，并将副本发送到 **ether3** 接口。要使用带有 `vlan-id` 匹配器的 ACL 规则，需要启用 [bridge vlan-filtering](/docs/bridging-and-switching#bridge-vlan-filtering)。

```ros
/interface/bridge
set bridge1 vlan-filtering=yes
/interface/ethernet/switch
set switch1 mirror-target=ether3
/interface/ethernet/switch/rule
add mirror=yes ports=ether1 switch=switch1 vlan-id=11
```

#### 基于 MAC 的镜像 {#mac-based-mirroring}

本示例将镜像来自 **ether1** 接口、MAC 目的地址或源地址为 64:D1:54:D9:27:E6 的传入流量，并将副本发送到 **ether3** 接口。

```ros
/interface/ethernet/switch
set switch1 mirror-target=ether3
/interface/ethernet/switch/rule
add mirror=yes ports=ether1 switch=switch1 dst-mac-address=64:D1:54:D9:27:E6/FF:FF:FF:FF:FF:FF
add mirror=yes ports=ether1 switch=switch1 src-mac-address=64:D1:54:D9:27:E6/FF:FF:FF:FF:FF:FF
```

#### 基于 IP 的镜像 {#ip-based-mirroring}

此示例将镜像来自 **ether1** 接口、IP 目标地址或源地址为 192.168.88.0/24 的入站流量，并将副本发送至 **ether3** 接口。

```ros
/interface/ethernet/switch
set switch1 mirror-target=ether3 mirror-source=none
/interface/ethernet/switch/rule
add mirror=yes ports=ether1 switch=switch1 src-address=192.168.88.0/24
add mirror=yes ports=ether1 switch=switch1 dst-address=192.168.88.0/24
```

还有其他选项，请查看 [ACL 部分](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#switch-rules-acl)，了解可用于匹配数据包的所有参数。

#### 远程交换机端口分析器 {#remote-switch-port-analyzer}

此示例将镜像来自 **ether2** 接口的入站和出站流量，副本将使用 999 作为 VLAN ID 封装到 802.1Q VLAN 中，数据包将发送至 **ether3** 接口。如果原始流量已带 VLAN 标签，RSPAN 将再添加一层 VLAN 标签作为外层标签。这会导致镜像流量被打上两次标签。如果 `mirror-target` 端口包含在 vlan-filtering 网桥中，则对于 RSPAN，无需在 `/interface/bridge/vlan` 菜单下将该接口设为带标签的 VLAN 成员。

```ros
/interface/ethernet/switch/port
set ether2 mirror-egress=yes mirror-ingress=yes
/interface/ethernet/switch
set switch1 mirror-target=ether3 rspan=yes rspan-egress-vlan-id=999 rspan-ingress-vlan-id=999
```

### 属性参考 {#property-reference}

**Sub-menu:** `/interface/ethernet/switch`

| Property | Description |
| :-- | :-- |
| **mirror-target** (*cpu \| name \| none*; Default: **none**) | Selects a single mirroring target port. Packets from `mirror-egress` and `mirror-ingress` (`/interface/ethernet/switch/port`) and mirror (`/interface/ethernet/switch/rule`) will be sent to the selected port. |
| **rspan** (*no \| yes*; Default: **no**) | Enables the Remote Switch Port Analyzer (RSPAN) feature on `mirror-target`. Traffic marked for ingress or egress mirroring is carried over a specified remote analyzer VLAN - `rspan-egress-vlan-id` and `rspan-ingress-vlan-id`. |
| **rspan-egress-vlan-id** (*integer: 1..4095*; Default: **1**) | Selects the VLAN ID for marked egress traffic. Only applies when `rspan` is enabled. |
| **rspan-ingress-vlan-id** (*integer: 1..4095*; Default: **1**) | Selects the VLAN ID for marked ingress traffic. Only applies when `rspan` is enabled. |

**Sub-menu:** `/interface/ethernet/switch/port`

| Property | Description |
| :-- | :-- |
| **mirror-egress** (*no \| yes*; Default: **no**) | Whether to send an egress packet copy to the `mirror-target` port. |
| **mirror-ingress** (*no \| yes*; Default: **no**) | Whether to send an ingress packet copy to the `mirror-target` port. |

**Sub-menu:** `/interface/ethernet/switch/rule`

| Property | Description |
| :-- | :-- |
| **mirror** (*no \| yes*; Default: **no**) | Whether to send a packet copy to `mirror-target` port. |

## 流量整形 {#traffic-shaping}

---

可以使用 ACL 规则限制匹配特定参数的入站流量，也可以按端口限制入站/出站流量。监管器用于入站流量，整形器用于出站流量。入站监管器通过丢弃数据包来控制接收的流量。所有超过所定义限制的流量都将被丢弃。这可能影响终端主机上的 TCP 拥塞控制机制，实际达到的带宽可能低于所定义的带宽。出站整形器会尝试将超过限制的数据包排队，而不是将其丢弃。最终，当输出队列满时，它也会丢弃数据包；不过，它应能更好地利用所定义的吞吐量。

### 基于端口的流量监管器与整形器 {#port-based-traffic-police-and-shaper}

```ros
/interface/ethernet/switch/port
set ether1 ingress-rate=10M egress-rate=5M
```

### 基于 MAC 的流量监管器 {#mac-based-traffic-policer}

```ros
/interface/ethernet/switch/rule
add ports=ether1 switch=switch1 src-mac-address=64:D1:54:D9:27:E6/FF:FF:FF:FF:FF:FF rate=10M
```

### 基于 VLAN 的流量监管器 {#vlan-based-traffic-policer}

```ros
/interface/bridge
set bridge1 vlan-filtering=yes
/interface/ethernet/switch/rule
add ports=ether1 switch=switch1 vlan-id=11 rate=10M
```

:::danger
启用 `vlan-filtering` 后，将过滤掉发往 CPU 的流量。启用 VLAN 过滤前，请确保已设置好[管理端口](/docs/bridging-and-switching#management-access-configuration)。
:::

### 基于协议的流量监管器 {#protocol-based-traffic-policer}

```ros
/interface/ethernet/switch/rule
add ports=ether1 switch=switch1 mac-protocol=ipx rate=10M
```

还有其他选项，请查看 [ACL 部分](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#switch-rules-acl)，了解可用于匹配数据包的所有参数。

:::warning
Switch Rule 表用于 QoS 功能。有关每台设备支持的规则数量，请参阅[此表](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#models)。
:::

:::danger
由于硬件限制，当 10Gbps 交换机端口以 10/100Mbps、1/2.5/5Gbps 速率连接时，`egress-rate` 和 `storm-rate` 设置在这些端口上无法正常工作。此限制适用于 98DX224S、98DX226S、98DX2528、98DX3236 交换芯片。
:::

## 流量风暴控制 {#traffic-storm-control}

---

自 RouterOS v6.42 起，可以启用流量风暴控制。当某些帧在网络中持续泛洪时，就可能出现流量风暴。风暴控制设置通常配置在非上行端口上，以限制这些特定端口上的入站风暴流量。通过最大限度地降低流量风暴对整个网络的影响，这有助于保护整个交换机及其连接的端口。

例如，如果形成了网络环路且未使用环路避免机制（例如 [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol)），广播或组播帧可能迅速淹没网络，导致网络性能下降甚至网络完全瘫痪。使用配备 Marvell Prestera 交换芯片的 MikroTik 设备，可以限制广播、未知组播和未知单播流量。当交换机中没有目标 MAC 地址对应的主机表项时，该流量会被视为未知单播流量。当交换机在 `/interface/bridge/mdb` 菜单中没有组播组表项时，该流量会被视为未知组播流量。风暴控制设置应应用于入口端口；出口流量将受到限制。

![Traffic Storm](/img/f275b4060eca4083.webp)

:::warning
风暴控制参数以链路速度的百分比（%）指定。如果链路速度为 1Gbps，则将 `storm-rate` 指定为 `10` 时，仅允许转发 100Mbps 的广播、未知组播和/或未知单播流量。
:::

**Sub-menu:** `/interface/ethernet/switch/port`

| 属性 | 说明 |
| :-- | :-- |
| **limit-broadcasts** (*yes \| no*; 默认：**yes**) | 限制交换机端口上的广播流量。 |
| **limit-unknown-multicasts** (*yes \| no*; 默认：**no**) | 限制交换机端口上的未知组播流量。 |
| **limit-unknown-unicasts** (*yes \| no*; 默认：**no**) | 限制交换机端口上的未知单播流量。 |
| **storm-rate** (*integer 0..100*; 默认：**100**) | 将广播、未知组播和/或未知单播流量限制为链路速率的百分比。 |

:::danger
配备 98DX224S、98DX226S、98DX2528、98DX3236 交换机芯片的设备无法区分未知组播流量与所有组播流量。例如，当使用 `limit-unknown-multicasts` 和 `storm-rate` 时，CRS326-24G-2S+ 将限制所有组播流量。对于其他设备，例如 CRS317-1G-16S+，`limit-unknown-multicasts` 参数将仅限制未知组播流量（即地址不在 `/interface/bridge/mdb).` 中）
:::

例如，要将 ether1（1Gbps）上的广播和未知单播流量限制为 1%（10Mbps），请使用以下命令：

```ros
/interface/ethernet/switch/port
set ether1 storm-rate=1 limit-broadcasts=yes limit-unknown-unicasts=yes
```

:::warning
由于硬件限制，当 10Gbps 交换机端口的链路速率为 10/100Mbps、1/2.5/5Gbps 时，`egress-rate` 和 `storm-rate` 设置无法正常工作。这适用于 98DX224S、98DX226S、98DX2528、98DX3236 交换机芯片。
:::

## MPLS 硬件卸载 {#mpls-hardware-offloading}

---

从 RouterOS v6.41 起，可以将某些 MPLS 功能卸载到交换芯片。为实现硬件卸载，交换机在 PE-P-PE 组网中必须充当 P（Provider）路由器。配置示例请参阅 [LDP 配置示例](/docs/user-guides/routing-and-networking-protocols/mpls/ldp#example-setup)。仅当 LDP 接口配置为交换机物理接口（例如 Ethernet、SFP、SFP+）时，才会进行硬件卸载。

:::warning
目前，仅使用 RouterOS v6.41 及更新版本的 `CRS317-1G-16S+` 和 `CRS309-1G-8S+` 能够对某些 MPLS 功能进行硬件卸载。`CRS317-1G-16S+` 和 `CRS309-1G-8S+` 的内置交换芯片无法从数据包中弹出 MPLS 标签；在 PE-P-PE 组网中，要实现硬件卸载，必须使用 explicit null，或者在 MPLS 网络中禁用 TTL 传播。

**注意：** 自 RouterOS v7 起，已移除 MPLS 硬件卸载。
:::

## 交换机规则（ACL） {#switch-rules-acl}

---

访问控制列表（ACL）包含入方向策略引擎和出方向策略引擎。有关每台设备支持多少条规则，请参阅[此表](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#models)。它是一款高级工具，可基于二层、三层和四层协议头字段条件，以线速进行数据包过滤、转发和修改。

对每个收到的数据包都会逐条检查 ACL 规则，直到找到匹配项。如果有多条规则都可能匹配，则只会触发第一条规则。不带任何动作参数的规则即为接受该数据包的规则。

启用 IGMP snooping、DHCP snooping、RoMON、PTP 或 loop-protect 等功能会自动创建动态 ACL 规则。每条动态规则都带有 `comment`，用于标明创建该规则的功能，因此可在 ACL 表中区分它们。将流量重定向或复制到 CPU 的动态规则使用 CPU 高优先级队列。添加新的 ACL 条目时，应考虑这些规则。创建新规则时使用 `place-before` 属性，或使用 `move` 命令调整 ACL 规则顺序。

:::warning
使用三层或四层匹配器时，并不需要将 `mac-protocol` 设置为特定的 IP 版本，但在过滤任何 IP 数据包时，建议设置 `mac-protocol=ip` 或 `mac-protocol=ipv6`。
:::

:::danger
当交换机的 ACL 规则被修改（例如添加、删除、禁用、启用或移动）时，现有的交换机规则会在短时间内失效。这可能导致在修改 ACL 规则期间出现部分数据包泄漏。
:::

**Sub-menu:** `/interface/ethernet/switch/rule`

| Property | Description |
| :-- | :-- |
| **copy-to-cpu** (*no \| yes*; Default: **no**) | Clones the matching packet and sends it to the CPU. |
| **cpu-high-priority** (*no \| yes*; Default: **no**) | Sends the matching packets to the CPU high-priority queue (`queue1`). Requires `redirect-to-cpu=yes` or `copy-to-cpu=yes` in the same rule. See [To CPU QoS](/docs/bridging-and-switching/quality-of-service#to-cpu-qos). |
| **disabled** (*yes \| no*; Default: **no**) | Enables or disables the ACL entry. |
| **dscp** (*0..63*) | Matching the DSCP field of the packet (only applies to IPv4 packets). |
| **dst-address** (*IP address/Mask*) | Matching destination IPv4 address and mask. If `mac-protocol=arp` is specified, matches the destination IP in ARP packets. Without `mac-protocol`, matches only IPv4 packets. |
| **dst-address6** (*IPv6 address/Mask*) | Matching destination IPv6 address and mask. |
| **dst-mac-address** (*MAC address/Mask*) | Matching destination MAC address and mask. |
| **dst-port** (*0..65535*) | Matching destination protocol port number (applies to IPv4 and IPv6 packets if `mac-protocol` is not specified). |
| **flow-label** (*0..1048575*) | Matching IPv6 flow label. |
| **mac-protocol** (*802.2 \| arp \| capsman \| dot1x \| homeplug-av \| ip \| ipv6 \| ipx \| lacp \| lldp \| loop-protect \| macsec \| mpls-multicast \| mpls-unicast \| mvrp \| packing-compr \| packing-simple \| pppoe \| pppoe-discovery \| rarp \| romon \| service-vlan \| vlan \| or 0..65535 \| or 0x0000-0xffff*) | Matching a particular MAC protocol specified by protocol name or number |
| **mirror** (*no \| yes*) | Clones the matching packet and sends it to the mirror-target port. |
| **new-dst-ports** (*ports \| bond \| all*) | Changes the destination port to the specified value: <br/><ul><li>If the setting is left empty (e.g. <code>new-dst-ports=""</code>), the packet will be dropped;</li><li>If a port or <a href="/docs/bridging-and-switching/marvell-prestera-switch-chip-features#bonding" rel="nofollow"> hardware-offloaded bonding </a>interface is specified, the packet will be redirected to that port. Only a single port or bond interface is supported;</li><li>if you use the <code>all</code> argument, packet will be allowed to pass through to the egress processing without being dropped;</li><li>If this parameter is not used, the packet will be accepted as is.</li></ul> |
| **new-qos-profile** (*QoS profile name*) | Assigns the matched packets to the named QoS profile. To send traffic to the CPU high-priority queue, use `cpu-high-priority=yes` instead. |
| **new-vlan-id** (*0..4095*) | Changes the VLAN ID to the specified value. Requires `vlan-filtering=yes`. |
| **new-vlan-priority** (*0..7*) | Changes the VLAN priority (priority code point). Requires `vlan-filtering=yes`. This is a legacy option, use `new-qos-profile` instead. |
| **new-vrf** (*vrf name*) | Assigns ingress traffic to a specified VRF. Requires [hardware-offloaded VRF](/docs/bridging-and-switching/l3-hardware-offloading#l3hw-feature-support) support on the switch chip. On VRF-unaware switches (98DX3xxx and 98DX2xxx series), setting `new-vrf` to anything other than `main` will be treated as `redirect-to-cpu=yes`. |
| **ports** (*ports \| bond*) | Matching switch interfaces where the rule will apply to incoming traffic. Multiple ports and [hardware-offloaded bonding](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#bonding) interfaces can be selected. Note that the `switch1-cpu` port cannot be selected. If `ports` property is left empty, the rule will apply to all switch interfaces. |
| **protocol** (*dccp \| ddp \| egp \| encap \| etherip \| ggp \| gre \| hmp \| icmp \| icmpv6 \| idpr-cmtp \| igmp \| ipencap \| ipip \| ipsec-ah \| ipsec-esp \| ipv6 \| ipv6-frag \| ipv6-nonxt \| ipv6-opts \| ipv6-route \| iso-tp4 \| l2tp \| ospf \| pim \| pup \| rdp \| rspf \| rsvp \| sctp \| st \| tcp \| udp \| udp-lite \| vmtp \| vrrp \| xns-idp \| xtp \| or 0..255*) | Matching a particular IP protocol specified by protocol name or number. Only applies to IPv4 packets if `mac-protocol` is not specified. To match certain IPv6 protocols, use the `mac-protocol=ipv6` setting. |
| **rate** (*0..4294967295*) | Sets ingress traffic limitation (bits per second) for matched traffic. |
| **redirect-to-cpu** (*no \| yes*) | Changes the destination port of a matching packet to the CPU. |
| **src-address** (*IP address/Mask*) | Matching source IPv4 address and mask. If `mac-protocol=arp` is specified, matches the source IP in ARP packets. Without `mac-protocol`, matches only IPv4 packets. |
| **src-address6** (*IPv6 address/Mask*) | Matching source IPv6 address and mask. |
| **src-mac-address** (*MAC address/Mask*) | Matching source MAC address and mask. |
| **src-port** (*0..65535*) | Matching source protocol port number (applies to IPv4 and IPv6 packets if `mac-protocol` is not specified). |
| **switch** (*switch group*) | Matching switch group on which the rule will apply. |
| **traffic-class** (*0..255*) | Matching IPv6 traffic class. |
| **vlan-id** (*0..4095*) | Matching VLAN ID. Requires `vlan-filtering=yes`. |
| **vlan-header** (*not-present \| present*) | Matching VLAN header, whether the VLAN header is present or not. Requires `vlan-filtering=yes`. |
| **vlan-priority** (*0..7*) | Matching VLAN priority (priority code point). |

### Action parameters

- copy-to-cpu
- redirect-to-cpu
- cpu-high-priority
- mirror
- new-dst-ports (can be used to drop packets)
- new-vlan-id
- new-vlan-priority (legacy, use new-qos-profile instead)
- new-vrf
- new-qos-profile
- keep-qos-fields
- rate

### Layer2 condition parameters

- dst-mac-address
- mac-protocol
- src-mac-address
- vlan-id
- vlan-header
- vlan-priority

### Layer3 condition parameters

- dscp
- protocol
- IPv4 conditions:
  - dst-address
  - src-address
- IPv6 conditions:
  - dst-address6
  - flow-label
  - src-address6
  - traffic-class

### Layer4 condition parameters

- dst-port
- src-port

:::warning
For VLAN-related matchers or VLAN-related action parameters to work, you need to enable `vlan-filtering` on the bridge interface and make sure that hardware offloading is enabled on those ports, otherwise, these parameters will not have any effect.
:::
:::warning
When bridge interface `ether-type` is set to `0x8100`, then VLAN-related ACL rules are relevant to frames tagged using regular/customer VLAN (TPID 0x8100); this includes `vlan-id` and `new-vlan-id`. When bridge interface `ether-type` is set to `0x88a8`, then ACL rules are relevant to frames tagged with 802.1ad service tag (TPID 0x88a8).
:::

### Rule counters

Each ACL rule counts the number of packets and bytes it has matched. These counters allow verifying whether a rule is working as expected and how much traffic it handles.

Counters are not displayed by the default `print` command, use `print stats` in the `/interface/ethernet/switch/rule` menu to display them:

```ros
[admin@MikroTik] > /interface/ethernet/switch/rule/print stats
Columns: SWITCH, COPY-TO-CPU, REDIRECT-TO-CPU, BYTES, PACKETS
# SWITCH   COPY-TO-CPU  REDIRECT-TO-CPU  BYTES  PACKETS
;;; count incoming ICMP
0 switch1  yes          no               68716      366
;;; drop ICMP to 192.168.99.1
1 switch1  no           no                   0        0
```

In this example, the first rule has matched 366 packets (68716 bytes), while the second rule has not matched any traffic yet.

Use the `reset-counters` command to clear the counters of selected rules, or `reset-counters [find]` to clear the counters of all rules at once:

```ros
[admin@MikroTik] > /interface/ethernet/switch/rule/reset-counters 0
```

WinBox shows the same counters in the **Statistics** tab of a rule window, together with the byte and packet rate graphs. The **Reset Counters** and **Reset All Counters** commands are in the rule window. Switches that do not count ACL traffic do not show the counters or the reset commands.

## Port Security

---

It is possible to limit allowed MAC addresses on a single switch port. For example, to allow the 64:D1:54:81:EF:8E MAC address on a switch port, start by switching multiple ports together. In this example, 64:D1:54:81:EF:8E is going to be located behind **ether1**.

Create an ACL rule to allow the given MAC address and drop all other traffic on **ether1** (for ingress traffic):

```ros
/interface/ethernet/switch/rule
add ports=ether1 src-mac-address=64:D1:54:81:EF:8E/FF:FF:FF:FF:FF:FF switch=switch1
add new-dst-ports="" ports=ether1 switch=switch1
```

Egress traffic can still contain information that should not reach devices with unknown MAC addresses.  
Assuming the ports are switched, disable MAC learning and disable unknown unicast flooding on **ether1**:

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 hw=yes learn=no unknown-unicast-flood=no
add bridge=bridge1 interface=ether2 hw=yes
```

With MAC learning disabled, you need to add a static host entry for 64:D1:54:81:EF:8E (for egress traffic):

```ros
/interface/bridge/host
add bridge=bridge1 interface=ether1 mac-address=64:D1:54:81:EF:8E
```

:::warning
Broadcast and multicast traffic will still be sent out from **ether1**. You can use the `broadcast-flood` and `unknown-multicast-flood` parameters to prevent it. Note that some solutions might depend on these settings, such as streaming protocols and DHCP.
:::

## Dual Boot

---

The “dual boot” feature allows you to choose which operating system you prefer to use on CRS3xx series switches, RouterOS or SwOS. The Device operating system could be changed using:

- Command-line (`/system/routerboard/settings/set boot-os=swos`)
- Winbox
- Webfig
- Serial Console

More details about SwOS are described here: [SwOS manual](https://help.mikrotik.com/docs/display/SWOS/SwOS).

:::warning
To check if a model supports booting into SwOS, refer to the [SwOS Model table](https://help.mikrotik.com/docs/spaces/SWOS/pages/76415036/CRS3xx+and+CSS3xx+series+Manual#CRS3xxandCSS3xxseriesManual-Models) and the product page under Specifications "Operating System".
:::

## Configuring SwOS using RouterOS

---

Since RouterOS 6.43 it is possible to load, save and reset SwOS configuration, as well as upgrade SwOS and set an IP address for the CRS3xx series switches by using RouterOS:

- Save configuration with `/system/swos/save-config`.

:::warning
The configuration will be saved on the same device with `swos.config` as a filename. Make sure you download the file from your device since the configuration file will be removed after a reboot.
:::

- Load configuration with `/system/swos/load-config`.
- Change password with `/system/swos/password`.
- Reset configuration with `/system/swos/reset-config`.
- Upgrade SwOS from RouterOS using `/system/swos/upgrade`.

:::warning
The upgrade command will automatically install the latest available SwOS primary backup version, make sure that your device has access to the Internet in order for the upgrade process to work properly. When the device is booted into SwOS, the version number will include the letter "p", indicating a primary backup version. You can then install the latest available SwOS secondary main version from the SwOS "Upgrade" menu.
:::

:::warning
Starting from RouterOS version 7.17, device-mode restricts SwOS/RouterOS transition for dual-boot; in order to enable: `/system/device-mode/update` routerboard=yes
:::

| Property | Description |
| :-- | :-- |
| **address-acquisition-mode** (*dhcp-only \| dhcp-with-fallback \| static*; Default: **dhcp-with-fallback**) | Changes address acquisition method: dhcp-only - uses only a DHCP client to acquire an address <br/> dhcp-with-fallback - for the first 10 seconds, it will try to acquire an address using a DHCP client. If the request is unsuccessful, then the address falls back to static as defined by the static-ip-address property <br/> static - the address is set as defined by the static-ip-address property |
| **allow-from** (*IP/Mask*; Default: **0.0.0.0/0**) | IP address or a network from which the switch is accessible. By default, the switch is accessible by any IP address. |
| **allow-from-ports** (*name*; Default: ) | List of switch ports from which the device is accessible. By default, all ports are allowed to access the switch |
| **allow-from-vlan** (*integer: 0..4094*; Default: **0**) | VLAN ID from which the device is accessible. By default, all VLANs are allowed |
| **identity** (*name*; Default: **Mikrotik**) | Name of the switch (used for the Mikrotik Neighbor Discovery protocol) |
| **static-ip-address** (*IP*; Default: **192.168.88.1**) | IP address of the switch in case the address-acquisition-mode is either set to dhcp-with-fallback or static. By setting a static IP address, the address acquisition process does not change, which is DHCP with fallback by default. This means that the configured static IP address will become active only when there are going to be no DHCP servers in the same broadcast domain |

## See also

[Basic VLAN switching](/docs/bridging-and-switching/user-guides/basic-vlan-switching)

[Bridge Hardware Offloading](/docs/bridging-and-switching#bridge-hardware-offloading)

[L3HW Route Hardware Offloading](/docs/bridging-and-switching/l3-hardware-offloading)

[Quality of Service](/docs/bridging-and-switching/quality-of-service)

[Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol)

[MTU on RouterBOARD](/docs/hardware/mtu-in-routeros)

[Layer2 misconfiguration](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)

[Bridge VLAN Table](/docs/bridging-and-switching/user-guides/bridge-vlan-table)

[Bridge IGMP/MLD snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)

[Multi-chassis Link Aggregation Group](/docs/high-availability-solutions/multi-chassis-link-aggregation-group)
