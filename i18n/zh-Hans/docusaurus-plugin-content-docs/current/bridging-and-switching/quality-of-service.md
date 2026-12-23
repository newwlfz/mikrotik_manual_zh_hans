---
sidebar_key: "bridging-and-switching/quality-of-service"
sidebar_position: 3
title: "服务质量"
description: "本文档介绍 MikroTik RouterOS 中针对配备 Marvell Prestera 交换芯片设备的服务质量（QoS）功能，详细说明 QoS 优先级、流量整形和拥塞管理。内容涵盖 RouterOS v7.23 的增强特性，如无损流量支持、动态缓冲区，以及适用于多种交换机型号的 QoS 设备兼容性表格。"
tags:
  - 'qos'
  - 'marvell-prestera'
  - 'active-queue-management'
source: https://manual.mikrotik.com/docs/bridging-and-switching/quality-of-service
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "服务质量"
---

本页介绍 RouterOS 中适用于具备 **[Marvell Prestera 交换芯片功能](./marvell-prestera-switch-chip-features.md)** 的设备的交换芯片 **服务质量（QoS）**。交换芯片将其应用于在交换端口之间转发的数据包；发送到 CPU 的数据包使用单独的队列（请参阅 To CPU QoS）。

QoS 是一组交换功能，用于对流量划分优先级并共享交换资源，使关键数据流能够以低延迟传输。

不同的应用需要不同的处理方式。语音和视频需要低延迟和少量丢包，而文件传输和其他数据则可以容忍更高的延迟和一定程度的丢包。

交换芯片会识别每个数据包的类型并为其分配优先级。它使用该优先级来选择发送队列、优先发送高优先级流量，并设置数据包报头中的优先级字段。

RouterOS 支持以下 QoS 功能：

1. **QoS 标记。** 根据入口数据包头部匹配 QoS 配置文件，然后按照所分配的 QoS 配置文件修改出口头部。
2. **QoS 强制执行。** 根据所分配的 QoS 配置文件和流量整形来避免或解决拥塞。
3. **QoS 策略。** 使用 ACL 规则分配 QoS 配置文件。
4. 主动队列管理：**WRED**（加权随机早期检测）、**ECN** 通知和处理、**PFC**（基于优先级的流量控制）。
5. 流量整形。

## 自动设置与无损流量 {#automatic-settings-and-lossless-traffic}

大多数 QoS 设置默认为 `auto`，因此 RouterOS 会选择最适合当前设置的选项。硬件资源是有限的，但当所有连接的设备都支持并已配置这些功能时，带 ECN 和 PFC 的主动队列管理可以防止数据包丢失（“无损”流量类别）。

:::info
并非所有设备都支持无损流量。请查看 QoS 设备支持表。
:::

- QoS Settings：`lossless-traffic-class` 列出无损流量类别，`lossless-buffers` 为其预留队列资源。两者均可保持为 `auto`。
- QoS Monitor：分别显示有损流量和无损流量的共享池使用情况。
- Tx Queue：队列没有共享池索引；RouterOS 根据流量类型（有损或无损）选择共享池。
- QoS Profile：`automap`（默认启用）将配置文件的 PCP 和 DSCP 值映射到该配置文件。RouterOS 会向 `/interface/ethernet/switch/qos/map/ip` 和 `/interface/ethernet/switch/qos/map/vlan` 添加动态条目（`D` 标志），因此带有 `dscp=46` 的 QoS 配置文件适用于在受信任端口上收到的 DSCP 46 数据包。相同值的静态映射条目会替换动态条目。

## QoS 术语 {#qos-terminology}

本节定义本文档中使用的关键术语和缩写：

- **QoS** - 服务质量（Quality of Service），一组允许网络管理员对流量划分优先级并分配网络资源的功能。
- **ACL** - 访问控制列表（Access Control List），一组用于根据指定条件过滤网络流量的交换机规则。
- **AQM** - 主动队列管理（Active Queue Management），一种拥塞控制机制，通过在队列溢出前丢弃或标记数据包来管理流量。
- **DSCP** - 差分服务代码点（Differentiated Services Code Point），IP 头中用于对网络流量划分优先级的 6 位字段。
- **ECN** - 显式拥塞通知（Explicit Congestion Notification），一种允许路由器在不丢弃数据包的情况下向终端设备发出拥塞信号的机制。
- **ETS** - 增强传输选择（Enhanced Transmission Selection），一种使用加权轮询在组内各队列之间分配带宽的流量调度方法。
- **PCP** - 优先级代码点（Priority Code Point），VLAN 头中用于在 VLAN 内对流量划分优先级的 3 位字段。
- **PFC** - 基于优先级的流量控制（Priority-based Flow Control，IEEE 802.1Qbb），一种暂停特定优先级队列上的流量以防止丢包的流量控制机制。
- **RoCE** - RDMA over Converged Ethernet，一种支持通过以太网网络进行远程直接内存访问的协议。
- **WRED** - 加权随机早期检测（Weighted Random Early Detection），一种在队列接近容量时随机丢弃数据包的拥塞避免机制。
- **/in/eth/sw/** - `/interface/ethernet/switch/` 的 CLI 快捷方式。

## 新一代 Marvell Prestera 交换芯片中的 QoS 增强 {#qos-enhancements-in-new-generation-marvell-prestera-switch-chips}

搭载新一代 Marvell Prestera 交换芯片的 MikroTik 设备（例如运行 [switch-marvell 软件包](../getting-started/installation-and-upgrade/packages.md#extra-packages) 的 CRS8xx 系列）提供了全新的 QoS 实施方式。早期型号需要在保证型 Tx 队列缓冲区与共享 Tx 队列缓冲区之间进行权衡。提高共享缓冲区百分比后，设备可以吸收更大的流量突发，但同时一个拥塞端口就可能占用全部共享缓冲区，从而限制其他端口的 QoS 能力。使用新一代交换芯片可兼得两者之长，其引入了**动态缓冲区**。交换芯片会根据当前拥塞程度动态调整端口和队列的缓冲区上限。如果设备内部没有拥塞，单个端口可以吸收较大的流量突发，从而避免数据包丢失。当多个端口的 Tx 队列大小增加时，设备会降低每端口和每队列的上限，从而公平使用共享资源，同时确保未拥塞的队列有足够的缓冲区继续转发流量。整个过程自动完成，用户无需进行任何配置。

新一代 Marvell Prestera 交换芯片的另一项改进是消除了用于存储控制数据的入队数据包描述符不足的问题。上一代设备具有 Packet Cap 和 Use 统计信息。当设备收到小数据包突发时，即使队列缓冲区足以存储有效载荷，也可能因达到 Packet Cap 而开始进行尾部丢弃。新一代设备可确保始终有足够的内存来存储控制数据，因此动态缓冲区大小成为唯一的限制因素。正因如此，新一代设备没有 Packet Cap/Use 统计信息。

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

## 应用和使用示例 {#applications-and-usage-examples}

### 基本配置示例 {#basic-configuration-example}

本示例在标准 best-effort 类之上为 VoIP（IP 电话）配置一个 QoS 级别。使用 CRS326-24G-2S+，配置如下：

- 所有端口均加入网桥，并使用 [VLAN 过滤](../bridging-and-switching.md#bridge-vlan-filtering)。
- `sfp-sfpplus2` 是连接到另一台交换机的 VLAN trunk。
- `ether2` 到 `ether9` 连接 IP 电话。
- `ether10` 到 `ether24` 连接其他主机。

首先，定义 QoS 配置文件。该配置文件设置流量类别（发送队列）以及出方向转发数据包的 DSCP 和 PCP 值：

```ros
/interface/ethernet/switch/qos/profile
add dscp=46 name=voip pcp=5 traffic-class=5
```

接下来，将 `voip` profile 分配给 IP 电话端口。该 profile 应用于这些端口接收到的数据包。其他所有以太网端口使用 `default` profile（`dscp=0`、`pcp=0`）：

```ros
/interface/ethernet/switch/qos/port
set ether2,ether3,ether4,ether5,ether6,ether7,ether8,ether9 profile=voip
```

Trunk 端口同时接收两种类型的流量。要区分它们，请信任接收数据包的 DSCP 和 PCP 字段：

```ros
/interface/ethernet/switch/qos/port
set sfp-sfpplus2 trust-l3=trust trust-l2=trust
```

`voip` profile 将 DSCP 46 和 PCP 5 映射到自身（`automap=yes`，默认值），因此受信任的端口无需映射条目。映射表中显示的是动态条目：

```ros
[admin@MikroTik] > /interface/ethernet/switch/qos/map/ip/print
Flags: D - DYNAMIC; H - HW-OFFLOADED
Columns: MAP, DSCP, PROFILE
#    MAP      DSCP  PROFILE
0 DH default    46  voip   
[admin@MikroTik] > /interface/ethernet/switch/qos/map/vlan/print
Flags: D - DYNAMIC; H - HW-OFFLOADED
Columns: MAP, PCP, DEI-ONLY, PROFILE
#    MAP      PCP  DEI-ONLY  PROFILE
0 DH default    5  no        voip   
```

要将其他值映射到该 profile，或使用 `automap=no` 的 profile，请添加静态映射条目：

```ros
/interface/ethernet/switch/qos/map/ip
add dscp=46 profile=voip

/interface/ethernet/switch/qos/map/vlan
add pcp=5 profile=voip
```

检查端口 QoS 设置：

```ros
[admin@MikroTik] > /interface/ethernet/switch/qos/port/print
Flags: R - RUNNING
Columns: NAME, SWITCH, PROFILE, MAP, TRUST-L2, TRUST-L3, TX-MANAGER
 #   NAME          SWITCH   PROFILE  MAP      TRUST-L2  TRUST-L3  TX-MANAGER
 0 R ether1        switch1  default  default  ignore    ignore    default   
 1 R ether2        switch1  voip     default  ignore    ignore    default   
 2 R ether3        switch1  voip     default  ignore    ignore    default   
 3   ether4        switch1  voip     default  ignore    ignore    default   
 4   ether5        switch1  voip     default  ignore    ignore    default   
 5   ether6        switch1  voip     default  ignore    ignore    default   
 6   ether7        switch1  voip     default  ignore    ignore    default   
 7   ether8        switch1  voip     default  ignore    ignore    default   
 8   ether9        switch1  voip     default  ignore    ignore    default   
 9   ether10       switch1  default  default  ignore    ignore    default   
10   ether11       switch1  default  default  ignore    ignore    default   
11   ether12       switch1  default  default  ignore    ignore    default   
12   ether13       switch1  default  default  ignore    ignore    default   
13   ether14       switch1  default  default  ignore    ignore    default   
14   ether15       switch1  default  default  ignore    ignore    default   
15   ether16       switch1  default  default  ignore    ignore    default   
16   ether17       switch1  default  default  ignore    ignore    default   
17   ether18       switch1  default  default  ignore    ignore    default   
18   ether19       switch1  default  default  ignore    ignore    default   
19   ether20       switch1  default  default  ignore    ignore    default   
20   ether21       switch1  default  default  ignore    ignore    default   
21   ether22       switch1  default  default  ignore    ignore    default   
22   ether23       switch1  default  default  ignore    ignore    default   
23   ether24       switch1  default  default  ignore    ignore    default   
24 R sfp-sfpplus1  switch1  default  default  ignore    ignore    default   
25 R sfp-sfpplus2  switch1  default  default  trust     trust     default   
26 R switch1-cpu   switch1  default  default  keep      keep      default   
```

使用此配置，从 `ether2` 到 `ether9` 接收的数据包会标记为 PCP 5 和 DSCP 46，而从 `ether10` 到 `ether24` 接收的数据包会标记为 PCP 0 和 DSCP 0。从 `sfp-sfpplus2` 接收且带有 PCP 5 的数据包保留 PCP 5 并获得 DSCP 46，而所有其他数据包都标记为 PCP 0 和 DSCP 0。

## Dante

所有支持 QoS 的 MikroTik 设备均与 Dante 音频网络兼容。

Dante 硬件使用以下 DSCP/Diffserv 优先级值进行流量优先级划分：

| Dante 优先级 | 用途 | DSCP 标签 | DSCP 值 |
| :-- | :-- | :-- | --: |
| High | 时间关键型 PTP 事件 | CS7 | 56 |
| Medium | 音频、PTP | EF | 46 |
| None | 其他流量 | BE | 0 |

本示例假设交换机使用其默认配置，其中包括一个默认网桥接口，所有以太网接口都已作为网桥端口加入。这些接口中的任何一个都可用于 Dante。

首先，为 Dante 流量类别创建 QoS 配置文件。内置的 `default` 配置文件对应 Dante 的 None 优先级。

```ros
/interface/ethernet/switch/qos/profile
add name=dante-ptp dscp=56 pcp=7 traffic-class=7
add name=dante-audio dscp=46 pcp=5 traffic-class=5
```

这些配置文件将 DSCP 56 和 46 映射到其自身（`automap`），因此无需添加 `/interface/ethernet/switch/qos/map/ip` 条目。

配置硬件队列，以对 Dante 流量实施 QoS：

```ros
/interface/ethernet/switch/qos/tx-manager/queue
set [find where traffic-class=7] schedule=strict-priority
set [find where traffic-class=5] schedule=strict-priority
```

Dante 的高优先级和中优先级流量按严格优先级顺序调度。设备会持续发送时间关键的 PTP 数据包，直到 queue7 为空，然后发送音频（queue5）。其他流量仅在 PTP 和音频队列为空时才会发送。

然后，在所有端口上信任接收到的 IP 数据包的 DSCP 字段，并在转发的数据包中保留 DSCP 值：

```ros
/interface/ethernet/switch/qos/port
set [find] trust-l3=keep
```

当 Dante 以多播模式运行时，请在网桥上启用 [IGMP snooping](./user-guides/bridge-igmp-mld-snooping.md)。随后，交换机仅将多播流量发送到已订阅设备的端口，而不再泛洪。还应启用 IGMP querier（除非 LAN 中已有其他设备充当该角色）、设置查询间隔，并开启 fast leave：

```ros
/interface/bridge
set [find name=bridge] igmp-snooping=yes multicast-querier=yes \
    query-interval=60s

/interface/bridge/port
set [find] fast-leave=yes
```

## 基于融合以太网的 RDMA（RoCE） {#rdma-over-converged-ethernet-roce}

RoCE 支持通过以太网对远程存储系统进行直接内存访问，而无需主机 CPU 参与。这显著降低了延迟和 CPU 开销，使 RoCE 非常适合高性能计算和数据中心环境。RoCE 还支持融合网络，其中各种服务（例如数据存储、网络和多媒体）运行在单一以太网基础设施上，从而简化网络管理，并降低维护独立网络的成本和复杂性。

RoCE 通过使用 **ECN** 和 **PFC** 机制实现这一点。这些功能有助于防止网络拥塞和数据包丢失，确保通信可靠且无损。兼容交换机请参阅 QoS 设备支持表。任何支持 ECN 和 PFC 的交换机都与 RoCE 兼容。虽然交换机可以支持 RoCE 环境，但终端主机也必须兼容 RoCE 协议，并配备支持 RDMA 的网络接口卡（NIC）。

RoCE 有两个主要版本。RoCEv1 作为以太网链路层协议运行，使用 Ethertype 0x8915。RoCEv2 在标准 IP 网络上运行，使用 UDP 目标端口号 4791。IP 头中的 ECN 位会被标记，以表示网络拥塞，并使用拥塞通知数据包（CNP）向发送方确认拥塞。对于流量优先级，RoCEv2 流量使用 DSCP 26，而 CNP 使用 DSCP 48。

以下示例在四个 100 Gbit/s 端口上配置带 PFC 和 ECN 的无损 RoCEv2。示例假设交换机使用默认配置，且网桥将所有以太网接口作为网桥端口。

主机也参与配置。每台主机将其 RoCEv2 数据包标记为 DSCP 26 并标记为支持 ECN，信任接收数据包的 DSCP 值，并在优先级 3 上运行 PFC。如果没有该标记，数据包会留在默认流量类别中，PFC 无法保护它们。有关使用 NVIDIA ConnectX 适配器的主机配置，请参阅 [NVIDIA DGX Spark 集群](./user-guides/nvidia-dgx-spark.md)。

首先，创建配置文件。非 RoCE 流量保留在现有的 `default` 配置文件中，流量类别为 1；RoCEv2 进入流量类别 3；CNP 进入流量类别 6。交换机会自行将 DSCP 值映射到这些配置文件。

```routeros
/interface/ethernet/switch/qos/profile
add dscp=26 name=roce traffic-class=3
add dscp=48 name=cnp traffic-class=6
```

默认队列调度无需更改（请参阅流量优先级）。流量类别 3 属于高优先级组，排在属于低优先级组的流量类别 1 之前，因此交换机会优先发送 RoCEv2 数据包。流量类别 6 具有严格优先级，因此 CNP 无需排在数据之后等待即可到达发送方。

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

使用这些阈值时，当交换机接收到的数据包填满无损缓冲池的 10% 时，交换机会暂停相应端口，并在低于该值 5% 时允许该端口再次发送。只要整个无损缓冲池保持在其全局限制以下，交换机就只暂停向拥塞端口发送数据的端口。达到该限制时，交换机会同时暂停所有配置了 PFC 配置文件的端口（全局 XOFF）。对于不支持 Dynamic Buffers 的交换芯片，请将暂停阈值保持在 25% 或以下，使缓冲池保持在限制以下（请参阅基于优先级的流量控制（PFC））。

为流量类别 3 启用 ECN 标记。当队列增长时，交换机会标记 RoCEv2 数据包，接收主机会用 CNP 回应，发送方会在交换机不得不暂停它们之前减速。队列因此保持较短，交换机发送的暂停帧也更少。交换机使用其 WRED 机制在 WRED 原本会丢弃数据包的位置进行标记，因此 `wred-threshold=high` 会让它按配置允许的最早时机开始标记。在此配置中，该阈值仅适用于 ECN 标记：没有队列会使用 WRED 丢弃数据包。

```routeros
/interface/ethernet/switch/qos/tx-manager/queue
set [find traffic-class=3] ecn=yes
/interface/ethernet/switch/qos/settings
set wred-threshold=high
```

ECN 不能替代 PFC：如果没有 PFC，交换机和主机在拥塞时会丢弃数据包。只有在数据包支持 ECN 时，`ecn=yes` 的队列才是无损的（请参阅 Explicit congestion notification (ECN)）。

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

有关 NVIDIA DGX Spark 集群（含 PFC 与不含 PFC）的完整交换机与主机配置，请参阅 [NVIDIA DGX Spark 集群](./user-guides/nvidia-dgx-spark.md)。

## QoS 标记 {#qos-marking}

### 映射范围 {#map-ranges}

一个映射条目可以列出多个 PCP 或 DSCP 值及范围，这样相关值可共用一个条目，而不必每个值单独占用一个条目。

在此示例中，PCP 值 0 和 2 使用 `default` QoS 配置文件，值 1 和 3-4 使用 `streaming` 配置文件，值 5 使用 `voip` 配置文件，值 6-7 使用 `control` 配置文件。这三个配置文件必须存在：

```ros
/interface/ethernet/switch/qos/map/vlan
add pcp=1,3-4 profile=streaming
add pcp=5 profile=voip
add pcp=6-7 profile=control
```

```ros
[admin@MikroTik] > /interface/ethernet/switch/qos/map/vlan/print
Flags: H - HW-OFFLOADED
Columns: MAP, PCP, DEI-ONLY, PROFILE
#   MAP      PCP  DEI-ONLY  PROFILE  
0 H default  1    no        streaming
             3-4                     
1 H default  5    no        voip     
2 H default  6-7  no        control  
```

在 98DX3236 交换机芯片上，仅支持内置的 `default` 映射，用户定义的映射虽可被接受，但会保持非活动状态（`I` 标志）。

### 端口、配置文件与映射的关系 {#port-profile-and-map-relation}

每个交换机端口都有二层和三层信任设置（`trust-l2`、`trust-l3`），用于决定接收的数据包如何分类到 QoS 配置文件，以及转发的数据包携带哪些 PCP 和 DSCP 值。两者的默认值均为 `ignore`。下表列出了所有组合：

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
| **keep** | **keep** | Trust both headers, but Layer 3 has higher precedence. In the case of an IP packet, use the DSCP field for QoS profile lookup (see `/in/eth/sw/qos/map/ip`). If the DSCP-to-QoS lookup fails, use the **default** profile. If the packet is not an IP packet but is VLAN-tagged, use the PCP field from the VLAN header for QoS profile lookup (see `/in/eth/sw/qos/map/vlan`).  If the VLAN-to-QoS lookup fails, use the **default** QoS profile. Non-IP untagged packets use the switch port's **profile**. Keep the original PCP of VLAN-tagged packets and the original DSCP of IP packets. |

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

### 使用交换机规则（ACL）进行 QoS 标记 {#qos-marking-with-switch-rules-acl}

交换机规则（ACL）可以通过 `new-qos-profile` 指定 QoS 配置文件。该方法支持根据各种数据包属性灵活地对流量进行分类。

以下示例根据源 MAC 地址分配 QoS 配置模板：

```ros
/interface/ethernet/switch/rule
add switch=switch1 ports=ether1,ether2 new-qos-profile=streaming \
    src-mac-address=00:01:02:00:00:00/FF:FF:FF:00:00:00
add switch=switch1 ports=ether1,ether2 new-qos-profile=voip \
    src-mac-address=04:05:06:00:00:00/FF:FF:FF:00:00:00
```

## QoS 强制执行 {#qos-enforcement}

### 硬件队列 {#hardware-queues}

每个交换机端口包含 8 个硬件发送（Tx）队列（queue0 至 queue7）。每个队列对应于由 [QoS profile](../cli-reference/interface/ethernet/switch/qos/profile.md) 定义的流量类别（tc0 至 tc7）。数据包进入交换机后，将获得 QoS profile 分配结果，以确定流量类别，并选择合适的出口队列进行发送。

硬件队列的大小不固定，可通过 [Transmission Manager](../cli-reference/interface/ethernet/switch/qos/tx-manager.md) 进行配置。此外，多个端口和队列可通过 *Shared Buffers* 机制相互共享资源。例如，一台配备 25 个端口的设备，其缓冲内存总共可缓存 1200 个数据包。如果平均分配资源，则每个端口获得 48 个独占缓冲单元，每个队列最多可缓存 6 个数据包（48 除以 8），通常不足以吸收哪怕短暂的流量突发。但是，如果将 50% 的缓冲单元分配用于共享，则每个端口保留 24 个独占缓冲单元（每个队列 3 个），同时单个队列最多可增长至 603 个缓冲单元（3 个独占缓冲单元加 600 个共享缓冲单元）。

RouterOS 支持为每个队列单独启用或禁用共享池。此功能可防止低优先级流量耗尽全部可用硬件内存。此外，端口缓冲限制可防止单个低速端口占用整个共享池。详情请参阅 [QoS Settings](../cli-reference/interface/ethernet/switch/qos/settings.md) 和 [Transmission Manager](../cli-reference/interface/ethernet/switch/qos/tx-manager.md)。

带有无损池的交换芯片会将共享缓冲区划分为有损池和无损池。当为某个流量类启用 PFC，或 `lossless-traffic-class` 中列出了该类时，该流量类使用无损池；否则使用有损池。使用 `lossless-buffers=auto` 时，共享缓冲区会在两个池之间平均分配，因此无损池占用 `shared-buffers` 所设置内存的一半。要更改该份额，请显式设置 `lossless-buffers`，例如 `lossless-buffers=100%` 可将整个共享池分配给无损流量。QoS Monitor 仅显示活动流量类所分配到的池。

:::info
默认的 best-effort 流量类别（PCP=0, DSCP=0）为流量类别 1，而优先级最低的流量（PCP=1）使用流量类别 0。
:::

### 发往 CPU 的 QoS {#to-cpu-qos}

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
仅当网桥设置 `forward-reserved-addresses` 为 `no`（默认值）时，保留组播帧才会被发送到 CPU 并优先处理。当 `forward-reserved-addresses=yes` 时，网桥会改为转发这些帧，因此它们不会使用高优先级 CPU 队列。保留地址的完整列表及使用这些地址的协议，请参阅[网桥设置](../bridging-and-switching.md#bridge-settings)。
:::

RouterOS 还会为在控制平面中检查数据包的功能创建带 `cpu-high-priority=yes` 的动态 ACL 规则：

- [IGMP and MLD snooping](./user-guides/bridge-igmp-mld-snooping.md).
- [DHCP and DHCPv6 snooping](../bridging-and-switching.md#dhcp-snooping-and-dhcp-option-82).
- [ARP inspection](../bridging-and-switching.md#arp-inspection-and-ip-source-guard).
- [RA guard](../bridging-and-switching.md#ra-guard).
- [Loop protect](./user-guides/loop-protect.md).
- [RoMON](../management-tools/romon.md).
- [PTP](../system-information-and-utilities/precision-time-protocol.md).

发送到 CPU 的所有其他数据包都使用 `queue0`。

#### 查看 TO_CPU 计数器 {#view-to_cpu-counters}

`switch-cpu` 端口会在 [QoS 端口统计](../cli-reference/interface/ethernet/switch/qos/port.md)中报告每个队列的计数器：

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
/interface/ethernet/switch/qos/port/print stats interval=1s \
    proplist=name,tx-queue0-packet,tx-queue1-packet where name~"cpu"
```

#### 使用 ACL 规则优先处理管理访问 {#prioritize-management-access-with-acl-rules}

二层环路或广播风暴可能因数据流量而使 CPU 饱和，并导致交换机无法访问。请优先处理管理流量，以便仍能登录、查找原因并停止环路。以下规则将通过 `ether1` 接收的 SSH 和 WinBox 流量放入高优先级 CPU 队列：

```ros
/interface/ethernet/switch/rule
add switch=switch1 ports=ether1 protocol=tcp dst-port=22 \
    redirect-to-cpu=yes cpu-high-priority=yes
add switch=switch1 ports=ether1 protocol=tcp dst-port=8291 \
    redirect-to-cpu=yes cpu-high-priority=yes
```

将 `ether1` 替换为管理流量进入交换机的端口。当数据包还必须转发到其目的地时，请使用 `copy-to-cpu=yes` 而不是 `redirect-to-cpu=yes`。

相同的规则结构也用于优先处理动态路由协议流量，例如 OSPF 或 BGP。`cpu-high-priority=yes` 需要在同一规则中配合 `redirect-to-cpu=yes` 或 `copy-to-cpu=yes`；否则 RouterOS 会拒绝该规则并报错 `failure: cpu-high-priority requires copy-to-cpu=yes or redirect-to-cpu=yes`。

规则发送到高优先级队列的数据包计入 CPU 端口的 `tx-queue1-packet`，规则自身的计数器位于 `/interface/ethernet/switch/rule/print stats`。

## 硬件资源 {#hardware-resources}

交换机芯片的硬件资源（内存）有限。有两项主要硬件资源与 QoS 操作相关：

- **数据包描述符** - 包含数据包控制信息，例如目标端口、报文头修改和其他元数据。
- **数据缓冲区** - 用于存储实际数据包载荷的内存块。缓冲区大小因交换机芯片型号而异；通常为 256 字节。

一个数据包描述符可能使用多个缓冲区（取决于载荷大小），在组播或广播流量情况下，缓冲区也可能由多个描述符共享。如果硬件没有足够的空闲描述符或缓冲区，数据包将被丢弃（tail-drop）。

硬件资源可以按目标类型（multicast/unicast）、按端口和按 TX 队列进行限制。达到其中任一限制时，将无法再为传输入队更多数据包，后续数据包会被丢弃。

因达到组播限制而被丢弃的数据包，由 [QoS Monitor](../cli-reference/interface/ethernet/switch/qos/monitor.md) 中的 `multicast-packet-drop` 字段进行统计。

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

严格优先级的一个缺点是：在对高优先级队列“过度优先”时，低优先级队列的时延会增加。假设 TC5 的可接受时延为 20ms，TC3 为 50ms。由于队列的严格优先级，出现在 Q5 中的流量会立即被传输，从而给低优先级队列（Q4..Q0）中的每个数据包增加额外的时延。Q5 中的数据包突发（例如语音通话开始）可能会暂时“瘫痪”Q3，使 TC3 的时延超过可接受的 50ms（甚至因队列已满而导致丢包），而 TC5 数据包的传输时延却为 &lt;1ms（远低于 20ms 的限制）。在中间传输部分 TC3 数据包只会让 TC5 损失一点时延，却能让两个类别都保持在各自的限制之内。这正是 **ETS** 的用途。

**增强传输选择（ETS）** 以加权轮询的方式调度来自多个队列（组成员）的流量进行传输。队列的权重决定了每一轮中从该队列传输的数据包数量。例如，如果 Q2、Q1 和 Q0 是组成员，权重分别为 3、2 和 1，则调度器从 Q2 传输 3 个数据包，从 Q1 传输 2 个，从 Q0 传输 1 个。上例中每一轮的实际传输顺序为 “Q2, Q1, Q0, Q2, Q1, Q2”——以实现更公平的调度。

有两个硬件组：`low-priority-group` 和 `high-priority-group`。两个组之间存在严格的优先级顺序：只有当 high-priority-group 中的*所有*队列都为空时，low-priority-group 才会传输。所有队列也可以只使用一个组。

RouterOS 默认（内置）的队列设置为：Q3-Q5 在 high-priority-group 内共享带宽，当 Q6 和 Q7 为空时传输数据包。Q0-Q2 是 low-priority-group 的成员，当 Q3-Q7 为空时传输数据包。

```ros
[admin@MikroTik] > /interface/ethernet/switch/qos/tx-manager/queue/print
Flags: I - INACTIVE, H - HW-OFFLOADED
Columns: TX-MANAGER, TRAFFIC-CLASS, SCHEDULE, WEIGHT, QUEUE-BUFFERS, USE-SHARED-BUFFERS
#   TX-MANAGER  TRAFFIC-CLASS  SCHEDULE             WEIGHT  QUEUE-BUFFERS  USE-SHARED-BUFFERS
0 I default                 0  low-priority-group        1  auto           no                
1 H default                 1  low-priority-group        2  auto           yes               
2 I default                 2  low-priority-group        3  auto           yes               
3 I default                 3  high-priority-group       3  auto           yes               
4 I default                 4  high-priority-group       4  auto           yes               
5 I default                 5  high-priority-group       5  auto           yes               
6 I default                 6  strict-priority              auto           yes               
7 I default                 7  strict-priority              auto           yes               
```

在 CRS326-24G-2S+ 上，当没有 QoS 配置文件使用某个队列的流量类别时，该队列处于非活动状态（`I`），因此仅使用 `default` 配置文件时，只有队列 1 处于活动状态。

:::tip
建议所有组成员彼此相邻。
:::

## 主动队列管理（AQM） {#active-queue-management-aqm}

### 加权随机早期检测（WRED） {#weighted-random-early-detection-wred}

WRED 是一种按队列运行的拥塞控制机制。它会在队列溢出之前丢弃数据包，从而向终端设备发出拥塞事件信号。WRED 依赖终端中响应丢包的速率节流机制，例如 TCP/IP。

WRED 使用随机丢包算法预判拥塞事件，并在拥塞实际发生前通过限制流量速率来响应。WRED 的随机性可防止 TCP 流全局同步所导致的吞吐量崩溃。

可以在每个 Tx Manager 中按队列启用或禁用 WRED。对于无损流量类别，应禁用 WRED。在本来就不应发生拥塞的高速端口上，也没有理由启用 WRED。

该行为由 WRED 阈值（[`/interface/ethernet/switch/qos/settings`](../cli-reference/interface/ethernet/switch/qos/settings.md) 中的 `wred-threshold`）控制：该值表示低于队列共享缓冲区上限（cap）的余量。交换机应用该阈值的方式取决于交换机芯片。

对于不支持 Dynamic Buffers 的交换芯片，在队列上启用 WRED 会按该余量降低其共享上限，以便为其他队列保留足够的缓冲区。`/interface/ethernet/switch/qos/port/print usage` 中的 `queueX-shared-packet-cap` 和 `queueX-shared-byte-cap` 值显示降低后的上限。当队列用量超过该上限时，开始随机丢包：

- `queueX-packet-use > queueX-shared-packet-cap`，或
- `queueX-byte-use > queueX-shared-byte-cap`。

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

# 将 TCP 流量移至 queue2
/interface/ethernet/switch/rule
add switch=switch1 ports=ether1,ether2,ether3,ether4 protocol=tcp \
    new-qos-profile=tcp-wred

# 在 queue1 和 queue2 之间设置相同的调度优先级（权重）
# 仅对 queue2（TCP 流量）应用 WRED
/interface/ethernet/switch/qos/tx-manager/queue
set [find where traffic-class=1] schedule=low-priority-group weight=2 \
    use-shared-buffers=yes wred=no
set [find where traffic-class=2] schedule=low-priority-group weight=2 \
    use-shared-buffers=yes wred=yes
```

## 显式拥塞通知（ECN） {#explicit-congestion-notification-ecn}

某些交换芯片型号支持针对 IP 数据包的硬件级 ECN 标记，并符合 RFC 3168 规范。交换芯片通过其 WRED 机制标记数据包：在拥塞期间不丢弃数据包，而是在 ECN 字段中为其打上 CE（Congestion Experienced，二进制 11）标志。只有具备 ECN 能力的 IP 数据包才能被打上该标记，即 ECN 字段值设置为 ECT(1) 或 ECT(0)（二进制 01 或 10）的数据包。不具备 ECN 能力的传输数据包（ECN=00）绝不会被标记。如果数据包已带有 CE 标记（ECN=11），则无论设备是否发生拥塞，它都会保留该标识。

要启用 ECN 标记，请在所需的 [Tx Manager Queue](../cli-reference/interface/ethernet/switch/qos/tx-manager.md) 上设置 **ecn=yes**。

:::danger
ECN 标记机制要求相应的 Tx 队列使用共享缓冲区（**use-shared-buffers=yes**）。
:::

当满足以下**全部**条件时，数据包会收到 CE 标记：

1. 数据包为 IPv4 或 IPv6。
2. IP 头中的 ECN 字段值为 ECT(1) 或 ECT(0)。
3. 出端口的 Tx Queue 已启用 **ecn=yes**，并使用共享缓冲区（**use-shared-buffers=yes**）。
4. 队列用量超过共享缓冲区容量：`queueX-packet-use > queueX-shared-packet-cap` 或 `queueX-byte-use > queueX-shared-byte-cap`。在带 Dynamic Buffers 的交换芯片上，队列达到 `wred-threshold` 所设置的填充水平。

ECN 标记使用 WRED 阈值，与 WRED 丢弃时相同（参见加权随机早期检测（WRED）），对 `wred=no` 的队列也是如此。在没有 Dynamic Buffers 的交换芯片上，对队列启用 ECN 会将其共享上限降低该余量，并且当队列使用量超过降低后的上限时，标记的概率随之增大。`wred-threshold` 越高，标记越早开始，因此发送方会更早降速，但在设置从同一点开始标记的配置中例外。ECN 标记不要求队列上发生 WRED 丢弃。

:::danger
ECN 可防止支持 ECN 的数据包被丢弃，因此，如果流量发送方未及时响应拥塞通知，队列用量可能会超过 WRED 阈值。
:::

ECN 标记仅保护支持 ECN 的数据包。当队列具有 **ecn=yes** 时，交换机会将其非 ECT 流量（ECN=00）视为有损流量，即使该队列属于无损流量类别也是如此。发生拥塞时，这些数据包会在交换机通过 PFC 暂停发送方之前被丢弃。仅当队列的发送方将其数据包标记为 ECT(0) 或 ECT(1) 时，才在该队列上设置 **ecn=yes**。同时承载这两种流量的队列（例如由主机标记的 RDMA 流量和未标记的批量 TCP 流量）仅对已标记的数据包是无损的。

## 基于优先级的流控（PFC） {#priority-based-flow-control-pfc}

基于优先级的流量控制（PFC）可为最多八个流量类别实现无损运行，确保某一流量类别中的拥塞不会暂停其他类别的流量。这样，对丢包敏感的流量类型便可与容忍丢包的流量类型共存于同一网络。

支持 PFC 的交换芯片遵循 IEEE 802.1Qbb PFC 标准，这意味着它们能够生成并响应 PFC 帧。当出端口发生拥塞时，源端口会为受影响的流量类别发送 PFC 帧。生成的 PFC 帧在暂停（XOFF）时使用定时器值 0xFFFF，在恢复（XON）时使用 0x0，并在优先级使能向量中设置相应的位。在接收端，PFC 帧会按帧中指定的时长暂停目标端口上的特定优先级队列。

在 RouterOS 中，PFC 配置按配置文件组织。每个端口可分配到一个特定的 PFC 配置文件，该配置文件定义要启用 PFC 的流量类别、发送 XOFF 帧的暂停阈值、发送 XON 帧的恢复阈值，以及所分配的端口应发送和/或接收 PFC 帧。

分配了 PFC 配置文件的端口（内置的 `disabled` 配置文件除外）使用 PFC 而不再使用 IEEE 802.3x 流控，因此 [`/interface/ethernet`](../wired-connections/ethernet.md) 的 `tx-flow-control` 和 `rx-flow-control` 设置不再适用。`disabled` 配置文件则保持 802.3x 流控设置生效。

在运行 [switch-marvell 软件包](../getting-started/installation-and-upgrade/packages.md#extra-packages) 的交换机上，即使只使用一个流量类别、所有流量都经过同一个队列，也应使用 PFC 而不是 IEEE 802.3x 流控。仅当对端设备不支持 PFC 时，才将 IEEE 802.3x 流控作为向后兼容选项使用。

当出端口发生拥塞时，PFC 会在入端口上触发。必须使用共享缓冲区，将入向流量的大小与等待在 Tx 队列中的数据包关联起来。对于每个已启用 PFC 的流量类别，请在相应的 Tx 队列上设置 **use-shared-buffers=yes**。

:::info
RouterOS 在流量类别与 Tx 队列之间实现 1:1 映射。流量类别为 0 的数据包入队到 queue0，TC1 入队到 queue1，依此类推，直到 TC7 入队到 queue7。因此，在本文档中，“流量类别”与“Tx 队列”这两个术语可互换使用。
:::

选择暂停阈值和恢复阈值时，需要考虑 PFC 帧的传输和处理延迟。例如，设备 A 在时刻 T 发生拥塞，向设备 B 发送一个 PFC 暂停帧，B 处理该帧并在时刻 T+D 停止发送。在增量时间 D 内，设备 B 继续发送流量，设备 A 需要有空闲缓冲区来吸收这些流量。暂停阈值设为 100% 时不会留下空闲缓冲区，数据包将被丢弃，这对无损流量类别是不可接受的。恢复阈值是低于暂停阈值的一个差值，处于暂停状态的端口在达到该差值时可以重新发送。当恢复阈值等于暂停阈值时，端口只有在自己的数据包离开缓冲区后才能再次发送，因此拥塞端口在增量时间 D 内处于空闲状态，吞吐量随之下降。

每个暂停阈值适用于一个入端口。交换机还会限制整个无损缓冲池的填充水平。当缓冲池达到该全局上限时，交换机会同时暂停所有带 PFC profile 的端口（全局 XOFF），包括没有向拥塞端口发送流量的端口。全局 XOFF 是避免丢包的最后手段。请选择能使缓冲池低于全局上限的阈值，这样交换机只会暂停向拥塞端口发送流量的端口：

- 在无 **Dynamic Buffers** 的交换芯片上（请参阅 QoS 设备支持表），每端口限制不会随拥塞端口数量扩展，因此 RouterOS 设置保守的全局限制以防止缓冲区溢出。将每个暂停阈值保持在池的 50% 以下，最好为 25% 或更低。
- 在带 **Dynamic Buffers** 的交换芯片上，每端口限制会随着拥塞端口增多而缩小，全局 XOFF 仅在池占用水平高得多时触发。
- 同时发生拥塞的端口，其缓冲区占用量会累加。例如，两个暂停阈值为 50% 的端口各自占用池的 40%，均低于各自的阈值，但合计占用池的 80% 并触发全局 XOFF。当多个此类端口可能同时拥塞时，应降低阈值。

默认阈值 `auto` 经过选择，可在大多数配置中正常工作。针对某一类流量调优的阈值和 ECN 在该类流量下效果更好：NVIDIA DGX Spark 设备之间使用 RDMA 时，请参阅 [NVIDIA DGX Spark 集群](./user-guides/nvidia-dgx-spark.md)。

PFC 接收需要所有关联队列的出速率来计算暂停时间。对于已启用 PFC 但未设置速率的流量类别，交换机会使用链路速率。派生速率位于 `/interface/ethernet/switch/qos/port/print detail` 中的 `egress-rate-queueX-actual`（将 X 替换为队列号），一旦 PFC 配置文件启用该流量类别，该字段就会出现。该速率不会存储在配置中，因此不会出现在 `export` 中。使用 `egress-rate-queueX` 设置的速率会覆盖链路速率，并且是 PFC 接收所用的速率。例如，在两个 10 Gbit/s 端口上为流量类别 3 启用 PFC 且未设置速率时可以正常工作：

```routeros
/interface/ethernet/switch/qos/priority-flow-control
add name=pfctc3 traffic-class=3 rx=yes
/interface/ethernet/switch/qos/port
set sfp-sfpplus1,sfp-sfpplus2 pfc=pfctc3
```
