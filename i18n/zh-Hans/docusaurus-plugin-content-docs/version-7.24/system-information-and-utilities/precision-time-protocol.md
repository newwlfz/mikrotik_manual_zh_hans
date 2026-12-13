---
title: "Precision Time Protocol"
description: 'MikroTik RouterOS documentation introduces Precision Time Protocol (PTP) for sub-microsecond clock synchronization across networks, supporting IEEE 1588-2008 with hardware timestamping and multiple profile options including 802.1AS, AES67, G.8275.1, and SMPTE for specialized industries.'
tags:
  - 'ptp'
  - 'precision-time-protocol'
  - 'ieee-1588'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/precision-time-protocol
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T23:10:54.023Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Precision Time Protocol（PTP）由电气电子工程师学会（IEEE）制定，是一种用于在局域网内同步时钟的协议。在电信、金融和工业自动化等对精确计时要求极高的行业和应用中，PTP 不可或缺。PTP 通常可确保亚微秒级的时间精度，但在满足硬件要求时，也可实现纳秒级精度。MikroTik 的 PTP 实现支持 IEEE 1588-2008（PTPv2），并包含硬件时间戳功能，可确保在纳秒范围内实现同步。有关 MikroTik PTP 功能的更多详细信息，请参阅下面的列表。

- 两步式普通时钟和边界时钟。
- 硬件时间戳，确保在纳秒（ns）范围内实现时钟同步。
- IPv4 和二层（L2）组播传输模式。
- 端到端（E2E）和对等（P2P）延迟机制。
- IEEE 1588-2008（PTPv2）。
- 支持的配置文件：
  - 802.1AS：用于音视频桥接（AVB）和时间敏感网络（TSN）的定时与同步，基于 IEEE 802.1AS-2020。
  - AES67：高性能 IP 音频互操作性。
  - G.8275.1：在支持 PTP 的网络中进行频率和相位同步。
  - SMPTE：专业广播环境中的音频/视频同步。

:::info
Mikrotik PTP 支持取决于硬件；请参阅[支持的设备](/docs/system-information-and-utilities/precision-time-protocol#supported-devices)列表。
:::

## 常规属性 {#general-properties}

**子菜单：** `/system/ptp`

| 属性 | 说明 |
| :-- | :-- |
| **port** | 用于添加、删除或查看已分配端口的子菜单。 |
| **status** | 显示 PTP 端口及其状态，以及从端口上延迟的子菜单。 |
| **comment**（*string*；默认值：） | PTP 配置文件的简短说明。 |
| **name**（*string*；默认值：） | PTP 配置文件的名称。 |
| **domain**（默认值：**auto**） | 用于区分不同 PTP 实例的标识符。 <br/> 每个 PTP 配置文件都定义了各自允许的 domain 范围和默认值： <br/> • 802.1AS 范围：0–127，默认：0（auto） • AES67 范围：0–127，默认：0（auto） • G.8275.1 范围：24–43，默认：24（auto） • SMPTE 范围：0–127，默认：127（auto） • 默认范围：0–127，默认：0（auto） <br/> 注意：- “auto” 表示使用配置文件的默认 domain 值。 |
| **delay-mode**（*auto \| e2e \| p2p*；默认值：**auto**） | <ul><li>auto - 根据所使用的配置文件自动选择延迟模式。</li><li>e2e - 使用延迟请求-响应机制。</li><li>p2p - 使用对等延迟机制。</li></ul> |
| **priority1**（*integer [0..255]*；auto；默认值：**auto**） | 参与 grandmaster 时钟选举的参数。 |
| **priority2**（*integer [0..255]*；auto；默认值：**auto**） | 参与备用 grandmaster 时钟选举的参数。 |
| **profile**（*802.1as; aes67; g8275.1; smpte; default;* 默认值：**default**） | 每个配置文件都为 PTP 运行参数和选项预定义了各自的 auto 值： <br/><ul><li>802.1as 是适用于音视频桥接和时间敏感网络的 PTP 适配版本。<u>默认(</u>auto)值：priority1=246, priority2=248, transport=l2-non-forwardable, delay-mode=p2p。</li></ul><ul><li>aes67 配置文件用于实现高性能的 IP 音频互操作。<u>默认</u>(auto)值：priority1=128, priority2=128, domain=0, transport=ipv4, delay-mode=e2e。</li></ul><ul><li>g8275.1 配置文件用于在全 PTP 感知网络中进行频率和相位同步。<u>默认</u>(auto)值：priority1=128, priority2=128, domain=24, transport=l2-non-forwardable, delay-mode=e2e。</li></ul><ul><li>smpte 配置文件用于专业广播环境中音视频设备的同步。<u>默认</u>(auto)值：priority1=128, priority2=128, domain=127, transport=ipv4, delay-mode=e2e。</li></ul><ul><li>default 配置文件，即 PTPv2 默认配置，相比其他配置文件提供更多配置选项。<u>默认</u>(auto)值：priority1=128, priority2=128, domain=0, transport=ipv4, delay-mode=e2e。</li></ul> |
| **transport**（*auto; ipv4; l2-forwardable; l2-non-forwardable;* 默认值：**auto**） | 要使用的传输协议： <br/><ul><li>auto - 根据所使用的 PTP 配置文件自动选择传输模式。</li><li>ipv4 - 使用 IPv4 组播地址 224.0.1.129 传输 PTP 主消息，使用 224.0.0.107 传输 PTP 对等延迟消息。</li><li>l2-forwardable - 使用组播 MAC 地址 <code>01-1B-19-00-00-00</code>，该地址会被不支持 PTP 的网络设备转发。</li><li>l2-non-forwardable - 使用组播 MAC 地址 <code>01-80-C2-00-00-0E</code>，确保 PTP 消息不会被不支持 PTP 的网络设备转发。</li></ul> |

## 配置 {#configuration}

在 MikroTik 设备上配置 Precision Time Protocol（PTP）的过程很简单。主要步骤包括创建 PTP 配置文件，并将相关端口分配给该配置文件以用于 PTP 操作。

#### 创建 PTP 配置文件 {#create-a-ptp-profile}

要创建 PTP 配置文件，请使用以下命令。本示例使用 802.1as 配置文件，也可根据需要选择其他可用配置文件：

```ros
/system/ptp/add name=ptp1 profile=802.1as
```

要验证配置文件是否已成功创建，请执行：

```routeros
/system/ptp/print
```

输出将显示所创建的配置文件及其当前设置：

```routeros
 Flags: I - inactive, X - disabled 
 0   name="ptp1" priority1=auto priority2=auto delay-mode=auto transport=auto profile=802.1as domain=auto  
```

:::note
默认情况下，每个配置文件的参数均设置为“auto”，该值会根据所选的配置文件自动选择相应值。手动调整前，请确认这些设置符合相关标准（例如 ITU-T G.8275.1、IEEE 802.1as、SMPTE、AES67）。
:::

#### 为 PTP 配置文件分配端口 {#assign-ports-to-the-ptp-profile}

作为最后一步，分配将参与 PTP 的端口。例如，加入几个 sfp28 接口。SFP28-12 连接到主时钟，而 SFP28-1 和 SFP28-2 连接到普通时钟/从时钟：

```ros
/system/ptp/port/add interface=sfp28-1 ptp=ptp1
/system/ptp/port/add interface=sfp28-2 ptp=ptp1
/system/ptp/port/add interface=sfp28-12 ptp=ptp1
```

#### VLAN 端口上的 PTP {#ptp-on-vlan-ports}

当 PTP 端口同时也是边界时钟设备上 VLAN 的一部分时，对于每个包含 PTP 端口的条目，都必须在 [Bridge VLAN Table](/docs/bridging-and-switching/user-guides/bridge-vlan-table) 中把网桥接口添加为 untagged 端口。

之所以需要这样做，是因为网桥接口充当通往 CPU 的网桥端口。因此，必须将其与 PTP 端口一起包含在 VLAN 表中，以确保数据包能够从物理端口正确接收，并通过网桥转发到 CPU。下面沿用之前的配置继续说明，以便更清楚地理解：

```routeros
# Create a new bridge interface
/interface/bridge/add name=bridge1

# Assign the ports that will be part of this bridge
/interface/bridge/port/add bridge=bridge1 interface=sfp28-1 pvid=10
/interface/bridge/port/add bridge=bridge1 interface=sfp28-2 pvid=20

# Create new entries for Bridge VLAN Table
/interface/bridge/vlan/add bridge=bridge1 vlan-ids=10 untagged=bridge1,sfp28-1
/interface/bridge/vlan/add bridge=bridge1 vlan-ids=20 untagged=bridge1,sfp28-2
```

:::note
这适用于 IPv4 和 L2-forwardable（01-1B-19-00-00-00）两种传输模式。唯一的例外是 L2-non-forwardable（01-80-C2-00-00-0E），在这种情况下，无需在 Bridge VLAN Table 中将网桥接口添加为 untagged 端口。

要查看每个配置文件的 default(auto) 传输模式值，请参阅 [“常规属性”](/docs/system-information-and-utilities/precision-time-protocol#general-properties) 一节。
:::

#### PTP 与 IGMP Snooping {#ptp-with-igmp-snooping}

如果网桥已启用 IGMP snooping，并且按上一示例配置了 VLAN，则必须为每个包含 PTP 端口的 VLAN 手动添加静态组播数据库（MDB）条目，这些 PTP 端口使用 **IPv4**（224.0.1.129）作为传输模式。这样可以确保 PTP 组播流量正确转发。

```routeros
/interface/bridge/mdb/add group=224.0.1.129 bridge=bridge1 ports=bridge1 vid=10
/interface/bridge/mdb/add group=224.0.1.129 bridge=bridge1 ports=bridge1 vid=20
```

:::note
仅当 IGMP snooping 与 VLAN 同时启用时，PTP 配置中才需要静态 MDB 条目。
:::

## 监控 {#monitoring}

要监控 PTP 配置的状态和性能，请使用以下命令：

```ros
/system/ptp/monitor 0
```

输出将提供有关该配置运行状态的详细信息：

```routeros
name: ptp1
clock-id: 64:D1:54:FF:FE:EB:AD:C7
priority1: 246
priority2: 248
i-am-gm: no
gm-clock-id: 64:D1:54:FF:FE:EB:AE:C3
gm-priority1: 100
gm-priority2: 248
master-clock-id: 64:D1:54:FF:FE:EB:AE:C3
slave-port: ether1
freq-drift: 2690 ppb
offset: 3 ns
hw-offset: -889419842 ns
slave-port-delay: 306 ns
```

该信息包括时钟 ID、优先级值和时间偏移等关键细节，这些对于监控 PTP 配置的准确性和同步至关重要。

#### 监控属性 {#monitor-properties}

| 属性 | 说明 |
| :-- | :-- |
| <strong>clock-id:</strong> | 本地时钟标识符，用于在 PTP 网络中唯一标识该时钟。 |
| <strong>priority1:</strong> | 用于选举最高级主时钟的优先级参数。值越低表示优先级越高。 |
| <strong>priority2:</strong> | 用于选举备用最高级主时钟的优先级参数。值越低表示优先级越高。 |
| <strong>i-am-gm:</strong> yes | no |
| <strong>gm-clock-id:</strong> | 最高级主时钟的标识符。该时钟提供主要时间源。 |
| <strong>gm-priority1:</strong> | 从设备所见的最高级主时钟的 <code>priority1</code> 值。 |
| <strong>gm-priority2:</strong> | 从设备所见的最高级主时钟的 <code>priority2</code> 值。 |
| <strong>master-clock-id:</strong> | PTP 通信路径中主时钟的标识符。根据网络拓扑，它可以是最高级主时钟或边界时钟。 |
| <strong>slave-port:</strong> | 设备上连接到主时钟或最高级主时钟的端口。 |
| <strong>freq-drift:</strong> | 主时钟与从时钟之间的频率漂移，单位为十亿分之一（ppb）。这表示从时钟频率相对于主时钟频率的偏差程度。 |
| <strong>offset:</strong> | 主时钟与从时钟之间的时间差，单位为纳秒（ns）。这反映同步精度。 |
| <strong>hw-offset:</strong> | 相对于硬件时钟的偏移差。 |
| <strong>slave-port-delay:</strong> | 数据包在两个设备之间传输的时间延迟，单位为纳秒（ns）。该延迟可能受网络中使用的线缆和收发器质量影响。 |
| <strong>name</strong> | PTP 配置文件的名称。 |

## 支持的设备 {#supported-devices}

- **CRS326-24G-2S+:** 仅在千兆以太网端口上支持。
- **CRS328-24P-4S+:** 仅在千兆以太网端口上支持。
- **CRS317-1G-16S+:** 所有端口均支持。
- **CRS326-24S+2Q+:** 在 SFP+ 和 QSFP+ 接口上支持。
- **CRS312-4C+8XG:** 所有端口均支持。
- **CRS318-16P-2S+:** 仅在千兆以太网端口上支持。
- **CRS318-1Fi-15Fr-2S:** 仅在千兆以太网端口上支持。

### RouterOS 7.16 及更高版本中新增的 PTP 支持 {#ptp-support-added-in-routeros-version-716-and-later}

- **CCR2116-12G-4S+:** Supported on all ports.
- **CCR2216-1G-12XS-2XQ:** Supported on all ports.
- **CRS518-16XS-2XQ:** Supported on all ports.
- **CRS504-4XQ:** Supported on all ports.
- **CRS510-8XS-2XQ:** Supported on all ports.
- **CRS520-4XS-16XQ:** Supported on all ports.

### PTP Support Added in RouterOS Version 7.17 and Later

- **CRS320-8P-8B-4S+RM:** Supported only on Gigabit Ethernet ports.
- **CRS326-4C+20G+2Q+:** Supported on all ports.

### PTP Support Added in RouterOS Version 7.20 and Later

- **RDS2216-2XG-4S+4XS-2XQ:** Supported on all ports.

:::info
Devices not listed in this section do not support Precision Time Protocol.
:::
:::info
The MGMT (management) port is not supported for PTP on any device. "All ports" refers to all data interfaces, excluding the MGMT port.
:::
