---
sidebar_key: "wireless/abgn/nv2"
sidebar_position: 4
title: "Nv2"
description: "Nv2，无线软件包中的 MikroTik TDMA 无线协议：接入点如何调度介质、它与 802.11 和 Nstreme 的对比、wireless-protocol 的取值、Nv2 接入点的设置、网络迁移到 Nv2、接入点同步、QoS 队列和 Nv2 安全性。"
tags:
  - 'nv2'
  - 'tdma'
  - 'qos'
source: https://manual.mikrotik.com/docs/wireless/abgn/nv2
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**软件包：** `wireless`

Nv2 是 MikroTik 针对 Atheros 802.11 无线芯片的无线协议。它使用 TDMA（时分多址）介质访问方式，而非常规 802.11 设备使用的 CSMA（载波侦听多路访问）。TDMA 解决了隐藏节点问题，并能更充分地利用介质，从而提供更好的吞吐量和更低的延迟，在点对多点网络中尤其如此。

Nv2 可在 Atheros 802.11n 芯片以及 AR5212 及之后的 802.11a/b/g 芯片上工作，不支持较旧的 AR5211 和 AR5210 芯片。802.11n 设备和较旧的设备可以处于同一 Nv2 网络中。

Nv2 接入点控制介质访问。它将时间划分为固定长度的周期。每个周期根据接入点和客户端上的队列状态，动态地划分为下行部分（从接入点到客户端）和上行部分（从客户端到接入点）。上行时间根据已连接客户端的带宽需求在其之间进行分配。在每个周期开始时，接入点广播调度表，告知每个客户端何时发送以及发送多长时间。

为允许新客户端连接，接入点会定期将上行时间分配给一个“未指定”客户端。新客户端利用该时间发起注册。随后接入点估算到该客户端的传播延迟，并开始为其调度上行时间，以完成注册并接收数据。

Nv2 为每个客户端单独选择数据速率，并使用 ARQ 进行数据传输。

对于 QoS，Nv2 具有可配置数量的优先级队列，并内置默认 QoS 策略。防火墙规则，或通过 VLAN 优先级或 MPLS EXP 位在网络中携带的优先级信息，可对其进行细化。

Nv2 接口最多可接受 511 个客户端。

Nv2 支持：

- TDMA 介质访问。
- WDS。
- QoS，支持可配置数量的优先级队列。
- 数据加密。
- RADIUS 认证。
- 统计字段。
- 固定下行模式和可配置的下行/上行比率。
- 接入点同步（实验性）。

Nv2 不支持虚拟接入点。在接口上设置 `wireless-protocol=nv2` 后，其虚拟接口会保持禁用状态，并带有注释 `virtual interfaces not supported in nv2`。

## 与其他无线协议的兼容性 {#compatibility-with-other-wireless-protocols}

Nv2 与任何其他无线协议（无论是否基于 TDMA）都不兼容，并且不基于任何此类协议。只有启用了 Nv2 的设备才能加入 Nv2 网络。

普通 802.11 设备无法看到 Nv2 接入点，也无法连接到该接入点。安装了 `wireless` 软件包的 RouterOS 设备会在扫描结果中看到 Nv2 接入点，并且仅当其 `wireless-protocol` 设置允许时才会连接到该接入点。

Nv2 不使用 CSMA，因此会干扰同一信道上的其他网络。其他网络也会干扰 Nv2 网络，因为 Nv2 会将所有非 Nv2 的信号都视为噪声。

简要说明：

- 只有 RouterOS 设备参与 Nv2 网络。
- 只有 RouterOS 设备在扫描时才能看到 Nv2 接入点。
- Nv2 网络会干扰同一信道上的其他网络。
- 同一信道上的任何其他网络，无论是否为 Nv2，都可能干扰 Nv2 网络。
- Nv2 设备不会连接到任何其他基于 TDMA 的网络。

## Nv2 与 Nstreme 和 802.11 的对比 {#how-nv2-compares-with-nstreme-and-80211}

### Nv2 和 802.11 {#nv2-and-80211}

- 接入点调度介质访问。这消除了隐藏节点问题，并允许采用集中式介质访问策略：接入点控制每个客户端使用多少时间，并且可以按策略分配时间，而不是让每个设备争用介质。
- 传播延迟开销更低。Nv2 没有每帧 ACK。这大幅提高吞吐量，尤其是在长距离链路上，此时数据帧及其后紧随的 ACK 帧的传播延迟会占用很大一部分介质时间。
- 每帧开销更低。Nv2 对帧进行聚合和分片，以填满分配的时间并降低每帧开销（帧间间隔、前导码）。

### Nv2 和 Nstreme {#nv2-and-nstreme}

- 轮询开销更低。Nv2 接入点不逐个轮询客户端，而是广播上行调度，一次向多个客户端分配时间（“组轮询”）。无需逐个轮询客户端，从而为数据传输留出更多时间。这提高了吞吐量，尤其是在点对多点网络中。
- 传播延迟开销更低。由于接入点不轮询每个客户端，它可以根据到每个客户端的估计距离（传播延迟）构建上行调度，从而最大限度地利用介质。这提高了吞吐量，尤其是在点对多点网络中。
- 延迟控制更强。更低的开销、可调整的周期大小和 QoS 功能可以更好地控制网络中的延迟。

## 配置 Nv2 {#configuring-nv2}

`wireless-protocol` 设置用于选择无线协议。其含义取决于接口是接入点还是客户端，这一点由接口的 `mode` 决定：

| 值 | 接入点 | 客户端 |
| :-- | :-- | :-- |
| `unspecified` | Nstreme 或 802.11 网络，具体取决于 `nstreme` 设置 | 连接到 Nstreme 或 802.11 网络，具体取决于 `nstreme` 设置 |
| `any`（默认） | 与 `unspecified` 相同 | 扫描任意协议的所有匹配网络，并使用所选网络的协议进行连接 |
| `802.11` | 802.11 网络 | 仅连接到 802.11 网络 |
| `nstreme` | Nstreme 网络 | 仅连接到 Nstreme 网络 |
| `nv2` | Nv2 网络 | 仅连接到 Nv2 网络 |
| `nv2-nstreme-802.11` | Nv2 网络 | 扫描 Nv2 网络，若找到合适的网络则连接。否则扫描 Nstreme 网络，然后扫描 802.11 网络 |
| `nv2-nstreme` | Nv2 网络 | 扫描 Nv2 网络，若找到合适的网络则连接。否则扫描 Nstreme 网络 |

值 `nv2-nstreme-802.11` 和 `nv2-nstreme` 并非混合协议或特殊协议。当客户端所连接网络的协议可能变化时（例如网络迁移到 Nv2 时），这些值可以简化客户端配置。

大多数 Nv2 设置仅在接入点上生效。客户端从接入点获取这些设置。以下设置对 access point 生效：

- `nv2-queue-count` - Nv2 网络使用多少个优先级队列。请参阅 Nv2 网络中的 QoS。
- `nv2-qos` - 帧如何映射到优先级队列。请参阅 Nv2 网络中的 QoS。
- `nv2-cell-radius` - 到网络中最远客户端的距离，单位为 km。它设置接入点为客户端分配用于发起连接的竞争时隙大小，以及用于估算到客户端距离的时隙大小。如果该值过小，距离较远的客户端可能难以连接，或出现“ranging timeout”错误并断开连接。在正常运行期间，其影响较小。为获得最佳性能，不要将其设置得高于必要值：否则接入点会预留没有客户端使用的时间，而不是将这些时间用于数据传输。
- `tdma-period-size` - 接入点用于调度介质访问的周期大小，单位为 ms。较小的周期可以降低延迟（接入点可以更早为客户端分配时间），但会增加协议开销并降低吞吐量。较大的周期会提高吞吐量并增加延迟。

  长链路可能需要更大的周期才能获得可接受的吞吐量。下行链路数据与上行链路数据之间存在一段无数据传输的间隙。客户端在接入点发送最后一帧后经过一个传播延迟才能接收到它，并且只有到那时才开始发送。来自客户端的帧再经过一个传播延迟后到达接入点，因此间隙是传播延迟的两倍。链路越长，每个周期中的间隙就越长。如果间隙占据周期的很大一部分，吞吐量就会下降，而增大周期能在牺牲延迟的情况下有所改善。选择能提供最佳吞吐量且延迟可接受的值。
- `nv2-mode` - 动态或固定的下行/上行比例。默认值为 `dynamic-downlink`。`fixed-downlink` 使用 `nv2-downlink-ratio`。`sync-master` 的工作方式与 `fixed-downlink` 相同，并允许其他接入点同步到该接入点。`sync-slave` 同步到主接入点（或已同步的接入点），并从其获取周期大小和下行比例。
- `nv2-downlink-ratio` - 周期中下行的部分，以百分比表示。上行部分由此计算得出。在 `dynamic-downlink` 模式下，当链路满载时使用该比例。范围为 20 到 80。默认值：`50`。

这些设置在接入点和客户端上都很重要：

- `nv2-security` - 启用或禁用 Nv2 网络中的安全性。请参阅 Nv2 网络中的安全性。
- `nv2-preshared-key` - 预共享密钥。请参阅 Nv2 网络中的安全性。
- `nv2-sync-secret` - 用于 Nv2 同步的密钥。主接入点和从接入点需要相同的密钥才能同步。

所有 Nv2 设置及其默认值均位于 [`/interface/wireless` CLI 参考](/docs/wireless/abgn/docs/cli-reference/interface/wireless) 中。

## 迁移到 Nv2 {#migrating-to-nv2}

通过 `wireless-protocol` 设置，网络可在几乎不停机的情况下迁移到 Nv2：

1. 将所有客户端配置为 `wireless-protocol=nv2-nstreme-802.11`。客户端仍使用旧协议连接到接入点，因为接入点尚未使用 Nv2。
2. 在接入点上配置 Nv2 设置。
3. 对于数据加密和认证，请在接入点和客户端上配置 Nv2 安全设置（请参阅“Nv2 网络中的安全”）。
4. 在接入点上设置 `wireless-protocol=nv2`。接入点切换到 Nv2，客户端使用 Nv2 进行连接。
5. 如果出现问题，请将接入点切回之前使用的协议。
6. 调整 Nv2 设置，以获得可接受的延迟和吞吐量。
7. 设置 QoS 策略。

基本故障排查：

- 客户端连接困难，或断开并出现“ranging timeout”错误：检查 `nv2-cell-radius` 是否足够大。
- 长链路的吞吐量较低，尽管信号和速率良好：增大 `tdma-period-size`。

## Nv2 接入点同步 {#nv2-access-point-synchronization}

同步功能使同一位置的多个 Nv2 接入点能够更好地协同工作，减少彼此间的干扰。同步的接入点使用相同频率，并在同一时间发送和接收。这样，同一频率即可在该位置重复用于多个接入点，使频率规划更加灵活。

要同步接入点：

- 选择一个主接入点，在其上设置 `nv2-mode=sync-master` 和 `nv2-sync-secret`。
- 在每个从接入点上使用主接入点的频率，并设置 `nv2-mode=sync-slave` 及相同的 `nv2-sync-secret`。
- 主接入点启用后，从接入点通过 `nv2-sync-secret` 搜索主接入点。
- 当从接入点找到主接入点时，会计算到主接入点的距离，因为主接入点可能位于其他位置。
- 随后，从接入点开始作为接入点工作，并采用主接入点的周期大小和下行链路比率。
- 其他从接入点可以同步到已经在工作的从接入点。
- 从接入点定期侦听主接入点，检查 `nv2-sync-secret` 是否仍然匹配，并采用已更改的参数。如果主接口被禁用后重新启用，所有从接入点也会被禁用，并从头开始同步。
- 如果主接入点停止工作，从接入点也会停止工作，因为它们没有同步信息。

### 配置示例 {#configuration-example}

主接入点：

```ros
/interface/wireless
set wlan1 mode=ap-bridge ssid=Sector1 frequency=5220 \
    wireless-protocol=nv2 nv2-mode=sync-master nv2-security=enabled \
    nv2-preshared-key=clients1 nv2-sync-secret=Tower1
```

从接入点：

```ros
/interface/wireless
set wlan1 mode=ap-bridge ssid=Sector2 frequency=5220 \
    wireless-protocol=nv2 nv2-mode=sync-slave nv2-security=enabled \
    nv2-preshared-key=clients2 nv2-sync-secret=Tower1
```

检查从接入点上的同步状态：

```ros
/interface/wireless/monitor wlan1
```

```text
                   status: running-ap
                  channel: 5220/20/an
        wireless-protocol: nv2
              noise-floor: -110dBm
       registered-clients: 1
    authenticated-clients: 1
           nv2-sync-state: synced
          nv2-sync-master: 02:00:00:00:84:38
        nv2-sync-distance: 1
     nv2-sync-period-size: 2
  nv2-sync-downlink-ratio: 50
```

使用 `wireless,debug` 日志主题时，主接入点会记录：

```text
 09:22:08 wireless,debug wlan1: 02:00:00:00:85:BE attempts to sync
```

从属接入点记录日志：

```text
09:22:08 wireless,debug wlan1: attempting to sync to 02:00:00:00:84:38
09:22:09 wireless,debug wlan1: synced to 02:00:00:00:84:38
```

## Nv2 网络中的 QoS {#qos-in-an-nv2-network}

Nv2 通过可配置数量的优先级队列实现 QoS。只有当所有更高优先级的队列均为空时，才会考虑发送某个队列，正如 802.1D-2004 所建议的那样。更高优先级队列中的所有帧都会先发送，之后才会考虑下一个队列。设计 QoS 策略时，应确保更高优先级的队列不会使较低优先级的队列得不到发送机会。

接入点控制网络的 QoS 策略，客户端从接入点获取该策略。在接入点上，`nv2-queue-count` 设置优先级队列的数量，`nv2-qos` 设置帧到队列的映射方式。

### nv2-qos=default

内置 QoS 策略会检查每个出站帧，并根据数据包类型和大小选择队列。如果没有内置规则匹配，则根据帧优先级选择队列，与使用 `nv2-qos=frame-priority` 时相同。

### nv2-qos=frame-priority

队列根据帧优先级选择。帧优先级不是报头字段：它仅在该数据包于本设备上处理期间有效。防火墙规则会显式设置它，或者转发过程根据入口优先级设置它，例如根据 MPLS EXP 位。有关帧优先级的更多信息：

- [EXP bit and MPLS queuing](/docs/user-guides/routing-and-networking-protocols/mpls/exp-bit-and-mpls-queuing)
- [WMM and VLAN priority](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority)

队列根据 802.1D 用户优先级到流量类别的映射来选择，该映射取决于队列数量（`nv2-queue-count`）。使用 4 个队列时，该映射与 WMM 使用的映射类似：

- 优先级 0、3 - 队列 0。
- 优先级 1、2 - 队列 1。
- 优先级 4、5 - 队列 2。
- 优先级 6、7 - 队列 3。

使用 2 个队列（默认）：

- 优先级 0、1、2、3 - 队列 0。
- 优先级 4、5、6、7 - 队列 1。

使用 8 个队列（最大值）：

- 优先级 1 - 队列 0。
- 优先级 2 - 队列 1。
- 优先级 0 - 队列 2。
- 优先级 3 - 队列 3。
- 优先级 4 - 队列 4。
- 优先级 5 - 队列 5。
- 优先级 6 - 队列 6。
- 优先级 7 - 队列 7。

802.1D-2004 包含其他映射、这些映射背后的原因以及推荐做法。

## Nv2 网络中的安全 {#security-in-an-nv2-network}

Nv2 安全包括：

- 采用 AES-CCM 和 128 位密钥的硬件加速数据加密。
- 用于密钥管理的 4 次握手，与 802.11i 中的握手类似。
- 预共享密钥认证，与 802.11i 中的认证类似。
- 定期更新的组密钥（用于广播和组播数据）。

Nv2 不使用 802.11 的安全机制，因此其安全配置方式不同。Nv2 接口忽略 `security-profile` 设置，并使用以下接口设置：

- `nv2-security` - 启用或禁用 Nv2 网络中的安全功能。启用了安全功能的接入点不接受禁用了安全功能的客户端，启用了安全功能的客户端也不会连接到未启用安全功能的接入点。
- `nv2-preshared-key` - 用于身份验证的预共享密钥。数据加密密钥在 4 次握手期间由其派生。两台设备需要相同的预共享密钥才能连接。如果密钥不同，连接将超时，因为另一方无法读取密钥交换消息。
