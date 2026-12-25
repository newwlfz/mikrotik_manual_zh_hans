---
sidebar_key: "bridging-and-switching/marvell-prestera-switch-chip-features"
sidebar_position: 1
title: "Marvell Prestera 交换芯片特性"
description: "搭载 Marvell Prestera 交换芯片的 MikroTik 设备：二层和三层硬件卸载、VLAN、bonding、端口隔离、镜像、流量整形、风暴控制、交换规则（ACL）、端口安全和 SwOS 双启动。"
tags:
  - 'crs3xx'
  - 'crs5xx'
  - 'crs4xx'
  - 'crs8xx'
  - 'prestera'
source: https://manual.mikrotik.com/docs/bridging-and-switching/marvell-prestera-switch-chip-features
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T04:00:30.262Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "llm"
sidebar_label: "Marvell Prestera 交换芯片特性"
---

部分 MikroTik 设备采用高性能、功能丰富的 Marvell Prestera 以太网交换芯片。这些设备适用于多种以太网应用：非管理型交换机、二层管理型交换机、运营商交换机、VLAN 间路由器和有线统一数据包处理器。

:::warning
本页仅适用于配备 Marvell Prestera 交换芯片的 MikroTik 设备，不适用于 [CRS1xx/CRS2xx 系列交换机](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)。
:::

## 功能 {#features}

<WideTable>

| 功能 | 说明 |
| :-- | :-- |
| **转发** | <ul class="bullets"><li>可配置端口用于交换或路由</li><li>完整的无阻塞线速交换</li><li>用于二层单播转发的大容量单播 FDB</li><li>转发数据库基于 IVL 工作</li><li>支持巨型帧</li><li>支持 IGMP/MLD Snooping</li><li>支持 DHCP Snooping，可自定义 Option 82（Circuit ID、Remote ID）</li><li>支持 DHCPv6 Snooping，可自定义 Option 18（Interface ID）和 Option 37（Remote ID）</li><li>支持 RA Guard</li></ul> |
| **路由** | <ul><li>三层硬件卸载：<ul><li>IPv4、IPv6 单播路由</li><li>支持 Ethernet、Bridge、Bonding 和 VLAN 接口</li><li>ECMP</li><li>Blackholes</li><li>卸载的 Fasttrack 连接 <sup>1</sup></li><li>针对 Fasttrack 连接的卸载 NAT <sup>1</sup></li><li>硬件卸载的 VRF <sup>1</sup></li><li>VRRP <sup>1</sup></li><li>多个 MTU 配置文件</li></ul></li></ul><br/><strong>重要提示：</strong>1. 仅适用于<a href="/docs/bridging-and-switching/l3-hardware-offloading#l3hw-device-support">部分交换机型号</a><br/> |
| **Spanning Tree Protocol** | <ul class="bullets"><li>STP</li><li>RSTP</li><li>MSTP</li><li>边缘端口、BPDU Guard、Root Guard</li></ul> |
| **镜像** | <ul class="bullets"><li>多种镜像类型：<ul class="bullets"><li>基于端口的镜像</li><li>基于 VLAN 的镜像</li><li>基于 MAC 的镜像</li><li>远程交换机端口分析器（RSPAN）</li></ul></li></ul> |
| **VLAN** | <ul class="bullets"><li>完全兼容 IEEE802.1Q 和 IEEE802.1ad VLAN</li><li>4k 个活动 VLAN</li><li>灵活的 VLAN 分配：<ul class="bullets"><li>基于端口的 VLAN</li><li>基于协议的 VLAN</li><li>基于 MAC 的 VLAN</li></ul></li><li>VLAN 过滤</li><li>入口 VLAN 转换</li><li>Multiple VLAN Registration Protocol（MVRP）</li></ul> |
| **Bonding** | <ul class="bullets"><li>支持 802.3ad（LACP）、balance-xor 和 active-backup 模式</li><li>每个 bonding 接口最多 8 个成员端口</li><li>硬件自动故障切换和负载均衡</li><li>MLAG</li></ul> |
| **服务质量（QoS）** | <ul class="bullets"><li>每个端口 8 个输出队列</li><li>DSCP 和 802.1p PCP 映射</li><li>基于端口的二层和三层信任设置</li><li>基于端口和队列的出向速率限制器</li><li>基于策略的 QoS，配合 ACL 规则</li><li>严格优先级（SP）和整形亏空加权轮询（SDWRR）队列调度</li><li>增强传输选择（ETS）调度</li><li>加权随机早期检测（WRED）<sup>1</sup></li><li>显式拥塞通知（ECN）<sup>1</sup></li><li>基于优先级的流量控制（PFC）<sup>1</sup></li><li>资源分配控制（基于队列、共享池和组播），并提供全面的监控能力</li><li>兼容 Dante 环境</li><li>兼容 RDMA over Converged Ethernet（RoCE）环境 <sup>1</sup></li><li>入口流量限制（基于端口或配合 ACL 规则）</li><li>流量风暴控制</li></ul><br/><strong>重要提示：</strong>1. 仅适用于<a href="/docs/bridging-and-switching/quality-of-service#qos-device-support">部分交换机型号</a><br/> |
| **端口隔离** | <ul class="bullets"><li>适用于 Private VLAN 实现</li></ul> |
| **访问控制列表** | <ul class="bullets"><li>入口 ACL 表</li><li>基于端口以及 L2、L3、L4 协议头字段进行分类</li><li>ACL 动作包括对协议头字段的过滤、转发和修改</li></ul> |
| **PTP** | <ul class="alternate"><li>两步法 Ordinary Clock 和 Boundary Clock。</li><li>硬件时间戳，确保纳秒（ns）级时钟同步。</li><li>IPv4 和二层（L2）组播传输模式。</li><li>端到端（E2E）和对等（P2P）延迟机制。</li><li>IEEE 1588-2008（PTPv2）。</li><li>支持的配置文件：<ul><li>802.1AS：面向音视频桥接（AVB）和时间敏感网络（TSN）的定时与同步。</li><li>AES67：高性能音频 IP 互操作性。</li><li>G.8275.1：PTP 感知网络中的频率和相位同步。</li><li>SMPTE：专业广播环境中的音视频同步。</li></ul></li></ul><br/><strong>重要提示：</strong>PTP 支持取决于硬件，请参阅<a href="/docs/system-information-and-utilities/precision-time-protocol#supported-devices">支持的设备</a>列表<br/> |

:::info
有关三层硬件卸载功能的支持情况和硬件限制，请参阅 [L3HW 设备支持](/docs/bridging-and-switching/l3-hardware-offloading#l3hw-device-support)。
:::

:::note
有关 QoS 硬件卸载功能的支持和硬件限制，请参阅[服务质量](/docs/bridging-and-switching/quality-of-service)手册。
:::

</WideTable>

## Models

下表列出了 Cloud Router Switch 型号与带有 Marvell Prestera 交换芯片的 CCR 路由器之间的主要区别。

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

要设置端口交换，请参阅[网桥硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)。

:::danger
只能有一个网桥启用硬件卸载。使用网桥端口的 `hw=yes/no` 参数选择由哪个网桥使用硬件卸载。其他网桥的端口由 CPU 转发。
:::

:::warning
网桥的 STP、RSTP 和 MSTP、IGMP snooping、DHCP snooping 以及 VLAN filtering 设置不影响硬件卸载。绑定接口同样支持硬件卸载，请参阅 [Bonding](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#bonding)。
:::

## VLAN

网桥在网桥内部提供感知 VLAN 的二层转发和 VLAN 标签更改。借助这些功能，网桥的工作方式更接近传统以太网交换机，并且避免了将隧道类 VLAN 接口桥接时出现的生成树兼容性问题。强烈建议使用网桥 VLAN filtering，以符合 STP (802.1D) 和 RSTP (802.1w) 标准；在 RouterOS 中支持 MSTP (802.1s) 也需要启用该功能。

### VLAN 过滤 {#vlan-filtering}

架构和配置步骤请参阅 [Bridge VLAN filtering](/docs/bridging-and-switching#bridge-vlan-filtering)。

#### 支持的 VLAN 实现 {#supported-vlan-implementations}

交换芯片可卸载多种 VLAN 分配方式：

- **基于端口的 VLAN：** 请参阅 [网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering) 中的分步配置。
- **基于协议的 VLAN：** 交换规则根据网络协议分配 VLAN ID。
- **基于 MAC 的 VLAN：** 交换规则根据源 MAC 地址分配 VLAN ID。

### 基于 MAC 的 VLAN 配置 {#mac-based-vlan-configuration}

:::warning 硬件和转发限制

- **规则容量：** 此功能使用交换机规则表。有关设备支持的规则数量，请参阅 [型号](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#models) 表。
- **CPU 转发限制：** 基于 MAC 的 VLAN 仅适用于在硬件端口之间交换的流量。如果数据包被路由或转发到 CPU，则使用网桥端口的 `pvid`，而不是交换机规则的 `new-vlan-id`。
- **DHCP 冲突：** 当网桥上启用 `dhcp-snooping=yes` 时，基于 MAC 的 VLAN 匹配对 DHCP 数据包不起作用。
:::

#### 基于 MAC 的 VLAN 示例 {#mac-based-vlan-example}

通过创建启用硬件卸载的网桥来启用端口交换：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
```

将 VLAN 添加到网桥 VLAN 表并指定端口：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 untagged=ether7 vlan-ids=200,300,400
```

添加按源 MAC 地址分配 VLAN ID 的交换机规则：

```ros
/interface/ethernet/switch/rule
add switch=switch1 ports=ether7 \
    src-mac-address=A4:12:6D:77:94:43/FF:FF:FF:FF:FF:FF new-vlan-id=200
add switch=switch1 ports=ether7 \
    src-mac-address=84:37:62:DF:04:20/FF:FF:FF:FF:FF:FF new-vlan-id=300
add switch=switch1 ports=ether7 \
    src-mac-address=E4:16:34:A1:CD:18/FF:FF:FF:FF:FF:FF new-vlan-id=400
```

来自这些 MAC 地址的数据帧以 untagged 方式进入 ether7 时，会以带标签方式从 ether2 发出，标签为匹配规则的 VLAN ID。

#### 基于协议的 VLAN {#protocol-based-vlan}

:::warning

- 基于协议的 VLAN 使用交换机规则表。各设备支持的规则数量请参阅 [型号](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#models) 表。
- 基于协议的 VLAN 仅在交换机端口之间正常工作，在交换机端口与 CPU 之间不生效。当数据包被转发到 CPU 时，始终使用网桥端口的 `pvid`，而不是交换机规则的 `new-vlan-id`。
- 启用 DHCP snooping 时，基于协议的 VLAN 对 DHCP 数据包不起作用。
:::

通过创建启用硬件卸载的网桥来启用端口交换：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether6 hw=yes
add bridge=bridge1 interface=ether7 hw=yes
add bridge=bridge1 interface=ether8 hw=yes
```

将 VLAN 添加到网桥 VLAN 表并指定端口：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 untagged=ether6 vlan-ids=200
add bridge=bridge1 tagged=ether2 untagged=ether7 vlan-ids=300
add bridge=bridge1 tagged=ether2 untagged=ether8 vlan-ids=400
```

添加按 MAC 协议分配 VLAN ID 的交换规则：

```ros
/interface/ethernet/switch/rule
add mac-protocol=ip new-vlan-id=200 ports=ether6 switch=switch1
add mac-protocol=ipx new-vlan-id=300 ports=ether7 switch=switch1
add mac-protocol=0x80F3 new-vlan-id=400 ports=ether8 switch=switch1
```

#### VLAN 隧道（Q-in-Q） {#vlan-tunneling-q-in-q}

提供商网桥（IEEE 802.1ad）、标签堆叠 VLAN 过滤和硬件卸载可以同时使用。配置方法请参阅 [Q-in-Q](/docs/bridging-and-switching/vlan#q-in-q)。

:::danger
采用 Marvell-98DX3257 交换芯片的设备（例如 CRS354 系列）不支持在 1 Gbps 以太网接口上对其他 VLAN 类型（`0x88a8` 和 `0x9100`）进行 VLAN 过滤。
:::

### 入口 VLAN 转换 {#ingress-vlan-translation}

入口端口上的交换规则可以将一个 VLAN ID 转换为另一个 VLAN ID。本例使用两条规则，每个方向各一条，以实现双向通信。

创建网桥并将端口添加到其中，同时启用硬件卸载：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
/interface/bridge/port
add interface=ether1 bridge=bridge1 hw=yes
add interface=ether2 bridge=bridge1 hw=yes
```

添加在双向转换 VLAN ID 的交换机规则：

```ros
/interface/ethernet/switch/rule
add new-dst-ports=ether2 new-vlan-id=20 ports=ether1 switch=switch1 \
    vlan-id=10
add new-dst-ports=ether1 new-vlan-id=10 ports=ether2 switch=switch1 \
    vlan-id=20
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

来自 ether1 的 VLAN 10 数据帧现在以 VLAN 20 数据帧的形式从 ether2 发出，而来自 ether2 的 VLAN 20 数据帧则以 VLAN 10 数据帧的形式从 ether1 发出。

:::warning
双向通信仅在两个交换机端口之间有效。在更多端口之间转换 VLAN ID 可能导致流量泛洪或同一 VLAN 端口之间的错误转发。

**注意：**启用 `vlan-filtering` 后，网桥会过滤发往 CPU 的流量。启用 VLAN 过滤之前，请先设置[管理端口](/docs/bridging-and-switching#management-access-configuration)。
:::

## (R/M)STP

搭载 Marvell Prestera 交换芯片的 MikroTik 设备在硬件中运行 STP、RSTP 和 MSTP。详情请参阅 [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol) 手册；有关配置和监控选项，请参阅 [Bridging and Switching](/docs/bridging-and-switching) 页面。

## Bonding

搭载 Marvell Prestera 交换芯片的 MikroTik 设备支持 bonding 接口的硬件卸载。仅 `802.3ad`（LACP）、`balance-xor`（static LAG）和 `active-backup` bonding 模式支持硬件卸载；其他 bonding 模式由 CPU 处理。有关 bonding 接口的更多信息，请参阅 [Bonding](/docs/high-availability-solutions/bonding)。

要创建硬件卸载的 bonding 接口，请使用受支持的 bonding 模式创建 bonding 接口：

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=ether1,ether2
```

将 bonding 接口与其他接口一起添加到网桥：

```ros
/interface/bridge
add name=bridge
/interface/bridge/port
add bridge=bridge interface=bond1 hw=yes
add bridge=bridge interface=ether3 hw=yes
add bridge=bridge interface=ether4 hw=yes
```

:::warning
不要将已属于 bond 的接口添加到网桥。RouterOS 会接受此类网桥端口，但会使其保持非活动状态。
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
使用硬件卸载的 bonding 接口时，交换芯片始终将 Layer2+Layer3+Layer4 作为发送哈希策略。更改发送哈希策略不会生效。
:::

### 配置示例 - 带 bond 的 VLAN {#configuration-example---vlans-with-bonds}

本示例配置多台交换机，包含 bonding 接口和基于端口的 VLAN。示例中还包括 DHCP Server、VLAN 间路由、管理 IP 地址和无效 VLAN 过滤。

该网络使用两台 CRS326-24G-2S+、一台 CRS317-1G-16S+ 和一台 CCR1072-1G-8S+。

![Three switches and a router connected with bonds: SwitchA and SwitchC each connect to SwitchB with a two-port bond, SwitchB connects to the router with a four-port bond](/img/4664a0d68abb9987.webp)

SwitchA 和 SwitchC 为来自 ether1-ether8 的所有流量打上 VLAN ID 10 标签，为 ether9-ether16 的流量打上 VLAN ID 20 标签，为 ether17-ether24 的流量打上 VLAN ID 30 标签。仅能通过来自 SwitchA 或 SwitchC 上 ether1 的带 VLAN 99 标签的流量进行管理。所有设备也可通过路由器使用带 VLAN 99 标签的流量访问。SFP+ 端口为 VLAN trunk 端口，并绑定为 LAG 接口。

#### 配置 bonding {#configure-bonding}

当需要更大带宽时，可使用绑定接口。链路聚合组还能在交换机之间提供自动硬件故障转移和负载均衡。在绑定中使用两个 10 Gbps 接口时，理论带宽上限为 20 Gbps。确保所有绑定接口以相同速率连接。

:::info
使用硬件卸载的网桥时，交换机芯片会聚合流量而不占用 CPU。
:::

要在 SwitchA 和 SwitchB 之间以及 SwitchC 和 SwitchB 之间，用 sfp-sfpplus1 和 sfp-sfpplus2 创建 20 Gbps 绑定接口，请在 **SwitchA** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bonding
add mode=802.3ad name=bond_1-2 slaves=sfp-sfpplus1,sfp-sfpplus2
```

要在 SwitchB 和路由器之间创建 40 Gbps 绑定接口，并创建通往 SwitchA 和 SwitchC 的 20 Gbps 绑定接口，请在 **SwitchB** 上使用以下命令：

```ros
/interface/bonding
add mode=802.3ad name=bond_1-2 slaves=sfp-sfpplus1,sfp-sfpplus2
add mode=802.3ad name=bond_3-4 slaves=sfp-sfpplus3,sfp-sfpplus4
add mode=802.3ad name=bond_5-6-7-8 \
    slaves=sfp-sfpplus5,sfp-sfpplus6,sfp-sfpplus7,sfp-sfpplus8
```

路由器使用软件 bonding 接口。在 **Router** 上使用以下命令：

```ros
/interface/bonding
add mode=802.3ad name=bond_1-2-3-4 \
    slaves=sfp-sfpplus1,sfp-sfpplus2,sfp-sfpplus3,sfp-sfpplus4
```

:::info
Bonding 不会创建链路速率更高的接口。它会创建一个虚拟接口，在多个接口之间对流量进行负载均衡。详情请参阅 [LAG 接口与负载均衡](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#lag-interfaces-and-load-balancing)。
:::

#### 配置端口交换 {#configure-port-switching}

每台交换机上所有使用的端口必须一起切换。配置 bonding 时，请将 bonding 接口添加为网桥端口，而不是添加各个 bonded 端口。在 **SwitchA** 和 **SwitchC** 上使用以下命令：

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

将 SwitchB 的所有 bonding 接口添加到同一个网桥。在 **SwitchB** 上使用以下命令：

```ros
/interface/bridge
add name=bridge vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=bond_1-2
add bridge=bridge interface=bond_3-4
add bridge=bridge interface=bond_5-6-7-8
```

#### 配置管理 IP {#configure-management-ip}

创建带 IP 地址的管理接口，以保留对交换机的访问。这样还能保持交换机可访问以进行升级，因为无效的 VLAN 过滤会阻断发往交换机的其他流量。

在 **SwitchA**、**SwitchB** 和 **SwitchC** 上创建可路由的 VLAN 接口：

```ros
/interface/vlan
add interface=bridge name=MGMT vlan-id=99
```

在路由器上，在 bonding 接口上创建可路由的 VLAN 接口。在 **Router** 上使用以下命令：

```ros
/interface/vlan
add interface=bond_1-2-3-4 name=MGMT vlan-id=99
```

示例使用以下地址：

| Device | Address |
| :-- | :-- |
| Router | 192.168.99.1 |
| SwitchA | 192.168.99.2 |
| SwitchB | 192.168.99.3 |
| SwitchC | 192.168.99.4 |

在每个交换机的 VLAN 接口上添加 IP 地址（将 X 替换为交换机编号）：

```ros
/ip/address
add address=192.168.99.X/24 interface=MGMT
```

在交换机上添加默认网关和 DNS 服务器：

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

SwitchA 和 SwitchC 上的大多数端口都是 access 端口，因此将所有端口设置为仅接受 untagged 数据包。在 **SwitchA** 和 **SwitchC** 上执行以下命令：

```ros
/interface/bridge/port
set [ find ] frame-types=admit-only-untagged-and-priority-tagged
```

SwitchA 和 SwitchC 上的 ether1 和 bonding 接口是例外：需要从这些接口进行管理访问，因此它们必须转发 tagged 流量。在 **SwitchA** 和 **SwitchC** 上执行以下命令：

```ros
/interface/bridge/port
set [find where interface=ether1] frame-types=admit-all
set [find where interface=bond_1-2] frame-types=admit-only-vlan-tagged
```

SwitchB 仅转发带标签的数据包。在 **SwitchB** 上使用以下命令：

```ros
/interface/bridge/port
set [ find ] frame-types=admit-only-vlan-tagged
```

可选地，在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，以禁用默认的未标记 VLAN 1（`pvid=1`）。管理流量通过网桥上的带标签 VLAN 传输，因此网桥无需接受未标记流量。在 **SwitchA**、**SwitchB** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bridge/set [find name=bridge] \
    frame-types=admit-only-vlan-tagged
```

配置网桥 VLAN 表。该网络允许 ether1-ether8 上的 VLAN 10、ether9-ether16 上的 VLAN 20、ether17-ether24 上的 VLAN 30，以及 bond\_1-2 上的 VLAN 10、20、30 和 99，还有 SwitchA 和 SwitchC 的 ether1 上的 VLAN 99。在 **SwitchA** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=bond_1-2 vlan-ids=10
add bridge=bridge tagged=bond_1-2 vlan-ids=20
add bridge=bridge tagged=bond_1-2 vlan-ids=30
add bridge=bridge tagged=bridge,bond_1-2,ether1 vlan-ids=99
```

:::warning
`frame-types` 设置为 `admit-all` 或 `admit-only-untagged-and-priority-tagged` 的网桥端口会自动添加为其 `pvid` VLAN 的未标记端口。
:::

同样在 SwitchB 上设置网桥 VLAN 表。在 **SwitchB** 上使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=bond_1-2,bond_3-4,bond_5-6-7-8 \
    vlan-ids=10,20,30
add bridge=bridge tagged=bond_1-2,bond_3-4,bond_5-6-7-8,bridge \
    vlan-ids=99
```

完成所有配置后，启用 VLAN 过滤。在 **SwitchA**、**SwitchB** 和 **SwitchC** 上使用以下命令：

```ros
/interface/bridge
set bridge vlan-filtering=yes
```

:::danger
仔细检查基于端口的 VLAN 是否已正确设置。如果出错，可能会失去对交换机的访问权限，且只能通过重置配置或使用串口控制台恢复。
:::

:::note
VLAN 过滤的详细说明请参阅 [网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering)。
:::

#### 配置 VLAN 间路由 {#configure-inter-vlan-routing}

进行 VLAN 间路由时，在路由器上为每个客户 VLAN ID 创建 VLAN 接口，并为其添加 IP 地址。请在之前创建的 bonding 接口上创建这些 VLAN 接口。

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
DHCP Server 的设置需要使用这些命令。如果只需在单台路由器上使用 DHCP Server 而不需要 VLAN 间路由，请使用[过滤器](/docs/firewall-and-quality-of-service/firewall/filter)规则阻止子网之间的通信。
:::

:::note
支持的设备可以通过 L3 硬件卸载转发流量。详情请参阅 [L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading)。
:::

#### 配置 DHCP Server {#configure-dhcp-server}

为每个 VLAN 中的 DHCP Server，在之前创建的每个 VLAN 接口上分别设置一个服务器。最好为每个 VLAN ID 分配独立的子网和独立的 IP 地址池。DNS 服务器可以是该 VLAN 中路由器的 IP 地址，也可以是全局 DNS 服务器，但该地址必须可达。

要设置 DHCP Server，请在 **Router** 上使用以下命令：

```ros
/ip/pool
add name=VLAN10_POOL ranges=192.168.10.100-192.168.10.200
add name=VLAN20_POOL ranges=192.168.20.100-192.168.20.200
add name=VLAN30_POOL ranges=192.168.30.100-192.168.30.200
/ip/dhcp-server
add address-pool=VLAN10_POOL disabled=no interface=VLAN10 \
    name=VLAN10_DHCP
add address-pool=VLAN20_POOL disabled=no interface=VLAN20 \
    name=VLAN20_DHCP
add address-pool=VLAN30_POOL disabled=no interface=VLAN30 \
    name=VLAN30_DHCP
/ip/dhcp-server/network
add address=192.168.10.0/24 dns-server=192.168.10.1 gateway=192.168.10.1
add address=192.168.20.0/24 dns-server=192.168.20.1 gateway=192.168.20.1
add address=192.168.30.0/24 dns-server=192.168.30.1 gateway=192.168.30.1
```

如果使用路由器的 DNS 服务器，请允许远程请求，并确保路由器上已配置 DNS 服务器。请在 **Router** 上使用以下命令：

```ros
/ip/dns
set allow-remote-requests=yes servers=8.8.8.8
```

:::danger
使用 `allow-remote-requests=yes` 时，请通过防火墙保护本地 DNS 服务器免受外部访问。任何互联网用户都能访问的 DNS 服务器可能被用于 DDoS 攻击。
:::

创建 NAT。将 sfp-sfpplus8 作为 WAN 端口，在 **Router** 上使用以下命令：

```ros
/ip/firewall/nat
add action=masquerade chain=srcnat out-interface=sfp-sfpplus8
```

#### 配置巨型帧 {#configure-jumbo-frames}

巨型帧可以提高此设置的总吞吐量。它们通过增大最大传输单元（MTU）来减少数据包开销。不支持巨型帧的设备无法从更大的 MTU 中获益。通常并非整个网络都支持巨型帧，但只要路径上的所有交换机都支持，支持巨型帧的设备之间的流量仍能获益。

在此情况下，如果 SwitchA 和 SwitchC 后面的客户端支持巨型帧，则巨型帧会有所帮助。启用巨型帧之前，请先查看 MAX-L2MTU：

```ros
[admin@SwitchA] > interface print 
Flags: R - RUNNING
Columns: NAME, TYPE, ACTUAL-MTU, L2MTU, MAX-L2MTU, MAC-ADDRESS
 #   NAME           TYPE   ACTUAL-MTU  L2MTU  MAX-L2MTU  MAC-ADDRESS      
 1 R sfp-sfpplus1   ether        1500   1584      10218  64:D1:54:FF:E3:7F

```

:::info
有关 MTU 的更多信息，请参阅 [RouterOS 中的 MTU](/docs/hardware/mtu-in-routeros) 手册。
:::

当已知 MAX-L2MTU 时，为网络流量选择 MTU 大小，并在 **SwitchA**、**SwitchB** 和 **SwitchC** 上使用以下命令：

```ros
/interface/ethernet
set [ find ] l2mtu=10218 mtu=10218
```

:::info
同时更改客户端设备上的 MTU。否则，上述设置不会生效。
:::

## 多机箱链路聚合组 {#multi-chassis-link-aggregation-group}

MLAG（Multi-chassis Link Aggregation Group）允许在两台独立设备上配置 LACP bond，而客户端设备的工作方式与连接到单台设备时相同。这样可在交换机发生故障时提供物理冗余。搭载 Marvell Prestera 交换芯片的 MikroTik 设备支持硬件卸载的 MLAG。详情请参阅[多机箱链路聚合组](/docs/high-availability-solutions/multi-chassis-link-aggregation-group)。

## L3 硬件卸载 {#l3-hardware-offloading}

三层硬件卸载（也称为 IP 交换或硬件路由）会将部分路由器功能卸载到交换芯片。路由因此可以达到线速，而仅靠 CPU 无法实现这一点。

可卸载的功能取决于交换芯片。详情请参阅 [L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading)。

## 端口隔离 {#port-isolation}

端口隔离可用于专用 VLAN 设置。示例请参阅 [端口隔离](/docs/bridging-and-switching/switch-chip-features#port-isolation)。硬件卸载的 bonding 接口不会列在 `/interface/ethernet/switch/port-isolation` 菜单中，但可以在 bond 的每个成员端口上配置端口隔离。

在 Marvell Prestera 交换芯片上，空的 `forwarding-override`（`forwarding-override=""`）不会将端口的入口流量转发到任何其他端口。要从端口移除隔离，请使用 `unset`：

```ros
/interface/ethernet/switch/port-isolation
unset ether2 forwarding-override
```

:::warning
端口隔离可与 VLAN 过滤网桥配合使用，同一 VLAN 的成员端口之间可以相互隔离。隔离按端口生效；无法按 VLAN 进行隔离。
:::

## IGMP/MLD snooping

配备 Marvell Prestera 交换芯片的 MikroTik 设备支持硬件 IGMP/MLD 侦听。详情请参阅 [IGMP/MLD 侦听](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)。

## DHCP 侦听和 DHCP option 82 {#dhcp-snooping-and-dhcp-option-82}

配备 Marvell Prestera 交换芯片的 MikroTik 设备支持带自定义 option 82（Circuit ID、Remote ID）的硬件 DHCP 侦听。交换机会创建一条注释为 `DHCP Snooping` 的动态交换机规则，将 DHCP 数据包重定向到 CPU 进行处理。详情请参阅 [DHCP 侦听和 DHCP option 82](/docs/bridging-and-switching#dhcp-snooping-and-dhcp-option-82)。

:::info
硬件卸载的 bonding 接口支持 DHCP snooping。
:::

## DHCPv6 snooping 和 DHCP 选项 18、选项 37 {#dhcpv6-snooping-and-dhcp-option-18-option-37}

配备 Marvell Prestera 交换芯片的 MikroTik 设备在硬件层面支持带有自定义选项 18（Interface ID）和选项 37（Remote ID）的 DHCPv6 snooping。交换机会创建一条动态交换规则，将 DHCPv6 数据包重定向到 CPU 进行处理。详情请参阅 [DHCPv6 snooping / DHCPv6 Shield](/docs/bridging-and-switching#dhcpv6-snooping--dhcpv6-shield)。

## RA Guard

配备 Marvell Prestera 交换芯片的 MikroTik 设备在硬件层面支持 RA Guard。交换机会创建一条动态交换规则，将相关的 IPv6 数据包重定向到 CPU 进行处理。详情请参阅 [RA Guard](/docs/bridging-and-switching#ra-guard)。

## Mirroring

镜像使交换机复制经过它的流量，并将副本发送到另一个端口，即 `mirror-target`。使用该功能设置 tap 设备，以便由单独的设备分析网络流量。对于简单镜像，在 `/interface/ethernet/switch/port` 中使用 [`mirror-ingress`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#mirror-ingress) 和 [`mirror-egress`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#mirror-egress) 选择源端口。对于按其他条件执行的高级镜像，使用交换机规则的 [`mirror`](/docs/cli-reference/interface/ethernet/switch/rule#mirror) 操作。

`mirror-target` 端口必须位于同一交换机芯片上。设备的框图和 `/interface/ethernet` 菜单显示各接口属于哪个交换机芯片。`mirror-target` 端口不必位于源端口的硬件卸载网桥中：它可以是独立接口（不是网桥端口），也可以是网桥端口。当 `mirror-target` 是网桥端口时，数据和镜像流量可以在同一 LAN 中传输。在这种情况下，请考虑使用 RSPAN（Remote Switch Port Analyzer），它在镜像流量通过网络发送之前将其放入单独的 VLAN。

将 `mirror-target` 设置为 `cpu`，可将副本发送到交换机芯片的 CPU 端口。

镜像属性在 CLI 参考中说明：[`mirror-target`](/docs/cli-reference/interface/ethernet/switch#mirror-target)、[`rspan`](/docs/cli-reference/interface/ethernet/switch#rspan)、[`rspan-ingress-vlan-id`](/docs/cli-reference/interface/ethernet/switch#rspan-ingress-vlan-id) 和 [`rspan-egress-vlan-id`](/docs/cli-reference/interface/ethernet/switch#rspan-egress-vlan-id) 位于 `/interface/ethernet/switch`，`mirror-ingress` 和 `mirror-egress` 位于 `/interface/ethernet/switch/port`，`mirror` 位于 `/interface/ethernet/switch/rule`。

### 镜像示例 {#mirroring-examples}

#### 基于端口的镜像 {#port-based-mirroring}

可以镜像多个源端口，并且对于每个端口，可以选择镜像入站流量、出站流量或两者。在本示例中，**ether2** 的入站和出站流量会被复制并发送到 **ether3**，用于监控或分析。

```ros
/interface/ethernet/switch/port
set ether2 mirror-egress=yes mirror-ingress=yes
/interface/ethernet/switch
set switch1 mirror-target=ether3
```

#### 基于 VLAN 的镜像 {#vlan-based-mirroring}

交换机规则可以镜像来自多个接口的数据包，这些接口通过 `ports` 设置选择。还可以匹配更详细的条件，例如 VLAN ID、MAC 地址或 IP 地址，以及 TCP 或 UDP 端口。只有**入口**数据包会被镜像到 `mirror-target` 接口。此示例镜像 **ether1** 的入站 VLAN 11 流量，并将副本发送到 **ether3**。带有 `vlan-id` 条件的交换机规则需要启用[网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering)。

```ros
/interface/bridge
set bridge1 vlan-filtering=yes
/interface/ethernet/switch
set switch1 mirror-target=ether3
/interface/ethernet/switch/rule
add mirror=yes ports=ether1 switch=switch1 vlan-id=11
```

#### 基于 MAC 的镜像 {#mac-based-mirroring}

此示例镜像 **ether1** 的入站流量，其目的 MAC 地址或源 MAC 地址为 64:D1:54:D9:27:E6，并将副本发送到 **ether3**。

```ros
/interface/ethernet/switch
set switch1 mirror-target=ether3
/interface/ethernet/switch/rule
add mirror=yes ports=ether1 switch=switch1 \
    dst-mac-address=64:D1:54:D9:27:E6/FF:FF:FF:FF:FF:FF
add mirror=yes ports=ether1 switch=switch1 \
    src-mac-address=64:D1:54:D9:27:E6/FF:FF:FF:FF:FF:FF
```

#### 基于 IP 的镜像 {#ip-based-mirroring}

此示例对 **ether1** 上目的 IP 地址或源 IP 地址位于 192.168.88.0/24 的入站流量进行镜像，并将副本发送至 **ether3**。

```ros
/interface/ethernet/switch
set switch1 mirror-target=ether3
/interface/ethernet/switch/rule
add mirror=yes ports=ether1 switch=switch1 src-address=192.168.88.0/24
add mirror=yes ports=ether1 switch=switch1 dst-address=192.168.88.0/24
```

有关所有可匹配数据包的参数，请参阅[交换机规则（ACL）](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#switch-rules-acl)。

#### 远程交换机端口分析器 {#remote-switch-port-analyzer}

此示例对 **ether2** 的入站和出站流量进行镜像。副本被放入 802.1Q VLAN 999，并从 **ether3** 发出。如果原始流量已有 VLAN 标签，RSPAN 会添加另一个 VLAN 标签作为外层标签，因此镜像流量带有两个标签。如果 `mirror-target` 端口位于 VLAN 过滤网桥中，则 RSPAN 不要求该端口在 `/interface/bridge/vlan` 中是该 VLAN 的带标签成员。

```ros
/interface/ethernet/switch/port
set ether2 mirror-egress=yes mirror-ingress=yes
/interface/ethernet/switch
set switch1 mirror-target=ether3 rspan=yes rspan-egress-vlan-id=999 \
    rspan-ingress-vlan-id=999
```

## 流量整形 {#traffic-shaping}

交换机规则可以限制匹配特定参数的入站流量，并且可以按端口限制入站和出站流量。入站流量由 policer 限制，出站流量由 shaper 限制。入站 policer 会丢弃超过限制的接收流量。这会影响终端主机的 TCP 拥塞控制，实际达到的带宽可能低于限制。出站 shaper 会将超过限制的数据包排队，而不是将其丢弃。当输出队列已满时它也会丢弃数据包，但能更好地利用设定的吞吐量。端口设置为 [`ingress-rate`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#ingress-rate) 和 [`egress-rate`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#egress-rate)，规则设置为 [`rate`](/docs/cli-reference/interface/ethernet/switch/rule#rate)。

### 基于端口的流量 policer 和 shaper {#port-based-traffic-policer-and-shaper}

```ros
/interface/ethernet/switch/port
set ether1 ingress-rate=10M egress-rate=5M
```

### 基于 MAC 的流量监管器 {#mac-based-traffic-policer}

```ros
/interface/ethernet/switch/rule
add ports=ether1 switch=switch1 \
    src-mac-address=64:D1:54:D9:27:E6/FF:FF:FF:FF:FF:FF rate=10M
```

### 基于 VLAN 的流量监管器 {#vlan-based-traffic-policer}

```ros
/interface/bridge
set bridge1 vlan-filtering=yes
/interface/ethernet/switch/rule
add ports=ether1 switch=switch1 vlan-id=11 rate=10M
```

:::danger
启用 `vlan-filtering` 后，网桥会过滤发往 CPU 的流量。启用 VLAN 过滤之前，请设置[管理端口](/docs/bridging-and-switching#management-access-configuration)。
:::

### 基于协议的流量监管器 {#protocol-based-traffic-policer}

```ros
/interface/ethernet/switch/rule
add ports=ether1 switch=switch1 mac-protocol=ipx rate=10M
```

有关所有可匹配数据包的参数，请参阅[交换机规则（ACL）](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#switch-rules-acl)。

:::warning
使用交换机规则的 QoS 会占用交换机规则表。各设备支持的规则数量请参阅 [型号](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#models) 表。
:::

:::danger
由于硬件限制，`egress-rate` 和 `storm-rate` 设置在链路速率为 10 Mbps、100 Mbps、1 Gbps、2.5 Gbps 或 5 Gbps 的 10 Gbps 交换机端口上无法正常工作。此限制适用于 98DX224S、98DX226S、98DX2528 和 98DX3236 交换芯片。
:::

## 流量风暴控制 {#traffic-storm-control}

当特定帧在网络中持续泛洪时，就会发生流量风暴。风暴控制通常配置在非上联端口上，用于限制这些端口接收到的风暴流量。这样可以保护整个交换机及其端口免受流量风暴的影响。

例如，如果产生网络环路且未使用环路避免机制（例如 [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol)），广播或多播帧可能迅速使网络过载，降低性能甚至完全中断。配备 Marvell Prestera 交换芯片的 MikroTik 设备可以限制广播、未知多播和未知单播流量。当交换机没有目的 MAC 地址的主机表项时，单播流量即为未知。当交换机在 `/interface/bridge/mdb` 中没有多播组表项时，多播流量即为未知。对入口端口应用风暴控制设置；随后离开交换机的流量会受到限制。

![A traffic storm: broadcast frames flood all ports of a switch](/img/f275b4060eca4083.webp)

风暴控制在 `/interface/ethernet/switch/port` 中按端口设置：

- [`storm-rate`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#storm-rate) 将限制设置为链路速度的百分比（默认 `100`）。
- [`limit-broadcasts`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#limit-broadcasts)（默认 `yes`）、[`limit-unknown-multicasts`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#limit-unknown-multicasts)（默认 `no`）和 [`limit-unknown-unicasts`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#limit-unknown-unicasts)（默认 `no`）选择该限制适用的流量类型。

:::warning
风暴控制参数是链路速度的百分比（%）。对于 1 Gbps 链路，`storm-rate=10` 仅转发 100 Mbps 的广播、未知多播和未知单播流量。
:::

:::danger
使用 98DX224S、98DX226S、98DX2528 和 98DX3236 交换芯片的设备无法区分未知组播流量与其他组播流量。例如，当使用 `limit-unknown-multicasts` 和 `storm-rate` 时，CRS326-24G-2S+ 会限制所有组播流量。其他设备（例如 CRS317-1G-16S+）使用 `limit-unknown-multicasts` 时仅限制未知组播流量（即不在 `/interface/bridge/mdb` 中的地址）。
:::

例如，要将 ether1（1 Gbps）上的广播和未知单播流量限制为 1%（10 Mbps）：

```ros
/interface/ethernet/switch/port
set ether1 storm-rate=1 limit-broadcasts=yes limit-unknown-unicasts=yes
```

:::warning
由于硬件限制，`egress-rate` 和 `storm-rate` 设置在链路速率为 10 Mbps、100 Mbps、1 Gbps、2.5 Gbps 或 5 Gbps 的 10 Gbps 交换端口上无法正常工作。这适用于 98DX224S、98DX226S、98DX2528 和 98DX3236 交换芯片。
:::

## MPLS 硬件卸载 {#mpls-hardware-offloading}

:::warning
MPLS 硬件卸载不可用：RouterOS 不会将 MPLS 功能卸载到交换芯片。
:::

## 交换机规则（ACL） {#switch-rules-acl}

访问控制列表包含入站和出站策略引擎。它是一种高级工具，可基于第 2 层、第 3 层和第 4 层协议头字段的条件，以线速进行数据包过滤、转发和修改。各设备支持的规则数量请参阅 [Models](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#models) 表。所有规则属性均在 [`/interface/ethernet/switch/rule`](/docs/cli-reference/interface/ethernet/switch/rule) 中说明。

交换机对每个接收到的数据包依次检查规则，直到有一条匹配。如果有多条规则可能匹配，则只有第一条生效。不带 action 参数的规则会接受该数据包。

IGMP snooping、DHCP snooping、RoMON、PTP 或 loop-protect 等功能可以创建动态交换机规则。每条动态规则都有一个 `comment`，其中标明创建该规则的功能，因此可以在规则表中将它们区分开。将流量重定向或复制到 CPU 的动态规则使用 CPU 高优先级队列。添加新规则时请考虑这些规则：创建规则时使用 `place-before` 属性，或使用 `move` 命令更改规则顺序。

:::warning
L3 和 L4 条件不要求将 `mac-protocol` 设置为 IP 版本。不过，过滤 IP 数据包时，请设置 `mac-protocol=ip` 或 `mac-protocol=ipv6`。
:::

:::danger
更改交换机规则（添加、删除、禁用、启用或移动）时，现有交换机规则会在短时间内处于非活动状态。更改期间可能有部分数据包漏过。
:::

### 操作参数 {#action-parameters}

- copy-to-cpu
- redirect-to-cpu
- cpu-high-priority
- mirror
- new-dst-ports（可用于丢弃数据包）
- new-vlan-id
- new-vlan-priority（旧版，请改用 new-qos-profile）
- new-vrf
- new-qos-profile
- keep-qos-fields
- rate

### 二层条件参数 {#layer-2-condition-parameters}

- dst-mac-address
- mac-protocol
- src-mac-address
- vlan-id
- vlan-header
- vlan-priority

### 三层条件参数 {#layer-3-condition-parameters}

- dscp
- protocol
- IPv4 条件：
  - dst-address
  - src-address
- IPv6 条件：
  - dst-address6
  - flow-label
  - src-address6
  - traffic-class

### 第 4 层条件参数 {#layer-4-condition-parameters}

- dst-port
- src-port

:::warning
要使 VLAN 相关条件和动作生效，请在网桥接口上启用 `vlan-filtering`，并确保端口已启用硬件卸载。否则，这些参数不会生效。
:::

:::warning
当网桥接口的 `ether-type` 为 `0x8100` 时，与 VLAN 相关的交换机规则（包括 `vlan-id` 和 `new-vlan-id`）适用于带有常规（客户）VLAN 标签（TPID 0x8100）的帧。当 `ether-type` 为 `0x88a8` 时，交换机规则适用于带有 802.1ad 服务标签（TPID 0x88a8）的帧。
:::

### 规则计数器 {#rule-counters}

每个交换机规则会统计其匹配到的数据包和字节数。使用计数器检查规则是否按预期工作以及处理了多少流量。

例如，ether2 上的两条规则：第一条丢弃发往 192.168.99.3 的 ICMP 数据包，第二条仅统计其余的 ICMP 数据包：

```ros
/interface/ethernet/switch/rule
add switch=switch1 ports=ether2 mac-protocol=ip protocol=icmp \
    dst-address=192.168.99.3/32 new-dst-ports="" \
    comment="drop ICMP to 192.168.99.3"
add switch=switch1 ports=ether2 mac-protocol=ip protocol=icmp \
    comment="count other ICMP"
```

默认情况下，`print` 命令不显示计数器。要显示计数器，请在 `/interface/ethernet/switch/rule` 中使用 `print stats`：

```ros
[admin@MikroTik] > /interface/ethernet/switch/rule/print stats
Columns: SWITCH, COPY-TO-CPU, REDIRECT-TO-CPU, BYTES, PACKETS
# SWITCH   COPY-TO-CPU  REDIRECT-TO-CPU  BYTES  PACKETS
;;; drop ICMP to 192.168.99.3
0 switch1  no           no                 222        3
;;; count other ICMP
1 switch1  no           no                 370        5
```

此处，第一条规则丢弃了 3 个数据包（222 字节），第二条规则统计了 5 个数据包（370 字节）。

使用 `reset-counters` 命令清除所选规则的计数器：

```ros
[admin@MikroTik] > /interface/ethernet/switch/rule/reset-counters [find comment="count other ICMP"]
[admin@MikroTik] > /interface/ethernet/switch/rule/print stats
Columns: SWITCH, COPY-TO-CPU, REDIRECT-TO-CPU, BYTES, PACKETS
# SWITCH   COPY-TO-CPU  REDIRECT-TO-CPU  BYTES  PACKETS
;;; drop ICMP to 192.168.99.3
0 switch1  no           no                 222        3
;;; count other ICMP
1 switch1  no           no                   0        0
```

要一次性清除所有规则的计数器，请使用 `reset-counters [find]`。

WinBox 在规则窗口的 **Statistics** 选项卡中显示相同的计数器，并附带字节速率和数据包速率图表。**Reset Counters** 和 **Reset All Counters** 命令位于规则窗口中。不统计交换机规则流量的交换机不显示计数器或重置命令。

## 端口安全 {#port-security}

可以将交换机端口限制为仅允许特定的 MAC 地址。例如，要仅允许 **ether1** 上的 64:D1:54:81:EF:8E MAC 地址，请先将多个端口加入同一交换机。在本示例中，64:D1:54:81:EF:8E 位于 **ether1** 之后。

创建交换机规则，允许该 MAC 地址，并丢弃在 **ether1** 上接收的所有其他流量（入口流量）：

```ros
/interface/ethernet/switch/rule
add ports=ether1 src-mac-address=64:D1:54:81:EF:8E/FF:FF:FF:FF:FF:FF \
    switch=switch1
add new-dst-ports="" ports=ether1 switch=switch1
```

出口流量仍可能携带不得到达 MAC 地址未知的设备的信息。端口启用交换后，在 **ether1** 上禁用 MAC 学习和未知单播泛洪：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 hw=yes learn=no \
    unknown-unicast-flood=no
add bridge=bridge1 interface=ether2 hw=yes
```

禁用 MAC 学习后，为 64:D1:54:81:EF:8E 添加静态主机条目（出口流量）：

```ros
/interface/bridge/host
add bridge=bridge1 interface=ether1 mac-address=64:D1:54:81:EF:8E
```

现在只有被允许的设备可以通过 ether1 发送流量。

:::warning
广播和组播流量仍会从 **ether1** 发出。要阻止此类流量，请使用 `broadcast-flood` 和 `unknown-multicast-flood` 参数。某些解决方案（例如流媒体协议和 DHCP）可能依赖这些设置。
:::

## 双启动 {#dual-boot}

双启动允许选择 CRS3xx 系列交换机的操作系统：RouterOS 或 SwOS。可通过以下方式更改操作系统：

- 命令行（`/system/routerboard/settings/set boot-os=swos`）
- WinBox
- WebFig
- 串口控制台

有关 SwOS 的更多信息，请参阅 [SwOS 手册](/docs/bridging-and-switching/swos)。

:::warning
要检查某个型号能否启动 SwOS，请参阅 SwOS 手册中的 [双启动操作](/docs/bridging-and-switching/swos/crs3#dual-boot-operation) 以及产品页面规格中的“Operating System”一行。
:::

## 使用 RouterOS 配置 SwOS {#configuring-swos-using-routeros}

在 RouterOS 中，可以加载、保存和重置 CRS3xx 系列交换机的 SwOS 配置、升级 SwOS 并设置其 IP 地址：

- 使用 `/system/swos/save-config` 保存配置。

:::warning
配置保存在与 `swos.config` 文件相同的设备上。请从设备下载该文件，因为设备重启后该文件会被删除。
:::

- 使用 `/system/swos/load-config` 加载配置。
- 使用 `/system/swos/password` 更改密码。
- 使用 `/system/swos/reset-config` 重置配置。
- 使用 `/system/swos/upgrade` 从 RouterOS 升级 SwOS。

:::warning
升级命令会安装最新的可用 SwOS 主备份版本。请确保设备可访问 Internet，升级才能正常工作。设备启动进入 SwOS 后，其版本号包含字母“p”，表示主备份版本。之后可在 SwOS 的“Upgrade”菜单中安装最新的 SwOS 次要主版本。
:::

:::warning
Device-mode 会限制双启动设备在 SwOS 和 RouterOS 之间切换。要允许切换，请使用 `/system/device-mode/update routerboard=yes` 启用 `routerboard` 功能，并通过物理操作设备（按下按钮或断电重启）确认更改。详情请参阅[设备模式](/docs/system-information-and-utilities/device-mode)。
:::

SwOS 设置（地址获取模式、静态 IP 地址、身份以及 `allow-from` 访问限制）位于 `/system/swos` 中。相关说明请参阅 [`/system/swos`](/docs/bridging-and-switching/swos)。

## 另请参阅 {#see-also}

- [Basic VLAN switching](/docs/bridging-and-switching/user-guides/basic-vlan-switching)
- [Bridge hardware offloading](/docs/bridging-and-switching#bridge-hardware-offloading)
- [L3 Hardware Offloading](/docs/bridging-and-switching/l3-hardware-offloading)
- [Quality of Service](/docs/bridging-and-switching/quality-of-service)
- [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol)
- [MTU in RouterOS](/docs/hardware/mtu-in-routeros)
- [Layer 2 misconfiguration](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)
- [Bridge VLAN table](/docs/bridging-and-switching/user-guides/bridge-vlan-table)
- [Bridge IGMP/MLD snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)
- [Multi-chassis Link Aggregation Group](/docs/high-availability-solutions/multi-chassis-link-aggregation-group)
