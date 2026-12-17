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
translated_at: "2026-12-17T13:42:36.384Z"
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

Set Layer3 trust mode (`trust-l3=keep`) on the switch ports of the RoCEv2 hosts and assign the PFC profile. The example uses 100 Gbit/s QSFP28 ports. Change the port names to match your interfaces.

```routeros
/interface/ethernet/switch/qos/port
set qsfp28-1-1 pfc=pfc-tc3 trust-l3=keep
set qsfp28-2-1 pfc=pfc-tc3 trust-l3=keep
set qsfp28-3-1 pfc=pfc-tc3 trust-l3=keep
set qsfp28-4-1 pfc=pfc-tc3 trust-l3=keep
```

PFC receive needs the egress rate of queue 3 to calculate the pause time. The switch takes it from the link speed: `egress-rate-queue3-actual` in `/interface/ethernet/switch/qos/port/print detail` shows the rate in use.

The switch shares its QoS settings and capabilities with neighboring devices over LLDP with the Data Center Bridging Capability Exchange Protocol (DCBX), which is on by default (`lldp-dcbx=yes`). Hosts without a DCBX agent ignore these announcements: configure their QoS by hand. If DCBX was turned off, turn it on again:

```routeros
/ip/neighbor/discovery-settings
set lldp-dcbx=yes
```

Set the L2MTU for jumbo frames, and an MTU of 9000 on the hosts. RDMA then sends the same data in fewer, larger packets. A change of `l2mtu` restarts the link for a few seconds.

```routeros
/interface/ethernet
set [find switch=switch1] l2mtu=9500
```

To check the configuration, print the QoS settings of the ports. A `;;;` comment line under a port names a setting that the port is missing.

```routeros
/interface/ethernet/switch/qos/port/print
```

PFC and ECN act only under congestion, for example when two hosts send to a third host at the full link rate. Reset the counters, run such a transfer, and read the counters:

```routeros
/interface/ethernet/reset-counters [find name~"qsfp28-.-1"]
/interface/ethernet/print stats where name~"qsfp28-.-1"
```

On a working configuration, `tx-pause` grows on the ports of the sending hosts, and `tx-drop-queue3-packet` and `rx-fcs-error` stay at 0 on all ports. With ECN, the senders slow down first, so the switch sends far fewer pause frames than with PFC alone. The receiving host counts the ECN-marked packets and the CNPs it sends.

For complete switch and host configurations for a cluster of NVIDIA DGX Spark units, with and without PFC, see [NVIDIA DGX Spark clusters](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark).

## QoS Marking

---

### Understanding Map Ranges

To avoid defining every possible PCP and DSCP mapping individually, RouterOS allows you to specify multiple values or ranges for PCP and DSCP when creating QoS profile mappings.

In this example, PCP values 0 and 2 use the default QoS profile, values 1 and 3-4 use the streaming profile, value 5 uses the voip profile, and values 6-7 use the control profile:

```ros
/interface/ethernet/switch/qos/map/vlan
add pcp=1,3-4 profile=streaming
add pcp=5 profile=voip
add pcp=6-7 profile=control
```

This approach simplifies configuration by grouping related priority values together rather than creating separate mappings rules for each individual value.

### Understanding Port, Profile, and Map relation

Each switch port has Layer2 and Layer3 trust settings that will change how ingress packets are classified into QoS profiles and what PCP and DSCP values will be used. Below are tables that describe all possible options:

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

### QoS Marking via Switch Rules (ACL)

Starting from **RouterOS v7.15**, you can assign QoS profiles to network traffic using Switch Rules (ACL). This method allows for flexible traffic classification based on various packet attributes.

The following example assigns a QoS profile based on the source MAC address:

```ros
/interface/ethernet/switch/rule
add new-qos-profile=stream port=ether1,ether2 src-mac-address=00:01:02:00:00:00/FF:FF:FF:00:00:00 switch=switch1
add new-qos-profile=voip port=ether1,ether2 src-mac-address=04:05:06:00:00:00/FF:FF:FF:00:00:00 switch=switch1
```

## QoS Enforcement

### Hardware Queues

Each switch port has eight hardware transmission (Tx) queues (queue0 through queue7). Each queue corresponds to a traffic class (tc0 through tc7) defined by a [QoS profile](/docs/cli-reference/interface/ethernet/switch/qos/profile). When a packet enters the switch, it receives a QoS profile assignment, which determines the traffic class and consequently selects the appropriate egress queue for transmission.

Hardware queues have variable sizes configured by the [Transmission Manager](/docs/cli-reference/interface/ethernet/switch/qos/tx-manager). Additionally, multiple ports and queues can share resources with each other through a mechanism called *Shared Buffers*. For example, a device with 25 ports has buffer memory sufficient to queue 1200 packets total. If resources are split equally, each port receives 48 exclusive buffers with a maximum of 6 packets per queue (48 divided by 8), which is typically insufficient to absorb even a short traffic burst. However, allocating 50% of buffers for sharing leaves each port with 24 exclusive buffers (3 per queue), while simultaneously allowing a single queue to grow up to 603 buffers (3 exclusive plus 600 shared).

RouterOS enables enabling or disabling the shared pool for each queue individually. This capability helps prevent low-priority traffic from consuming all available hardware memory. Additionally, port buffer limits can restrict a single low-speed port from occupying the entire shared pool. For more details, see [QoS Settings](/docs/cli-reference/interface/ethernet/switch/qos/settings) and [Transmission Manager](/docs/cli-reference/interface/ethernet/switch/qos/tx-manager).

Switch chips with a lossless pool divide the shared buffers into a lossy and a lossless pool. A traffic class uses the lossless pool when PFC is enabled for it or `lossless-traffic-class` lists it, and the lossy pool otherwise. With `lossless-buffers=auto`, the shared buffers are split evenly between the two pools, so the lossless pool holds half of the memory set by `shared-buffers`. Set `lossless-buffers` explicitly to change the share, for example `lossless-buffers=100%` to give the whole shared pool to lossless traffic. The QoS Monitor shows only the pools that an active traffic class is assigned to.

:::info
The default best-effort traffic class (PCP=0, DSCP=0) is traffic class 1, while the lowest priority traffic (PCP=1) uses traffic class 0.
:::

### To CPU QoS

Prestera switch chips use a separate set of transmit queues for frames destined to the CPU (the control plane). This is independent of the port QoS queues used for forwarded traffic. The switch assigns every trapped packet a CPU code and maps high-priority codes to `queue1`. Every CPU lane has one `queue0` and one `queue1`, and each packet leaves through one of them:

- `queue0` carries regular data traffic sent to the CPU.
- `queue1` is the high-priority queue and is served first.

The separation keeps the control plane responsive when data traffic saturates the CPU. A data packet storm toward the CPU fills `queue0` and can be dropped there, while control traffic in `queue1` continues to be delivered. On boards with several CPU lanes, for example CCR2116 and CRS520, each lane has its own queue pair and RouterOS distributes traffic between the lanes. The TO_CPU counters on these boards report one value per lane.

:::note
TO_CPU traffic uses only two priorities. `queue1` is the highest, unlike the eight port queues where `queue7` is the highest. The port QoS profile, DSCP, and PCP marking of an ingress packet do not affect which TO_CPU queue the packet uses.
:::

#### Default High-Priority Traffic

The switch assigns the high-priority CPU queue to control traffic trapped by these traffic types:

- Spanning tree BPDUs and other reserved multicast control frames in the `01:80:C2:00:00:0x` range, including LACP, 802.1X, MVRP, LLDP, and MLAG.
- IPv6 ICMP and neighbor discovery.
- ARP broadcast and ARP replies addressed to the router.
- Traffic matched by a switch rule with `cpu-high-priority=yes`.

:::note
Reserved multicast frames are sent to the CPU and prioritized only when the bridge setting `forward-reserved-addresses` is `no`, which is the default. With `forward-reserved-addresses=yes` the bridge forwards these frames instead, so they do not use the high-priority CPU queue. For the full list of reserved addresses and the protocols that use them, see [bridge settings](/docs/bridging-and-switching#bridge-settings).
:::

RouterOS also creates dynamic ACL rules with `cpu-high-priority=yes` for features that inspect packets in the control plane:

- [IGMP and MLD snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping).
- [DHCP and DHCPv6 snooping](/docs/bridging-and-switching#dhcp-snooping-and-dhcp-option-82).
- [ARP inspection](/docs/bridging-and-switching#arp-inspection-and-ip-source-guard).
- [RA guard](/docs/bridging-and-switching#ra-guard).
- [Loop protect](/docs/bridging-and-switching/user-guides/loop-protect).
- [RoMON](/docs/management-tools/romon).
- [PTP](/docs/system-information-and-utilities/precision-time-protocol).

All other packets sent to the CPU use `queue0`.

#### Viewing TO_CPU Counters

The `switch-cpu` port reports per-queue counters in the [QoS port statistics](/docs/cli-reference/interface/ethernet/switch/qos/port):

```ros
/interface/ethernet/switch/qos/port/print stats where name=switch1-cpu
```

The fields to monitor are:

- `tx-queue0-packet` and `tx-queue0-byte` - regular traffic delivered to the CPU.
- `tx-queue1-packet` and `tx-queue1-byte` - high-priority traffic delivered to the CPU.
- `tx-drop-queue0-packet` and `tx-drop-queue1-packet` - packets dropped in the corresponding queue.

Queue0 counters growing while queue1 counters stay flat mean that data traffic is reaching the CPU without high-priority traffic. Queue0 drops under load are expected because the CPU cannot process every packet. Queue1 should keep delivering control traffic.

On boards with several CPU lanes, the same field prints one value per lane. To monitor the changes live, use:

```ros
/interface/ethernet/switch/qos/port/print stats proplist=name,tx-queue0-packet,tx-queue1-packet interval=1s where name~"cpu"
```

#### Prioritizing Management Access with ACL Rules

A Layer 2 loop or a broadcast storm can saturate the CPU with data traffic and make the switch unreachable. Prioritize the management traffic so you can still log in, find the cause, and stop the loop. The following rules put SSH and WinBox traffic received on `ether1` into the high-priority CPU queue:

```ros
/interface/ethernet/switch/rule/add switch=switch1 ports=ether1 protocol=tcp dst-port=22 redirect-to-cpu=yes cpu-high-priority=yes
/interface/ethernet/switch/rule/add switch=switch1 ports=ether1 protocol=tcp dst-port=8291 redirect-to-cpu=yes cpu-high-priority=yes
```

Replace `ether1` with the port where management traffic enters the switch. Use `copy-to-cpu=yes` instead of `redirect-to-cpu=yes` when the packet must also be forwarded to its destination.

You can use the same rule structure to prioritize dynamic routing protocol traffic, such as OSPF or BGP. `cpu-high-priority=yes` requires `redirect-to-cpu=yes` or `copy-to-cpu=yes` in the same rule, otherwise RouterOS rejects the rule.

## Hardware Resources

The switch chip has limited hardware resources (memory). Two main hardware resources are relevant to QoS operations:

- **Packet descriptor** - Contains packet control information such as the target port, header modifications, and other metadata.
- **Data buffer** - Memory chunk that stores the actual packet payload. Buffer size varies depending on the switch chip model; typically 256 bytes.

One packet descriptor may use multiple buffers (depending on the payload size), and buffers may be shared by multiple descriptors in cases of multicast or broadcast traffic. If the hardware does not have enough free descriptors or buffers, the packet gets dropped (tail-drop).

Hardware resources can be limited per destination type (multicast/unicast), per port, and per TX queue. When any of these limits are reached, no additional packets can be enqueued for transmission, and subsequent packets get dropped.

Packets dropped because the multicast limit is reached are counted by the `multicast-packet-drop` field in [QoS Monitor](/docs/cli-reference/interface/ethernet/switch/qos/monitor).

RouterOS abstracts low-level hardware details, allowing resource limits to be configured either in terms of packets or as a percentage of the total amount. RouterOS automatically calculates the required hardware descriptor and buffer count based on the user-specified packet limit and port's MTU. Additionally, RouterOS includes preconfigured hardware resources, eliminating the need for manual configuration in common QoS scenarios.

:::danger
Modifying any hardware resource allocation parameter at runtime causes a temporary device halt during which no packets can be enqueued or transmitted. Temporary packet loss is expected while the device is forwarding traffic.
:::

## Resource Saving (Previous Generation Devices)

:::info
This section applies only to devices that do **not** support **Dynamic Buffers**.
:::

Because hardware resources cannot be reallocated at runtime, RouterOS cannot automatically release queue buffers reserved for inactive ports. These buffers remain unused. However, if you know that a specific port will never be used (for example, it stays physically disconnected), you can manually free the corresponding queue resources by assigning the built-in "offline" tx-manager with minimum resources:

```ros
/interface/ethernet/switch/qos/port
set sfp-sfpplus1 tx-manager=offline
set sfp-sfpplus2 tx-manager=offline
```

:::danger
Do not configure the "offline" tx-manager on the **switch-cpu** port.
:::
:::warning
When configuring the `tx-manager` setting for a QSFP+ or QSFP28 interface, you must apply the same configuration to all four sub-interfaces of that port. For example, if interface qsfp28-1-1 is active and linked at 100Gbps, while sub-interfaces (qsfp28-1-2, qsfp28-1-3, qsfp28-1-4) show a non-running flag, **do not assign the "offline" tx-manager to those non-running sub-interfaces**. Doing so will affect the 100Gbps link as well. However, if none of the four sub-interfaces are running, it is safe to assign the "offline" tx-manager setting.

The four sub-interfaces share one hardware port, so the port `usage` values are the same for all of them. The port `stats` counters are kept per sub-interface.
:::

## Traffic Prioritization

The hardware supports two types of traffic transmission prioritization:

- **Strict Priority** - traffic from higher queues is always transmitted first.
- **Enhanced Transmission Selection (ETS)** - multiple queues participate in packet transmission scheduling at the same time using weighted round-robin.

**Strict Priority** queuing is straightforward. If the highest priority queue (Q7) has packets, those are transmitted first. When Q7 is empty, packets from Q6 get transmitted, and so on. The packets from the lowest priority queue (Q0) are transmitted only if all other queues are empty.

The downside of strict prioritization is increased latency in lower queues while "overprioritizing" higher queues. Suppose the acceptable latency of TC5 is 20ms, TC3 - 50ms. Traffic appearing in Q5 gets immediately transmitted due to the strict priority of the queue, adding extra latency to every packet in the lower queues (Q4..Q0). A packet burst in Q5 (e.g., a start of a voice call) may temporarily "paralyze" Q3, increasing TC3 latencies over the acceptable 50ms (or even causing packet drops due to a full queue) while TC5 packets get transmitted at &lt;1ms (way below the 20ms limit). Slightly sacrificing TC5 latency by transmitting TC3 packets in between would make everybody happy. That is what **ETS** is for.

**Enhanced Transmission Selection (ETS)** schedules traffic for transmission from multiple queues (group members) in a weighted round-robin manner. A queue's weight sets the number of packets transmitted from the queue in each round. For example, if Q2, Q1, and Q0 are the group members, and their weights are 3, 2, and 1, respectively, the scheduler transmits 3 packets from Q2, 2 from Q1, and 1 from Q0. The actual transmission order in each round of the above example is "Q2, Q1, Q0, Q2, Q1, Q2" - for even fairer scheduling.

There are two hardware groups: `low-priority-group` and `high-priority-group`. There is a strict priority ordering between the two groups: the low-priority-group transmits only when *all* queues in the high-priority-group are empty. However, it is possible to use only one group for all queues.

The default (built-in) RouterOS queue setup is listed below. Q3-Q5 share the bandwidth within the high-priority group, where packets are transmitted while Q6 and Q7 are empty. Q0-Q2 are the members of the low-priority-group, where packets are transmitted while Q3-Q7 are empty.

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
It is recommended that all group members are adjacent to each other.
:::

## Active Queue Management (AQM)

### Weighted Random Early Detection (WRED)

WRED is a congestion control mechanism that operates on a per-queue basis. It signals congestion events to end-point devices by dropping packets before queue overflow occurs. WRED relies on rate throttling mechanisms in end-points that respond to packet loss, such as TCP/IP.

WRED uses a randomized packet drop algorithm to anticipate congestion events and respond to them by throttling traffic rates before congestion actually happens. The randomness property of WRED prevents throughput collapse caused by global synchronization of TCP flows.

WRED can be enabled or disabled per queue in each Tx Manager. Disable WRED for lossless traffic classes. There is also no reason to enable WRED on high-speed ports where congestion should not occur in the first place.

The behavior is controlled via the WRED threshold (`wred-threshold` in [`/interface/ethernet/switch/qos/settings`](/docs/cli-reference/interface/ethernet/switch/qos/settings)): a margin below the queue's full shared buffer limit (cap). How the switch applies it depends on the switch chip.

On switch chips without Dynamic Buffers, enabling WRED on a queue lowers its shared cap by the margin, so that enough buffers remain for the other queues. The `queueX-shared-packet-cap` and `queueX-shared-byte-cap` values in `/interface/ethernet/switch/qos/port/print usage` show the lowered cap. Random packet drops begin when queue usage exceeds it:

- `queueX-packet-use > queueX-shared-packet-cap`, or
- `queueX-byte-use > queueX-shared-byte-cap`.

The more the usage exceeds the lowered cap, the higher the packet drop chance becomes, reaching 100% at the lowered cap plus `wred-packet-cap` or `wred-byte-cap` (in `/interface/ethernet/switch/qos/monitor`).

On switch chips with Dynamic Buffers, the switch chip adjusts the queue limits by itself, and the WRED threshold sets the relative queue fill level at which random drops begin.

RouterOS selects the size of the margin from the queue or shared pool capacities. The `wred-threshold` setting chooses between three sizes: `low`, `medium` (default) and `high`. A higher threshold is a larger margin, so drops begin sooner. In some configurations, two or all three settings start drops at the same point:

- On switch chips without Dynamic Buffers, a shared cap cannot go below a minimum value. When the `medium` margin already reaches it, `high` lowers the cap no further, so both start at the same point. Larger `shared-buffers` or `lossless-buffers` values in the QoS settings raise the caps, and the settings then differ again.
- On switch chips with Dynamic Buffers, the switch chip supports only a few fill levels. At low PFC pause thresholds, all `wred-threshold` values can map to the same fill level.

:::danger
WRED requires the respective Tx queue to use shared buffers (**use-shared-buffers=yes**).
:::

Choosing a WRED threshold value involves a tradeoff between congestion anticipation and burst absorption. Setting a higher WRED threshold may lead to earlier traffic rate throttling and, therefore, resolve congestion. However, a high threshold causes packet drops in limited traffic bursts that could be absorbed by the queue buffers and transmitted losslessly if WRED didn't activate.

For example, initiating a remote database connection usually starts with heavier traffic (a "packet burst") during the initialization phase, then the traffic rate drops to a "reasonable" level. Any packet drop during the initialization phase results in a slower database connection due to the need for retransmission. Therefore, lowering the WRED threshold or entirely disabling WRED on such traffic is recommended. The opposite case is video streaming, where early congestion detection helps select a comfortable streaming rate without losing too much bandwidth on retransmission or sacrificing quality level.

:::info
Use Switch Rules (ACL) or other QoS Marking techniques to differentiate traffic and place packets into queues with the desired WRED settings.
:::

The following script applies WRED only to TCP/IP traffic by redirecting it to queue2. UDP and other packets remain in queue1 since their end-points typically cannot respond to early drops. Queue1 and queue2 are scheduled equally without prioritizing one queue over another:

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

## Explicit Congestion Notification (ECN)

Certain switch chip models support hardware-level ECN marking for IP packets, compliant with RFC 3168. The switch chip marks packets with its WRED mechanism: instead of dropping packets during congestion, it marks them with the CE (Congestion Experienced, binary 11) flag in the ECN field. Only ECN-capable IP packets can receive this mark—those with the ECN field value set to ECT(1) or ECT(0) (binary 01 or 10). Non-ECN-capable transport packets (ECN=00) are never marked. If a packet already carries the CE mark (ECN=11), it retains this designation regardless of whether the device experiences congestion.

Enable ECN marking by setting **ecn=yes** on the desired [Tx Manager Queue](/docs/cli-reference/interface/ethernet/switch/qos/tx-manager).

:::danger
The ECN marking mechanism requires the respective Tx queue to use shared buffers (**use-shared-buffers=yes**).
:::

A packet receives the CE mark when **all** of the following conditions are met:

1. The packet is IPv4 or IPv6.
2. The ECN field value in the IP header is either ECT(1) or ECT(0).
3. The egress port's Tx Queue has **ecn=yes** enabled and uses shared buffers (**use-shared-buffers=yes**).
4. Queue usage exceeds the shared buffer capacity: `queueX-packet-use > queueX-shared-packet-cap` or `queueX-byte-use > queueX-shared-byte-cap`. On switch chips with Dynamic Buffers, the queue reaches the fill level that `wred-threshold` sets.

ECN marking uses the WRED threshold as WRED drops do (see [Weighted Random Early Detection (WRED)](/docs/bridging-and-switching/quality-of-service#weighted-random-early-detection-wred)), also on queues with `wred=no`. On switch chips without Dynamic Buffers, enabling ECN on a queue lowers its shared cap by the margin, and the chance of a mark grows with the queue usage above the lowered cap. A higher `wred-threshold` starts the marking sooner, so the senders slow down earlier, except in the configurations where the settings start marking at the same point. ECN marking does not need WRED drops on the queue.

:::danger
ECN prevents drops of ECN-capable packets, so queue usage may exceed WRED thresholds if the traffic sender does not respond to congestion notification in time.
:::

ECN marking protects only ECN-capable packets. When a queue has **ecn=yes**, the switch treats its non-ECT traffic (ECN=00) as lossy, also when the queue belongs to a lossless traffic class. These packets are dropped under congestion before the switch pauses the senders with PFC. Set **ecn=yes** on a queue only when its senders mark their packets as ECT(0) or ECT(1). A queue that carries both, for example RDMA traffic marked by the hosts and unmarked bulk TCP, is lossless only for the marked packets.

## Priority-based Flow Control (PFC)

Priority-based Flow Control (PFC) enables lossless operation for up to eight traffic classes, ensuring that congestion in one traffic class does not pause traffic in other classes. This allows loss-sensitive traffic types to coexist with loss-tolerant traffic types on the same network.

PFC-capable switch chips comply with IEEE 802.1Qbb PFC standard, meaning they can generate and respond to PFC frames. When congestion occurs on an egress port, the source port transmits a PFC frame for the affected traffic class. The generated PFC frames use timer value 0xFFFF for pause (XOFF) and 0x0 for resume (XON), with the appropriate bit set in the priority enable vector. On the receiving end, the PFC frame pauses the specific priority queues on the destination port for the duration specified in the PFC frame.

In RouterOS, PFC configuration is organized into profiles. Each port can be assigned to a specific PFC profile, which defines the traffic classes to enable PFC on, the pause and resume thresholds for sending XOFF and XON frames respectively, and whether the assigned ports should transmit and/or receive PFC frames.

When congestion occurs on an egress port, PFC is triggered on the ingress port. Shared buffers must be used to associate the amount of ingress traffic with the packets waiting in Tx queues. For each PFC-enabled traffic class, set **use-shared-buffers=yes** on the corresponding Tx queue.

:::info
RouterOS implements a 1:1 mapping between traffic classes and Tx queues. Packets with traffic class 0 are enqueued in queue0, TC1 in queue1, and so on up to TC7 in queue7. Therefore, the terms "traffic class" and "Tx queue" are used interchangeably throughout this documentation.
:::

When selecting pause and resume thresholds, account for the delay in transmitting and processing PFC frames. For example, device A experiences congestion at time T, sends a PFC pause frame to device B, and B processes the frame and stops transmitting at time T+D. During the delta time D, device B continues sending traffic, and device A needs free buffers to absorb it. A pause threshold of 100% leaves none, and packets drop, which is unacceptable for lossless traffic classes. The resume threshold is the distance below the pause threshold at which a paused port can send again. A resume threshold equal to the pause threshold lets the port send again only when its packets have left the buffer, so the congested port idles during the delta time D, reducing throughput.

Each pause threshold applies to one ingress port. The switch also limits the fill level of the whole lossless buffer pool. When the pool reaches this global limit, the switch pauses all ports with a PFC profile at the same time (global XOFF), including ports that send nothing to the congested port. The global XOFF is a last resort against packet drops. Choose thresholds that keep the pool below the global limit, so that the switch pauses only the ports that send to a congested port:

- On switch chips without **Dynamic Buffers** (see the QoS Device Support table), the per-port limits do not scale with the number of congested ports, so RouterOS sets a conservative global limit to prevent buffer overflow. Keep each pause threshold below 50% of the pool, preferably at 25% or less.
- On switch chips with **Dynamic Buffers**, the per-port limits shrink as more ports congest, and the global XOFF triggers only at a much higher pool fill level.
- The buffer use of ports that congest at the same time adds up. For example, two ports with a 50% pause threshold that hold 40% of the pool each stay below their own threshold, but together they fill 80% of the pool and trigger the global XOFF. Lower the thresholds when several such ports can congest at the same time.

The default thresholds, `auto`, are chosen to work in most configurations. Thresholds and ECN tuned for one kind of traffic work better for that traffic: for RDMA between NVIDIA DGX Spark units, see [NVIDIA DGX Spark clusters](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark).

PFC receive needs the egress rate of all associated queues to calculate the pause time. For a PFC-enabled traffic class without a set rate, the switch uses the link speed. The derived rate is in `egress-rate-queueX-actual` (replace X with the queue number) in `/interface/ethernet/switch/qos/port/print detail`, and the field appears once a PFC profile enables the traffic class. That rate is not stored in the configuration, so it does not appear in `export`. A rate set with `egress-rate-queueX` overrides the link speed and is the rate PFC receive uses. For example, PFC on traffic class 3 on two 10 Gbit/s ports works with no rate set:

```routeros
/interface/ethernet/switch/qos/priority-flow-control/add name=pfctc3 traffic-class=3 rx=yes
/interface/ethernet/switch/qos/port/set sfp-sfpplus1,sfp-sfpplus2 pfc=pfctc3
```
