---
sidebar_key: "bridging-and-switching/quality-of-service"
sidebar_position: 3
title: "Quality of Service"
description: 'This documentation introduces Quality of Service (QoS) features in MikroTik RouterOS for devices with Marvell Prestera switch chips, detailing QoS prioritization, traffic shaping, and congestion management. It covers RouterOS v7.23 enhancements like lossless traffic support, dynamic buffers, and QoS device compatibility tables for various switch models.'
tags:
  - 'qos'
  - 'marvell-prestera'
  - 'active-queue-management'
source: https://manual.mikrotik.com/docs/bridging-and-switching/quality-of-service
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T14:14:56.243Z"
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

## RouterOS v7.23 中的 QoS 变更 {#qos-changes-in-routeros-v723}

RouterOS v7.23 在服务质量（QoS）卸载方面引入了重大变更。这些变更简化了配置过程，并增加了对“无损”流量类别的支持。尽管硬件资源有限，但当所有已连接的设备都支持这些功能并已正确配置时，使用 ECN 和/或 PFC 的主动队列管理可以防止数据包丢失。之前的 RouterOS 版本已支持 ECN 和 PFC，但 v7.23 简化了它们的配置方式。

:::info
并非所有设备都支持无损流量。请查看 QoS 设备支持表。
:::

### 配置变更摘要 {#configuration-change-summary}

- QoS Settings：大多数更改项默认设置为“auto”，由 RouterOS 为当前配置选择最合适的已知设置。
- QoS Settings：新增 `lossless-traffic-class` 和 `lossless-buffers`，可显式指定无损流量，并为其预留队列资源。用户也可以将这些字段保留为“auto”。
- QoS Monitor：分别显示有损流量和无损流量的共享池使用情况。
- Tx Queue：已移除共享池索引。RouterOS 会根据流量类型（有损或无损）自动选择共享池。
- QoS Profile：新增了自动映射到指定 PCP 和 DSCP 值的功能（默认启用）。例如，添加 DSCP=46 的 QoS Profile 后，该配置会自动应用于从受信任端口接收的流量。

## QoS Terminology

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

| Switch Chip | Models | QoS Profiles | QoS Maps | Tx Managers | WRED | ECN | PFC | Lossless Buffers | Dynamic Buffers | Port/Queue Usage Stats |
| :-- | :-- | --: | --: | --: | :-- | :-- | :-- | :-- | :-- | :-- |
| **98DX3236** | CRS305-1G-4S+IN <br/> CRS326-24G-2S+ (RM/IN) <br/> CRS328-24P-4S+RM <br/> CRS328-4C-20S-4S+RM | 128 | 1 | 8 |  |  |  |  |  | Current values |
| **98DX226S** | CRS305-1G-4S+OUT (FiberBox Plus) <br/> CRS310-1G-5S-4S+ (netFiber 9/IN) <br/> CRS310-8G+2S+IN <br/> CRS318-16P-2S+OUT (netPower 16P) <br/> CRS320-8P-8B-4S+RM <br/> CRS418-8P-8G-2S+RM <br/> CRS418-8P-8G-2S+5axQ2axQ-RM | 128 | 1 | 8 |  |  |  |  |  | Current values |
| **98DX224S** | CRS318-1Fi-15Fr-2S-OUT (netPower 15FR) | 128 | 1 | 8 |  |  |  |  |  | Current values |
| **98DX2528** | CRS304-4XG-IN | 128 | 1 | 8 |  |  |  |  |  | Current values |
| **98DX8525** | CCR2216-1G-12XS-2XQ <br/> CRS518-16XS-2XQ-RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | Max fill <sup>1</sup> |
| **98DX4310** | CRS504-4XQ (IN/OUT) <br/> CRS510-8XS-2XQ-IN <br/> RDS2216-2XG-4S+4XS-2XQ | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | Max fill <sup>1</sup> |
| **98DX8208** | CRS309-1G-8S+IN | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | Current values <sup>2</sup> |
| **98DX8212** | CRS312-4C+8XG-RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | Current values <sup>2</sup> |
| **98DX8216** | CRS317-1G-16S+RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | Current values <sup>2</sup> |
| **98DX8332** | CRS326-24S+2Q+RM <br/> CRS326-4C+20G+2Q+RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | Current values <sup>2</sup> |
| **98DX3257** | CRS354-48G-4S+2Q+RM <br/> CRS354-48P-4S+2Q+RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | Current values <sup>2</sup> |
| **98DX3255** | CCR2116-12G-4S+ | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | Current values <sup>2</sup> |
| **98CX8410** | CRS520-4XS-16XQ-RM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ |  | Unavailable <sup>3</sup> |
| **98DX7335** | CRS812-8DS-2DQ-2DDQ-RM <br/> CRS804-4DDQ-hRM | 1024 | 12 | 15 | ✔ | ✔ | ✔ | ✔ | ✔ | Current values + Max fill |

</WideTable>

<sup>**1**</sup> The device gathers max queue fill statistics instead of displaying the current usage values. Use the `reset-counters` command to clear those stats.  
<sup>**2**</sup> Due to hardware limitations, some switch chip models may experience temporary traffic flow disruption while reading or polling QoS port/queue usage data.  
<sup>**3**</sup> Usage data for individual queues on a port is unavailable; only the aggregate total usage for the entire physical port can be accessed.

## 应用与使用示例 {#applications-and-usage-examples}

---

### 基本配置示例 {#basic-configuration-example}

本示例演示如何在标准 Best Effort 类之上为 VoIP（IP 电话）配置单个 QoS 级别。该配置使用 CRS326-24G-2S+ 设备，设置如下：

- 所有端口均已桥接，并使用 **[vlan-filtering](/docs/bridging-and-switching#bridge-vlan-filtering)**；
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

:::note
如果运行的是 RouterOS 7.23 或更高版本，VLAN 优先级和 IP DSCP 映射会自动创建，因此无需执行此步骤。如果使用的是较早的 RouterOS 版本，则必须使用 QoS profile 手动创建 VLAN 优先级和 IP DSCP 映射：
:::

```routeros
/interface/ethernet/switch/qos/map/ip
add dscp=46 profile=voip

/interface/ethernet/switch/qos/map/vlan
add pcp=5 profile=voip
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

以下示例在四个 100 Gbit/s 端口上配置带 PFC 和 ECN 的无损 RoCEv2。示例假设交换机使用默认配置，且网桥将所有以太网接口作为网桥端口。

主机也参与配置。每台主机将其 RoCEv2 数据包标记为 DSCP 26 并标记为支持 ECN，信任接收数据包的 DSCP 值，并在优先级 3 上运行 PFC。如果没有该标记，数据包会留在默认流量类别中，PFC 无法保护它们。有关使用 NVIDIA ConnectX 适配器的主机配置，请参阅 [NVIDIA DGX Spark 集群](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark)。

首先，创建配置文件。非 RoCE 流量保留在现有的 `default` 配置文件中，流量类别为 1；RoCEv2 进入流量类别 3；CNP 进入流量类别 6。交换机会自行将 DSCP 值映射到这些配置文件。

```routeros
/interface/ethernet/switch/qos/profile
add dscp=26 name=roce traffic-class=3
add dscp=48 name=cnp traffic-class=6
```

默认队列调度无需更改（请参阅[流量优先级](/docs/bridging-and-switching/quality-of-service#traffic-prioritization)）。流量类别 3 属于高优先级组，排在低优先级组中的流量类别 1 之前，因此交换机会优先发送 RoCEv2 数据包。流量类别 6 具有严格优先级，因此 CNP 无需排在数据之后等待即可到达发送方。

在融合网络中，默认类别中的流量（例如用户流量）会在 RoCEv2 流量占满链路时等待。若要改为让其获得同等份额，可将流量类别 1 放入高优先级组，并为其配置与流量类别 3 相同的权重（ETS）。当两个类别都有数据包等待时，交换机便会轮流从每个类别各发送一个数据包。任一类别仍可在另一类别空闲时使用整条链路。

```routeros
/interface/ethernet/switch/qos/tx-manager/queue
set [find traffic-class=1] schedule=high-priority-group weight=1
set [find traffic-class=3] schedule=high-priority-group weight=1
```

:::tip
尽管使用 `schedule=low-priority-group` 可以为另一组 traffic-classes 创建单独的 ETS 调度和带宽分配，但不建议将此设置与 `lldp-dcbx=yes` 一起使用。原因是 ETS Configuration/Recommendation TLV 设计用于在多个 traffic classes 之间处理单一带宽分配，因此应改用 `schedule=high-priority-group`。
:::

为流量类别 3 创建 PFC 配置文件，暂停阈值为 10%，恢复阈值为 5%。

```routeros
/interface/ethernet/switch/qos/priority-flow-control
add name=pfc-tc3 rx=yes traffic-class=3 tx=yes \
    pause-threshold=10% resume-threshold=5%
```

使用这些阈值时，当端口接收的数据包填满无损缓冲池的 10%，交换机会暂停该端口；当占用低于该值 5 个百分点时，再允许该端口发送。交换机只暂停那些向拥塞端口发送数据的端口，前提是整个无损缓冲池仍低于其全局上限。达到该上限时，它会同时暂停所有带有 PFC 配置文件的端口（全局 XOFF）。在没有 Dynamic Buffers 的交换机芯片上，请将暂停阈值保持在 25% 或更低，以使缓冲池保持在上限以下（请参阅[基于优先级的流量控制（PFC）](/docs/bridging-and-switching/quality-of-service#priority-based-flow-control-pfc)）。

为流量类别 3 启用 ECN 标记。当队列增长时，交换机会标记 RoCEv2 数据包，接收主机会用 CNP 回应，发送方会在交换机不得不暂停它们之前减速。队列因此保持较短，交换机发送的暂停帧也更少。交换机使用其 WRED 机制在 WRED 原本会丢弃数据包的位置进行标记，因此 `wred-threshold=high` 会让它按配置允许的最早时机开始标记。在此配置中，该阈值仅适用于 ECN 标记：没有队列会使用 WRED 丢弃数据包。

```routeros
/interface/ethernet/switch/qos/tx-manager/queue
set [find traffic-class=3] ecn=yes
/interface/ethernet/switch/qos/settings
set wred-threshold=high
```

ECN 不能替代 PFC：没有 PFC 时，交换机和主机会在拥塞时丢弃数据包。带有 `ecn=yes` 的队列仅对支持 ECN 的数据包是无损的（请参阅[显式拥塞通知（ECN）](/docs/bridging-and-switching/quality-of-service#explicit-congestion-notification-ecn)）。

在 RoCEv2 主机的交换机端口上设置 Layer3 信任模式（`trust-l3=keep`），并分配 PFC 配置文件。示例使用 100 Gbit/s QSFP28 端口。请根据实际接口修改端口名称。

```routeros
/interface/ethernet/switch/qos/port
set qsfp28-1-1 pfc=pfc-tc3 trust-l3=keep
set qsfp28-2-1 pfc=pfc-tc3 trust-l3=keep
set qsfp28-3-1 pfc=pfc-tc3 trust-l3=keep
set qsfp28-4-1 pfc=pfc-tc3 trust-l3=keep
```

PFC 接收需要队列 3 的出方向速率来计算暂停时间。交换机从链路速率获取该值：`/interface/ethernet/switch/qos/port/print detail` 中的 `egress-rate-queue3-actual` 显示当前使用的速率。

交换机通过 LLDP 和 Data Center Bridging Capability Exchange Protocol（DCBX）与相邻设备共享其 QoS 设置与能力，该协议默认开启（`lldp-dcbx=yes`）。没有 DCBX 代理的主机会忽略这些通告：请手动配置其 QoS。如果 DCBX 已关闭，请重新开启：

```routeros
/ip/neighbor/discovery-settings
set lldp-dcbx=yes
```

为巨型帧设置 L2MTU，并在主机上将 MTU 设置为 9000。RDMA 随后会用更少、更大的数据包发送相同的数据。更改 `l2mtu` 会导致链路重启数秒。

```routeros
/interface/ethernet
set [find switch=switch1] l2mtu=9500
```

要检查配置，请打印端口的 QoS 设置。端口下方的 `;;;` 注释行会指出该端口缺少的设置。

```routeros
/interface/ethernet/switch/qos/port/print
```

PFC 和 ECN 仅在拥塞时生效，例如两台主机以满链路速率向第三台主机发送数据时。重置计数器，执行一次此类传输，然后读取计数器：

```routeros
/interface/ethernet/reset-counters [find name~"qsfp28-.-1"]
/interface/ethernet/print stats where name~"qsfp28-.-1"
```

在正常工作的配置中，发送主机的端口上 `tx-pause` 会增长，而所有端口上的 `tx-drop-queue3-packet` 和 `rx-fcs-error` 均保持为 0。启用 ECN 时，发送方会先降速，因此交换机发送的暂停帧远少于仅启用 PFC 时。接收主机会统计带 ECN 标记的数据包及其发送的 CNP。

有关 NVIDIA DGX Spark 集群（含 PFC 与不含 PFC）的完整交换机与主机配置，请参阅 [NVIDIA DGX Spark 集群](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark)。

## QoS Marking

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

| **qos-trust-l2** | **qos-trust-l3** | Behavior |
| :-- | :-- | :-- |
| **ignore** | **ignore** | The port is considered untrusted. Both headers are ignored, and the port's **profile** is forced to all ingress packets. This is the default setting. |
| **ignore** | **trust** | Trust the Layer 3 header. Use the DSCP field from the IP header of ingress packets for QoS profile lookup (see `/in/eth/sw/qos/map/ip`). If the lookup fails (no QoS profiles are mapped to the given DSCP value), the **default** QoS profile is used (not the switch port's QoS profile). The switch port's **profile** field is used only for non-IP traffic. |
| **ignore** | **keep** | Trust the Layer 3 header. Use the DSCP field from the IP header of ingress packets for QoS profile lookup (see `/in/eth/sw/qos/map/ip`). If the lookup fails, the **default** QoS profile is used. The switch port's **profile** field is used only for non-IP traffic. If the forwarded/routed packet is VLAN-tagged, its PCP value is set from the selected QoS profile. However, the original DSCP value of the packet is kept intact. |
| **trust** | **ignore** | Trust the Layer 2 header, but ignore L3. If an ingress packet is VLAN-tagged, use the PCP field from the VLAN header for QoS profile lookup (see `/in/eth/sw/qos/map/vlan`). If the lookup fails (no QoS profiles are mapped to the given PCP value), the **default** QoS profile is used. The switch port's **profile** field is used only for untagged traffic. |
| **trust** | **trust** | Trust both headers, but Layer 3 has higher precedence. In the case of an IP packet, use the DSCP field for QoS profile lookup (see `/in/eth/sw/qos/map/ip`). If the DSCP-to-QoS lookup fails, use the **default** profile. If the packet is not an IP packet but is VLAN-tagged, use the PCP field from the VLAN header for QoS profile lookup (see `/in/eth/sw/qos/map/vlan`).  If the VLAN-to-QoS lookup fails, use the **default** QoS profile. Non-IP untagged packets use the switch port's **profile**. |
| **trust** | **keep** | The same as **trust+trust**, but the original DSCP value is preserved in forwarded/routed packets. |
| **keep** | **ignore** | Trust the Layer 2 header but ignore L3. If an ingress packet is VLAN-tagged, use the PCP field from the VLAN header for QoS profile lookup (see `/in/eth/sw/qos/map/vlan`). If the lookup fails (no QoS profiles are mapped to the given PCP value), the **default** QoS profile is used. The switch port's **profile** field is used only for untagged traffic. If the packet is VLAN-tagged on both ingress and egress, the original PCP value is kept. |
| **keep** | **trust** | Trust both headers, but Layer 3 has higher precedence. In the case of an IP packet, use the DSCP field for QoS profile lookup (see `/in/eth/sw/qos/map/ip`). If the DSCP-to-QoS lookup fails, use the **default** profile. If the packet is not an IP packet but is VLAN-tagged, use the PCP field from the VLAN header for QoS profile lookup (see `/in/eth/sw/qos/map/vlan`).  If the VLAN-to-QoS lookup fails, use the **default** QoS profile. Non-IP untagged packets use the switch port's **profile**. If the packet is VLAN-tagged on both ingress and egress, the original PCP value is kept. The DSCP value in forwarded/routed packets is set from the selected QoS profile. |
| **keep** | **keep** | Trust both headers, but Layer 3 has higher precedence. In the case of an IP packet, use the DSCP field for QoS profile lookup (see `/in/eth/sw/qos/map/ip`). If the DSCP-to-QoS lookup fails, use the **default** profile. If the packet is not an IP packet but is VLAN-tagged, use the PCP field from the VLAN header for QoS profile lookup (see `/in/eth/sw/qos/map/vlan`).  If the VLAN-to-QoS lookup fails, use the **default** QoS profile. Non-IP untagged packets use the switch port's **profile**. Keep both the original PCP and/or DSCP values intact in cases of VLAN-tagged and/or IP packets, respectively. |

<WideTable>

| **Port settings** |  | The selected QoS profile and the source for PCP / DSCP field values in forwarded/routed packets |  |  |  |  |  |  |  |  |  |  |  |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **qos-trust-l2** | **qos-trust-l3** | VLAN-Tagged IP |  |  | Untagged IP |  |  | VLAN-Tagged Non-IP |  |  | Untagged Non-IP |  |  |
|  |  | QoS Profile | PCP | DSCP | QoS Profile | PCP <sup>1</sup> | DSCP | QoS Profile | PCP | DSCP | QoS Profile | PCP <sup>1</sup> | DSCP |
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

以下示例根据源 MAC 地址分配 QoS 配置模板：

```ros
/interface/ethernet/switch/rule
add new-qos-profile=stream port=ether1,ether2 src-mac-address=00:01:02:00:00:00/FF:FF:FF:00:00:00 switch=switch1
add new-qos-profile=voip port=ether1,ether2 src-mac-address=04:05:06:00:00:00/FF:FF:FF:00:00:00 switch=switch1
```

## QoS Enforcement

### 硬件队列 {#hardware-queues}

每个交换机端口包含 8 个硬件发送（Tx）队列（queue0 至 queue7）。每个队列对应于由 [QoS profile](/docs/cli-reference/interface/ethernet/switch/qos/profile) 定义的流量类别（tc0 至 tc7）。数据包进入交换机后，将获得 QoS profile 分配结果，以确定流量类别，并选择合适的出口队列进行发送。

硬件队列的大小不固定，可通过 [Transmission Manager](/docs/cli-reference/interface/ethernet/switch/qos/tx-manager) 进行配置。此外，多个端口和队列可通过 *Shared Buffers* 机制相互共享资源。例如，一台配备 25 个端口的设备，其缓冲内存总共可缓存 1200 个数据包。如果平均分配资源，则每个端口获得 48 个独占缓冲单元，每个队列最多可缓存 6 个数据包（48 除以 8），通常不足以吸收哪怕短暂的流量突发。但是，如果将 50% 的缓冲单元分配用于共享，则每个端口保留 24 个独占缓冲单元（每个队列 3 个），同时单个队列最多可增长至 603 个缓冲单元（3 个独占缓冲单元加 600 个共享缓冲单元）。

RouterOS 支持为每个队列单独启用或禁用共享池。此功能可防止低优先级流量耗尽全部可用硬件内存。此外，端口缓冲限制可防止单个低速端口占用整个共享池。详情请参阅 [QoS Settings](/docs/cli-reference/interface/ethernet/switch/qos/settings) 和 [Transmission Manager](/docs/cli-reference/interface/ethernet/switch/qos/tx-manager)。

带有无损池的交换芯片会将共享缓冲区划分为有损池和无损池。当为某个流量类启用 PFC，或 `lossless-traffic-class` 中列出了该类时，该流量类使用无损池；否则使用有损池。使用 `lossless-buffers=auto` 时，共享缓冲区会在两个池之间平均分配，因此无损池占用 `shared-buffers` 所设置内存的一半。要更改该份额，请显式设置 `lossless-buffers`，例如 `lossless-buffers=100%` 可将整个共享池分配给无损流量。QoS Monitor 仅显示活动流量类所分配到的池。

:::info
默认的 best-effort 流量类别（PCP=0, DSCP=0）为流量类别 1，而优先级最低的流量（PCP=1）使用流量类别 0。
:::

### To CPU QoS

Prestera 交换芯片为发往 CPU（控制平面）的帧使用一组独立的发送队列。这与用于转发流量的端口 QoS 队列无关。交换芯片会为每个被捕获的数据包分配一个 CPU 代码，并将高优先级代码映射到 `queue1`。每个 CPU 通道都有一个 `queue0` 和一个 `queue1`，每个数据包都通过其中之一离开：

- `queue0` 承载发往 CPU 的常规数据流量。
- `queue1` 是高优先级队列，会优先得到处理。

这种分离可在数据流量使 CPU 饱和时保持控制平面的响应能力。发往 CPU 的数据包风暴会填满 `queue0`，并可能在该队列中被丢弃，而 `queue1` 中的控制流量仍会继续送达。在具有多个 CPU 通道的板卡上（例如 CCR2116 和 CRS520），每个通道都有自己的一对队列，RouterOS 会在各通道之间分发流量。这些板卡上的 TO_CPU 计数器会按通道分别报告一个值。

:::note
TO_CPU 流量仅使用两个优先级。`queue1` 是最高优先级，而八个端口队列中最高的是 `queue7`。入站数据包的端口 QoS 配置文件、DSCP 和 PCP 标记不会影响该数据包使用哪个 TO_CPU 队列。
:::

#### 默认高优先级流量 {#default-high-priority-traffic}

交换机为以下流量类型截获的控制流量分配高优先级 CPU 队列：

- `01:80:C2:00:00:0x` 范围内的生成树 BPDU 和其他保留组播控制帧，包括 LACP、802.1X、MVRP、LLDP 和 MLAG。
- IPv6 ICMP 和邻居发现。
- 发往路由器的 ARP 广播和 ARP 应答。
- 由 `cpu-high-priority=yes` 的交换机规则匹配的流量。

:::note
仅当网桥设置 `forward-reserved-addresses` 为 `no`（默认值）时，保留组播帧才会被发送到 CPU 并优先处理。当 `forward-reserved-addresses=yes` 时，网桥会改为转发这些帧，因此它们不会使用高优先级 CPU 队列。保留地址的完整列表及使用这些地址的协议，请参阅[网桥设置](/docs/bridging-and-switching#bridge-settings)。
:::

RouterOS 还会为在控制平面中检查数据包的功能创建带 `cpu-high-priority=yes` 的动态 ACL 规则：

- [IGMP and MLD snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping).
- [DHCP and DHCPv6 snooping](/docs/bridging-and-switching#dhcp-snooping-and-dhcp-option-82).
- [ARP inspection](/docs/bridging-and-switching#arp-inspection-and-ip-source-guard).
- [RA guard](/docs/bridging-and-switching#ra-guard).
- [Loop protect](/docs/bridging-and-switching/user-guides/loop-protect).
- [RoMON](/docs/management-tools/romon).
- [PTP](/docs/system-information-and-utilities/precision-time-protocol).

发送到 CPU 的所有其他数据包都使用 `queue0`。

#### 查看 TO_CPU 计数器 {#viewing-to_cpu-counters}

`switch-cpu` 端口会在 [QoS 端口统计](/docs/cli-reference/interface/ethernet/switch/qos/port)中报告每个队列的计数器：

```ros
/interface/ethernet/switch/qos/port/print stats where name=switch1-cpu
```

需要监控的字段如下：

- `tx-queue0-packet` 和 `tx-queue0-byte`：交付到 CPU 的常规流量。
- `tx-queue1-packet` 和 `tx-queue1-byte`：交付到 CPU 的高优先级流量。
- `tx-drop-queue0-packet` 和 `tx-drop-queue1-packet`：在对应队列中丢弃的数据包。

Queue0 计数器持续增长而 Queue1 计数器保持不变，说明数据流量正在到达 CPU，但没有高优先级流量。负载下出现 Queue0 丢包是预期现象，因为 CPU 无法处理每一个数据包。Queue1 应持续传送控制流量。

在具有多个 CPU 通道的板卡上，同一字段会为每个通道打印一个值。要实时监控这些变化，请使用：

```ros
/interface/ethernet/switch/qos/port/print stats proplist=name,tx-queue0-packet,tx-queue1-packet interval=1s where name~"cpu"
```

#### 使用 ACL 规则优先处理管理访问 {#prioritizing-management-access-with-acl-rules}

二层环路或广播风暴可能因数据流量而使 CPU 饱和，并导致交换机无法访问。请优先处理管理流量，以便仍能登录、查找原因并停止环路。以下规则将通过 `ether1` 接收的 SSH 和 WinBox 流量放入高优先级 CPU 队列：

```ros
/interface/ethernet/switch/rule/add switch=switch1 ports=ether1 protocol=tcp dst-port=22 redirect-to-cpu=yes cpu-high-priority=yes
/interface/ethernet/switch/rule/add switch=switch1 ports=ether1 protocol=tcp dst-port=8291 redirect-to-cpu=yes cpu-high-priority=yes
```

将 `ether1` 替换为管理流量进入交换机的端口。当数据包还必须转发到其目的地时，请使用 `copy-to-cpu=yes` 而不是 `redirect-to-cpu=yes`。

可以使用相同的规则结构来优先处理动态路由协议流量，例如 OSPF 或 BGP。`cpu-high-priority=yes` 要求在同一规则中设置 `redirect-to-cpu=yes` 或 `copy-to-cpu=yes`，否则 RouterOS 会拒绝该规则。

## 硬件资源 {#hardware-resources}

交换机芯片的硬件资源（内存）有限。有两项主要硬件资源与 QoS 操作相关：

- **数据包描述符** - 包含数据包控制信息，例如目标端口、报文头修改和其他元数据。
- **数据缓冲区** - 用于存储实际数据包载荷的内存块。缓冲区大小因交换机芯片型号而异；通常为 256 字节。

一个数据包描述符可能使用多个缓冲区（取决于载荷大小），在组播或广播流量情况下，缓冲区也可能由多个描述符共享。如果硬件没有足够的空闲描述符或缓冲区，数据包将被丢弃（tail-drop）。

硬件资源可以按目标类型（multicast/unicast）、按端口和按 TX 队列进行限制。达到其中任一限制时，将无法再为传输入队更多数据包，后续数据包会被丢弃。

因达到组播限制而被丢弃的数据包，由 [QoS Monitor](/docs/cli-reference/interface/ethernet/switch/qos/monitor) 中的 `multicast-packet-drop` 字段进行统计。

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
为 QSFP+ 或 QSFP28 接口配置 `tx-manager` 设置时，必须对该端口的全部四个子接口应用相同的配置。例如，如果接口 qsfp28-1-1 处于活动状态并已建立 100Gbps 链路，而子接口（qsfp28-1-2、qsfp28-1-3、qsfp28-1-4）显示 non-running 标志，**请勿将“offline”的 tx-manager 分配给这些未运行的子接口**。否则也会影响 100Gbps 链路。但是，如果四个子接口均未运行，则可以安全地分配“offline”的 tx-manager 设置。

四个子接口共享同一个硬件端口，因此它们的端口 `usage` 值相同。端口 `stats` 计数器按子接口分别记录。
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

该行为通过 WRED 阈值控制（[`/interface/ethernet/switch/qos/settings`](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）：即低于队列共享缓冲区总上限（cap）的余量。交换机如何应用该阈值取决于交换芯片。

对于不支持 Dynamic Buffers 的交换芯片，在队列上启用 WRED 会按该余量降低其共享上限，以便为其他队列保留足够的缓冲区。`/interface/ethernet/switch/qos/port/print usage` 中的 `queueX-shared-packet-cap` 和 `queueX-shared-byte-cap` 值显示降低后的上限。当队列用量超过该上限时，开始随机丢包：

- `queueX-packet-use > queueX-shared-packet-cap`, or
- `queueX-byte-use > queueX-shared-byte-cap`.

用量超出降低后的上限越多，丢包概率越高；当用量达到降低后的上限加 `wred-packet-cap` 或 `wred-byte-cap`（在 `/interface/ethernet/switch/qos/monitor` 中）时，丢包概率达到 100%。

对于支持 Dynamic Buffers 的交换芯片，交换芯片会自行调整队列限制，WRED 阈值则设置开始随机丢包的相对队列填充水平。

RouterOS 根据队列或共享池容量来确定余量的大小。`wred-threshold` 设置可在三档大小之间选择：`low`、`medium`（默认）和 `high`。阈值越高，余量越大，丢弃也就越早开始。在某些配置中，两档或全部三档设置会在同一位置开始丢弃：

- 在不支持 Dynamic Buffers 的交换芯片上，共享上限不能低于某个最小值。当 `medium` 余量已经达到该值时，`high` 也无法进一步降低上限，因此两者从同一位置开始。QoS 设置中较大的 `shared-buffers` 或 `lossless-buffers` 值会提高上限，此时各档设置又会有所不同。
- 在支持 Dynamic Buffers 的交换芯片上，交换芯片仅支持少数几个填充级别。当 PFC 暂停阈值较低时，所有 `wred-threshold` 值都可能映射到同一填充级别。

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

某些交换芯片型号支持针对 IP 数据包的硬件级 ECN 标记，并符合 RFC 3168 规范。交换芯片通过其 WRED 机制标记数据包：在拥塞期间不丢弃数据包，而是在 ECN 字段中为其打上 CE（Congestion Experienced，二进制 11）标志。只有具备 ECN 能力的 IP 数据包才能被打上该标记，即 ECN 字段值设置为 ECT(1) 或 ECT(0)（二进制 01 或 10）的数据包。不具备 ECN 能力的传输数据包（ECN=00）绝不会被标记。如果数据包已带有 CE 标记（ECN=11），则无论设备是否发生拥塞，它都会保留该标识。

要启用 ECN 标记，请在所需的 [Tx Manager Queue](/docs/cli-reference/interface/ethernet/switch/qos/tx-manager) 上设置 **ecn=yes**。

:::danger
ECN 标记机制要求相应的 Tx 队列使用共享缓冲区（**use-shared-buffers=yes**）。
:::

当满足以下**全部**条件时，数据包会收到 CE 标记：

1. 数据包为 IPv4 或 IPv6。
2. IP 头中的 ECN 字段值为 ECT(1) 或 ECT(0)。
3. 出端口的 Tx Queue 已启用 **ecn=yes**，并使用共享缓冲区（**use-shared-buffers=yes**）。
4. 队列用量超过共享缓冲区容量：`queueX-packet-use > queueX-shared-packet-cap` 或 `queueX-byte-use > queueX-shared-byte-cap`。在带 Dynamic Buffers 的交换芯片上，队列达到 `wred-threshold` 所设置的填充水平。

ECN 标记与 WRED 丢弃一样使用 WRED 阈值（请参阅 [加权随机早期检测（WRED）](/docs/bridging-and-switching/quality-of-service#weighted-random-early-detection-wred)），在 `wred=no` 的队列上也是如此。在不带 Dynamic Buffers 的交换芯片上，在队列上启用 ECN 会将其共享上限下调一个余量，并且随着队列用量超过下调后的上限，标记概率会增加。较高的 `wred-threshold` 会更早开始标记，因此发送方会更早减速，但在设置会在同一点开始标记的配置中除外。ECN 标记不需要队列上发生 WRED 丢弃。

:::danger
ECN 可防止支持 ECN 的数据包被丢弃，因此，如果流量发送方未及时响应拥塞通知，队列用量可能会超过 WRED 阈值。
:::

ECN 标记仅保护支持 ECN 的数据包。当队列具有 **ecn=yes** 时，交换机会将其非 ECT 流量（ECN=00）视为有损流量，即使该队列属于无损流量类别也是如此。发生拥塞时，这些数据包会在交换机通过 PFC 暂停发送方之前被丢弃。仅当队列的发送方将其数据包标记为 ECT(0) 或 ECT(1) 时，才在该队列上设置 **ecn=yes**。同时承载这两种流量的队列（例如由主机标记的 RDMA 流量和未标记的批量 TCP 流量）仅对已标记的数据包是无损的。

## 基于优先级的流量控制（PFC） {#priority-based-flow-control-pfc}

基于优先级的流量控制（PFC）可为最多八个流量类别实现无损运行，确保某一流量类别中的拥塞不会暂停其他类别的流量。这样，对丢包敏感的流量类型便可与容忍丢包的流量类型共存于同一网络。

支持 PFC 的交换芯片遵循 IEEE 802.1Qbb PFC 标准，这意味着它们能够生成并响应 PFC 帧。当出端口发生拥塞时，源端口会为受影响的流量类别发送 PFC 帧。生成的 PFC 帧在暂停（XOFF）时使用定时器值 0xFFFF，在恢复（XON）时使用 0x0，并在优先级使能向量中设置相应的位。在接收端，PFC 帧会按帧中指定的时长暂停目标端口上的特定优先级队列。

在 RouterOS 中，PFC 配置以配置文件的形式组织。每个端口可分配到特定的 PFC 配置文件，该文件定义要启用 PFC 的流量类别、分别用于发送 XOFF 和 XON 帧的暂停与恢复阈值，以及所分配的端口应发送和/或接收 PFC 帧。

当出端口发生拥塞时，PFC 会在入端口上触发。必须使用共享缓冲区，将入向流量的大小与等待在 Tx 队列中的数据包关联起来。对于每个已启用 PFC 的流量类别，请在相应的 Tx 队列上设置 **use-shared-buffers=yes**。

:::info
RouterOS 在流量类别与 Tx 队列之间实现 1:1 映射。流量类别为 0 的数据包入队到 queue0，TC1 入队到 queue1，依此类推，直到 TC7 入队到 queue7。因此，在本文档中，“流量类别”与“Tx 队列”这两个术语可互换使用。
:::

选择暂停阈值和恢复阈值时，需要考虑 PFC 帧的传输和处理延迟。例如，设备 A 在时刻 T 发生拥塞，向设备 B 发送一个 PFC 暂停帧，B 处理该帧并在时刻 T+D 停止发送。在增量时间 D 内，设备 B 继续发送流量，设备 A 需要有空闲缓冲区来吸收这些流量。暂停阈值设为 100% 时不会留下空闲缓冲区，数据包将被丢弃，这对无损流量类别是不可接受的。恢复阈值是低于暂停阈值的一个差值，处于暂停状态的端口在达到该差值时可以重新发送。当恢复阈值等于暂停阈值时，端口只有在自己的数据包离开缓冲区后才能再次发送，因此拥塞端口在增量时间 D 内处于空闲状态，吞吐量随之下降。

每个暂停阈值适用于一个入端口。交换机还会限制整个无损缓冲池的填充水平。当缓冲池达到该全局上限时，交换机会同时暂停所有带 PFC profile 的端口（全局 XOFF），包括没有向拥塞端口发送流量的端口。全局 XOFF 是避免丢包的最后手段。请选择能使缓冲池低于全局上限的阈值，这样交换机只会暂停向拥塞端口发送流量的端口：

- 对于不带 **Dynamic Buffers** 的交换芯片（请参阅 QoS Device Support 表），每端口上限不会随拥塞端口数量而变化，因此 RouterOS 会设置一个保守的全局上限，以防止缓冲区溢出。请将每个暂停阈值保持在缓冲池的 50% 以下，最好为 25% 或更低。
- 对于带 **Dynamic Buffers** 的交换芯片，每端口上限会随着拥塞端口数量增加而缩小，而且只有在缓冲池填充水平高得多时才会触发全局 XOFF。
- 同时发生拥塞的端口，其缓冲区用量会累加。例如，两个暂停阈值为 50% 的端口各自占用缓冲池的 40%，虽然都低于各自的阈值，但合计会占满缓冲池的 80% 并触发全局 XOFF。当可能同时有多个这样的端口发生拥塞时，请降低阈值。

默认阈值 `auto` 经过选择，可在大多数配置中正常工作。针对某一类流量调优的阈值和 ECN 在该类流量下效果更好：NVIDIA DGX Spark 设备之间使用 RDMA 时，请参阅 [NVIDIA DGX Spark 集群](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark)。

PFC receive needs the egress rate of all associated queues to calculate the pause time. For a PFC-enabled traffic class without a set rate, the switch uses the link speed. The derived rate is in `egress-rate-queueX-actual` (replace X with the queue number) in `/interface/ethernet/switch/qos/port/print detail`, and the field appears once a PFC profile enables the traffic class. That rate is not stored in the configuration, so it does not appear in `export`. A rate set with `egress-rate-queueX` overrides the link speed and is the rate PFC receive uses. For example, PFC on traffic class 3 on two 10 Gbit/s ports works with no rate set:

```routeros
/interface/ethernet/switch/qos/priority-flow-control/add name=pfctc3 traffic-class=3 rx=yes
/interface/ethernet/switch/qos/port/set sfp-sfpplus1,sfp-sfpplus2 pfc=pfctc3
```
