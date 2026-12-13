---
title: "Precision Time Protocol"
description: 'MikroTik RouterOS documentation introduces Precision Time Protocol (PTP) for sub-microsecond clock synchronization across networks, supporting IEEE 1588-2008 with hardware timestamping and multiple profile options including 802.1AS, AES67, G.8275.1, and SMPTE for specialized industries.'
tags:
  - 'ptp'
  - 'precision-time-protocol'
  - 'ieee-1588'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/precision-time-protocol
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T22:36:41.953Z"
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

Configuring Precision Time Protocol (PTP) on MikroTik devices is a straightforward process. The primary steps involve creating a PTP profile and assigning the relevant ports to this profile for PTP operation.

#### Create a PTP Profile

To create a PTP profile, use the following command. In this example, we use the 802.1as profile, but you can select from other available profiles as needed:

```ros
/system/ptp/add name=ptp1 profile=802.1as
```

To verify that the profile has been created successfully, execute:

```routeros
/system/ptp/print
```

The output will display the created profile with its current settings:

```routeros
 Flags: I - inactive, X - disabled 
 0   name="ptp1" priority1=auto priority2=auto delay-mode=auto transport=auto profile=802.1as domain=auto  
```

:::note
By default, parameters for each profile are configured to "auto," which automatically selects the appropriate values based on the profile chosen. Before making manual adjustments, verify that the settings conform to relevant standards (e.g., ITU-T G.8275.1, IEEE 802.1as, SMPTE, AES67).
:::

#### Assign Ports to the PTP Profile

As the final step, assign the ports that will participate in PTP. For example, let's include a few sfp28 interfaces.  SFP28-12 is connected to the grandmaster clock, while SFP28-1 and SFP28-2 are connected to an ordinary clock/slave:

```ros
/system/ptp/port/add interface=sfp28-1 ptp=ptp1
/system/ptp/port/add interface=sfp28-2 ptp=ptp1
/system/ptp/port/add interface=sfp28-12 ptp=ptp1
```

#### PTP on VLAN Ports

When PTP ports are also part of VLANs on your boundary clock device, you must add a bridge interface as an untagged port in the [Bridge VLAN Table](/docs/bridging-and-switching/user-guides/bridge-vlan-table) for every entry that includes a PTP port.

This is necessary because the bridge interface functions as a bridge port towards the CPU. Therefore, it must be included in the VLAN table along with the PTP ports ensuring that packets can be correctly received from the physical port and forwarded to the CPU via the bridge. Let's continue with our previous configuration to make this clearer:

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
This applies to the IPv4 and L2-forwardable (01-1B-19-00-00-00) transport modes. The only exception is L2-non-forwardable (01-80-C2-00-00-0E), in which case there is no need to add a bridge interface as an untagged port in the Bridge VLAN Table.

To check the default(auto) transport mode values for each profile, please refer to the ["General Properties](/docs/system-information-and-utilities/precision-time-protocol#general-properties)" section.
:::

#### PTP with IGMP Snooping

If IGMP snooping is enabled on your bridge and VLANs are configured as shown in the previous example, you must manually add static Multicast Database (MDB) entries for each VLAN containing PTP ports that use **IPv4** (224.0.1.129) as their transport mode. This ensures proper forwarding of PTP multicast traffic.

```routeros
/interface/bridge/mdb/add group=224.0.1.129 bridge=bridge1 ports=bridge1 vid=10
/interface/bridge/mdb/add group=224.0.1.129 bridge=bridge1 ports=bridge1 vid=20
```

:::note
Static MDB entries in PTP setup are only required when IGMP snooping is enabled alongside VLANs.
:::

## Monitoring

To monitor the status and performance of the PTP profile, use the following command:

```ros
/system/ptp/monitor 0
```

The output will provide detailed information about the profile's operational status:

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

This information includes critical details such as the clock IDs, priority values, and timing offsets, which are essential for monitoring the accuracy and synchronization of your PTP setup.

#### Monitor Properties

| Property | Description |
| :-- | :-- |
| <strong>clock-id:</strong> | Local clock identifier, used to uniquely identify the clock within the PTP network. |
| <strong>priority1:</strong> | The priority parameter used in the election of the grandmaster clock. A lower value indicates higher priority. |
| <strong>priority2:</strong> | The priority parameter used in the election of the backup grandmaster clock. A lower value indicates higher priority. |
| <strong>i-am-gm:</strong> yes | no |
| <strong>gm-clock-id:</strong> | Identifier of the grandmaster clock. This is the clock providing the primary time source. |
| <strong>gm-priority1:</strong> | The <code>priority1</code> value of the grandmaster clock as seen from the slave device. |
| <strong>gm-priority2:</strong> | The <code>priority2</code> value of the grandmaster clock as seen from the slave device. |
| <strong>master-clock-id:</strong> | Identifier of the master clock in the PTP communication path. This may be a grandmaster clock or a boundary clock, depending on the network topology. |
| <strong>slave-port:</strong> | The port on the device that is connected to the master or grandmaster clock. |
| <strong>freq-drift:</strong> | The frequency drift between the master and slave clocks, measured in parts per billion (ppb). This indicates how much the slave clock's frequency deviates from the master clock's frequency. |
| <strong>offset:</strong> | The time difference between the master and slave clocks, measured in nanoseconds (ns). This reflects the synchronization accuracy. |
| <strong>hw-offset:</strong> | Offset difference from the hardware clock. |
| <strong>slave-port-delay:</strong> | The time delay for packets traveling between two devices, measured in nanoseconds (ns). This delay can be influenced by the quality of cables and transceivers used in the network. |
| <strong>name</strong> | Name of the PTP profile. |

## Supported Devices

- **CRS326-24G-2S+:** Supported only on Gigabit Ethernet ports.
- **CRS328-24P-4S+:** Supported only on Gigabit Ethernet ports.
- **CRS317-1G-16S+:** Supported on all ports.
- **CRS326-24S+2Q+:** Supported on SFP+ and QSFP+ interfaces.
- **CRS312-4C+8XG:** Supported on all ports.
- **CRS318-16P-2S+:** Supported only on Gigabit Ethernet ports.
- **CRS318-1Fi-15Fr-2S:** Supported only on Gigabit Ethernet ports.

### PTP Support Added in RouterOS Version 7.16 and Later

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
