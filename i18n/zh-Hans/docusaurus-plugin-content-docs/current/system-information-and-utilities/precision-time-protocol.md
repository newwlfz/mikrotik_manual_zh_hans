---
sidebar_key: "system-information-and-utilities/precision-time-protocol"
sidebar_position: 12
title: "Precision Time Protocol"
description: 'Precision Time Protocol (PTP, IEEE 1588-2008) clock synchronization on RouterOS: supported hardware, profiles (802.1AS, AES67, G.8275.1, SMPTE 2059), ports, hardware timestamping and synchronization monitoring.'
tags:
  - 'ptp'
  - 'precision-time-protocol'
  - 'ieee-1588'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/precision-time-protocol
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Precision Time Protocol（PTP，IEEE 1588-2008，也称为 PTPv2）用于在本地网络中同步时钟，这在电信、广播、音频制作和工业自动化中十分重要。MikroTik 的实现具有以下特性：

- 两步 Ordinary Clock 和 Boundary Clock；作为 slave 时，RouterOS 无需任何配置即可与一步和两步 master 同步。
- 端到端（E2E）Transparent Clock（RouterOS 7.27 或更高版本），仅限受支持的设备（请参阅[受支持的设备](/docs/system-information-and-utilities/precision-time-protocol#supported-devices)）。
- 硬件时间戳，可将时钟同步精度提升至纳秒级。
- IPv4 和 Layer 2 组播传输模式。
- 端到端（E2E）和对等（P2P）延迟机制。
- 配置文件：802.1AS（AVB/TSN，依据 IEEE 802.1AS-2020）、AES67（基于 IP 的音频）、G.8275.1（电信频率和相位同步）以及 SMPTE 2059（专业广播）。

:::info
PTP 支持取决于硬件；请参阅[受支持的设备](/docs/system-information-and-utilities/precision-time-protocol#supported-devices)。未列出的设备完全没有 `/system/ptp` 菜单。任何设备的 MGMT（管理）端口均不支持 PTP；“all ports”指所有数据接口，不包括 MGMT 端口。
:::

## 时钟角色 {#clock-roles}

PTP 网络由以下时钟构成：

- **主时钟（Grandmaster clock，GM）**：PTP 域的时间源。它并不是一类独立的设备：由最佳主时钟算法（BMCA，见下文）选出一个时钟作为主时钟，其他所有时钟都与其同步。
- **普通时钟（Ordinary clock，OC）**：只有一个 PTP 端口的时钟。它要么是主时钟，要么是从时钟。
- **边界时钟（Boundary clock，BC）**：具有多个 PTP 端口的时钟。其中一个端口是朝向主时钟的从端口；其余端口是朝向下游时钟的主端口。边界时钟终止来自其主时钟的同步路径，并朝其从时钟开启一条新的同步路径。
- **透明时钟（Transparent clock，TC）**：不同步自身的时钟。它转发 PTP 报文，并将每个报文在设备内停留的时间（驻留时间，residence time）添加到报文中，以便下游时钟将其扣除（参见[透明时钟](/docs/system-information-and-utilities/precision-time-protocol#transparent-clock)）。

RouterOS 以两步普通时钟或边界时钟方式运行，并在[支持的设备](/docs/system-information-and-utilities/precision-time-protocol#supported-devices)中标记的设备上作为 E2E 透明时钟运行。

![PTP clock roles: a grandmaster feeds a boundary clock, which feeds an ordinary clock directly and a second ordinary clock through a transparent clock](/img/bba65b8eaaa90a6a.svg#gh-light-mode-only)![PTP clock roles: a grandmaster feeds a boundary clock, which feeds an ordinary clock directly and a second ordinary clock through a transparent clock](/img/5b004e9ac318e086.svg#gh-dark-mode-only)

M 和 S 分别标记每条链路的主端口和从端口。位于透明时钟之后的普通时钟是边界时钟的从时钟：透明时钟本身没有主端口或从端口，它只在两者之间转发并修正报文。

主时钟通过最佳主时钟算法（BMCA）选举产生。在端口上设置 `role=bmca` 后，该端口会比较来自邻居的 announcement 报文，并选择主（master）或从（slave）角色。比较时钟时，按以下顺序比较主时钟的这些属性，在第一个存在差异的属性处取值较小者胜出：

1. `priority1`
2. 时钟等级
3. 时钟精度
4. 时钟偏差（`offsetScaledLogVariance`）
5. `priority2`
6. 时钟标识（决胜项）

`priority1` 和 `priority2` 是用户设置的值；其他属性来自主时钟的质量。

G.8275.1 配置文件使用其自身的选举规则（ITU-T G.8275.1 的 Alternate BTCA）。`priority1` 固定为 128，不参与比较。按以下顺序比较时钟，在第一个存在差异的属性处取值较小者胜出：

1. 时钟类别
2. 时钟精度
3. 时钟偏差（`offsetScaledLogVariance`）
4. `priority2`
5. 接收端口的本地优先级（`localPriority`）
6. 时钟标识（打破平局的依据）

RouterOS 不提供 `localPriority` 设置。

与 `domain` 一样，`priority1` 和 `priority2` 在 [`/system/ptp`](/docs/cli-reference/system/ptp) 中设置。域用于隔离共享同一网络的独立 PTP 实例。如果不希望由 BMCA 决定，可以在 [`/system/ptp/port`](/docs/cli-reference/system/ptp/port#role) 中使用 `role` 属性强制指定端口的角色：`role=master` 或 `role=slave` 会固定该角色，并禁用该端口上的 BMCA 决策。静态角色层级适用于时钟层级不允许变化的网络（例如工业网络），以及未实现 BMCA 的 PTP 设备。

## PTP 如何实现同步 {#how-ptp-synchronizes}

从时钟通过交换四种报文与主时钟同步。主时钟和从时钟在硬件中记录每条定时报文离开或到达的准确时间：即四个时间戳 t1 至 t4。t1 和 t4 从主时钟的时钟读取，t2 和 t3 从从时钟的时钟读取。

1. 主时钟发送 **Sync** 报文。t1 是它离开主时钟的时间。
2. t2 是 Sync 报文到达从时钟的时间。
3. 主时钟发送 **Follow_Up** 报文，将 t1 传送给从时钟（两步模式）。
4. 从时钟发送 **Delay_Req** 报文。t3 是它离开从时钟的时间。
5. t4 是 Delay_Req 报文到达主时钟的时间。主时钟在 **Delay_Resp** 报文中将 t4 返回给从时钟。

![PTP message exchange: Sync and Follow_Up from master to slave, Delay_Req from slave to master and Delay_Resp back, with the timestamps t1 to t4 on each clock's time axis and the timestamps the slave knows after each message](/img/ed10d2619e99fc40.svg#gh-light-mode-only)![PTP message exchange: Sync and Follow_Up from master to slave, Delay_Req from slave to master and Delay_Resp back, with the timestamps t1 to t4 on each clock's time axis and the timestamps the slave knows after each message](/img/fb18e1af511fa260.svg#gh-dark-mode-only)

每条时钟的时间轴向下延伸。箭头倾斜是因为每条报文跨越链路都需要时间：该时间就是 PTP 测量的路径延迟。实线箭头是定时报文；虚线箭头仅向从时钟传送时间戳。

从时钟根据这四个时间戳计算平均路径延迟及其偏移：

```text
mean path delay = ((t2 - t1) + (t4 - t3)) / 2
offset          = (t2 - t1) - mean path delay
```

从时钟根据偏移量校正其时钟。`/system/ptp/monitor` 将结果显示为 `offset`，将测得的延迟显示为 `slave-port-delay`（请参阅[监控同步](/docs/system-information-and-utilities/precision-time-protocol#monitor-synchronization)）。

:::note
该计算假设两个方向的延迟相同。如果两个方向的延迟相差 d，则从时钟的时间会偏差 d/2，PTP 无法发现此误差。
:::

路径上的透明时钟会将其驻留时间添加到 Sync（或 Follow_Up）和 Delay_Req 报文的校正字段中，从时钟会将该时间移除，因此在交换机内部排队所花费的时间不计入路径延迟。

### One-step and two-step

两步主时钟在单独的 Follow_Up 报文中发送 t1，而一步主时钟将 t1 写入 Sync 报文本身，并且不发送 Follow_Up。RouterOS 采用两步模式发送。作为从时钟，RouterOS 无需任何配置即可与一步和两步主时钟同步。

### 延迟机制：E2E 和 P2P {#delay-mechanisms-e2e-and-p2p}

| 机制 | 报文 | 测量内容 |
| :-- | :-- | :-- |
| E2E（端到端） | `Delay_Req`、`Delay_Resp` | 从时钟测量到其主时钟的整条路径延迟，如上图所示。 |
| P2P（对等） | `Pdelay_Req`、`Pdelay_Resp`、`Pdelay_Resp_Follow_Up` | 每个端口测量自身与直接相连邻居之间链路的延迟，主时钟和从时钟状态下均如此。 |

在 RouterOS 中，802.1AS 配置文件使用 P2P，其他配置文件使用 E2E（`delay-mode=auto`）。G.8275.1 配置文件仅允许 E2E。路径上的每个时钟必须使用相同的机制。

## Configure PTP

配置分为两步：在 [`/system/ptp`](/docs/cli-reference/system/ptp) 中创建 PTP 配置文件，然后在 [`/system/ptp/port`](/docs/cli-reference/system/ptp/port) 中分配参与该配置文件的端口。

Create a profile instance (this example uses the 802.1AS profile):

```ros
/system/ptp/add name=ptp1 profile=802.1as
```

PTP only syncs when all clocks in the chain run the same profile, so make the profile (and with it the domain, transport and delay mode) match your grandmaster and the rest of the PTP network.

| Profile | `profile=` | Use |
| :-- | :-- | :-- |
| Default | `default` | General-purpose IEEE 1588 synchronization, when no industry profile is required. |
| 802.1AS | `802.1as` | Time-sensitive audio, video and control traffic in Ethernet networks (AVB, TSN). |
| AES67 | `aes67` | Professional audio over IP, including low-latency live sound. |
| G.8275.1 | `g8275.1` | Telecom phase/time and frequency synchronization where every node on the path is a PTP clock (boundary or transparent clock), with no PTP-unaware switches. |
| SMPTE 2059 | `smpte-2059` | Synchronization of audio and video equipment in professional broadcast. |

Choose the profile your grandmaster and the other devices in the PTP network use. The values each profile presets are listed in [technical details](/docs/system-information-and-utilities/precision-time-protocol#technical-details).

Profile parameters left at `auto` take the values their profile defines (for example 802.1AS sets `priority1=246`, `priority2=248`, transport on layer 2 and P2P delay measurement — the per-profile presets are listed in the CLI reference rows).

`delay-mode` selects how the path delay is measured: `e2e` (end-to-end request-response between the slave and the master) or `p2p` (peer delay measured between neighboring ports). 802.1AS uses P2P delay measurement, the other profiles E2E. See [delay mechanisms](/docs/system-information-and-utilities/precision-time-protocol#delay-mechanisms-e2e-and-p2p).

Some profiles restrict the values you can set, and RouterOS refuses a change that breaks the restriction:

:::note
With the `g8275.1` profile, `priority1` must be `auto`, `domain` must be 24-43 or `auto`, and transport must be a Layer 2 mode.

With the `802.1as` profile, `delay-mode` and `transport` must be `auto`.

`priority2` is accepted on every profile.
:::

```ros
[admin@MikroTik] > /system/ptp/print
 Flags: I - inactive, X - disabled
 0   name="ptp1" priority1=auto priority2=auto delay-mode=auto transport=auto profile=802.1as domain=auto
```

Then assign the ports of the profile. Here sfp28-12 is connected to the grandmaster clock, while sfp28-1 and sfp28-2 connect to an ordinary clock (slave):

```ros
/system/ptp/port/add interface=sfp28-1 ptp=ptp1
/system/ptp/port/add interface=sfp28-2 ptp=ptp1
/system/ptp/port/add interface=sfp28-12 ptp=ptp1
```

`ptp-mode` in [`/system/ptp`](/docs/cli-reference/system/ptp) selects between ordinary-clock and transparent-clock behaviour. A port can be disabled and enabled in place with `/system/ptp/port/disable` and `/system/ptp/port/enable`. A disabled port shows the `X` flag in `/system/ptp/port/print`.

### Port intervals

The timing of PTP messages on a port is set with the four interval properties in [`/system/ptp/port`](/docs/cli-reference/system/ptp/port): [`announce-interval`](/docs/cli-reference/system/ptp/port#announce-interval), [`sync-interval`](/docs/cli-reference/system/ptp/port#sync-interval), [`delay-interval`](/docs/cli-reference/system/ptp/port#delay-interval) and [`pdelay-interval`](/docs/cli-reference/system/ptp/port#pdelay-interval). Each takes log2 of the interval in seconds, from -6 (1/64 s, 64 messages per second) to 1 (2 s), or `default`, which uses the value the profile defines. Shorter intervals send more messages, which can improve the offset and reduce jitter at the cost of more network traffic.

Default message rates per profile:

| Profile | announce-interval | sync-interval |
| :-- | :-- | :-- |
| default | 1 (one every 2 s) | 0 (one per second) |
| 802.1AS | 0 (one per second) | -3 (8 per second) |
| AES67 | 1 (one every 2 s) | -3 (8 per second) |
| G.8275.1 | -3 (8 per second) | -4 (16 per second) |
| SMPTE 2059 | 0 (one per second) | -3 (8 per second) |

:::warning
RouterOS accepts the full -6 to 1 range on every profile, and the table shows what each profile uses by default. A value the profile's standard does not permit may stop other clocks from synchronizing.
:::

### Transparent clock

:::info
Transparent clock requires RouterOS 7.27 or newer.
:::

A transparent clock does not synchronize its own clock to a master. It forwards PTP messages between its ports and adds the time each message spent inside the device (residence time) to the correction field of the message, so the downstream clock can remove it.

```ros
/interface/bridge/add name=bridge1
/interface/bridge/port/add bridge=bridge1 interface=sfp28-1
/interface/bridge/port/add bridge=bridge1 interface=sfp28-2
/system/ptp/add name=tc1 profile=g8275.1 transport=l2-forwardable \
    domain=24 ptp-mode=transparent-clock
/system/ptp/port/add ptp=tc1 interface=sfp28-1
/system/ptp/port/add ptp=tc1 interface=sfp28-2
```

Both PTP ports of the transparent clock are members of the same bridge.

:::note
On a device without transparent clock support, the commands are accepted, but the PTP instance stays inactive. `/system/ptp/print` shows the instance with the `I` (inactive) flag, and the `about` property shows the reason: `E2E transparent clock is not supported on this device`.
:::

### Multiple PTP domains

One device can run several [`/system/ptp`](/docs/cli-reference/system/ptp) instances at the same time, each with its own profile and domain, for example to serve two separate PTP networks.

```ros
/system/ptp/add name=telecom profile=g8275.1 domain=24
/system/ptp/add name=media profile=smpte-2059 domain=127
/system/ptp/port/add ptp=telecom interface=sfp28-1
/system/ptp/port/add ptp=telecom interface=sfp28-2
/system/ptp/port/add ptp=media interface=ether1
/system/ptp/port/add ptp=media interface=ether2
```

:::note
A port can belong to one PTP instance only. Adding a port already used by one instance to a second one is accepted, but the second instance stays inactive (`I` flag) and its `about` shows `overlapping interfaces`.
:::

### PTP over bonding

A bonding interface cannot be a PTP port. Add each member port of the bond to [`/system/ptp/port`](/docs/cli-reference/system/ptp/port) instead.

```ros
/interface/bonding/add name=bond1 mode=802.3ad slaves=sfp28-1,sfp28-2
/system/ptp/add name=ptp1 profile=g8275.1
/system/ptp/port/add ptp=ptp1 interface=sfp28-1
/system/ptp/port/add ptp=ptp1 interface=sfp28-2
```

When a member link goes down, PTP continues on another member port within a few seconds, and returns to the first one after its link is back.

:::note
With `mode=active-backup`, PTP uses only the bond's active member, so it moves to another port only when the bond switches its active member.
:::

### PTP on VLAN ports

When PTP ports are also part of VLANs on your boundary clock device, you must add a bridge interface as an untagged port in the [bridge VLAN table](/docs/bridging-and-switching/user-guides/bridge-vlan-table) for every entry that includes a PTP port. Continuing the example with sfp28-1 in VLAN 10 and sfp28-2 in VLAN 20:

```ros
/interface/bridge/add name=bridge1
/interface/bridge/port/add bridge=bridge1 interface=sfp28-1 pvid=10
/interface/bridge/port/add bridge=bridge1 interface=sfp28-2 pvid=20
/interface/bridge/vlan/add bridge=bridge1 vlan-ids=10 \
    untagged=bridge1,sfp28-1
/interface/bridge/vlan/add bridge=bridge1 vlan-ids=20 \
    untagged=bridge1,sfp28-2
```

This is necessary because the bridge interface functions as a bridge port towards the CPU. Therefore, it must be included in the VLAN table along with the PTP ports, so packets can be correctly received from the physical port and forwarded to the CPU through the bridge.

If PTP instead arrives tagged over a trunk port, set the tag directly on the PTP port with `vlan-id` in [`/system/ptp/port`](/docs/cli-reference/system/ptp/port).

:::note
This applies to the IPv4 and L2-forwardable (01-1B-19-00-00-00) transport modes. The only exception is L2-non-forwardable (01-80-C2-00-00-0E), where the bridge does not have to be included in the bridge VLAN table.

To check the default (auto) transport mode values for each profile, refer to the [`transport`](/docs/cli-reference/system/ptp) description in the CLI reference.
:::

### PTP with IGMP snooping

When IGMP snooping is enabled on a bridge with PTP ports, RouterOS automatically creates the Multicast Database (MDB) entries for PTP traffic. PTP works directly with the switch ports and does not know the VLAN of a port, so in a VLAN-aware bridge setup set `vlan-id` on each PTP port to tell RouterOS which VLAN the PTP traffic belongs to. Continuing the example above:

```ros
/system/ptp/port/set [find interface=sfp28-1] vlan-id=10
/system/ptp/port/set [find interface=sfp28-2] vlan-id=20
```

## Monitor synchronization

Check whether the ports are up and running first:

```ros
/system/ptp/status/print
```

The `state`, `delay` and `as-capable` columns show where a port is stuck before synchronization settles.

Port states:

| State | Meaning |
| :-- | :-- |
| `listening` | The port waits for announce messages to decide its role. Seen for about 8 s after the configuration is added. |
| `pre-master` | The port is about to become master, seen briefly. |
| `master` | The port sends time to the clock connected to it. |
| `master (gm)` | As `master`, and this device is the grandmaster. |
| `slave` | The port synchronizes to the master. The `delay` column shows the measured path delay, for example `delay=225 ns`. |
| `disabled` | The port has no link. |

A disabled port, or a port of an inactive instance, is not listed in `/system/ptp/status/print`.

Then monitor the profile instance (by number or name) with [`/system/ptp/monitor`](/docs/cli-reference/system/ptp/monitor):

```ros
/system/ptp/monitor ptp1
```

An example of a synchronized clock:

```text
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
slave-port-delay: 306 ns
```

The values to watch: `i-am-gm`/`gm-clock-id` say who is the grandmaster, the `offset` is the time error against the master clock, `freq-drift` the long-term clock frequency correction, and `slave-port-delay` the measured one-way path delay of the slave port.

An example of a clock synchronized through a boundary clock:

```text
              name: ptp1
          clock-id: D4:01:C3:FF:FE:C1:33:8B
         priority1: 128
         priority2: 200
           i-am-gm: no
       gm-clock-id: D4:01:C3:FF:FE:C1:33:96
      gm-priority1: 128
      gm-priority2: 10
   master-clock-id: D4:01:C3:FF:FE:C1:33:8A
        slave-port: ether2
        freq-drift: 1 ppb
            offset: 2 ns
  slave-port-delay: 72 ns
```

When the clock syncs through a boundary clock, `master-clock-id` is the boundary clock and `gm-clock-id` is still the grandmaster.

## Troubleshoot PTP

Check the PTP instance and its ports in this order:

```ros
/system/ptp/print detail
/system/ptp/port/print detail
/system/ptp/status/print
```

- The instance flags `I` (inactive) and `X` (disabled) show an instance that is not running. `/system/ptp/print detail` shows the reason in the `about` property: `no ports added` when no port in `/system/ptp/port` joins the instance, `ports are not running` when its ports have no link, or `E2E transparent clock is not supported on this device` when a transparent clock instance runs on a device without support.
- On a port, the `X` flag shows a disabled port and the `I` flag an inactive one; the `about` property gives the reason.
- A port that stays in `listening` receives no announce messages from a master: check the cabling, the domain, the transport and the profile.
- Verify that every clock in the chain uses the same profile, domain, transport and delay mode. A mismatch keeps the clocks from synchronizing.
- If PTP runs through a bridge with IGMP snooping or VLANs, see [PTP on VLAN ports](/docs/system-information-and-utilities/precision-time-protocol#ptp-on-vlan-ports) and [PTP with IGMP snooping](/docs/system-information-and-utilities/precision-time-protocol#ptp-with-igmp-snooping).

## Supported devices

| Model | PTP ports | Transparent clock |
| :-- | :-- | :-- |
| CCR2116-12G-4S+ | All ports | No |
| CCR2216-1G-12XS-2XQ | All ports | No |
| CRS312-4C+8XG | All ports | No |
| CRS317-1G-16S+ | All ports | No |
| CRS318-16P-2S+ | Gigabit Ethernet ports only | No |
| CRS318-1Fi-15Fr-2S | 100M Ethernet ports only | No |
| CRS320-8P-8B-4S+RM | Gigabit Ethernet ports only | No |
| CRS326-24G-2S+ | Gigabit Ethernet ports only | No |
| CRS326-24S+2Q+ | SFP+ and QSFP+ interfaces | No |
| CRS326-4C+20G+2Q+ | All ports | No |
| CRS328-24P-4S+ | Gigabit Ethernet ports only | No |
| CRS504-4XQ | All ports | No |
| CRS510-8XS-2XQ | All ports | No |
| CRS518-16XS-2XQ | All ports | No |
| CRS520-4XS-16XQ | All ports | No |
| CRS804-4DDQ | QSFP56-DD ports | Yes |
| CRS812-8DS-2DQ-2DDQ | All ports | Yes |
| RDS2216-2XG-4S+4XS-2XQ | All ports | No |

:::info
Devices not listed in this section do not support Precision Time Protocol.
:::

## Technical details

Profiles preset the parameters whose values you left at `auto`:

| Profile | priority1 | priority2 | domain | transport | delay-mode |
| :-- | :-- | :-- | :-- | :-- | :-- |
| default | 128 | 128 | 0 | ipv4 | e2e |
| 802.1AS | 246 | 248 | 0 | l2-non-forwardable | p2p |
| AES67 | 128 | 128 | 0 | ipv4 | e2e |
| G.8275.1 | 128 | 128 | 24 | l2-non-forwardable | e2e |
| SMPTE 2059 | 128 | 128 | 127 | ipv4 | e2e |

- IPv4 transport multicasts PTP primary messages to 224.0.1.129 and peer delay messages to 224.0.0.107.
- L2-forwardable uses the multicast MAC 01-1B-19-00-00-00, which PTP-unaware bridges forward; L2-non-forwardable uses 01-80-C2-00-00-0E, which compliant bridges cannot forward, so PTP communication stays on the local link.
- Domains separate independent PTP instances on one network; allowed ranges differ per profile (0-127 for most profiles, 24-43 for G.8275.1).

For all parameters, see the [`/system/ptp`](/docs/cli-reference/system/ptp), [`/system/ptp/port`](/docs/cli-reference/system/ptp/port), [`/system/ptp/status`](/docs/cli-reference/system/ptp/status) and [`/system/ptp/monitor`](/docs/cli-reference/system/ptp/monitor) CLI reference pages.
