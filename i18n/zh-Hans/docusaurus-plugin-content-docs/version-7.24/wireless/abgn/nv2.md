---
title: "Nv2"
description: 'Nv2 is a MikroTik proprietary wireless protocol using TDMA for efficient media access in PtMP networks, supporting both Atheros 802.11n and legacy devices without hardware upgrades. It offers dynamic rate selection, QoS, encryption, RADIUS auth, and synchronization features but is incompatible with other wireless protocols.'
tags:
  - 'nv2'
  - 'tdma'
  - 'qos'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/nv2
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T05:12:13.248Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Nv2 是 MikroTik 开发的专有无线协议，用于 Atheros 802.11 无线芯片。它基于 TDMA（时分多址）媒体访问技术，与普通 802.11 设备所用的 CSMA（载波侦听多路访问）技术不同。TDMA 解决了隐藏节点问题并提升媒体利用率，从而带来更好的吞吐量和时延——在 PtMP 网络中尤为明显。

Nv2 支持 Atheros 802.11n 芯片以及自 AR5212 起的旧款 802.11a/b/g 芯片，但不支持更早的 AR5211 和 AR5210 芯片。这意味着 11n 设备与旧款设备可以加入同一网络，部署 Nv2 无需升级硬件。

Nv2 网络中的媒体访问由 Nv2 接入点（AP）控制。AP 将时间划分为固定大小的“周期”，再依据 AP 与客户端上的队列状态，把这些周期动态拆分为下行（AP 到客户端）与上行（客户端到 AP）两部分。上行时间再按各已连接客户端的带宽需求在其间分配。每个周期开始时，AP 广播调度信息，告知客户端何时发送以及可使用多长时间。

为便于新客户端接入，Nv2 AP 会定期为“未指定”客户端分配上行时间。新客户端利用该时间间隔向 AP 发起注册。随后 AP 估算自身与客户端之间的传播延迟，并开始定期为该客户端调度上行时间，以完成注册并接收数据。

Nv2 针对每个客户端动态选择速率，并对数据传输使用 ARQ，从而在 Nv2 链路上实现可靠通信。

在 QoS 方面，Nv2 支持数量可变的优先级队列，并内置默认的 QoS 调度器。可通过基于防火墙规则的精细化 QoS 策略，或利用 VLAN 优先级或 MPLS EXP 位在网络中传播的优先级信息加以补充。

Nv2 协议每个接口最多支持 511 个客户端。

## Nv2 协议实现状态 {#nv2-protocol-implementation-status}

Nv2 包含以下功能：

| 功能 | 描述 |
|---|---|
| TDMA 介质访问 | 用于介质控制的时分多址 |
| WDS 支持 | 兼容无线分布式系统 |
| QoS 支持 | 数量可变的优先级队列 |
| 数据加密 | 对传输的数据进行加密 |
| RADIUS 认证 | 基于 RADIUS 的认证功能 |
| 统计字段 | 可用的统计和报告字段 |
| 固定下行模式 | 支持固定下行操作 |
| 上行/下行比率 | 支持可配置的上行/下行比率 |
| Nv2 AP 同步 | 对 AP 同步的实验性支持 |

## 与其他无线协议的兼容性和共存 {#compatibility-and-coexistence-with-other-wireless-protocols}

Nv2 协议与任何其他可用的无线协议或实现均不兼容，也不以这些协议或实现为基础，无论其基于 TDMA 还是其他类型。这意味着 **只有支持 Nv2 且已启用 Nv2 的设备才能加入 Nv2 网络**。

普通 802.11 设备无法识别 Nv2 AP，也无法连接到 Nv2 AP。支持 Nv2 的 RouterOS 设备（即运行 RouterOS 5.0rc1 或更高版本）在执行 scan 命令时可以看到 Nv2 AP，但只有在配置正确时才能连接到 Nv2 AP。

由于 Nv2 不使用 CSMA 技术，它可能会干扰同一信道上运行的其他网络。同样，其他网络也可能干扰 Nv2 网络，因为所有非 Nv2 信号都会被当作噪声。

关于兼容性和共存的关键要点如下：

* 只有 RouterOS 设备才能加入 Nv2 网络。
* 扫描时，只有 RouterOS 设备能看到 Nv2 AP。
* Nv2 网络会干扰同一信道上的其他网络。
* Nv2 网络可能受到同一信道上任何其他网络的影响，无论该网络是否为 Nv2。
* 启用 Nv2 的设备不会连接到任何其他基于 TDMA 的网络。

## Nv2 与 Nstreme 和 802.11 的对比 {#how-nv2-compares-with-nstreme-and-80211}

### Nv2 与 802.11 {#nv2-vs-80211}

Nv2 与 802.11 的主要区别：

* 介质访问由 AP 调度：这消除了隐藏节点问题，并允许实施集中式介质访问策略：AP 控制每个客户端使用的时间量，并可根据某种策略为客户端分配时间，而不是让每台设备争用介质访问。
* 降低传播延迟开销：Nv2 中没有逐帧 ACK，这显著提高了吞吐量，尤其是在长距离链路上，数据帧和后续 ACK 帧的传播延迟会显著降低介质使用效率。
* 降低每帧开销：Nv2 实现帧聚合与分片，以最大化分配到的介质使用率并降低每帧开销（帧间间隔、前导码）。

### Nv2 与 Nstreme 的对比 {#nv2-vs-nstreme}

Nv2 与 Nstreme 的主要区别：

* 降低轮询开销：Nv2 AP 不再逐个轮询客户端，而是广播上行调度，为多个客户端分配时间；这可以视为“组轮询”，不会把时间浪费在逐个轮询单个客户端上，从而为实际数据传输留出更多时间。这可提升吞吐量，在 PtMP 配置中尤为明显。
* 降低传播延迟开销：Nv2 无需逐个轮询客户端；因此可以根据到客户端的估计距离（传播延迟）创建上行调度，使介质的使用最为高效。这可提升吞吐量，在 PtMP 配置中尤为明显。
* 对延迟的控制更强：更低的开销、可调的周期大小以及 QoS 特性，使网络中的延迟更易于控制。

## 配置 Nv2 {#configuring-nv2}

**wireless-protocol** 设置用于控制选择并使用哪种无线协议。请注意，该设置的含义取决于接口角色（AP 或客户端），而接口角色由接口的 **mode** 设置决定。下表列出了 **wireless-protocol** 的可能取值及其含义。

| 取值 | AP | 客户端 |
| :-- | :-- | :-- |
| unspecified | 根据旧的 **nstreme** 设置建立 nstreme 或 802.11 网络 | 根据旧的 **nstreme** 设置连接到 nstreme 或 802.11 网络 |
| any | 与 **unspecified** 相同 | 扫描所有匹配的网络，无论采用何种协议，并使用所选网络的协议进行连接 |
| 802.11 | 建立 802.11 网络 | 仅连接到 802.11 网络 |
| nstreme | 建立 Nstreme 网络 | 仅连接到 Nstreme 网络 |
| Nv2 | 建立 Nv2 网络 | 仅连接到 Nv2 网络 |
| Nv2-nstreme-802.11 | 建立 Nv2 网络 | 扫描 Nv2 网络，若找到合适的网络则连接；否则扫描 Nstreme 网络，若找到合适的网络则连接；否则扫描 802.11 网络，若找到合适的网络则连接。 |
| Nv2-nstreme | 建立 Nv2 网络 | 扫描 Nv2 网络，若找到合适的网络则连接；否则扫描 Nstreme 网络，若找到合适的网络则连接 |

请注意，**wireless-protocol** 的取值 **Nv2-nstreme-802.11** 和 **Nv2-nstreme** **并不**指定某种混合或特殊类型的协议——这些取值旨在简化客户端配置，适用于客户端必须连接的网络协议可能发生变化的情况。使用这些取值有助于将网络迁移到 Nv2 协议。

大多数 Nv2 设置仅对 Nv2 AP 有意义——Nv2 客户端会自动从 AP 适配必要的设置。以下设置与 Nv2 AP 相关：

* **Nv2-queue-count** - 指定 Nv2 网络中使用的优先级队列数量。详情请参阅 [Nv2 网络中的 QoS](#qos-in-nv2-network)。
* **Nv2-qos** - 控制帧到优先级队列的映射策略。详情请参阅 [Nv2 网络中的 QoS](#qos-in-nv2-network)。
* **Nv2-cell-radius** - 指定 Nv2 网络中距最远客户端的距离，单位为 km。此设置会影响 AP 为客户端发起连接所分配的竞争时隙大小，也会影响用于估算与客户端之间距离的时隙大小。如果此设置过小，距离较远的客户端可能难以连接，和/或出现“ranging timeout”错误而断开连接。尽管正常运行时该设置的影响应可忽略不计，但为保持最高性能，建议非必要不要增大此设置，这样 AP 就不会预留实际上从未使用的时间，而是将其分配给实际的数据传输。
* **tdma-period-size** - 指定 Nv2 AP 用于媒体接入调度的周期大小，单位为 ms。较短的周期有可能降低延迟（因为 AP 可以更早地为客户端分配时间），但会增加协议开销，从而降低吞吐量。另一方面，增大周期会提高吞吐量，但也会增加延迟。对于特别长的链路，可能需要增大此值才能获得可接受的吞吐量。可能需要这样做，是因为下行（从 AP 到客户端）与上行（从客户端到 AP）数据之间存在“传播间隙”，在此期间没有数据传输。该间隙是必要的，因为客户端必须收到来自 AP 的最后一帧；这发生在 AP 发送后的传播延迟之后，只有到那时客户端才能发送。因此，来自客户端的帧会在客户端发送后的传播延迟之后到达 AP（所以该间隙为传播延迟的两倍）。距离越长，每个周期中所需的传播间隙就越大。如果传播间隙占周期的很大一部分，实际吞吐量可能变得不可接受，此时应以增加延迟为代价增大周期大小。基本上，必须谨慎选择此设置的值，以最大化吞吐量，同时将延迟保持在可接受的水平。
* **Nv2-mode** - 指定使用动态或固定的下行/上行比例。默认值为“dynamic-downlink”。

“sync-master” - 作用等同于 nv2-mode=fixed-downlink（因此使用 nv2-downlink-ratio），但允许从设备同步到此主设备；“sync-slave” - 尝试同步到主设备（或已同步的从设备），并根据主设备调整 period-size 和下行比例设置。

* **Nv2-downlink-ratio** - 指定 Nv2 下行比例。上行比例根据 downlink-ratio 值自动计算。使用 dynamic-downlink 模式时，链路完全饱和时也会使用 downlink-ratio。最小值为 20，最大值为 80。默认值为 50。

以下设置对 Nv2 AP 和 Nv2 客户端均很重要：

* **Nv2-security** - specifies Nv2 security mode, for more details see [Security in Nv2 network](#security-in-nv2-network).
* **Nv2-preshared-key** - specifies a preshared key to be used, for more details see [Security in Nv2 network](#security-in-nv2-network).
* **nv2-sync-secret** - specifies a secret key for use in the Nv2 synchronization. The secret should match on Master and Slave devices in order to establish the synced state.

## Migrating to Nv2

Using **wireless-protocol** setting makes migration or evaluation of Nv2 protocol in existing networks really simple and reduces downtime as much as possible. These are the recommended steps:

* Upgrade AP to a version that supports Nv2, but do not enable Nv2 on AP yet.
* Upgrade clients to a version that supports Nv2.
* Configure all clients with **wireless-protocol=Nv2-nstreme-802.11**. Clients will still connect to AP using the protocol that was used previously, because AP is not changed over to Nv2 yet.
* Configure Nv2 related settings on AP.
* If it is necessary to use data encryption and secure authentication, configure Nv2 security related settings on AP and clients (refer to [Security in Nv2 network](#security-in-nv2-network)).
* Set **wireless-protocol=Nv2** on AP. This will make the AP change to Nv2 protocol. Clients should now connect using Nv2 protocol.
* In case of some trouble you can easily switch back to previous protocol by simply changing it back to whatever was used before on the AP.
* Fine tune Nv2 related settings to get acceptable latency and throughput.
* Implement a QoS policy for maximum performance.

The basic troubleshooting guide:

* Clients have trouble connecting or disconnect with "ranging timeout" error - check that **Nv2-cell-radius** setting is set appropriately.
* Unexpectedly low throughput on long distance links although signal and rate are fine - try to increase **tdma-period-size** setting.

## Nv2 AP Synchronization

This feature will let multiple MikroTik Nv2 APs on the same location coexist in a better fashion by reducing the interference between each other. This feature will synchronize the transmit/receive time windows of APs on the same frequency, so that all synced MikroTik Nv2 APs transmit/receive at the same time. That allows reusing the same wireless frequency on the location for multiple APs giving more flexibility in frequency planning.

To make Nv2 synced setup:

* For Nv2 Synchronization a Master Nv2 AP should be chosen and "nv2-mode=sync-master" should be specified together with "nv2-sync-secret".
* For Nv2 Slave APs the same wireless frequency as Master AP should be used and "nv2-mode=sync-slave" should be specified with the same "nv2-sync-secret" as in the Master AP configuration.
* When Master AP is enabled Slave APs will try to start searching for Master AP by matching it against specified "nv2-sync-secret".
* After Master AP is found the Slave AP will calculate the distance to the Master AP as it is possible that Master AP is located not at the same location.
* Then Slave AP starts operating as an AP and it adapts the period size and downlink ratio from the synced Master AP.
* In addition after the Slave AP is operational other Slave APs can use this Slave AP to sync with.
* Slave AP periodically listens for the Master AP and checks if the "nv2-sync-secret" still matches and adapts the parameters again. If Master AP interface is disabled/enabled all the Slaves will also be disabled and will start the synchronization process from the beginning.
* If Master AP stops working Slave APs will also stop working as they do not have sync information.

### Configuration example

Master AP:

```
 /interface/wireless/set wlan1 mode=ap-bridge ssid=Sector1 frequency=5220 nv2-mode=sync-master nv2-preshared-key=clients1 nv2-sync-secret=Tower1
```

Slave AP:

```
 /interface/wireless/set wlan1 mode=ap-bridge ssid=Sector2 frequency=5220 nv2-mode=sync-slave nv2-preshared-key=clients2 nv2-sync-secret=Tower1
```

Monitor interface on the Slave AP:

```
[admin@SlaveAP] /interface/wireless> monitor wlan1
                   status: running-ap
                  channel: 5220/20/an
        wireless-protocol: nv2
              noise-floor: -110dBm
       registered-clients: 1
    authenticated-clients: 1
           nv2-sync-state: synced
          nv2-sync-master: 4C:5E:0C:57:84:38
        nv2-sync-distance: 1
     nv2-sync-period-size: 2
  nv2-sync-downlink-ratio: 50
```

Debug logs on the Master AP:

```
 09:22:08 wireless,debug wlan1: 4C:5E:0C:57:85:BE attempts to sync
```

Debug logs on the Slave AP:

```
09:22:08 wireless,debug wlan1: attempting to sync to 4C:5E:0C:57:84:38 
09:22:09 wireless,debug wlan1: synced to 4C:5E:0C:57:84:38 
```

## QoS in Nv2 network

QoS in Nv2 is implemented by means of a variable number of priority queues. A queue is considered for transmission based on the rule recommended by 802.1D-2004 - only if all higher priority queues are empty. In practice this means that at first all frames from the queue with higher priority will be sent, and only then the next queue is considered. Therefore QoS policy must be designed with care so that higher priority queues do not make lower priority queues starve.

QoS policy in an Nv2 network is controlled by the AP, clients adapt the policy from the AP. On the AP QoS policy is configured with **Nv2-queue-count** and **Nv2-qos** parameters. **Nv2-queue-count** parameter specifies the number of priority queues used. Mapping of frames to queues is controlled by the **Nv2-qos** parameter.

### Nv2-qos=default

In this mode the outgoing frame is first inspected by the built-in QoS policy algorithm that selects the queue based on packet type and size. If built-in rules do not match, the queue is selected based on the frame priority field, as in **Nv2-qos=frame-priority** mode.

### Nv2-qos=frame-priority

In this mode the QoS queue is selected based on the frame priority field. Note that the frame priority field is not some field in headers and therefore it is valid only while the packet is processed by the given device. The frame priority field must be set either explicitly by firewall rules or implicitly from the ingress priority by the frame forwarding process, for example, from MPLS EXP bits. For more information on the frame priority field see:

* [EXP bit and MPLS Queuing](/docs/user-guides/routing-and-networking-protocols/mpls/exp-bit-and-mpls-queuing)
* [WMM and VLAN priority](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority)

Queue is selected based on frame priority according to 802.1D recommended user priority to traffic class mapping. Mapping depends on the number of available queues (**Nv2-queue-count** parameter). For example, if the number of queues is 4, mapping is as follows (pay attention to how this mapping resembles mapping used by WMM):

* Priority 0,3 -> queue 0.
* Priority 1,2 -> queue 1.
* Priority 4,5 -> queue 2.
* Priority 6,7 -> queue 3.

If the number of queues is 2 (default), mapping is as follows:

* priority 0,1,2,3 -> queue 0.
* priority 4,5,6,7 -> queue 1.

If the number of queues is 8 (maximum possible), mapping is as follows:

* Priority 1 -> queue 0.
* Priority 2 -> queue 1.
* Priority 0 -> queue 2.
* Priority 3 -> queue 3.
* Priority 4 -> queue 4.
* Priority 5 -> queue 5.
* Priority 6 -> queue 6.
* Priority 7 -> queue 7.

For other mappings, discussion on the rationale for these mappings and recommended practices please see 802.1D-2004.

## Security in Nv2 network

Nv2 security implementation has the following features:

* Hardware accelerated data encryption using AES-CCM with 128 bit keys.
* 4-way handshake for key management (similar to that of 802.11i).
* Preshared key authentication method (similar to that of 802.11i).
* Periodically updated group keys (used for broadcast and multicast data).

Being a proprietary protocol, Nv2 does not use security mechanisms of 802.11, therefore security configuration is different. An interface using Nv2 protocol ignores **security-profile** setting. Instead, security is configured by the following interface settings:

* **Nv2-security** - this setting enables/disables use of security in the Nv2 network. Note that when security is enabled on the AP, it will not accept clients with disabled security. In the same way clients with enabled security will not connect to unsecure APs.
* **Nv2-preshared-key** - preshared key to use for authentication. Data encryption keys are derived from the preshared key during the 4-way handshake. The preshared key must be the same in order for 2 devices to establish a connection. If the preshared key differs, the connection will time out because the remote party will not be able to correctly interpret key exchange messages.
