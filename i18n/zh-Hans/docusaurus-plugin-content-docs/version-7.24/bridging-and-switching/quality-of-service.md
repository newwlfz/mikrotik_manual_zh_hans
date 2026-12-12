---
title: "Quality of Service"
description: 'This documentation introduces Quality of Service (QoS) features in MikroTik RouterOS for devices with Marvell Prestera switch chips, detailing QoS prioritization, traffic shaping, and congestion management. It covers RouterOS v7.23 enhancements like lossless traffic support, dynamic buffers, and QoS device compatibility tables for various switch models.'
tags:
  - 'qos'
  - 'marvell-prestera'
  - 'active-queue-management'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching/quality-of-service
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T13:08:44.253Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本文档介绍 RouterOS 中适用于配备 **[Marvell Prestera 交换芯片](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)** 的设备的 **服务质量（QoS）** 实现。

QoS 是网络交换机中的一组功能，使网络管理员能够为流量设置优先级并分配网络资源，以确保关键数据以低延迟顺畅传输。

网络交换机中 QoS 的主要功能是管理流量，以满足不同类型网络应用的特定需求。例如，语音和视频数据需要低延迟和最小丢包，以确保高质量通信；而文件传输和其他数据应用则可以容忍更高的延迟和丢包。

QoS 的工作原理是：识别流经交换机的流量类型，并根据其需求为其分配优先级。交换机随后利用这些信息修改数据包报头并对流量进行优先级排序，确保高优先级流量比低优先级流量获得优先处理。

要支持所有 QoS 功能，需要 RouterOS v7.15 或更高版本：

1. **QoS 标记。** 根据入方向数据包头部匹配 QoS 配置文件，然后按照分配的 QoS 配置文件修改出方向头部。
2. **QoS 执行。** 根据分配的 QoS 配置文件和流量整形来避免或解决拥塞。
3. **QoS 策略。** 通过 ACL 规则分配 QoS 配置文件。
4. 主动队列管理：**WRED**（加权随机早期检测）、**ECN** 通知与处理、**PFC**（基于优先级的流量控制）。
5. 流量整形。

### RouterOS v7.23 中的 QoS 变更 {#qos-changes-in-routeros-v723}

RouterOS v7.23 在服务质量（QoS）卸载方面引入了重大变更。这些变更简化了配置过程，并增加了对“无损”流量类别的支持。尽管硬件资源有限，但当所有已连接的设备都支持这些功能并已正确配置时，使用 ECN 和/或 PFC 的主动队列管理可以防止数据包丢失。之前的 RouterOS 版本已支持 ECN 和 PFC，但 v7.23 简化了它们的配置方式。

:::info
并非所有设备都支持无损流量。请查看 QoS 设备支持表。
:::

#### 配置变更摘要 {#configuration-change-summary}

- QoS Settings：大多数更改项默认设置为“auto”，由 RouterOS 为当前配置选择最合适的已知设置。
- QoS Settings：新增 `lossless-traffic-class` 和 `lossless-buffers`，可显式指定无损流量，并为其预留队列资源。用户也可以将这些字段保留为“auto”。
- QoS Monitor：分别显示有损流量和无损流量的共享池使用情况。
- Tx Queue：已移除共享池索引。RouterOS 会根据流量类型（有损或无损）自动选择共享池。
- QoS Profile：新增了自动映射到指定 PCP 和 DSCP 值的功能（默认启用）。例如，添加 DSCP=46 的 QoS Profile 后，该配置会自动应用于从受信任端口接收的流量。

## QoS 术语 {#qos-terminology}

本节定义本文档中使用的关键术语和缩写：

- **QoS** - 服务质量，一组允许网络管理员对流量划分优先级并分配网络资源的功能。
- **ACL** - 访问控制列表，一组用于根据指定条件过滤网络流量的交换机规则。
- **AQM** - 主动队列管理，一种拥塞控制机制，通过在队列溢出前丢弃或标记数据包来管理流量。
- **DSCP** - 差分服务代码点，IP 头中的 6 位字段，用于对网络流量划分优先级。
- **ECN** - 显式拥塞通知，一种允许路由器向终端设备发出拥塞信号而不丢弃数据包的机制。
- **ETS** - 增强传输选择，一种流量调度方法，使用加权轮询在多个队列组之间分配带宽。
- **PCP** - 优先级代码点，VLAN 头中的 3 位字段，用于在 VLAN 内对流量划分优先级。
- **PFC** - 基于优先级的流量控制（IEEE 802.1Qbb），一种在特定优先级队列上暂停流量以防止丢包的流量控制机制。
- **RoCE** - 融合以太网上的 RDMA，一种在以太网上实现远程直接内存访问的协议。
- **WRED** - 加权随机早期检测，一种拥塞避免机制，在队列接近容量时随机丢弃数据包。
- **/in/eth/sw/** - `/interface/ethernet/switch/` 的 CLI 快捷方式。

## 新一代 Marvell Prestera 交换芯片中的 QoS 增强 {#qos-enhancements-in-new-generation-marvell-prestera-switch-chips}

配备新一代 Marvell Prestera 交换芯片（例如运行 [switch-marvell package](/docs/getting-started/installation-and-upgrade/packages#extra-packages) 的 CRS8xx 系列）的 MikroTik 设备，在 QoS 实施方面提供了新方法。此前的型号需要在保证型 Tx 队列缓冲区与共享 Tx 队列缓冲区之间进行权衡。通过提高共享缓冲区百分比，设备可以吸收更大的流量突发，但同时，一个拥塞端口可能占用所有共享缓冲区，从而限制其他端口的 QoS 能力。使用新一代交换芯片可通过引入 **Dynamic Buffers**（动态缓冲区）兼顾两者优势。交换芯片会根据当前拥塞程度动态调整端口和队列缓冲区限制。如果设备内部没有拥塞，单个端口可以吸收大量突发流量，从而防止丢包。当多个端口的 Tx 队列大小增加时，设备会降低每端口和每队列限制，确保共享资源的公平使用，同时保证非拥塞队列有足够的缓冲区继续转发流量。整个过程自动完成，用户无需进行任何配置。

新一代 Marvell Prestera 交换芯片的另一项改进，是消除了用于存储控制数据的入队数据包描述符短缺问题。上一代设备提供了 Packet Cap 和 Use 统计信息。当设备收到突发的小数据包时，即使有足够的队列缓冲区来存储有效载荷，也可能因为触及 Packet Cap 而开始尾部丢弃数据包。新一代设备确保始终有足够的内存来存储控制数据，使 Dynamic Buffer 大小成为唯一的限制因素。因此，新一代设备中没有 Packet Cap/Use 统计信息。

新一代设备要求始终启用 QoS HW Offloading（**qos-hw-offloading=yes**）。RouterOS 会忽略用户将其禁用的请求，同时保留该字段以保持向后兼容。

## QoS 设备支持 {#qos-device-support}

<WideTable>

| 交换芯片 | 型号 | QoS 配置文件 | QoS 映射 | 发送管理器 | WRED | ECN | PFC | 无损缓冲区 | 动态缓冲区 | 端口/队列使用统计 |
| :-- | :-- | --: | --: | --: | :-- | :-- | :-- | :-- | :-- | :-- |
| **98DX3236** | CRS305-1G-4S+IN <br/> CRS326-24G-2S+ (RM/IN) <br/> CRS328-24P-4S+RM <br/> CRS328-4C-20S-4S+RM | 128 | 1 | 8 |  |  |  |  |  | 当前值 |
| **98DX226S** | CRS305-1G-4S+OUT (FiberBox Plus) <br/> CRS310-1G-5S-4S+ (netFiber 9/IN) <br/> CRS310-8G+2S+IN <br/> CRS318-16P-2S+OUT (netPower 16P) <br/> CRS320-8P-8B-4S+RM <br/> CRS418-8P-8G-2S+RM <br/> CRS418-8P-8G-2S+5axQ2axQ-RM | 128 | 1 | 8 |  |  |  |  |  | 当前值 |
| **98DX224S** | CRS318-1Fi-15Fr-2S-OUT (netPower 15FR) | 128 | 1 | 8 |  |  |  |  |  | 当前值 |
| **98DX2528** | CRS304-4XG-IN | 128 | 1 | 8 |  |  |  |  |  | 当前值 |
| **98DX8525** | CCR2216-1G-12XS-2XQ <br/> CRS518-16XS-2XQ-RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | 最大填充 <sup>1</sup> |
| **98DX4310** | CRS504-4XQ (IN/OUT) <br/> CRS510-8XS-2XQ-IN <br/> RDS2216-2XG-4S+4XS-2XQ | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | 最大填充 <sup>1</sup> |
| **98DX8208** | CRS309-1G-8S+IN | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | 当前值 <sup>2</sup> |
| **98DX8212** | CRS312-4C+8XG-RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | 当前值 <sup>2</sup> |
| **98DX8216** | CRS317-1G-16S+RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | 当前值 <sup>2</sup> |
| **98DX8332** | CRS326-24S+2Q+RM <br/> CRS326-4C+20G+2Q+RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | 当前值 <sup>2</sup> |
| **98DX3257** | CRS354-48G-4S+2Q+RM <br/> CRS354-48P-4S+2Q+RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | 当前值 <sup>2</sup> |
| **98DX3255** | CCR2116-12G-4S+ | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | 当前值 <sup>2</sup> |
| **98CX8410** | CRS520-4XS-16XQ-RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | 不可用 <sup>3</sup> |
| **98DX7335** | CRS812-8DS-2DQ-2DDQ-RM <br/> CRS804-4DDQ-hRM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ | ✔ | 当前值 + 最大填充 |

</WideTable>

<sup>**1**</sup> The device gathers max queue fill statistics instead of displaying the current usage values. Use the `reset-counters` command to clear those stats.  
<sup>**2**</sup> Due to hardware limitations, some switch chip models may experience temporary traffic flow disruption while reading or polling QoS port/queue usage data.  
<sup>**3**</sup> Usage data for individual queues on a port is unavailable; only the aggregate total usage for the entire physical port can be accessed.

## 应用与使用示例 {#applications-and-usage-examples}

---

### 基本配置示例 {#basic-configuration-example}

本示例演示如何在标准 Best Effort 类之上为 VoIP（IP 电话）配置单个 QoS 级别。该配置使用 CRS326-24G-2S+ 设备，设置如下：

- 所有端口均已桥接，并使用 **[vlan-filtering](/docs/bridging-and-switching/quality-of-service#bridge-vlan-filtering)**；
- sfp-sfpplus1 作为 VLAN Trunk 端口，连接至另一台交换机；
- ether1 至 ether9 是用于 IP 电话的专用端口；
- ether10 至 ether24 是用于主机连接的标准端口。

首先，定义一个 QoS 配置文件。该配置文件指定在出方向转发数据包时将应用的 DSCP 和 PCP 值：

```ros
/interface/ethernet/switch/qos/profile
add dscp=46 name=voip pcp=5 traffic-class=5
```

接下来，将 VoIP QoS 配置文件分配到用于 IP 电话的专用端口。该操作会将配置文件应用于这些端口的入方向流量。其他所有以太网端口将使用默认配置文件（其中 dscp=0 且 pcp=0）：

```ros
/interface/ethernet/switch/qos/port
set ether1 profile=voip
set ether2 profile=voip
set ether3 profile=voip
set ether4 profile=voip
set ether5 profile=voip
set ether6 profile=voip
set ether7 profile=voip
set ether8 profile=voip
set ether9 profile=voip
```

Trunk 端口会接收两种类型的 QoS 流量。要区分二者，请启用 trust-l3 和 trust-l2：

```ros
/interface/ethernet/switch/qos/port
set sfp-sfpplus1 trust-l3=trust trust-l2=trust
```

> **注意：** 如果运行的是 RouterOS 7.23 或更高版本，VLAN 优先级和 IP DSCP 映射会自动创建，因此无需执行此步骤。如果使用的是较早版本的 RouterOS，则必须通过 QoS 配置文件手动创建 VLAN 优先级和 IP DSCP 映射：

```routeros
/interface/ethernet/switch/qos/map/ip
add dscp=46 profile=voip

/interface/ethernet/switch/qos/map/vlan
add pcp=5 profile=voip
```

最后，为上述设置启用 QoS 硬件卸载，使其生效：

```ros
/interface/ethernet/switch
set switch1 qos-hw-offloading=yes
```

可以使用 `print` 命令验证端口 QoS 设置：

```ros
[admin@MikroTik] /interface/ethernet/switch/qos/port/print
Column: NAME, SWITCH, PROFILE, MAP, TRUST-L2, TRUST-L3
 # NAME          SWITCH   PROFILE  MAP      TRUST-L2  TRUST-L3  TX-MANAGER
 0 ether1        switch1  voip     default  ignore    ignore    default
 1 ether2        switch1  voip     default  ignore    ignore    default
 2 ether3        switch1  voip     default  ignore    ignore    default
 3 ether4        switch1  voip     default  ignore    ignore    default
 4 ether5        switch1  voip     default  ignore    ignore    default
 5 ether6        switch1  voip     default  ignore    ignore    default
 6 ether7        switch1  voip     default  ignore    ignore    default
 7 ether8        switch1  voip     default  ignore    ignore    default
 8 ether9        switch1  voip     default  ignore    ignore    default
 9 ether10       switch1  default  default  ignore    ignore    default
10 ether11       switch1  default  default  ignore    ignore    default
11 ether12       switch1  default  default  ignore    ignore    default
12 ether13       switch1  default  default  ignore    ignore    default
13 ether14       switch1  default  default  ignore    ignore    default
14 ether15       switch1  default  default  ignore    ignore    default
15 ether16       switch1  default  default  ignore    ignore    default
16 ether17       switch1  default  default  ignore    ignore    default
17 ether18       switch1  default  default  ignore    ignore    default
18 ether19       switch1  default  default  ignore    ignore    default
19 ether20       switch1  default  default  ignore    ignore    default
20 ether21       switch1  default  default  ignore    ignore    default
21 ether22       switch1  default  default  ignore    ignore    default
22 ether23       switch1  default  default  ignore    ignore    default
23 ether24       switch1  default  default  ignore    ignore    default
24 sfp-sfpplus1  switch1  default  default  trust     ignore    default
25 sfp-sfpplus2  switch1  default  default  ignore    ignore    default
26 switch1-cpu   switch1   
```

在此配置下，端口 ether1 至 ether9 上的入站数据包会被标记为优先级码点（PCP）值 5 和区分服务码点（DSCP）值 46。端口 ether10 至 ether24 上的入站数据包会被标记为 PCP 和 DSCP 值 0。在 sfp-sfpplus1 端口上收到数据包时，PCP 值为 5 的数据包会保留其 PCP 值 5 和 DSCP 值 46，而所有其他数据包则被标记为 PCP 和 DSCP 值 0。

## Dante

从 RouterOS v7.15 开始，所有支持 QoS 的 MikroTik 设备均兼容 Dante 音频网络。

Dante 硬件使用以下 DSCP/Diffserv 优先级值进行流量优先级划分：

| Dante 优先级 | 用途 | DSCP 标签 | DSCP 值 |
| :-- | :-- | :-- | --: |
| High | 时间关键型 PTP 事件 | CS7 | 56 |
| Medium | 音频、PTP | EF | 46 |
| None | 其他流量 | BE | 0 |

本示例假设交换机使用其默认配置，其中包括一个默认网桥接口，所有以太网接口都已作为网桥端口加入。这些接口中的任何一个都可用于 Dante。

首先，创建 QoS 配置文件以匹配 Dante 流量类别。已经存在一个预置的“default”配置文件，它对应 Dante 的 None 优先级。

```ros
/interface/ethernet/switch/qos/profile
add name=dante-ptp dscp=56 pcp=7 traffic-class=7
add name=dante-audio dscp=46 pcp=5 traffic-class=5
```

如果运行的 RouterOS 版本为 7.23 或更高版本，IP DSCP 映射会自动创建，因此无需执行此步骤。如果使用的是较早的 RouterOS 版本，请根据 DSCP 值创建与 QoS profile 匹配的 QoS 映射：

```ros
/interface/ethernet/switch/qos/map/ip
add dscp=56 profile=dante-ptp
add dscp=46 profile=dante-audio
```

配置硬件队列，以对 Dante 流量实施 QoS：

```ros
/interface/ethernet/switch/qos/tx-manager/queue
set [find where traffic-class=7] schedule=strict-priority
set [find where traffic-class=5] schedule=strict-priority
```

Dante 的高优先级和中优先级流量按严格优先级顺序调度。设备会持续发送时间关键的 PTP 数据包，直到 queue7 为空，然后继续传输音频（queue5）。仅当 PTP 和音频队列为空时，才传输其他流量。

下一步是为入站 Layer 3 数据包（IP DSCP 字段）启用信任模式：

```ros
/interface/ethernet/switch/qos/port
set [find] trust-l3=keep
```

最后，启用 QoS 硬件卸载，以使上述设置生效：

```ros
/interface/ethernet/switch
set switch1 qos-hw-offloading=yes
```

在组播模式下使用 Dante 时，建议在交换机上启用 IGMP snooping。该功能仅将流量转发到已订阅设备的端口，避免不必要的泛洪。此外，启用 IGMP querier（如果同一 LAN 中的其他设备尚未启用）、调整查询间隔并启用 fast-leave，可以进一步优化组播性能。

```ros
/interface/bridge
set [find name=bridge] igmp-snooping=yes multicast-querier=yes query-interval=60s

/interface/bridge/port
set [find] fast-leave=yes
```

## 基于融合以太网的 RDMA（RoCE） {#rdma-over-converged-ethernet-roce}

RoCE 支持通过以太网对远程存储系统进行直接内存访问，而无需主机 CPU 参与。这显著降低了延迟和 CPU 开销，使 RoCE 非常适合高性能计算和数据中心环境。RoCE 还支持融合网络，其中各种服务（例如数据存储、网络和多媒体）运行在单一以太网基础设施上，从而简化网络管理，并降低维护独立网络的成本和复杂性。

RoCE 通过使用 **ECN** 和 **PFC** 机制来实现这一点。这些功能有助于防止网络拥塞和数据包丢失，确保可靠、无损的通信。兼容交换机请参阅[设备功能表](/docs/bridging-and-switching/quality-of-service#qos-device-support)。虽然交换机可以支持 RoCE 环境，但终端主机也必须兼容 RoCE 协议，并配备支持 RDMA 的网络接口卡（NIC）。

RoCE 有两个主要版本。RoCEv1 作为以太网链路层协议运行，使用 Ethertype 0x8915。RoCEv2 在标准 IP 网络上运行，使用 UDP 目标端口号 4791。IP 头中的 ECN 位会被标记，以表示网络拥塞，并使用拥塞通知数据包（CNP）向发送方确认拥塞。对于流量优先级，RoCEv2 流量使用 DSCP 26，而 CNP 使用 DSCP 48。

以下示例可用于通过 PFC 和 ECN 实现无损 RoCEv2，并假设交换机使用其默认配置，其中包括一个默认网桥接口，所有以太网接口都已作为网桥端口添加。推荐的最低 RouterOS 版本为 7.17。

首先，配置其他配置文件。非 RoCE 流量将分配到已存在的“default”配置文件，流量类别为 1，RoCEv2 分配到流量类别 3，CNP 分配到流量类别 6。

```routeros
/interface/ethernet/switch/qos/profile
add dscp=26 name=roce traffic-class=3
add dscp=48 name=cnp traffic-class=6
```

如果运行的 RouterOS 版本为 7.23 或更高，IP DSCP 映射会自动创建，因此无需执行此步骤。如果使用的是较早的 RouterOS 版本，请创建 QoS 映射，以便根据 DSCP 值匹配 QoS 配置文件。

```routeros
/interface/ethernet/switch/qos/map/ip
add dscp=26 profile=roce
add dscp=48 profile=cnp
```

配置硬件队列和调度器。对 traffic-class 1 和 traffic-class 3 使用 ETS（`schedule=high-priority-group`），两者各分配 50% 带宽（`weight=1`），并对 traffic-class 6 使用严格优先级调度。此外，对 traffic-class 3 启用 ECN（`ecn=yes`），以在交换机中标记经历拥塞的 IP 数据包。

```routeros
/interface/ethernet/switch/qos/tx-manager/queue
set 1 schedule=high-priority-group weight=1
set 3 schedule=high-priority-group weight=1 ecn=yes
set 6 schedule=strict-priority
```

:::tip
尽管使用 `schedule=low-priority-group` 可以为另一组 traffic-classes 创建单独的 ETS 调度和带宽分配，但不建议将此设置与 `lldp-dcbx=yes` 一起使用。原因是 ETS Configuration/Recommendation TLV 设计用于在多个 traffic classes 之间处理单一带宽分配，因此应改用 `schedule=high-priority-group`。
:::

为 traffic-class 3 配置 PFC 配置文件，以确保 RoCEv2 流量处于无损环境。

```routeros
/interface/ethernet/switch/qos/priority-flow-control
add name=pfc-tc3 rx=yes traffic-class=3 tx=yes
```

在预期有 RoCEv2 流量的交换机端口上设置 Layer3 信任模式（`trust-l3=keep`）。为 queue3 设置 PFC（`pfc=pfc-tc3`）和出站速率，以满足 PFC 要求（`egress-rate-queue3=10.0Gbps`）。本示例使用 10Gbps SFP+ 接口，可将出站速率设置为与接口的物理速率一致。请根据接口速率更改此属性。

```routeros
/interface/ethernet/switch/qos/port
set sfp-sfpplus1 egress-rate-queue3=10.0Gbps pfc=pfc-tc3 trust-l3=keep
set sfp-sfpplus2 egress-rate-queue3=10.0Gbps pfc=pfc-tc3 trust-l3=keep
set sfp-sfpplus3 egress-rate-queue3=10.0Gbps pfc=pfc-tc3 trust-l3=keep
set sfp-sfpplus4 egress-rate-queue3=10.0Gbps pfc=pfc-tc3 trust-l3=keep
```

启用 QoS 硬件卸载，以使上述设置生效。

```routeros
/interface/ethernet/switch
set switch1 qos-hw-offloading=yes
```

启用 LLDP Data Center Bridging Capability Exchange Protocol（DCBX），以与其他相邻设备共享 QoS 设置和能力。

```routeros
/ip/neighbor/discovery-settings
set lldp-dcbx=yes
```

作为可选步骤，增大 L2MTU 以容纳更大的数据包。

```routeros
/interface/ethernet
set [find switch=switch1] l2mtu=9500
```

## QoS 标记 {#qos-marking}

---

### 了解映射范围 {#understanding-map-ranges}

为避免逐一单独定义所有可能的 PCP 和 DSCP 映射，RouterOS 允许在创建 QoS 配置文件映射时，为 PCP 和 DSCP 指定多个值或范围。

在此示例中，PCP 值 0 和 2 使用默认 QoS 配置文件，值 1 和 3-4 使用 streaming 配置文件，值 5 使用 voip 配置文件，值 6-7 使用 control 配置文件：

```ros
/interface/ethernet/switch/qos/map/vlan
add pcp=1,3-4 profile=streaming
add pcp=5 profile=voip
add pcp=6-7 profile=control
```

该方法将相关的优先级值分组，而不是为每个单独的值分别创建映射规则，从而简化了配置。

### 理解 Port、Profile 与 Map 之间的关系 {#understanding-port-profile-and-map-relation}

每个交换机端口都有 Layer2 和 Layer3 信任设置，这些设置会改变入站数据包分类到 QoS profile 的方式，以及将使用哪些 PCP 和 DSCP 值。以下表格描述了所有可能的选项：

| **qos-trust-l2** | **qos-trust-l3** | 行为 |
| :-- | :-- | :-- |
| **ignore** | **ignore** | 该端口被视为不受信任。两个头部都会被忽略，端口的 **profile** 会强制应用于所有入站数据包。这是默认设置。 |
| **ignore** | **trust** | 信任 Layer 3 头部。使用入站数据包 IP 头部的 DSCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/ip`）。如果查找失败（没有 QoS profile 映射到给定的 DSCP 值），则使用 **default** QoS profile（而不是交换机端口的 QoS profile）。交换机端口的 **profile** 字段仅用于非 IP 流量。 |
| **ignore** | **keep** | 信任 Layer 3 头部。使用入站数据包 IP 头部的 DSCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/ip`）。如果查找失败，则使用 **default** QoS profile。交换机端口的 **profile** 字段仅用于非 IP 流量。如果转发/路由的数据包带有 VLAN 标签，其 PCP 值将根据所选的 QoS profile 设置。但是，数据包原始的 DSCP 值保持不变。 |
| **trust** | **ignore** | 信任 Layer 2 头部，但忽略 L3。如果入站数据包带有 VLAN 标签，则使用 VLAN 头部的 PCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/vlan`）。如果查找失败（没有 QoS profile 映射到给定的 PCP 值），则使用 **default** QoS profile。交换机端口的 **profile** 字段仅用于未打标签的流量。 |
| **trust** | **trust** | 信任两个头部，但 Layer 3 的优先级更高。对于 IP 数据包，使用 DSCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/ip`）。如果 DSCP 到 QoS 的查找失败，则使用 **default** profile。如果数据包不是 IP 数据包但带有 VLAN 标签，则使用 VLAN 头部的 PCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/vlan`）。如果 VLAN 到 QoS 的查找失败，则使用 **default** QoS profile。非 IP 且未打标签的数据包使用交换机端口的 **profile**。 |
| **trust** | **keep** | 与 **trust+trust** 相同，但在转发/路由的数据包中保留原始 DSCP 值。 |
| **keep** | **ignore** | 信任 Layer 2 头部但忽略 L3。如果入站数据包带有 VLAN 标签，则使用 VLAN 头部的 PCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/vlan`）。如果查找失败（没有 QoS profile 映射到给定的 PCP 值），则使用 **default** QoS profile。交换机端口的 **profile** 字段仅用于未打标签的流量。如果数据包在入站和出站时都带有 VLAN 标签，则保留原始 PCP 值。 |
| **keep** | **trust** | 信任两个头部，但 Layer 3 的优先级更高。对于 IP 数据包，使用 DSCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/ip`）。如果 DSCP 到 QoS 的查找失败，则使用 **default** profile。如果数据包不是 IP 数据包但带有 VLAN 标签，则使用 VLAN 头部的 PCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/vlan`）。如果 VLAN 到 QoS 的查找失败，则使用 **default** QoS profile。非 IP 且未打标签的数据包使用交换机端口的 **profile**。如果数据包在入站和出站时都带有 VLAN 标签，则保留原始 PCP 值。转发/路由的数据包中的 DSCP 值将根据所选的 QoS profile 设置。 |
| **keep** | **keep** | 信任两个头部，但 Layer 3 的优先级更高。对于 IP 数据包，使用 DSCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/ip`）。如果 DSCP 到 QoS 的查找失败，则使用 **default** profile。如果数据包不是 IP 数据包但带有 VLAN 标签，则使用 VLAN 头部的 PCP 字段进行 QoS profile 查找（参见 `/in/eth/sw/qos/map/vlan`）。如果 VLAN 到 QoS 的查找失败，则使用 **default** QoS profile。非 IP 且未打标签的数据包使用交换机端口的 **profile**。对于带有 VLAN 标签和/或 IP 数据包的情况，分别保留原始 PCP 和/或 DSCP 值不变。 |

<WideTable>

| **端口设置** |  | 所选的 QoS 配置文件，以及转发或路由数据包中 PCP / DSCP 字段值的来源 |  |  |  |  |  |  |  |  |  |  |  |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **qos-trust-l2** | **qos-trust-l3** | 带 VLAN 标签的 IP |  |  | 未标记的 IP |  |  | 带 VLAN 标签的非 IP |  |  | 未标记的非 IP |  |  |
|  |  | QoS 配置文件 | PCP | DSCP | QoS 配置文件 | PCP <sup>1</sup> | DSCP | QoS 配置文件 | PCP | DSCP | QoS 配置文件 | PCP <sup>1</sup> | DSCP |
| ignore | ignore | profile | profile | profile | profile | profile | profile | profile | profile | - | profile | profile | - |
| ignore | trust | map/ip | map/ip | map/ip | map/ip | map/ip | map/ip | profile | profile | - | profile | profile | - |
| ignore | keep | `/map/ip` | `/map/ip` | original | `/map/ip` | `/map/ip` | original | profile | profile | - | profile | profile | - |
| trust | ignore | map/vlan | map/vlan | map/vlan | profile | profile | profile | map/vlan | map/vlan | - | profile | profile | - |
| trust | trust | `/map/ip` | `/map/ip` | `/map/ip` | `/map/ip` | `/map/ip` | `/map/ip` | `/map/vlan` | `/map/vlan` | - | profile | profile | - |
| trust | keep | `/map/ip` | `/map/ip` | original | `/map/ip` | `/map/ip` | original | `/map/vlan` | `/map/vlan` | - | profile | profile | - |
| keep | ignore | map/vlan | original | map/vlan | profile | profile | profile | map/vlan | original | - | profile | profile | - |
| keep | trust | map/ip | original | map/ip | map/ip | profile | map/ip | map/vlan | original | - | profile | profile | - |
| keep | keep | map/ip | original | original | map/ip | profile | original | map/vlan | original | - | profile | profile | - |

</WideTable>

<sup>**1**</sup> Applies only when ingress traffic is untagged, but the egress interface requires the frames to be VLAN-tagged.

### 通过交换机规则（ACL）进行 QoS 标记 {#qos-marking-via-switch-rules-acl}

自 **RouterOS v7.15** 起，可使用交换机规则（ACL）为网络流量分配 QoS 配置文件。该方法可根据各种数据包属性灵活分类流量。

**子菜单：** `/interface/ethernet/switch/rule`

| 新增/更改的属性 | 说明 |
| :-- | :-- |
| **new-qos-profile** (*name*) | 要分配给匹配数据包的 [QoS 配置模板](#qos-profile) 的名称。 |
| **keep-qos-fields** (*yes \| no*；默认：**no**) | 是保留 QoS 字段（PCP、DSCP）的原始值（*yes*），还是将其替换为所分配 QoS 配置模板中的值（*no*）？仅在设置了 **new-qos-profile** 时相关。 |
| **new-vlan-priority** (*0..7*) | 已弃用，应替换为相应的 **new-qos-profile**。为向后兼容而保留。仅在 qos-hw-offloading=no 时相关。 |

以下示例根据源 MAC 地址分配 QoS 配置模板：

```ros
/interface/ethernet/switch/rule
add new-qos-profile=stream port=ether1,ether2 src-mac-address=00:01:02:00:00:00/FF:FF:FF:00:00:00 switch=switch1
add new-qos-profile=voip port=ether1,ether2 src-mac-address=04:05:06:00:00:00/FF:FF:FF:00:00:00 switch=switch1
```

## QoS 强制执行 {#qos-enforcement}

### 硬件队列 {#hardware-queues}

每个交换机端口都有八个硬件发送（Tx）队列（queue0 至 queue7）。每个队列对应一个由 [QoS 配置文件](#qos-profile) 定义的流量类别（tc0 至 tc7）。数据包进入交换机时，会获得一个 QoS 配置文件分配，由此确定流量类别，并进而选择相应的出站队列进行传输。

硬件队列的大小可变，由 [传输管理器](#transmission-manager) 配置。此外，多个端口和队列可通过称为*共享缓冲区*的机制彼此共享资源。例如，一台具有 25 个端口的设备，其缓冲内存总共可排队 1200 个数据包。如果资源平均分配，每个端口可获得 48 个独占缓冲区，每个队列最多 6 个数据包（48 除以 8），这通常不足以吸收哪怕一次短暂的流量突发。但是，将 50% 的缓冲区分配给共享后，每个端口仍保留 24 个独占缓冲区（每个队列 3 个），同时单个队列最多可增长到 603 个缓冲区（3 个独占缓冲区加 600 个共享缓冲区）。

RouterOS 允许对每个队列单独启用或禁用共享池。该功能有助于防止低优先级流量耗尽所有可用的硬件内存。此外，端口缓冲区限制可防止单个低速端口占用整个共享池。详情请参阅 [QoS 设置](#qos-settings) 和 [传输管理器](#transmission-manager)。

:::info
The default best-effort traffic class (PCP=0, DSCP=0) is traffic class 1, while the lowest priority traffic (PCP=1) uses traffic class 0.
:::

## 硬件资源 {#hardware-resources}

交换机芯片的硬件资源（内存）有限。有两项主要硬件资源与 QoS 操作相关：

- **数据包描述符** - 包含数据包控制信息，例如目标端口、报文头修改和其他元数据。
- **数据缓冲区** - 用于存储实际数据包载荷的内存块。缓冲区大小因交换机芯片型号而异；通常为 256 字节。

一个数据包描述符可能使用多个缓冲区（取决于载荷大小），在组播或广播流量情况下，缓冲区也可能由多个描述符共享。如果硬件没有足够的空闲描述符或缓冲区，数据包将被丢弃（tail-drop）。

硬件资源可以按目标类型（multicast/unicast）、按端口和按 TX 队列进行限制。达到其中任一限制时，将无法再为传输入队更多数据包，后续数据包会被丢弃。

RouterOS 对底层硬件细节进行了抽象，使资源限制既可以按数据包数量配置，也可以按总量的百分比配置。RouterOS 会根据用户指定的数据包限制和端口的 MTU 自动计算所需的硬件描述符和缓冲区数量。此外，RouterOS 还内置了预配置的硬件资源，因此在常见的 QoS 场景中无需手动配置。

:::danger
在运行时修改任何硬件资源分配参数都会导致设备临时停止运行，在此期间无法入队或传输任何数据包。设备转发流量时，预期会出现临时的数据包丢失。
:::

## 资源节省（上一代设备） {#resource-saving-previous-generation-devices}

:::info
本节仅适用于**不**支持 **Dynamic Buffers** 的设备。
:::

由于硬件资源无法在运行时重新分配，RouterOS 无法自动释放为不活动端口预留的队列缓冲区。这些缓冲区会保持未使用状态。但是，如果您知道某个特定端口将永远不会被使用（例如，该端口始终处于物理断开状态），则可以通过为内置的“offline” tx-manager 分配最小资源，手动释放相应的队列资源：

```ros
/interface/ethernet/switch/qos/port
set sfp-sfpplus1 tx-manager=offline
set sfp-sfpplus2 tx-manager=offline
```

:::danger
请勿在 **switch-cpu** 端口上配置“offline” tx-manager。
:::
:::warning
为 QSFP+ 或 QSFP28 接口配置 `tx-manager` 设置时，必须对该端口的全部四个子接口应用相同配置。例如，如果接口 qsfp28-1-1 处于活动状态并以 100Gbps 速率连接，而子接口（qsfp28-1-2、qsfp28-1-3、qsfp28-1-4）显示 non-running 标志，**请勿向这些 non-running 子接口分配“offline” tx-manager**。这样做也会影响 100Gbps 链路。但是，如果四个子接口均未运行，则可以安全地分配“offline” tx-manager 设置。
:::

## 流量优先级 {#traffic-prioritization}

硬件支持两种流量传输优先级机制：

- **Strict Priority** - 优先级更高的队列的流量始终优先发送。
- **Enhanced Transmission Selection (ETS)** - 多个队列通过加权轮询同时参与数据包发送调度。

**严格优先级**排队机制较为简单直接。如果最高优先级队列（Q7）中有数据包，则优先传输这些数据包。当 Q7 为空时，传输 Q6 的数据包，依此类推。只有当其他所有队列都为空时，才传输最低优先级队列（Q0）的数据包。

严格优先级的缺点是：在“过度优先”较高优先级队列时，较低优先级队列的时延会增加。假设 TC5 的可接受时延为 20 ms，TC3 为 50 ms。由于队列具有严格优先级，进入 Q5 的流量会被立即发送，从而为较低优先级队列（Q4..Q0）中的每个数据包增加额外时延。Q5 中的突发数据包（例如语音呼叫开始时）可能会暂时“瘫痪” Q3，使 TC3 的时延超过可接受的 50 ms（甚至因队列已满而导致丢包），而 TC5 数据包则以 &lt;1ms 的时延发送（远低于 20 ms 的限制）。如果通过穿插发送 TC3 数据包来略微牺牲 TC5 的时延，就能让各方都满意。这正是 **ETS** 的用途。

**增强传输选择（ETS）**以加权轮询的方式，从多个队列（组成员）中调度流量进行发送。队列的权重决定了每轮从该队列发送的数据包数量。例如，如果 Q2、Q1 和 Q0 是组成员，其权重分别为 3、2 和 1，则调度器会从 Q2 发送 3 个数据包，从 Q1 发送 2 个，从 Q0 发送 1 个。在上述示例的每一轮中，实际发送顺序为“Q2、Q1、Q0、Q2、Q1、Q2”，从而实现更公平的调度。

共有两个硬件组：`low-priority-group` 和 `high-priority-group`。两组之间存在严格的优先级顺序：仅当 high-priority-group 中的*所有*队列均为空时，low-priority-group 才会发送。不过，也可以仅使用一个组来承载所有队列。

RouterOS 的默认（内置）队列设置如下所示。Q3-Q5 在高优先级组内共享带宽，当 Q6 和 Q7 为空时才会发送数据包。Q0-Q2 是 low-priority-group 的成员，当 Q3-Q7 为空时才会发送数据包。

```ros
[admin@MikroTik] /interface/ethernet/switch/qos/tx-manager/queue> print 
Columns: TX-MANAGER, TRAFFIC-CLASS, SCHEDULE, WEIGHT, QUEUE-BUFFERS, USE-SHARED-BUFFERS
#  TX-MANAGER  TRAFFIC-CLASS  SCHEDULE             WEIGHT  QUEUE-BUFFERS  USE-SHARED-BUFFERS
0  default     0              low-priority-group   1       auto           no                
1  default     1              low-priority-group   2       auto           yes                
2  default     2              low-priority-group   3       auto           yes                
3  default     3              high-priority-group  3       auto           yes               
4  default     4              high-priority-group  4       auto           yes               
5  default     5              high-priority-group  5       auto           yes               
6  default     6              strict-priority              auto           yes               
7  default     7              strict-priority              auto           yes 
```

:::tip
建议所有组成员彼此相邻。
:::

## 主动队列管理（AQM） {#active-queue-management-aqm}

### 加权随机早期检测（WRED） {#weighted-random-early-detection-wred}

WRED 是一种按队列运行的拥塞控制机制。它会在队列溢出之前丢弃数据包，从而向终端设备发出拥塞事件信号。WRED 依赖终端中响应丢包的速率节流机制，例如 TCP/IP。

WRED 使用随机丢包算法预判拥塞事件，并在拥塞实际发生前通过限制流量速率来响应。WRED 的随机性可防止 TCP 流全局同步所导致的吞吐量崩溃。

可以在每个 Tx Manager 中按队列启用或禁用 WRED。对于无损流量类别，应禁用 WRED。在本来就不应发生拥塞的高速端口上，也没有理由启用 WRED。

WRED 的行为通过 WRED 阈值来控制。WRED 阈值定义了可超过队列共享缓冲区上限（cap）的最大数据包数或字节数。当队列使用量超过其相应容量时，开始随机丢包：

- `queueX-packet-use > queueX-shared-packet-cap`，或
- `queueX-byte-use > queueX-shared-byte-cap`。

使用量超出容量越多，丢包概率就越高，并在达到 `queueX-shared-packet-cap + wred-packet-threshold`（或等效字节数）时升至 100%。

RouterOS 会根据队列或共享池容量自动选择实际的 WRED 阈值。用户可通过 QoS Settings 调整阈值。

:::danger
WRED 要求相应的 Tx 队列使用共享缓冲区（**use-shared-buffers=yes**）。
:::

选择 WRED 阈值需要在拥塞预判与突发吸收之间权衡。设置较高的 WRED 阈值可能会更早地限制流量速率，从而缓解拥塞。然而，高阈值会使有限的流量突发发生丢包，而这些突发本可被队列缓冲区吸收；若 WRED 未触发，则可无损发送。

例如，发起远程数据库连接时，初始化阶段通常先产生较大的流量（“数据包突发”），随后流量速率降至“合理”水平。初始化期间任何丢包都会因需要重传而导致数据库连接变慢。因此，建议对此类流量降低 WRED 阈值，或完全禁用 WRED。相反的情况是视频流，早期拥塞检测有助于选择舒适的流媒体速率，而不会因重传损失过多带宽，也不会牺牲质量级别。

:::info
使用 Switch Rules (ACL) 或其他 QoS Marking 技术来区分流量，并将数据包放入具有所需 WRED 设置的队列。
:::

以下脚本通过将 TCP/IP 流量重定向到 queue2，仅对 TCP/IP 流量应用 WRED。UDP 及其他数据包仍留在 queue1 中，因为其端点通常无法对早期丢弃作出响应。queue1 和 queue2 被平等调度，不会优先处理其中一个队列：

```ros
/interface/ethernet/switch/qos/profile
add name=tcp-wred traffic-class=2 pcp=0 dscp=0

# move TCP traffic to queue2
/interface/ethernet/switch/rule
add new-qos-profile=tcp-wred ports=ether1,ether2,ether3,ether4 protocol=tcp switch=switch1

# set the same scheduling priority (weight) between queue1 and queue2
# apply WRED only to queue2 - TCP traffic
/interface/ethernet/switch/qos/tx-manager/queue/
set [find where traffic-class=1] weight=2 schedule=low-priority-group use-shared-buffers=yes wred=no
set [find where traffic-class=2] weight=2 schedule=low-priority-group use-shared-buffers=yes wred=yes
```

## 显式拥塞通知（ECN） {#explicit-congestion-notification-ecn}

部分交换芯片型号支持对 IP 数据包进行硬件级 ECN 标记，符合 RFC 3168。该机制的工作方式与 WRED 类似，但在发生拥塞时不会丢弃数据包，而是在 ECN 字段中将其标记为 CE（Congestion Experienced，二进制 11）。只有支持 ECN 的 IP 数据包才能收到该标记，即 ECN 字段值为 ECT(1) 或 ECT(0)（二进制 01 或 10）的数据包。不支持 ECN 的传输数据包（ECN=00）永远不会被标记。如果数据包已带有 CE 标记（ECN=11），则无论设备是否发生拥塞，都会保留该标识。

要启用 ECN 标记，请在所需的 [Tx Manager Queue](/docs/bridging-and-switching/quality-of-service#transmission-manager) 上设置 **ecn=yes**。

:::danger
ECN 标记机制要求相应的 Tx 队列使用共享缓冲区（**use-shared-buffers=yes**）。
:::

当满足以下**全部**条件时，数据包会收到 CE 标记：

1. 数据包为 IPv4 或 IPv6。
2. IP 报头中的 ECN 字段值为 ECT(1) 或 ECT(0)。
3. 出端口的 Tx Queue 已启用 **ecn=yes**，并使用共享缓冲区（**use-shared-buffers=yes**）。
4. 队列用量超过共享缓冲区容量：`queueX-packet-use > queueX-shared-packet-cap` 或 `queueX-byte-use > queueX-shared-byte-cap`。

:::danger
由于启用 ECN（ecn=yes）后不会丢弃支持 ECN 的数据包，若流量发送方未及时响应拥塞通知，队列用量可能超过 WRED 阈值。
:::

## 基于优先级的流量控制（PFC） {#priority-based-flow-control-pfc}

基于优先级的流量控制（PFC）可为最多八个流量类别实现无损运行，确保某一流量类别中的拥塞不会暂停其他类别的流量。这样，对丢包敏感的流量类型便可与容忍丢包的流量类型共存于同一网络。

支持 PFC 的交换芯片遵循 IEEE 802.1Qbb PFC 标准，这意味着它们能够生成并响应 PFC 帧。当出端口发生拥塞时，源端口会为受影响的流量类别发送 PFC 帧。生成的 PFC 帧在暂停（XOFF）时使用定时器值 0xFFFF，在恢复（XON）时使用 0x0，并在优先级使能向量中设置相应的位。在接收端，PFC 帧会按帧中指定的时长暂停目标端口上的特定优先级队列。

在 RouterOS 中，PFC 配置以配置文件的形式组织。每个端口可分配到特定的 PFC 配置文件，该文件定义要启用 PFC 的流量类别、分别用于发送 XOFF 和 XON 帧的暂停与恢复阈值，以及所分配的端口应发送和/或接收 PFC 帧。

当出端口发生拥塞时，PFC 会在入端口上触发。必须使用共享缓冲区，将入向流量的大小与等待在 Tx 队列中的数据包关联起来。对于每个已启用 PFC 的流量类别，请在相应的 Tx 队列上设置 **use-shared-buffers=yes**。

:::info
RouterOS 在流量类别与 Tx 队列之间实现 1:1 映射。流量类别为 0 的数据包入队到 queue0，TC1 入队到 queue1，依此类推，直到 TC7 入队到 queue7。因此，在本文档中，“流量类别”与“Tx 队列”这两个术语可互换使用。
:::

选择暂停阈值和恢复阈值时，需考虑 PFC 帧的发送和处理延迟。例如，设备 A 在时刻 T 发生拥塞，向设备 B 发送 PFC 暂停帧，设备 B 在时刻 T+D 处理该帧并停止发送。在 delta 时间 D 内，设备 B 仍在继续发送流量。如果设备 A 将暂停阈值配置为 100%，则其没有空闲缓冲区可用，数据包可能被丢弃，这对于无损流量类别是不可接受的。将暂停阈值设置得更低（例如 80%），可在仍保留空闲内存的情况下发送 PFC 暂停帧，从而在 delta 时间 D 内吸收流量。恢复阈值同样遵循这一原则。将其设置为 0% 会使设备在 delta 时间内保持空闲，从而降低整体吞吐量。

PFC 接收需要为所有相关队列设置 egress rate，以计算暂停时间，即使该速率与线速相同。例如，若 PFC 运行在流量类别 3 上，则所分配的端口需要设置 `egress-rate-queue3`。

```routeros
/interface/ethernet/switch/qos/priority-flow-control/add name=pfctc3 traffic-class=3 rx=yes
/interface/ethernet/switch/qos/port/set sfp-sfpplus1,sfp-sfpplus2 pfc=pfctc3 egress-rate-queue3=10G
```

## 属性参考 {#property-reference}

### 交换机设置 {#switch-settings}

**子菜单：** `/interface/ethernet/switch`

交换机 QoS 设置（在现有设置之外）。

| 属性 | 说明 |
| :-- | :-- |
| **qos-hw-offloading**（*yes \| no*；默认：**no**） | 为指定的交换机芯片启用 QoS（前提是该芯片支持 QoS）。<br/> 新一代设备始终强制 <strong>qos-hw-offloading=yes</strong>。 |

:::tip
启用 QoS 后，关闭 **qos-hw-offloading** 设置并不能完全恢复到之前的功能。建议在禁用该设置后重启设备。
:::

### 端口设置 {#port-settings}

**子菜单：** `/interface/ethernet/switch/qos/port`

该子菜单用于配置单个交换机端口的 QoS 设置。它允许为到达特定端口的入向数据包分配 QoS 配置文件。如果端口被配置为 trusted，则所分配的配置文件可被基于数据包头部值的匹配规则覆盖。

默认情况下，所有端口均为 untrusted，并使用默认 QoS 配置文件（Best-Effort，PCP=0，DSCP=0）。在此默认状态下，出向数据包中的优先级字段会被清除。

#### 端口统计 {#port-stats}

**Example**

```ros
[admin@Mikrotik] /interface/ethernet/switch/qos/port> print stats where name=ether2
                  name:     ether2
             tx-packet:      2 887
               tx-byte:  3 938 897
           drop-packet:      1 799
             drop-byte:  2 526 144
      tx-queue0-packet:         50
      tx-queue1-packet:      1 871
      tx-queue3-packet:        774
      tx-queue5-packet:        192
        tx-queue0-byte:      3 924
        tx-queue1-byte:  2 468 585
        tx-queue3-byte:  1 174 932
        tx-queue5-byte:    291 456
    drop-queue1-packet:      1 799
      drop-queue1-byte:  2 526 144
```

| 属性 | 说明 |
| :-- | :-- |
| **name** | 端口名称。 |
| **tx-packet** | 通过此端口发送的数据包总数。 |
| **tx-byte** | 通过此端口发送的字节总数。 |
| **drop-packet** | 本应通过此端口发送，但因资源不足（例如队列缓冲区）或 QoS Enforcement 而被丢弃的数据包总数。 |
| **drop-byte** | 本应通过此端口发送但被丢弃的字节总数。 |
| **tx-queue0-packet** .. **tx-queue7-packet** | 从相应队列通过此端口发送的数据包数。 |
| **tx-queue0-byte** .. **tx-queue7-byte** | 从相应队列通过此端口发送的字节数。 |
| **drop-queue0-packet** .. **drop-queue7-packet** | 从相应队列丢弃（或由于资源不足而根本未入队）的数据包数。 |
| **drop-queue0-byte** .. **drop-queue7-byte** | 从相应队列丢弃的字节数。 |

#### 端口资源与使用情况 {#port-resourcesusage}

:::danger
由于硬件限制，某些交换机芯片型号在访问 QoS 端口 `usage` 数据时可能会导致流量中断。端口 `usage` 仅用于诊断/故障排查。如需监控，请改用 QoS `monitor` 或端口 `stats`。
:::

**Example**

```ros
[admin@crs326] /interface/ethernet/switch/qos/port> print usage where name=ether2
                 name:  ether2
           packet-cap:     136
           packet-use:       5
             byte-cap:  35 840
             byte-use:   9 472
    queue0-packet-cap:     130
    queue0-packet-use:       1
    queue1-packet-cap:       5
    queue1-packet-use:       4
    queue3-packet-cap:      65
    queue3-packet-use:       2
      queue0-byte-cap:  24 576
      queue0-byte-use:     256
      queue1-byte-cap:   7 680
      queue1-byte-use:   6 144
      queue3-byte-cap:  14 080
      queue3-byte-use:   3 072
```

| 属性 | 说明 |
| :-- | :-- |
| **name** | 端口名称。 |
| **packet-cap** | 端口的数据包容量。可通过该端口入队等待发送的最大数据包数。 |
| **packet-use** <sup>1</sup> | 端口的数据包使用量。当前在该端口所有队列中入队的数据包数。 |
| **byte-cap** | 端口的字节容量（缓冲区大小）。可通过该端口入队等待发送的最大字节数。 |
| **byte-use** <sup>1</sup> | 端口的字节使用量。当前为已入队数据包分配的硬件缓冲区大小（以字节为单位）。由于缓冲区按块分配（通常每块 256B），因此分配的缓冲区大小可能大于实际有效载荷。 |
| **queue0-packet-cap** .. **queue7-packet-cap** <sup>2</sup> | 单个队列容量。可在相应队列中入队的最大数据包数（除非启用了 **Shared Buffers**）。 |
| **queue0-shared-packet-cap** .. **queue7-shared-packet-cap** <sup>2</sup> | 共享队列容量（单个队列容量 + 共享缓冲区）。可在相应队列中入队的最大数据包数。 |
| **queue0-packet-use** .. **queue7-packet-use** <sup>2</sup> | 队列数据包使用量。相应队列中已入队的数据包数。 |
| **queue0-byte-cap** .. **queue7-byte-cap** <sup>2</sup> | 单个队列容量。可在相应队列中入队的最大字节数（除非启用了 **Shared Buffers**）。 |
| **queue0-shared-byte-cap** .. **queue7-shared-byte-cap** <sup>2</sup> | 共享队列容量（单个队列容量 + 共享缓冲区）。可在相应队列中入队的最大字节数。 |
| **queue0-byte-use** .. **queue7-byte-use** <sup>2</sup> | 队列缓冲区使用量（以字节为单位）。当前为相应队列中的数据包分配的硬件缓冲区大小（以字节为单位）。 |
| **queue0-byte-max** .. **queue7-byte-max** <sup>2</sup> | 队列缓冲区最大填充水平（以字节为单位）。仅在提供队列统计服务的设备上可用。使用 `reset-counters` 命令重置数值。 |

<sup>**1**</sup> Port's packet/byte usage can exceed the capacity if Shared Buffers are enabled.  
<sup>**2**</sup> Only the queues in use are printed.

#### 端口 PFC 统计（前几代） {#port-pfc-stats-previous-generations}

**Example**

```ros
[admin@crs317] /interface/ethernet/switch/qos/port> print pfc interval=1 where running
                 name:  sfp-sfpplus1 sfp-sfpplus2   ether1
                  pfc:          roce     disabled disabled
               pfc-tx:            46            
        pfc-paused-tc:             3            
 pfc3-pause-threshold:     1 048 576            
pfc3-resume-threshold:        10 240            
             pfc3-use:     1 075 200
```

| 属性 | 说明 |
| :-- | :-- |
| **name** | 端口名称。 |
| **pfc** | PFC 配置文件名称。 |
| **pfc-rx** | 接收的 PFC 帧计数。 |
| **pfc-tx** | 发送的 PFC 帧计数。 |
| **pfc-paused-tc** | 应暂停的流量类别列表（从发送方角度）。PFC 暂停帧（XOFF）会定期发送，并使用此端口设置的所列定时器。 |
| **pfc0-pause-threshold .. pfc7-pause-threshold** | 相应流量类别的暂停阈值。仅显示已启用 PFC 的流量类别。 |
| **pfc0-resume-threshold .. pfc7-resume-threshold** | 相应流量类别的恢复阈值。仅显示已启用 PFC 的流量类别。 |
| **pfc0-use .. pfc7-use** | 相应流量类别的当前缓冲区用量（字节）。换言之，它是指从该端口接收的、在所有端口上排队的数据包总大小。仅显示已启用 PFC 的流量类别。 |

#### 端口 PFC 统计（新一代） {#port-pfc-stats-new-generations}

**Example**

```routeros
[admin@crs812] /interface/ethernet/switch/qos/port> print pfc interval=1 where pfc=roce
                 name:       sfp56-5 
                  pfc:          roce
             rx-pause:           287              
             tx-pause:            46             
             pfc3-use:     2 184 200 
```

| 属性 | 说明 |
| :-- | :-- |
| **name** | 端口名称。 |
| **pfc** | PFC 配置文件名称。 |
| **pfc0-use .. pfc7-use** | 相应流量类别的当前缓冲区用量（字节）。换言之，它是指从该端口接收的、在所有端口上排队的数据包总大小。仅显示已启用 PFC 的流量类别。 |
| **rx-pause** | 接收的暂停帧计数。 |
| **tx-pause** | 发送的暂停帧计数。 |

### QoS 菜单 {#qos-menu}

**子菜单：** `/interface/ethernet/switch/qos`

整个 QoS 硬件配置位于 `/in/eth/sw/qos` 下。这种集中管理方式可将所有与 QoS 相关的配置项保存在同一位置，便于使用 `/in/eth/sw/qos/export` 监控和导出设置。

QoS 条目有两个主要标志指示器：

- **H** - 硬件卸载表项。
- **I** - 非活动表项。

### QoS 设置 {#qos-settings}

**子菜单：** `/interface/ethernet/switch/qos/settings`

| 属性 | 说明 |
| :-- | :-- |
| **mirror-buffers**（*percent*：1..90；默认：**auto**） | 用于[镜像](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#mirroring)流量的数据包缓冲区最大数量（占总缓冲区内存的百分比）。 |
| **mirror-profile**（*name*；默认：**default**） | 分配给[镜像](/docs/bridging-and-switching/marvell-prestera-switch-chip-features#mirroring)数据包的 [QoS 配置文件](#qos-profile)名称（参见 **`/in/eth/sw/qos/profile`**）。 |
| **multicast-buffers**（*percent*：1..90；默认：**auto**） | 用于组播/广播流量的数据包缓冲区最大数量（占总缓冲区内存的百分比）。 |
| **shared-buffers**（*percent*：0..90；默认：**auto**） | 各端口之间共享的数据包缓冲区最大数量（占总缓冲区内存的百分比）。将其设置为 0 将禁用缓冲区共享。剩余的缓冲区内存会在各端口之间分配。<br/>在使用 <strong>Dynamic Buffers</strong> 的新一代交换芯片上，所有缓冲区均被视为共享。交换芯片会根据当前拥塞程度自动调整端口和队列的缓冲区限制。使用 auto 值可让设备利用 100% 的可用缓冲区内存，这是大多数场景下的推荐设置。在延迟比避免丢包更重要的特定场景中，可以手动降低缓冲区限制。 |
| **lossless-buffers**（*percent*：0..100；默认：**auto**） | 如果设备支持多个共享缓冲池，此设置可用于调整无损池的大小（占 *共享* 缓冲区内存的百分比，其中 100% 表示由 **shared-buffers** 设置分配的所有共享缓冲区）。例如，如果 shared-buffers=50 且 lossless-buffers=80，则无损池获得总缓冲区内存的 40%（50% 的 80%，即“0.8 \* 0.5 = 0.4”），而有损池获得剩余的 10% 共享缓冲区。 |
| **lossless-traffic-class**（*integer array*：0..7；默认：**auto**） | 无损流量类别列表。 |
| **wred-threshold**（*low \| medium \| high*；默认：**medium**） | 共享队列上限（`queueX-shared-packet-cap` 或 `queueX-shared-byte-cap`）之上发生随机丢弃的数据包相对数量。该阈值仅适用于启用了[加权随机早期检测](/docs/bridging-and-switching/quality-of-service#weighted-random-early-detection-wred)（**wred=yes**）且使用共享缓冲区的队列（**use-shared-buffers=yes**）。队列缓冲区填充水平越高，数据包丢弃概率越大。*low* 阈值表示随机尾部丢弃开始得更晚；*high* 则表示开始得更早。 |

### QoS Monitor

**Command:**`/interface/ethernet/switch/qos/monitor`

#### Example

```ros
[admin@crs312] /interface/ethernet/switch/qos> monitor once
           total-packet-cap: 11 480   
           total-packet-use: 0        
             total-byte-cap: 2648.0KiB
             total-byte-use: 0        
       multicast-packet-cap: 1 148    
       multicast-packet-use: 0        
         multicast-byte-cap: 264.8KiB 
         multicast-byte-use: 0        
  mirror-ingress-packet-cap: 1 148    
  mirror-ingress-packet-use: 0        
    mirror-ingress-byte-cap: 264.8KiB 
    mirror-ingress-byte-use: 0        
   mirror-egress-packet-cap: 1 148    
   mirror-egress-packet-use: 0        
     mirror-egress-byte-cap: 264.8KiB 
     mirror-egress-byte-use: 0        
      lossy-pool-packet-cap: 2 301    
      lossy-pool-packet-use: 0        
   lossless-pool-packet-cap: 2 301    
   lossless-pool-packet-use: 0        
        lossy-pool-byte-cap: 530.0KiB 
        lossy-pool-byte-use: 0        
     lossless-pool-byte-cap: 530.0KiB 
     lossless-pool-byte-use: 0 
```

Monitors hardware QoS resources.

| Property | Description |
| :-- | :-- |
| **total-packet-cap** *(integer)* | Total packet capacity. The maximum number of hardware packet descriptors that the device can store in all queues. |
| **total-packet-use** *(integer)* | Total packet usage. The current number of packet descriptors residing in the hardware memory. |
| **total-byte-cap** *(byte)* | Total tx memory capacity. |
| **total-byte-use** *(byte)* | Total tx memory usage. The current number of bytes occupied by the packets in all tx queues. |
| **multicast-packet-cap***(integer)* | Multicast packet capacity. The maximum number of hardware packet descriptors that can be used by multicast/broadcast traffic. Depends on the **multicast-buffers** setting. |
| **multicast-packet-use** *(integer)* | Multicast packet usage. The hardware makes a copy of the packet descriptor for each multicast destination. |
| **mirror-ingress-packet-cap** *(integer)* | Ingress mirror packet capacity. The maximum number of hardware packet descriptors that can be used by ingress mirrored traffic. Depends on the **mirror-buffers** setting. |
| **mirror-ingress-packet-use** *(integer)* | Ingress mirror packet usage. |
| **mirror-ingress-byte-cap** *(byte)* | Ingress mirror byte capacity. Depends on the **mirror-buffers** setting. |
| **mirror-ingress-byte-use** *(byte)* | Ingress mirror byte usage. |
| **mirror-egress-packet-cap** *(integer)* | Egress mirror packet capacity. The maximum number of hardware packet descriptors that can be used by egress mirrored traffic. Depends on the **mirror-buffers** setting. |
| **mirror-egress-packet-use** *(integer)* | Egress mirror packet usage. |
| **mirror-egress-byte-cap** *(byte)* | Egress mirror byte capacity. Depends on the **mirror-buffers** setting. |
| **mirror-egress-byte-use** *(byte)* | Egress mirror byte usage. |
| **shared-packet-cap** *(integer)* | Shared packet capacity. The maximum number of hardware packet descriptors that can be shared between ports and tx queues. Depends on the **shared-buffers** setting. |
| **shared-packet-use** *(integer)* | Shared packet usage. The current number of shared packet descriptors used by all tx queues. |
| **shared-byte-cap** *(byte)* | Shared tx memory capacity. Depends on the **shared-buffers** setting. |
| **shared-byte-use** *(byte)* | Shared tx memory usage. The current number of shared buffers occupied by the packets in all tx queues. |
| **lossy-pool-packet-cap**(integer) | Shared packet capacity of the lossy pool. The field is omitted if the device does not support multiple shared pools. |
| **lossy-pool-packet-use (integer)** | Shared packet usage of the lossy pool. The field is omitted if the device does not support multiple shared pools. |
| **lossless-pool-packet-cap (integer)** | Shared packet capacity of the lossless pool. The field is omitted if the device does not support multiple shared pools. |
| **lossless-pool-packet-use (integer)** | Shared packet usage of the lossless pool. The field is omitted if the device does not support multiple shared pools. |
| **wred-packet-cap** *(integer)* | The maximum packet count that a queue can use above the shared cap (`queueX-shared-packet-cap` in `/in/eth/sw/qos/port/print usage`) to trigger a random tail drop. For example, if `queue1-shared-packet-cap=3072` and `wred-packet-cap=512`, WRED triggers when `queue1-packet-use` exceeds 3072, reaching 100% drop rate at 3072+512=3584 packets. |
| **wred-byte-cap** *(integer)* | The maximum byte count that a queue can use above the shared cap (`queueX-shared-byte-cap`) to trigger a random tail drop. For example, if `queue1-shared-byte-cap=768KiB` and `wred-byte-cap=128KiB`, WRED triggers when `queue1-packet-use` exceeds 768KiB, reaching 100% drop rate at 768+128=896KiB. |

### QoS Profile

**Sub-menu:** `/interface/ethernet/switch/qos/profile`

QoS profiles determine priority field values (PCP, DSCP) for the forwarded/routed packets. Congestion avoidance/resolution is based on QoS profiles. Each packet gets a QoS profile assigned based on the ingress switch port QoS settings (see `/in/eth/sw/port`).

| Property | Description |
| :-- | :-- |
| ****color**** (*green \| yellow \| red*; Default: **green**) | Traffic color for color-aware drop precedence management. Leave the default value (green) for color-blind drop precedence management. |
| ****dscp**** (*integer: 0..63*; Default: **0**) | IPv4/IPv6 DSCP field value for the egress packets assigned to the QoS profile. |
| **name** (*string*; Default: ) | The user-defined name of the QoS profile. |
| **pcp** (*integer: 0..7*; Default: **0**) | VLAN priority value (IEEE 802.1q PCP - Priority Code Point). Used only if the egress packets assigned to the QoS profile are VLAN-tagged (have the 802.1q header). The value can be further altered via the QoS Egress Map. |
| **traffic-class** (*integer: 0..7*; Default: **0**) | The traffic class determines the packet priority and the egress queue (see **tx-manager**). The queue number is usually the same as the traffic class (packets with tc0 go into queue0, tc1 - queue1, ... tc7 - queue7). Unlike pcp, where 0 means the default priority but 1 - the lowest one (and further customizable), traffic classes are strictly ordered. TC0 always selects the lowest priority, etc. |
| ******automap******(yes*\| no*; Default: **yes**) | Automatically maps packets with matching PCP or DSCP values to this QoS profile. Only applies to **trusted** ports. |

### QoS Mapping

**Sub-menu:** `/interface/ethernet/switch/qos/map`

Priority-to-profile mapping table(-s) for trusted packets. All switch chips have one built-in map - **default**. In addition, some models allow the user to define custom mapping tables and assign different maps to various switch ports via the **qos-map** property:

- Devices based on **Marvell Prestera **98DX224S, 98DX226S****, or ****98DX3236**** switch chip models support only one map - default.
- Devices based on **Marvell Prestera 98DX8xxx**, **98DX4xxx** switch chips, or **98DX325x** model devices support up to 12 maps (the default + 11 user-defined).

| Property | Description |
| :-- | :-- |
| **name** (*string*; Default: ) | The user-defined name of the mapping table. |

#### `VLAN Map`

**Sub-menu:** `/interface/ethernet/switch/qos/map/vlan`

Matches VLAN priorities (802.1p PCP/DEI fields) to QoS profiles. By default, all values are matched to the default QoS profile.

| Property | Description |
| :-- | :-- |
| ****dei-only**** (yes *\| no*; Default: **no**) | Maps only packets with DEI (formerly CFI) bit set in the VLAN header. |
| **map** (*name*; Default: **default**) | The name of the mapping table. |
| **profile** (*name*; Default: ) | The name of the QoS profile to assign to the matched packets. |
| **pcp** (*range: 0..7*; Default: **0**) | VLAN priority (PCP) value(-s) for the lookup. |

#### DSCP Map

**Sub-menu:** `/interface/ethernet/switch/qos/map/ip`

Matches DSCP values to QoS profiles.

| Property | Description |
| :-- | :-- |
| **dscp** (*range: 0..63*; Default: **0**) | DSCP value(-s) for the lookup. |
| **map** (*name*; Default: **default**) | The name of the mapping table. If not set, the standard (built-in) mapping table gets altered. |
| **profile** (*name*; Default: ) | The name of the QoS profile to assign to the matched packets. |

### Transmission Manager

**Sub-menu:** `/interface/ethernet/switch/qos/tx-manager`

Transmission (Tx) Manager controls packet enqueuing for transmission and packet tx order. Different switch ports can be assigned to different Tx managers. The maximum number of hardware Tx managers depends on the switch chip model.

| Property | Description |
| :-- | :-- |
| **name** (*string*; Default: ) | The user-defined name of the Tx Manager |
| **queue-buffers***(percent: 0%..100% \| bytes \| auto;*Default:**auto**) | The total number of hardware Tx buffers allocated to all ports linked to this Tx Manager. Any value but **auto** is NOT scaled by the number of ports. For example, if queue-buffers=30%, and there are 3 ports using this Tx Manager, each respective port receives 10% of the total available resources. Adding two more ports to the Tx Manager drops per-port buffers down to 6% (30/5). |

:::info
Port status has no effect on the allocated resources. Running ports receive the same amount of queue buffers as disconnected or disabled ones if all of them are assigned to the same Tx Manager.
:::

#### Transmission Queue Scheduler

**Sub-menu:** `/interface/ethernet/switch/qos/tx-manager/queue`

Each port has eight Tx queues. The assigned Tx Manager controls packet enqueuing and schedules transmission orders. Each queue can have either strict priority (where packets with the highest traffic class are always transmitted first) or be grouped together for a weighted round-robin tx schedule.

Creating a Tx Manager automatically creates all eight respective queue schedulers.

:::danger
Changing any properties of Tx manager or queues completely halts traffic enqueueing and transmission during the offload process. Temporary packet loss is expected while the device is forwarding traffic.
:::

| Property | Description |
| :-- | :-- |
| **tx-manager** (*name*; *read-only*) | The linked Tx Manager |
| **traffic-class** (*integer: 0..7*;  *read-only*) | The traffic class (tc0..tc7) and the respective port queue (queue0..queue7) that the scheduler controls. |
| **schedule**(*strict-priority \| high-priority-group \| low-priority-group* ) | <ul><li><strong>strict-priority</strong> - packets in the respective queue are always scheduled before moving to lower traffic classes. Packets with lower traffic classes are not transmitted until the current queue is empty.</li><li><strong>high-priority-group</strong> - all queues in the group are scheduled together by using a weighted round-robin principle. For example, if TC5 has weight 4, TC4 - 3, and TC3 - 2, then the scheduler transmits 4 packets from queue5, 3 packets from Q4, and 2 packets from Q3 in a single round. To achieve lower latency, each round is "sliced" between all queues in the group. In other words, the packet order in each round of the above example is "Q5, Q4, Q3, Q5, Q4, Q3, Q5, Q4, Q5".</li><li><strong>low-priority-group</strong> - similar logic to the high-priority-group, but the low-priority-group is scheduled only when all queues in the high-priority-group are empty.</li></ul> |
| **weight** *(integer: 0..255;* Default: **1**) | The weight value for the traffic class if it is a member of a schedule group. The field is not used in the case of a strict priority schedule. |
| ****queue-buffers*****(percent: 0%..100% \| bytes \| auto;*Default:**auto**) | The number of hardware Tx buffers allocated to this queue. Any value but **auto** is NOT scaled by the number of ports, i.e., the value gets split on ports linked to the Tx Manager. When given in percent, it means percentage of the tx-manager's queue-buffers value. |
| ****use-shared-buffers**** *(yes \| no)* | Allow the queue to use the shared buffer pool when **queue-buffers**are full. If the queue is full and the shared buffers are disabled, the packet gets dropped. If the shared buffers are enabled, the queue may use up to **shared-packet-cap** or **shared-poolX-packet-cap** (see [QoS Settings](#qos-settings) for details) packets from the shared pool. |
| ****wred****(*yes \| no*; Default: **no)** | Enables/disables [Weighted Random Early Detection](/docs/bridging-and-switching/quality-of-service#weighted-random-early-detection-wred) for the given queue. |
| *****ecn (******yes \| no; Default: **no**)* | Enables/disables [ECN marking](http://help.mikrotik.com#ecn) of the transmitted packets. |
| ****wred-actual****(*yes \| no*;  read-only) | The actual WRED value. |
| ****ecn-actual**** (*yes \| no*;  read-only) | The actual ECN value. |

:::danger
On some device models, due to hardware limitations, enabling ECN on one queue turns on CE marking of ECN-capable packets on all queues. In such cases, `ecn-actual=yes` despite `ecn=no`.
:::

### Priority-based Flow Control (PFC) {#priority-based-flow-control-pfc-1}

**Sub-menu:** `/interface/ethernet/switch/qos/priority-flow-control`

[PFC](/docs/bridging-and-switching/quality-of-service#priority-based-flow-control-pfc-1) configuration is organized in profiles. Different switch ports can be assigned to different PFC profiles. The maximum number of hardware Tx managers depends on the switch chip model. The builtin profile named "**disabled**" cannot be changed.

| Property | Description |
| :-- | :-- |
| **name** (*string*; Default: ) | The user-defined name of the PFC profile |
| **pause-threshold** (*percent: 0%..100% \| bytes \| auto;* Default: **auto)** | Transmits a pause frame (XOFF) when the total size of enqueued packets reaches this threshold. Enqueued packets are counted per ingress port. Applies only when **tx=yes**. The value can be given either explicitly in bytes or percent of the respective shared pool size (**shared-poolX-byte-cap**). |
| **resume-threshold** (*percent: 0%..100% \| bytes \| auto;* Default: **auto)** | Transmits a resume frame (XON) when the total size of enqueued packets drops down to this threshold. Enqueued packets are counted per ingress port. Applies only when **tx=yes**. The value can be given either explicitly in bytes or percent of the respective shared pool size (**shared-poolX-byte-cap**). |
| ****rx**** (*yes \| no*; Default: **no)** | Enables receiving of PFC frames. The received PFC frame pauses the specific priority queues on the port that received the PFC frame for the duration specified by the PFC frame. Disabling rx disables queue pausing. |
| **traffic-class** (*integer array: 0..7*) | The list of PFC-enabled traffic classes. |
| **tx** (*yes \| no*; Default: **no)** | Enables transmission of PFC frames. |
