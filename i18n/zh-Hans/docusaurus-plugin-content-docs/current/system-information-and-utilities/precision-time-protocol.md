---
sidebar_key: "system-information-and-utilities/precision-time-protocol"
sidebar_position: 12
title: "Precision Time Protocol"
description: "RouterOS 上的 Precision Time Protocol（PTP，IEEE 1588-2008）时钟同步：支持的硬件、配置文件（802.1AS、AES67、G.8275.1、SMPTE 2059）、端口、硬件时间戳和同步监控。"
tags:
  - 'ptp'
  - 'precision-time-protocol'
  - 'ieee-1588'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/precision-time-protocol
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

Precision Time Protocol（PTP，IEEE 1588-2008，也称为 PTPv2）用于在本地网络中同步时钟，这在电信、广播、音频制作和工业自动化中十分重要。MikroTik 的实现具有以下特性：

- 两步 Ordinary Clock 和 Boundary Clock；作为 slave 时，RouterOS 无需任何配置即可与一步和两步 master 同步。
- 端到端（E2E）Transparent Clock（RouterOS 7.27 或更高版本），仅限受支持的设备（请参阅[受支持的设备](./precision-time-protocol.md#supported-devices)）。
- 硬件时间戳，可将时钟同步精度提升至纳秒级。
- IPv4 和 Layer 2 组播传输模式。
- 端到端（E2E）和对等（P2P）延迟机制。
- 配置文件：802.1AS（AVB/TSN，依据 IEEE 802.1AS-2020）、AES67（基于 IP 的音频）、G.8275.1（电信频率和相位同步）以及 SMPTE 2059（专业广播）。

:::info
PTP 支持取决于硬件；请参阅[受支持的设备](./precision-time-protocol.md#supported-devices)。未列出的设备完全没有 `/system/ptp` 菜单。任何设备的 MGMT（管理）端口均不支持 PTP；“all ports”指所有数据接口，不包括 MGMT 端口。
:::

## 时钟角色 {#clock-roles}

PTP 网络由以下时钟构成：

- **主时钟（Grandmaster clock，GM）**：PTP 域的时间源。它并不是一类独立的设备：由最佳主时钟算法（BMCA，见下文）选出一个时钟作为主时钟，其他所有时钟都与其同步。
- **普通时钟（Ordinary clock，OC）**：只有一个 PTP 端口的时钟。它要么是主时钟，要么是从时钟。
- **边界时钟（Boundary clock，BC）**：具有多个 PTP 端口的时钟。其中一个端口是朝向主时钟的从端口；其余端口是朝向下游时钟的主端口。边界时钟终止来自其主时钟的同步路径，并朝其从时钟开启一条新的同步路径。
- **透明时钟（Transparent clock，TC）**：不同步自身的时钟。它转发 PTP 报文，并将每个报文在设备内停留的时间（驻留时间，residence time）添加到报文中，以便下游时钟将其扣除（参见[透明时钟](./precision-time-protocol.md#transparent-clock)）。

RouterOS 以两步普通时钟或边界时钟方式运行，并在[支持的设备](./precision-time-protocol.md#supported-devices)中标记的设备上作为 E2E 透明时钟运行。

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

`priority1` 和 `priority2` 与 `domain` 一样，在 [`/system/ptp`](../cli-reference/system/ptp.md) 中设置。域用于分隔共享同一网络的独立 PTP 实例。可以固定端口的角色，而不让 BMCA 决定，详情请参阅[静态端口角色](./precision-time-protocol.md#static-port-roles)。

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

从时钟根据偏移量校正其时钟。`/system/ptp/monitor` 将结果显示为 `offset`，将测得的延迟显示为 `slave-port-delay`（请参阅[监控同步](./precision-time-protocol.md#monitor-synchronization)）。

:::note
该计算假设两个方向的延迟相同。如果两个方向的延迟相差 d，则从时钟的时间会偏差 d/2，PTP 无法发现此误差。
:::

路径上的透明时钟会将其驻留时间添加到 Sync（或 Follow_Up）和 Delay_Req 报文的校正字段中，从时钟会将该时间移除，因此在交换机内部排队所花费的时间不计入路径延迟。

### 一步模式和两步模式 {#one-step-and-two-step}

两步主时钟在单独的 Follow_Up 报文中发送 t1，而一步主时钟将 t1 写入 Sync 报文本身，并且不发送 Follow_Up。RouterOS 采用两步模式发送。作为从时钟，RouterOS 无需任何配置即可与一步和两步主时钟同步。

### 延迟机制：E2E 和 P2P {#delay-mechanisms-e2e-and-p2p}

| 机制 | 报文 | 测量内容 |
| :-- | :-- | :-- |
| E2E（端到端） | `Delay_Req`、`Delay_Resp` | 从时钟测量到其主时钟的整条路径延迟，如上图所示。 |
| P2P（对等） | `Pdelay_Req`、`Pdelay_Resp`、`Pdelay_Resp_Follow_Up` | 每个端口测量自身与直接相连邻居之间链路的延迟，主时钟和从时钟状态下均如此。 |

在 RouterOS 中，802.1AS 配置文件使用 P2P，其他配置文件使用 E2E（`delay-mode=auto`）。G.8275.1 配置文件仅允许 E2E。路径上的每个时钟必须使用相同的机制。

## 配置 PTP {#configure-ptp}

配置分为两步：在 [`/system/ptp`](../cli-reference/system/ptp.md) 中创建 PTP 配置文件，然后在 [`/system/ptp/port`](../cli-reference/system/ptp/port.md) 中分配参与该配置文件的端口。

创建配置文件实例（此示例使用 802.1AS 配置文件）：

```ros
/system/ptp/add name=ptp1 profile=802.1as
```

仅当链路中的所有时钟运行同一配置文件时，PTP 才能同步，因此请使该配置文件（以及随附的域、传输和延迟模式）与主时钟及 PTP 网络中的其余设备相匹配。

| 配置文件 | `profile=` | 用途 |
| :-- | :-- | :-- |
| Default | `default` | 通用 IEEE 1588 同步，适用于不需要行业配置文件的情况。 |
| 802.1AS | `802.1as` | 以太网中时间敏感的音频、视频和控制流量（AVB、TSN）。 |
| AES67 | `aes67` | 基于 IP 的专业音频，包括低延迟现场扩声。 |
| G.8275.1 | `g8275.1` | 电信相位/时间和频率同步，要求路径上的每个节点都是 PTP 时钟（边界时钟或透明时钟），且没有不支持 PTP 的交换机。 |
| SMPTE 2059 | `smpte-2059` | 专业广播中音频和视频设备的同步。 |

选择主时钟和 PTP 网络中其他设备使用的配置文件。各配置文件预设的值列于[技术细节](./precision-time-protocol.md#technical-details)。

保留为 `auto` 的配置文件参数会采用其配置文件定义的值（例如，802.1AS 会设置 `priority1=246`、`priority2=248`，传输模式为第 2 层，并采用 P2P 延迟测量——各配置文件的预设值列在 CLI 参考表中）。

`delay-mode` 用于选择路径延迟的测量方式：`e2e`（从时钟与主时钟之间的端到端请求-响应）或 `p2p`（在相邻端口之间测量的对等延迟）。802.1AS 使用 P2P 延迟测量，其他配置文件使用 E2E。详情请参阅[延迟机制](./precision-time-protocol.md#delay-mechanisms-e2e-and-p2p)。

某些配置文件会限制可设置的值，RouterOS 会拒绝违反该限制的更改：

:::note
使用 `g8275.1` 配置文件时，`priority1` 必须为 `auto`，`domain` 必须为 24-43 或 `auto`，且传输必须为第 2 层模式。

使用 `802.1as` 配置文件时，`delay-mode` 和 `transport` 必须为 `auto`。

所有配置文件均接受 `priority2`。
:::

```ros
[admin@MikroTik] > /system/ptp/print
 Flags: I - inactive, X - disabled
 0   name="ptp1" priority1=auto priority2=auto delay-mode=auto transport=auto profile=802.1as domain=auto
```

然后分配配置文件的端口。此处 sfp28-12 连接至 grandmaster clock，而 sfp28-1 和 sfp28-2 连接至普通时钟（slave）：

```ros
/system/ptp/port/add interface=sfp28-1 ptp=ptp1
/system/ptp/port/add interface=sfp28-2 ptp=ptp1
/system/ptp/port/add interface=sfp28-12 ptp=ptp1
```

[`/system/ptp`](../cli-reference/system/ptp.md) 中的 `ptp-mode` 用于在 ordinary-clock 和 transparent-clock 行为之间选择。可使用 `/system/ptp/port/disable` 和 `/system/ptp/port/enable` 原地禁用和启用端口。已禁用的端口在 `/system/ptp/port/print` 中显示 `X` 标志。

### 端口间隔 {#port-intervals}

端口上 PTP 消息的时序由 [`/system/ptp/port`](../cli-reference/system/ptp/port.md) 中的四个间隔属性设置：[`announce-interval`](../cli-reference/system/ptp/port.md#announce-interval)、[`sync-interval`](../cli-reference/system/ptp/port.md#sync-interval)、[`delay-interval`](../cli-reference/system/ptp/port.md#delay-interval) 和 [`pdelay-interval`](../cli-reference/system/ptp/port.md#pdelay-interval)。每个属性取间隔秒数的 log2 值，范围为 -6（1/64 s，每秒 64 条消息）到 1（2 s），或取 `default`（使用配置文件定义的值）。较短的间隔会发送更多消息，可改善 offset 并降低 jitter，但代价是网络流量增加。

每个配置文件的默认报文速率：

| 配置文件 | announce-interval | sync-interval |
| :-- | :-- | :-- |
| default | 1（每 2 秒一次） | 0（每秒一次） |
| 802.1AS | 0（每秒一次） | -3（每秒 8 次） |
| AES67 | 1（每 2 秒一次） | -3（每秒 8 次） |
| G.8275.1 | -3（每秒 8 次） | -4（每秒 16 次） |
| SMPTE 2059 | 0（每秒一次） | -3（每秒 8 次） |

:::warning
RouterOS 在每个配置文件上都接受 -6 到 1 的完整范围，表中显示各配置文件的默认取值。若某取值不在该配置文件标准允许的范围内，可能导致其他时钟无法同步。
:::

### 静态端口角色 {#static-port-roles}

静态角色使主/从层级保持固定。在时钟层级不得变化的场景中使用，例如工业和汽车网络，以及未实现 BMCA 的 PTP 设备。

| [`role`](../cli-reference/system/ptp/port.md#role) | 行为 |
| :-- | :-- |
| `bmca`（默认） | BMCA 决定该端口是主端口还是从端口。 |
| `master` | 该端口始终为主端口。它发送 Announce、Sync 和 Follow_Up 报文并响应 Delay_Req，即使收到来自更优时钟的 Announce 报文也仍保持为主端口。该端口不使用 BMCA。 |
| `slave` | 该端口始终为从端口。它与链路上的主端口同步，发送 Delay_Req 且不发送 Announce 报文，即使其自身时钟优于主端口时钟。 |

静态角色适用于所有配置文件。使用 `802.1as` 时，静态角色需要 RouterOS 7.27 或更高版本。使用 `802.1as`（P2P 延迟）时，链路两端交换 Pdelay 消息，而不是 Delay_Req 和 Delay_Resp，无论端口角色如何。

在 ether1 上，将 RouterOS 作为 slave 同步到不运行 BMCA 的 grandmaster：

```ros
/system/ptp/add name=ptp1
/system/ptp/port/add ptp=ptp1 interface=ether1 role=slave
```

在 ether2 上，使 RouterOS 作为 master 面向仅接受固定 master 的设备：

```ros
/system/ptp/add name=ptp1
/system/ptp/port/add ptp=ptp1 interface=ether2 role=master
```

:::note
使用静态角色时，BMCA 不会纠正错误的配置。将每条链路的一端配置为 master，另一端配置为 slave。两个相互对接的 `role=master` 端口都会保持 master 状态，两者均无法同步。
:::

静态端口角色即 IEEE 1588-2019 第 17.6 条所述的端口状态外部配置。

### 透明时钟 {#transparent-clock}

:::info
透明时钟需要 RouterOS 7.27 或更高版本。
:::

透明时钟不会将自己的时钟同步到主时钟。它在自己的端口之间转发 PTP 报文，并将每条报文在设备内部停留的时间（驻留时间）添加到报文的 correction 字段，以便下游时钟将其扣除。

```ros
/interface/bridge/add name=bridge1
/interface/bridge/port/add bridge=bridge1 interface=sfp28-1
/interface/bridge/port/add bridge=bridge1 interface=sfp28-2
/system/ptp/add name=tc1 profile=g8275.1 transport=l2-forwardable \
    domain=24 ptp-mode=transparent-clock
/system/ptp/port/add ptp=tc1 interface=sfp28-1
/system/ptp/port/add ptp=tc1 interface=sfp28-2
```

透明时钟的两个 PTP 端口属于同一个网桥。

:::note
在不支持透明时钟的设备上，命令会被接受，但 PTP 实例保持非活动状态。`/system/ptp/print` 会显示该实例带有 `I`（非活动）标志，`about` 属性则显示原因：`E2E transparent clock is not supported on this device`。
:::

### 多个 PTP 域 {#multiple-ptp-domains}

一台设备可以同时运行多个 [`/system/ptp`](../cli-reference/system/ptp.md) 实例，每个实例都有自己的配置文件和域，例如用于服务两个独立的 PTP 网络。

```ros
/system/ptp/add name=telecom profile=g8275.1 domain=24
/system/ptp/add name=media profile=smpte-2059 domain=127
/system/ptp/port/add ptp=telecom interface=sfp28-1
/system/ptp/port/add ptp=telecom interface=sfp28-2
/system/ptp/port/add ptp=media interface=ether1
/system/ptp/port/add ptp=media interface=ether2
```

:::note
一个端口只能属于一个 PTP 实例。将已被某个实例使用的端口添加到第二个实例时，操作会被接受，但第二个实例保持不活动状态（`I` 标志），其 `about` 显示 `overlapping interfaces`。
:::

### 基于 bonding 的 PTP {#ptp-over-bonding}

bonding 接口不能作为 PTP 端口。请改为将 bond 的每个成员端口添加到 [`/system/ptp/port`](../cli-reference/system/ptp/port.md)。

```ros
/interface/bonding/add name=bond1 mode=802.3ad slaves=sfp28-1,sfp28-2
/system/ptp/add name=ptp1 profile=g8275.1
/system/ptp/port/add ptp=ptp1 interface=sfp28-1
/system/ptp/port/add ptp=ptp1 interface=sfp28-2
```

当成员链路断开时，PTP 会在几秒内继续使用另一个成员端口，并在第一条链路恢复后返回该端口。

:::note
在 `mode=active-backup` 下，PTP 仅使用 bond 的活动成员，因此只有当 bond 切换其活动成员时，PTP 才会移动到另一个端口。
:::

### VLAN 端口上的 PTP {#ptp-on-vlan-ports}

当 PTP 端口同时属于边界时钟设备上的 VLAN 时，对于每个包含 PTP 端口的条目，必须在[网桥 VLAN 表](../bridging-and-switching/user-guides/bridge-vlan-table.md)中将网桥接口添加为未标记端口。继续以 sfp28-1 位于 VLAN 10、sfp28-2 位于 VLAN 20 的示例说明：

```ros
/interface/bridge/add name=bridge1
/interface/bridge/port/add bridge=bridge1 interface=sfp28-1 pvid=10
/interface/bridge/port/add bridge=bridge1 interface=sfp28-2 pvid=20
/interface/bridge/vlan/add bridge=bridge1 vlan-ids=10 \
    untagged=bridge1,sfp28-1
/interface/bridge/vlan/add bridge=bridge1 vlan-ids=20 \
    untagged=bridge1,sfp28-2
```

这一点是必要的，因为网桥接口充当面向 CPU 的网桥端口。因此，必须将其与 PTP 端口一同加入 VLAN 表，以便能够从物理端口正确接收数据包，并通过网桥转发到 CPU。

如果 PTP 改为通过 trunk 端口以带标签方式到达，请在 [`/system/ptp/port`](../cli-reference/system/ptp/port.md) 中使用 `vlan-id` 直接在 PTP 端口上设置标签。

:::note
这适用于 IPv4 和可二层转发（01-1B-19-00-00-00）传输模式。唯一的例外是不可二层转发（01-80-C2-00-00-0E）模式，此时网桥不必加入网桥 VLAN 表。

要查看每个配置文件默认（auto）传输模式的值，请参阅 CLI 参考中 [`transport`](../cli-reference/system/ptp.md) 的说明。
:::

### PTP 与 IGMP snooping {#ptp-with-igmp-snooping}

在启用了 IGMP snooping 且包含 PTP 端口的网桥上，RouterOS 会自动为 PTP 流量创建组播数据库（MDB）条目。PTP 直接与交换端口协同工作，无法获知端口的 VLAN，因此在 VLAN-aware 网桥配置中，请在每个 PTP 端口上设置 `vlan-id`，以告知 RouterOS 该 PTP 流量所属的 VLAN。沿用上方的示例：

```ros
/system/ptp/port/set [find interface=sfp28-1] vlan-id=10
/system/ptp/port/set [find interface=sfp28-2] vlan-id=20
```

## 监控同步 {#monitor-synchronization}

先检查端口是否已启动并正常运行：

```ros
/system/ptp/status/print
```

`state`、`delay` 和 `as-capable` 列显示端口在同步稳定之前卡在哪个状态。

端口状态：

| 状态 | 含义 |
| :-- | :-- |
| `listening` | 端口等待 announce 报文以确定其角色。添加配置后约 8 s 内可见。 |
| `pre-master` | 端口即将成为 master，短暂出现。 |
| `master` | 端口向与其连接的时钟发送时间。 |
| `master (gm)` | 与 `master` 相同，且本设备为 grandmaster。 |
| `slave` | 端口同步到 master。`delay` 列显示测得的路径延迟，例如 `delay=225 ns`。 |
| `disabled` | 端口无链路。 |

禁用的端口或非活动实例的端口不会出现在 `/system/ptp/status/print` 中。

`as-capable` 列显示 `yes`，表示此端口与链路另一端的时钟可以相互运行 IEEE 802.1AS，且端口仅在为 `yes` 时传输时间。`neigh-freq-drift` 列显示链路另一端时钟相对于此时钟的测量频率差，单位为 ppb。

使用 `802.1as` 时，在链的中间时钟上：

```text
0  interface=sfp28-1 state="slave" delay=0 ns port-nr=1 as-capable=yes
   neigh-freq-drift=9326 ppb

1  interface=sfp28-2 state="master" delay=1 ns port-nr=2 as-capable=yes
   neigh-freq-drift=4499 ppb
```

然后使用 [`/system/ptp/monitor`](../cli-reference/system/ptp/monitor.md) 监控配置文件实例（通过编号或名称）：

```ros
/system/ptp/monitor ptp1
```

同步时钟的示例：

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

需关注的值：`i-am-gm`/`gm-clock-id` 指明谁是 grandmaster，`offset` 是与主时钟的时间误差，`freq-drift` 是长期时钟频率校正值，`slave-port-delay` 是测得的从端口单向路径延迟。

通过边界时钟同步的时钟示例：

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

当时钟通过边界时钟同步时，`master-clock-id` 为边界时钟，`gm-clock-id` 仍为主时钟。

## PTP 故障排查 {#troubleshoot-ptp}

按以下顺序检查 PTP 实例及其端口：

```ros
/system/ptp/print detail
/system/ptp/port/print detail
/system/ptp/status/print
```

- 实例标志 `I`（未激活）和 `X`（已禁用）表示实例未运行。`/system/ptp/print detail` 会在 `about` 属性中显示原因：`/system/ptp/port` 中没有端口加入该实例时显示 `no ports added`，其端口无链路时显示 `ports are not running`，在不支持透明时钟的设备上运行透明时钟实例时显示 `E2E transparent clock is not supported on this device`。
- 在端口上，`X` 标志表示端口已禁用，`I` 标志表示端口未激活；`about` 属性给出原因。
- 一直处于 `listening` 状态的端口收不到来自主时钟的 announce 消息：请检查线缆、域、传输方式和配置文件。
- 确认链中的每个时钟使用相同的配置文件、域、传输方式和延迟模式。不匹配会导致时钟无法同步。
- 如果 PTP 通过启用了 IGMP snooping 或 VLAN 的网桥运行，请参阅 [VLAN 端口上的 PTP](./precision-time-protocol.md#ptp-on-vlan-ports) 和 [启用 IGMP snooping 的 PTP](./precision-time-protocol.md#ptp-with-igmp-snooping)。

## 支持的设备 {#supported-devices}

| 产品型号 | PTP 端口 | 透明时钟 |
| :-- | :-- | :-- |
| CCR2116-12G-4S+ | 所有端口 | 否 |
| CCR2216-1G-12XS-2XQ | 所有端口 | 否 |
| CRS312-4C+8XG | 所有端口 | 否 |
| CRS317-1G-16S+ | 所有端口 | 否 |
| CRS318-16P-2S+ | 仅千兆以太网端口 | 否 |
| CRS318-1Fi-15Fr-2S | 仅 100M 以太网端口 | 否 |
| CRS320-8P-8B-4S+RM | 仅千兆以太网端口 | 否 |
| CRS326-24G-2S+ | 仅千兆以太网端口 | 否 |
| CRS326-24S+2Q+ | SFP+ 和 QSFP+ 接口 | 否 |
| CRS326-4C+20G+2Q+ | 所有端口 | 否 |
| CRS328-24P-4S+ | 仅千兆以太网端口 | 否 |
| CRS504-4XQ | 所有端口 | 否 |
| CRS510-8XS-2XQ | 所有端口 | 否 |
| CRS518-16XS-2XQ | 所有端口 | 否 |
| CRS520-4XS-16XQ | 所有端口 | 否 |
| CRS804-4DDQ | QSFP56-DD 端口 | 是 |
| CRS812-8DS-2DQ-2DDQ | 所有端口 | 是 |
| RDS2216-2XG-4S+4XS-2XQ | 所有端口 | 否 |

:::info
本节未列出的设备不支持 Precision Time Protocol。
:::

## 技术细节 {#technical-details}

配置文件会预设那些值保留为 `auto` 的参数：

| Profile | priority1 | priority2 | domain | transport | delay-mode |
| :-- | :-- | :-- | :-- | :-- | :-- |
| default | 128 | 128 | 0 | ipv4 | e2e |
| 802.1AS | 246 | 248 | 0 | l2-non-forwardable | p2p |
| AES67 | 128 | 128 | 0 | ipv4 | e2e |
| G.8275.1 | 128 | 128 | 24 | l2-non-forwardable | e2e |
| SMPTE 2059 | 128 | 128 | 127 | ipv4 | e2e |

- IPv4 传输将 PTP 主消息组播到 224.0.1.129，将对等延迟消息组播到 224.0.0.107。
- L2-forwardable 使用组播 MAC 01-1B-19-00-00-00，不支持 PTP 的网桥会转发该地址；L2-non-forwardable 使用 01-80-C2-00-00-0E，符合标准的网桥无法转发该地址，因此 PTP 通信保持在本地链路上。
- 域用于分隔同一网络上相互独立的 PTP 实例；不同配置文件允许的范围不同（大多数配置文件为 0-127，G.8275.1 为 24-43）。

有关所有参数，请参阅 [`/system/ptp`](../cli-reference/system/ptp.md)、[`/system/ptp/port`](../cli-reference/system/ptp/port.md)、[`/system/ptp/status`](../cli-reference/system/ptp/status.md) 和 [`/system/ptp/monitor`](../cli-reference/system/ptp/monitor.md) CLI 参考页面。
