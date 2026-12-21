---
sidebar_key: "bridging-and-switching/switch-chip-features"
sidebar_position: 7
title: "交换芯片功能"
description: "本页介绍 MikroTik RouterOS 的交换芯片功能，详述各型号所支持的 Port Switching 和 Mirroring 等功能，以及带宽控制和 VLAN 配置方面的限制。"
tags:
  - 'switch-chip'
  - 'port-mirroring'
  - 'vlan'
source: https://manual.mikrotik.com/docs/bridging-and-switching/switch-chip-features
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:45:29.777Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "交换芯片功能"
---

MikroTik 设备使用多种类型的交换芯片，每种类型具有不同的功能集。本页介绍不含 Marvell Prestera 交换芯片的设备所使用的交换芯片。

:::info
Cloud Router Switch（CRS）系列设备采用高级交换芯片，支持多种功能。对于配备 Marvell Prestera 交换芯片的设备（例如 CRS3xx），请参阅 [Marvell Prestera 交换芯片功能](./marvell-prestera-switch-chip-features.md)。CRS1xx 和 CRS2xx 系列设备的交换芯片，请参阅 [CRS1xx/CRS2xx 系列交换机](./user-guides/crs1xx-2xx-series-switches-examples.md)。
:::

| 交换芯片 | 端口交换 | 端口镜像 | TX 限制¹ | RX 限制¹ | 主机表 | VLAN 表² | 规则表 |
| :-- | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| 88E6393X | ✓ | ✓ | ✓ | ✓ | 最多 16K | 最多 4K | 最多 256 条规则 |
| 88E6191X, 88E6190 | ✓ | ✓ | ✓ | ✓ | 最多 16K | 最多 4K | ✗ |
| MT7621, MT7531, RTL8367 | ✓ | ✓ | ✓ | ✓ | 最多 2K | 最多 4K | ✗ |
| EN7523 | ✓ | ✓ | ✓ | ✓ | 最多 1K | 最多 4K | ✗ |
| QCA8337, Atheros8327 | ✓ | ✓ | ✓ | ✓ | 最多 2K | 最多 4K | 最多 92 条规则 |
| Atheros8316 | ✓ | ✓ | ✓ | ✗ | 最多 2K | 最多 4K | 最多 32 条规则 |
| Atheros8227 | ✓ | ✓ | ✓ | ✗ | 最多 1K | 最多 4K | ✗ |
| Atheros7240 | ✓ | ✓ | ✓ | ✗ | 最多 2K | 16 | ✗ |
| ICPlus175D | ✓ | ✓ | ✗ | ✗ | 最多 2K | ✗ | ✗ |
| IPQ-PPE | ✓ | ✗ | ✗ | ✗ | 最多 2K | ✗ | ✗ |
| PIPE 98PX1012 | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| QCA8386 | ✓ | ✓ | ✗ | ✗ | 最多 2K | 在网桥中² | 最多 96 条规则 |

1. 在 RTL8367、88E6393X、88E6191X、88E6190、MT7621、MT7531 和 EN7523 交换芯片上，通过 `/interface/ethernet/switch/port` 中的 [`egress-rate`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#egress-rate) 和 [`ingress-rate`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#ingress-rate) 属性设置 TX 和 RX 速率限制。在 QCA8337、Atheros8327、Atheros8316、Atheros8227 和 Atheros7240 交换芯片上，通过 `/interface/ethernet` 中的 `bandwidth` 属性设置，请参阅[以太网](../wired-connections/ethernet.md)。
2. 在 88E6393X、88E6191X、88E6190、MT7621、MT7531、EN7523、RTL8367 和 QCA8386 交换芯片上，VLAN 表通过 `/interface/bridge` 中的[带硬件卸载的网桥 VLAN 过滤](../bridging-and-switching.md#bridge-vlan-filtering)进行配置。其他带 VLAN 表的交换芯片使用 `/interface/ethernet/switch/vlan`，请参阅 [VLAN 表](./switch-chip-features.md#vlan-table)。

| RouterBoard | 交换芯片说明 |
| :-- | :-- |
| **MA53UG+HbeH (hAP be³ Media)** | QCA8386 (ether2-ether5) |
| **C52iG-5HaxD2HaxD-TC (hAP ax²), C53UiG+5HPaxD2HPaxD (hAP ax³), Chateau ax series** | IPQ-PPE (ether1-ether5) |
| **cAPGi-5HaxD2HaxD (cAP ax)** | IPQ-PPE (ether1-ether2) |
| **L009 series** | 88E6190 (ether2-ether8, sfp1) |
| **RB5009 series** | 88E6393X (ether1-ether8, sfp-sfpplus1) |
| **CCR2004-16G-2S+** | 88E6191X (ether1-ether8); 88E6191X (ether9-ether16); |
| **RB4011iGS+** | RTL8367 (ether1-ether5); RTL8367 (ether6-ether10); |
| **RB1100AHx4** | RTL8367 (ether1-ether5); RTL8367 (ether6-ether10); RTL8367 (ether11-ether13) |
| **L41G-2axD (hAP ax lite)** | MT7531 (ether1-ether4) |
| **RB750Gr3 (hEX), RB760iGS (hEX S)** | MT7621 (ether1-ether5) |
| **E50UG (hEX Refresh)** | EN7523 (ether2-ether5) |
| **RBM33G** | MT7621 (ether1-ether3) |
| **RB3011 series** | QCA8337 (ether1-ether5); QCA8337 (ether6-ether10) |
| **RB OmniTik ac series** | QCA8337 (ether1-ether5) |
| **RBwsAP-5Hac2nD (wsAP ac lite)** | Atheros8227 (ether1-ether3) |
| **RB941-2nD (hAP lite)** | Atheros8227 (ether1-ether4) |
| **RB951Ui-2nD (hAP); RB952Ui-5ac2nD (hAP ac lite); RB750r2 (hEX lite); RB750UPr2 (hEX PoE lite); RB750P-PBr2 (PowerBox); RB750P r2; RBOmniTikU-5HnDr2 (OmniTIK 5); RBOmniTikUPA-5HnDr2 (OmniTIK 5 PoE)** | Atheros8227 (ether1-ether5) |
| **RB750Gr2 (hEX); RB962UiGS-5HacT2HnT (hAP ac); RB960PGS (hEX PoE); RB960PGS-PB (PowerBox Pro)** | QCA8337 (ether1-ether5) |
| **RB953GS** | Atheros8327 (ether1-ether3+sfp1) |
| **RB850Gx2** | Atheros8327 (ether1-ether5)，ether1 可选 |
| **RB2011 series** | Atheros8327 (ether1-ether5+sfp1); Atheros8227 (ether6-ether10) |
| **RB750GL; RB751G-2HnD; RB951G-2HnD; RBD52G-5HacD2HnD (hAP ac²), RBD53iG-5HacD2HnD (hAP ac³), RBD53GR-5HacD2HnD&R11e-LTE6 (hAP ac³ LTE6 kit), RBD53G-5HacD2HnD-TC&EG12-EA (Chateau LTE12)** | Atheros8327 (ether1-ether5) |
| **RBcAPGi-5acD2nD (cAP ac), RBwAPGR-5HacD2HnD (wAP R ac and wAP ac LTE series), RBwAPG-5HacD2HnD (wAP ac), RBD25G-5HPacQD2HPnD (Audience), RBD25GR-5HPacQD2HPnD&R11e-LTE6 (Audience LTE6 kit),** | Atheros8327 (ether1-ether2) |
| **RBD22UGS-5HPacD2HnD (mANTBox 52 15s)** | Atheros8327 (ether1-sfp1) |
| **RB1100AH** | Atheros8327 (ether1-ether5); Atheros8327 (ether6-ether10) |
| **RB1100AHx2** | Atheros8327 (ether1-ether5); Atheros8327 (ether6-ether10) |
| **CCR1009-8G-1S-1S+; CCR1009-8G-1S** | Atheros8327 (ether1-ether4) |
| **RB493G** | Atheros8316 (ether1+ether6-ether9); Atheros8316 (ether2-ether5) |
| **RB435G** | Atheros8316 (ether1-ether3)，ether1 可选 |
| **RB450G** | Atheros8316 (ether1-ether5)，ether1 可选 |
| **RB450Gx4** | Atheros8327 (ether1-ether5) |
| **RB433GL** | Atheros8327 (ether1-ether3) |
| **RB750G** | Atheros8316 (ether1-ether5) |
| **RB1200** | Atheros8316 (ether1-ether5) |
| **RB1100** | Atheros8316 (ether1-ether5); Atheros8316 (ether6-ether10) |
| **DISC Lite5** | Atheros8227 (ether1) |
| **RBmAP2nD** | Atheros8227 (ether1-ether2) |
| **RBmAP2n** | Atheros7240 (ether1-ether2) |
| **RB750** | Atheros7240 (ether2-ether5) |
| **RB750UP** | Atheros7240 (ether2-ether5) |
| **RB751U-2HnD** | Atheros7240 (ether2-ether5) |
| **RB951-2n** | Atheros7240 (ether2-ether5) |
| **RB951Ui-2HnD** | Atheros8227 (ether1-ether5) |
| **RB433 series** | ICPlus175D (ether2-ether3)；旧型号使用 ICPlus175C |
| **RB450** | ICPlus175D (ether2-ether5)；旧型号使用 ICPlus175C |
| **RB493 series** | ICPlus178C (ether2-ether9) |
| **RB816** | ICPlus178C (ether1-ether16) |

交换机配置位于 `/interface/ethernet/switch` 菜单中。该菜单列出设备的所有交换芯片，并包含端口、规则、VLAN、主机和端口隔离的子菜单：

```ros
[admin@MikroTik] > /interface/ethernet/switch/print 
Flags: I - invalid 
 #   NAME         TYPE             MIRROR-SOURCE       MIRROR-TARGET       SWITCH-ALL-PORTS
 0   switch1      Atheros-8327     none                none               
 1   switch2      Atheros-8227     none                none               
```

可用设置取决于交换芯片类型。所有属性均在 CLI 参考中有说明：[`/interface/ethernet/switch`](../cli-reference/interface/ethernet/switch.md)、[`port`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port)、[`vlan`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/vlan)、[`host`](../cli-reference/interface/ethernet/switch/host.md)、[`rule`](../cli-reference/interface/ethernet/switch/rule.md) 和 [`port-isolation`](../cli-reference/interface/ethernet/switch/port-isolation.md)。

## 功能 {#features}

### 端口交换 {#port-switching}

:::warning
端口交换需使用启用了硬件卸载的网桥进行配置。设置方法请参阅 [网桥硬件卸载](../bridging-and-switching.md#bridge-hardware-offloading)。
:::

#### 切换所有端口 {#switch-all-ports}

在 RB450G、RB435G 和 RB850Gx2 设备上，可以通过 `/interface/ethernet/switch` 中的 [`switch-all-ports`](../cli-reference/interface/ethernet/switch.md#switch-all-ports) 属性将 ether1 从交换组中移除或添加到交换组。默认情况下，ether1 属于交换组。移除后，ether1 作为独立的以太网端口工作：在桥接和路由模式下可向其他端口提供更高的吞吐量，但无法进行交换。

![WinBox switch window with the switch-all-ports setting](/img/913fb84cea71ea81.webp)

### 端口镜像 {#port-mirroring}

端口镜像使交换机能够复制进出某个端口（[`mirror-source`](../cli-reference/interface/ethernet/switch.md#mirror-source)）的所有流量，并将副本从另一个端口（[`mirror-target`](../cli-reference/interface/ethernet/switch.md#mirror-target)）发送出去。可用它来设置接收特定端口全部流量的“监听”设备。`mirror-source` 和 `mirror-target` 端口必须属于同一交换芯片；`/interface/ethernet` 菜单会显示各端口属于哪个交换机。设置 `mirror-target=cpu` 可将镜像数据包发送到交换芯片的 CPU 端口。端口镜像独立于交换组工作。

镜像数据包的其他来源是 [switch rules](./switch-chip-features.md#rule-table) 和 [static host entries](./switch-chip-features.md#host-table) 的 `mirror` 操作：两者都会将匹配数据包的副本发送到 `mirror-target`。在 88E6393X 交换芯片上，规则可以使用 [`mirror-ports`](../cli-reference/interface/ethernet/switch/rule.md#mirror-ports) 将副本发送到多个端口。

88E6393X、88E6191X 和 88E6190 交换芯片按端口进行镜像：在源端口上设置 [`mirror-ingress`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#mirror-ingress) 和 [`mirror-egress`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#mirror-egress)，并在 `/interface/ethernet/switch/port` 中使用 `mirror-ingress-target`、在 `/interface/ethernet/switch` 中使用 `mirror-egress-target` 选择目标。

将 ether2 的入站和出站流量镜像到 ether3：

```ros
/interface/ethernet/switch
set switch1 mirror-source=ether2 mirror-target=ether3
```

:::danger
在具有两个或更多交换芯片的设备上，如果两个交换芯片的 `mirror-source` 以太网端口位于同一网桥中，请勿在两个交换芯片上都设置 `mirror-target=cpu`。这会形成环路，可能导致设备无法访问。
:::

### 端口设置 {#port-settings}

在 `/interface/ethernet/switch/vlan` 中带有 [VLAN 表](./switch-chip-features.md#vlan-table) 的交换芯片上，`/interface/ethernet/switch/port` 菜单包含每个端口的 VLAN 交换和过滤设置。查看本页顶部的交换芯片表，确认设备是否具有 VLAN 表。

- [`vlan-mode`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#vlan-mode) 选择入站流量如何对照 VLAN 表进行检查：`disabled`、`fallback`、`check` 或 `secure`。
- [`vlan-header`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#vlan-header) 选择出站流量的 VLAN 标签如何处理：`leave-as-is` 用于 hybrid 端口，`always-strip` 用于 access 端口，`add-if-missing` 用于 trunk 端口。
- [`default-vlan-id`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#default-vlan-id) 设置添加到未标记入站流量的 VLAN ID。

:::danger
入站流量是**进入**端口的流量，即**入站端口**。出站流量是**离开**端口的流量，即**出站端口**。要正确设置 VLAN 过滤，请区分二者：某些属性仅适用于入站流量，另一些仅适用于出站流量。
:::

:::warning
在 **QCA8337** 和 **Atheros8327** 交换芯片上，使用默认的 `vlan-header=leave-as-is`。交换芯片根据 `default-vlan-id` 属性判断哪些端口是 access 端口。仅在 access 端口和 hybrid 端口上使用 `default-vlan-id`，以指定其未打标签的入口流量所属的 VLAN。
:::

### VLAN 表 {#vlan-table}

VLAN 表保存针对具有特定 802.1Q 标签的数据包的转发规则。这些规则的优先级高于通过[网桥硬件卸载](../bridging-and-switching.md#bridge-hardware-offloading)配置的交换组。每个表项将一个 VLAN ID 映射到一组一个或多个端口，带有该 VLAN 标签的数据包只能通过这些端口离开交换芯片。每个交换端口的 [`vlan-mode`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/port#vlan-mode) 属性控制交换芯片如何应用该表。

基于 VLAN ID 的转发使用在主机表中动态学习或手动添加的 MAC 地址。QCA8337 和 Atheros8327 交换芯片还支持独立 VLAN 学习（IVL），即按 VLAN ID 学习 MAC 地址，因此同一个 MAC 地址可用于多个 VLAN。通过 [`independent-learning`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/vlan#independent-learning) 为每个表项选择 IVL 或共享 VLAN 学习。

不带 VLAN 标签的数据包会按带有该端口 `default-vlan-id` 的 VLAN 标签来处理。当 `vlan-mode=check` 或 `vlan-mode=secure` 时，添加一条 VLAN ID 与 `default-vlan-id` 相同的 VLAN 表条目，以便转发不带 VLAN 标签的数据包。

[`/interface/ethernet/switch/vlan`](/docs/bridging-and-switching/docs/cli-reference/interface/ethernet/switch/vlan) 菜单描述了各条目的属性。

:::warning
配备 **MT7621**、**MT7531**、**EN7523**、**RTL8367**、**88E6393X**、**88E6191X** 和 **88E6190** 交换芯片的设备支持[硬件卸载的 VLAN 过滤](../bridging-and-switching.md#bridge-vlan-filtering)。这些设备上不提供 `/interface/ethernet/switch` 菜单中与 VLAN 相关的配置。
:::

#### VLAN 转发 {#vlan-forwarding}

将 `vlan-mode`、`vlan-header` 和 VLAN 表结合使用，可配置 VLAN 标记、去标记和过滤。每种组合会产生不同结果。下表显示对于每种 `vlan-mode`，当入端口收到特定流量时，出端口会发送什么。

Legend:

- **L** - `vlan-header` 设置为 `leave-as-is`
- **S** - `vlan-header` 设置为 `always-strip`
- **A** - `vlan-header` 设置为 `add-if-missing`
- **U** - 发送不带标签的流量
- **T** - 发送带标签的流量，标签在入端口上已存在
- **TA** - 发送带标签的流量，标签在入端口上添加
- **DI** - 由于 `vlan-mode` 中选择的模式，流量在入端口被丢弃
- **DE** - 由于在 VLAN 表中未找到出端口，流量在出端口被丢弃
- **VID match** - 入端口流量的 VLAN 标签中的 VLAN ID 存在于 VLAN 表中
- **Port match** - 对于该 VLAN ID，入端口存在于 VLAN 表中

|  |  |  |  |  |  |  |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| *VLAN Mode = disabled* | 出口端口不在 VLAN 表中 |  |  | 出口端口在 VLAN 表中 |  |  |
|  | L | S | A | L | S | A |
| 不带标签流量 | U | U | TA | U | U | TA |
| 带标签流量；VID 不匹配 | T | U | T |  |  |  |
| 带标签流量；VID 匹配；端口不匹配 | T | U | T | T | U | T |
| 带标签流量；VID 匹配；端口匹配 | T | U | T | T | U | T |

|  |  |  |  |  |  |  |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| *VLAN Mode = fallback* | 出口端口不在 VLAN 表中 |  |  | 出口端口在 VLAN 表中 |  |  |
|  | L | S | A | L | S | A |
| 不带标签流量 | U | U | TA | U | U | TA |
| 带标签流量；VID 不匹配 | T | U | T |  |  |  |
| 带标签流量；VID 匹配；端口不匹配 | DE | DE | DE | T | U | T |
| 带标签流量；VID 匹配；端口匹配 | DE | DE | DE | T | U | T |

|  |  |  |  |  |  |  |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| *VLAN Mode = check* | 出口端口不在 VLAN 表中 |  |  | 出口端口在 VLAN 表中 |  |  |
|  | L | S | A | L | S | A |
| 不带标签流量 |  |  |  |  |  |  |
| 带标签流量；VID 不匹配 | DI | DI | DI |  |  |  |
| 带标签流量；VID 匹配；端口不匹配 | DE | DE | DE | T | U | T |
| 带标签流量；VID 匹配；端口匹配 | DE | DE | DE | T | U | T |

|  |  |  |  |  |  |  |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| *VLAN Mode = secure* | 出口端口不在 VLAN 表中 |  |  | 出口端口在 VLAN 表中 |  |  |
|  | L | S | A | L | S | A |
| 不带标签流量 |  |  |  |  |  |  |
| 带标签流量；VID 不匹配 | DI | DI | DI |  |  |  |
| 带标签流量；VID 匹配；端口不匹配 | DI | DI | DI | DI | DI | DI |
| 带标签流量；VID 匹配；端口匹配 | DE | DE | DE | T | U | T |

:::warning
上述表格适用于高级配置，并用于复核您对每个 VLAN 相关属性如何影响数据包的理解。
:::

### 主机表 {#host-table}

主机表是交换芯片内部 MAC 地址到端口的映射。其中保存动态条目和静态条目。

交换芯片自行添加动态条目。这称为学习：当交换芯片在某个端口上收到数据包时，它会将该数据包的源 MAC 地址和该端口添加到主机表中。当带有该目标 MAC 地址的数据包到达时，交换芯片便知道应将其转发到哪个端口。如果目标 MAC 地址不在主机表中（未知单播流量），交换芯片会将数据包转发到组内的所有端口。动态条目约 5 分钟后超时。学习仅在属于交换组的端口上生效，因此在设置端口交换之前不会产生动态条目。

静态条目会接管具有相同 MAC 地址的动态条目。由于端口交换是通过硬件卸载网桥配置的，因此在一个表（网桥主机表或交换主机表）中创建的静态条目会在另一个表中显示为动态条目。交换主机表（`/interface/ethernet/switch/host`）中的静态条目还可以对匹配的帧执行复制、重定向、丢弃或镜像操作，请参阅 [`/interface/ethernet/switch/host`](../cli-reference/interface/ethernet/switch/host.md)。

:::warning
每个交换芯片可存储的 MAC 地址数量有限，请参阅本页顶部交换芯片表中的主机表大小。不同交换芯片处理主机表已满的方式不同，且无法配置该行为：

- QCA8337 和 Atheros8327 会移除较旧的条目，以便为较新的 MAC 地址腾出空间。
- Atheros8316、Atheros8227、Atheros7240、ICPlus175D 和 RTL8367 会忽略新的 MAC 地址，并且仅在条目超时后才将其移除。
- MT7621、MT7531 和 EN7523 结合了这两种方式：它们会续期有限数量的条目，其余条目则保留至超时。
:::

:::warning
在 Atheros8316、Atheros8227 和 Atheros7240 交换芯片上，只要交换机组的至少一个硬件卸载网桥端口处于活动状态，交换机 CPU 端口就始终参与主机学习。此时交换机 CPU 端口会从没有硬件卸载的接口学习 MAC 地址。当一个网桥同时包含启用和未启用硬件卸载的端口时，这可能导致数据包丢失。即使主机位于不同的逻辑网络中，只要交换机组的同一个 MAC 地址被使用两次，也可能发生数据包丢失。仅当所有网桥端口都能使用硬件卸载时才启用它；如果有一个或多个网桥端口无法使用，则应在所有交换机端口上禁用硬件卸载。
:::

:::note
当启用硬件卸载的网桥设置了 `forward-reserved-addresses=no`，且 `protocol-mode` 设置为 `stp` 或 `rstp` 时，**QCA8337** 和 **Atheros8327** 交换芯片会自动将保留组播 MAC 地址（01:80:C2:00:00:0x）添加到主机表。兼容 802.1Q 的网桥不会转发这些地址，而它们对于 R/STP 正常工作至关重要。由于主机表空间有限，交换机仅为 VLAN 1 添加这些 MAC 地址。
:::

:::info
为确保发往这些目标 MAC 地址的数据包得到正确处理：

- 将交换机端口设置为默认 VLAN 1（`default-vlan-id=auto` 或 `default-vlan-id=1`）。
- 如果在 VLAN 表中配置了 VLAN 1，它必须使用独立 VLAN 学习（`independent-learning=yes`）。
:::

### 规则表 {#rule-table}

规则表基于 L2、L3 和 L4 协议头的字段，以线速过滤、转发和标记数据包。`/interface/ethernet/switch/rule` 菜单保存一个有序的规则列表，类似 `/ip/firewall/filter`：交换机对每个数据包依次检查规则，直到有一条匹配。如果多条规则都可能匹配，则只有第一条生效。没有动作参数的规则接受该数据包。

每条规则都有条件和动作：

- 条件匹配入端口、MAC 地址、MAC 协议、VLAN ID 和优先级、IPv4 或 IPv6 地址、IP 协议、端口、DSCP 以及 IPv6 流标签和流量类别。
- 动作将数据包复制到 CPU（`copy-to-cpu`）、重定向到 CPU（`redirect-to-cpu`）、镜像（`mirror`）、发送到其他端口或丢弃（`new-dst-ports`）、更改其 VLAN ID 或优先级（`new-vlan-id`、`new-vlan-priority`），或限制其速率（`rate`）。

某些条件和动作仅在特定交换芯片上可用。[`/interface/ethernet/switch/rule`](../cli-reference/interface/ethernet/switch/rule.md) 菜单列出了所有属性以及支持该属性的交换芯片。

:::warning
IPv4 和 IPv6 专用条件不能在同一规则中使用。
:::

:::warning
规则表完全在交换芯片中处理，因此规则数量有限。根据规则使用的条件（MAC 层、IP 层、IPv6、L4 层），生效规则数量在 Atheros8316 交换芯片上为 8 到 32，在 Atheros8327 和 QCA8337 交换芯片上为 8 到 92，在 88E6393X 交换芯片上为 42 到 256。更改规则集后，运行 `/interface/ethernet/switch/rule/print` 并检查列表末尾没有无效规则。无效规则未能容纳到交换芯片中。
:::

### 端口隔离 {#port-isolation}

端口隔离将网络划分为多个部分，例如确保某些设备无法访问其他设备。它通过 `/interface/ethernet/switch/port-isolation` 中的 [`forwarding-override`](../cli-reference/interface/ethernet/switch/port-isolation.md#forwarding-override) 属性限制端口可转发到的交换端口。多个端口用逗号分隔。端口隔离仅在同一交换芯片的端口之间生效，并且所有交换芯片均支持。

:::info
(R/M)STP 仅在私有 VLAN 设置中正常工作。它在多个隔离的交换组中无法正常工作，因为交换组可能接收不到 BPDU，从而无法检测网络环路。
:::

:::warning
`forwarding-override` 属性仅影响入口流量。未设置 `forwarding-override` 的交换机端口可将数据包发送到所有交换机端口。
:::

:::warning
带有 VLAN 表的交换芯片（**QCA8337**、**Atheros8327**、**Atheros8316**、**Atheros8227** 和 **Atheros7240**）在交换机端口上启用 VLAN 查找（`vlan-mode` 设置为 `fallback`、`check` 或 `secure`）时，可以覆盖端口隔离配置。若还要隔离同一 VLAN 内的端口，请添加带有 `new-dst-ports` 属性的交换机规则。不支持交换机规则的设备无法规避此限制。
:::

#### Private VLAN

在某些设置中，所有流量必须发往上行端口，而其他所有端口彼此隔离。这称为 **private VLAN** 配置。**switch** 将所有以太网帧直接转发到上行端口，**router** 则过滤不需要的数据包并限制交换机端口后方设备之间的访问。

![Private VLAN: a switch forwards the traffic of each isolated port to the uplink port, which connects to a router](/img/ae49133a966da305.webp)

首先，将所需端口全部切换为：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add interface=sfp1 bridge=bridge1 hw=yes
add interface=ether1 bridge=bridge1 hw=yes
add interface=ether2 bridge=bridge1 hw=yes
add interface=ether3 bridge=bridge1 hw=yes
```

:::warning
默认情况下，网桥接口的 `protocol-mode` 设置为 `rstp`。在某些设备上，这会禁用硬件卸载，因为其交换芯片不支持该功能。支持的功能请参阅 [网桥硬件卸载](../bridging-and-switching.md#bridge-hardware-offloading)。
:::

然后覆盖每个必须隔离的交换机端口的出端口（除上联端口外的所有端口）：

```ros
/interface/ethernet/switch/port-isolation
set ether1 forwarding-override=sfp1
set ether2 forwarding-override=sfp1
set ether3 forwarding-override=sfp1
```

:::warning
交换芯片可以有多个上联端口。要使用它们，请在 `forwarding-override` 中列出接口，并用逗号分隔。
:::

`forwarding-override` 可以引用接口列表，而不必逐个列出交换机端口。所有已命名接口列表中的端口会与显式列出的端口合并，合并后的集合显示在只读属性 `current-forwarding-override` 中。接口列表只会添加端口，无法从解析后的集合中排除某个端口。

#### 隔离的交换机分组 {#isolated-switch-groups}

在某些设置中，一组设备必须与其他组隔离，例如在一个交换机上运行多个网络。使用端口隔离时，交换机端口只能通过一组交换机端口进行通信。在本示例中，**ether1-ether3** 上的设备只能与 **ether1-ether3** 上的设备通信，**ether4-ether5** 上的设备只能与 **ether4-ether5** 上的设备通信。**ether1-ether3** 无法与 **ether4-ether5** 通信。

:::warning
端口隔离仅在属于同一交换机的端口之间可用。
:::

![Isolated switch groups: ports of group A and ports of group B on one switch cannot reach each other](/img/af23c24ae48bc2f6.webp)

首先，切换所有端口：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 hw=yes
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether3 hw=yes
add bridge=bridge1 interface=ether4 hw=yes
add bridge=bridge1 interface=ether5 hw=yes
```

:::warning
默认情况下，网桥接口的 `protocol-mode` 设置为 `rstp`。在某些设备上，这会禁用硬件卸载，因为其交换芯片不支持该功能。支持的功能请参阅[网桥硬件卸载](../bridging-and-switching.md#bridge-hardware-offloading)。
:::

然后，在每个端口上将 `forwarding-override` 设置为该端口所属隔离交换组中的其他端口（不包含该端口本身）。为 **A** 设备创建隔离交换组：

```ros
/interface/ethernet/switch/port-isolation
set ether1 forwarding-override=ether2,ether3
set ether2 forwarding-override=ether1,ether3
set ether3 forwarding-override=ether1,ether2
```

为 **B** 设备创建隔离交换组：

```ros
/interface/ethernet/switch/port-isolation
set ether4 forwarding-override=ether5
set ether5 forwarding-override=ether4
```

### CPU 流控 {#cpu-flow-control}

每个交换芯片都有一个称为 **switchX-cpu** 的特殊端口，即交换芯片的 CPU 端口。该端口将流量从交换芯片转发到 CPU，是管理流量和路由功能所必需的。默认情况下，交换芯片会确保 CPU 端口不发生拥塞：当链路容量超出时，会发送暂停帧。此功能称为 **CPU 流控**。如果没有它，对路由或管理至关重要的数据包可能会被丢弃。

在配备 QCA8337、Atheros8227、Atheros8327、Atheros7240、Atheros8316、88E6191X 和 88E6393X 交换芯片的设备上，可以使用 [`cpu-flow-control`](../cli-reference/interface/ethernet/switch.md#cpu-flow-control) 属性禁用 CPU 流控。其他交换芯片始终使用该功能。要禁用 CPU 流控：

```ros
/interface/ethernet/switch/set switch1 cpu-flow-control=no
```

在支持硬件 QoS 的交换芯片上，发往 CPU 的流量在交换芯片内部也会获得优先处理：高优先级控制数据包（例如 BPDU）会由 CPU 高优先级队列先于常规流量得到处理，因此发往 CPU 的数据包风暴不会阻塞它们。详情请参阅 [发往 CPU 的 QoS](./quality-of-service.md#to-cpu-qos)。

### 统计信息 {#statistics}

部分交换芯片会报告统计数据。使用这些数据查看交换芯片向 CPU 发送了多少数据包，并监控 CPU 流量控制。交换芯片统计信息示例：

```ros
[admin@MikroTik] > /interface/ethernet/switch/print stats

                      name:      switch1
            driver-rx-byte:  221 369 701
          driver-rx-packet:    1 802 975
            driver-tx-byte:   42 621 969
          driver-tx-packet:      310 485
                  rx-bytes:  414 588 529
                 rx-packet:    2 851 236
              rx-too-short:            0
               rx-too-long:            0
              rx-broadcast:    1 040 309
                  rx-pause:            0
              rx-multicast:      486 321
              rx-fcs-error:            0
            rx-align-error:            0
               rx-fragment:            0
                rx-control:            0
             rx-unknown-op:            0
           rx-length-error:            0
             rx-code-error:            0
          rx-carrier-error:            0
                 rx-jabber:            0
                   rx-drop:            0
                  tx-bytes:   44 071 621
                 tx-packet:      312 597
              tx-too-short:            0
               tx-too-long:        8 397
              tx-broadcast:        2 518
                  tx-pause:        2 112
              tx-multicast:        7 142
    tx-excessive-collision:            0
     tx-multiple-collision:            0
       tx-single-collision:            0
     tx-excessive-deferred:            0
               tx-deferred:            0
         tx-late-collision:            0
        tx-total-collision:            0
                   tx-drop:            0
                 tx-jabber:            0
              tx-fcs-error:            0
                tx-control:        2 112
               tx-fragment:            0
                  tx-rx-64:        6 646
              tx-rx-65-127:    1 509 891
             tx-rx-128-255:    1 458 299
             tx-rx-256-511:      178 975
            tx-rx-512-1023:          953
           tx-rx-1024-1518:          672
            tx-rx-1519-max:            0
```

在某些设备上，多个 CPU 核心通过独立的数据通道连接到交换芯片。这些设备会报告数据包在 CPU 端口与交换芯片之间由哪条数据通道传输：每个计数器为每条数据通道提供一行，第一行对应第一条数据通道，第二行对应第二条数据通道，依此类推。CPU 与交换芯片之间有多条数据通道的设备上的交换芯片统计信息示例：

```ros
[admin@MikroTik] > /interface/ethernet/switch/print stats
                  name:      switch1
        driver-rx-byte:  226 411 248
                                   0
      driver-rx-packet:    1 854 971
                                   0
        driver-tx-byte:   45 988 067
                                   0
      driver-tx-packet:      345 282
                                   0
              rx-bytes:  233 636 763
                                   0
             rx-packet:    1 855 018
                                   0
          rx-too-short:            0
                                   0
           rx-too-long:            0
                                   0
              rx-pause:            0
                                   0
          rx-fcs-error:            0
                                   0
           rx-overflow:            0
                                   0
              tx-bytes:   47 433 203
                                   0
             tx-packet:      345 282
                                   0
    tx-total-collision:            0
                                   0
```

## 设置示例 {#setup-examples}

:::info
使用 `vlan-mode=secure` 时，将所有需要的接口添加到 VLAN 表中。若要使同一设备上的路由功能通过启用了 `vlan-mode=secure` 的端口正常工作，请将 switchX-cpu 接口添加到 VLAN 表，以允许从这些端口访问 CPU。示例请参阅[管理访问配置](./switch-chip-features.md#management-access-configuration)。
:::

:::note
交换芯片与 CPU 可以在交换-路由设置中协同工作，此时设备同时充当交换机和路由器。配置示例请参阅[VLAN 间路由](./switch-chip-features.md#inter-vlan-routing)。
:::

:::warning
允许从某个端口访问 CPU，即意味着该端口可以访问路由器或交换机本身，而这并不总是需要的。当允许从特定 VLAN ID 和端口访问 CPU 时，请使用仅允许特定服务的防火墙过滤规则来保护设备。
:::

:::warning
采用 **MT7621**、**MT7531**、**EN7523**、**RTL8367**、**88E6393X**、**88E6191X** 和 **88E6190** 交换芯片的设备支持[硬件卸载 VLAN 过滤](../bridging-and-switching.md#bridge-vlan-filtering)。这些设备上不提供 `/interface/ethernet/switch` 菜单中的 VLAN 相关配置。
:::

:::warning
要使交换机规则的 VLAN 相关条件和动作在 **88E6393X** 交换芯片上生效，请在网桥接口上启用 `vlan-filtering`，并确保端口已启用硬件卸载。否则，这些参数不会生效。
:::

### VLAN 示例 1（干道端口和接入端口） {#vlan-example-1-trunk-and-access-ports}

带 Atheros 交换芯片的设备可用于 802.1Q trunking。**QCA8337**、**Atheros8316**、**Atheros8327**、**Atheros8227** 和 **Atheros7240** 交换芯片支持该功能。在本示例中，**ether3**、**ether4** 和 **ether5** 为 access 端口，**ether2** 为 trunk 端口。各 access 端口的 VLAN ID 为：ether3 - 200，ether4 - 300，ether5 - 400。

![Trunk and access ports: ether2 carries VLANs 200, 300 and 400 tagged, ether3, ether4 and ether5 carry one VLAN each untagged](/img/d235e6fd5caac3d6.webp)

将所需端口一起切换：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether3 hw=yes
add bridge=bridge1 interface=ether4 hw=yes
add bridge=bridge1 interface=ether5 hw=yes
```

:::warning
默认情况下，网桥接口的 `protocol-mode` 设置为 `rstp`。在某些设备上，这会禁用硬件卸载，因为其交换芯片不支持该功能。支持的功能请参阅 [Bridge hardware offloading](../bridging-and-switching.md#bridge-hardware-offloading)。
:::

添加 VLAN 表项，以允许带有特定 VLAN ID 的帧在端口之间传输：

```ros
/interface/ethernet/switch/vlan
add ports=ether2,ether3 switch=switch1 vlan-id=200
add ports=ether2,ether4 switch=switch1 vlan-id=300
add ports=ether2,ether5 switch=switch1 vlan-id=400
```

在每个端口上设置 `vlan-mode` 和 `vlan-header`，并在每个 access 端口上设置 `default-vlan-id`：

```ros
/interface/ethernet/switch/port
set ether2 vlan-mode=secure vlan-header=add-if-missing
set ether3 vlan-mode=secure vlan-header=always-strip default-vlan-id=200
set ether4 vlan-mode=secure vlan-header=always-strip default-vlan-id=300
set ether5 vlan-mode=secure vlan-header=always-strip default-vlan-id=400
```

- 在交换机上，`vlan-mode=secure` 使交换机严格使用 VLAN 表。
- 在接入端口上，`vlan-header=always-strip` 会从离开交换机芯片的帧中移除 VLAN 头。
- 在 trunk 端口上，`vlan-header=add-if-missing` 会为未打标签的帧添加 VLAN 头。
- `default-vlan-id` 选择添加到接入端口未打标签入站流量的 VLAN ID。

:::warning
在 **QCA8337** 和 **Atheros8327** 交换机芯片上，使用默认的 `vlan-header=leave-as-is`。交换机芯片根据 `default-vlan-id` 属性确定哪些端口是接入端口。仅在接入端口和混合端口上使用 `default-vlan-id`，以选择其未打标签入站流量的 VLAN。
:::

### VLAN 示例 2（trunk 端口和混合端口） {#vlan-example-2-trunk-and-hybrid-ports}

混合端口同时转发带标签和未打标签的流量。只有部分千兆交换机芯片支持此配置（**QCA8337**、**Atheros8327**）。

![Trunk and hybrid ports: ether2 carries VLANs 200, 300 and 400 tagged, ether3, ether4 and ether5 carry one VLAN untagged and the others tagged](/img/238fa201dac1535f.webp)

将所需端口一起切换：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether3 hw=yes
add bridge=bridge1 interface=ether4 hw=yes
add bridge=bridge1 interface=ether5 hw=yes
```

:::warning
默认情况下，网桥接口的 `protocol-mode` 设置为 `rstp`。在某些设备上，这会禁用硬件卸载，因为其交换芯片不支持该功能。支持的功能请参阅 [网桥硬件卸载](../bridging-and-switching.md#bridge-hardware-offloading)。
:::

添加 VLAN 表项，以允许带有特定 VLAN ID 的帧在端口之间传输：

```ros
/interface/ethernet/switch/vlan
add ports=ether2,ether3,ether4,ether5 switch=switch1 vlan-id=200
add ports=ether2,ether3,ether4,ether5 switch=switch1 vlan-id=300
add ports=ether2,ether3,ether4,ether5 switch=switch1 vlan-id=400
```

在所有端口上设置 `vlan-mode`，并在 hybrid 端口上设置 `default-vlan-id`：

```ros
/interface/ethernet/switch/port
set ether2 vlan-mode=secure vlan-header=leave-as-is
set ether3 vlan-mode=secure vlan-header=leave-as-is default-vlan-id=200
set ether4 vlan-mode=secure vlan-header=leave-as-is default-vlan-id=300
set ether5 vlan-mode=secure vlan-header=leave-as-is default-vlan-id=400
```

- `vlan-mode=secure` 使交换机严格使用 VLAN 表。
- `default-vlan-id` 选择端口上未标记入站流量所属的 VLAN。
- 使用 `vlan-mode=secure` 时，QCA8337 和 Atheros8327 交换芯片会忽略交换机端口的 `vlan-header` 选项。VLAN 表项处理所有出站标记和去除标记，所有端口的行为与 `vlan-header=leave-as-is` 相同：带标记进入的帧带标记发出，只有属于 `default-vlan-id` VLAN 的帧不带标记发出。

### 管理访问配置 {#management-access-configuration}

以下示例展示了几种访问设备本身的方法。每种方法都需要已切换的端口。切换端口：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add interface=ether1 bridge=bridge1 hw=yes
add interface=ether2 bridge=bridge1 hw=yes
```

:::warning
默认情况下，网桥接口的 `protocol-mode` 设置为 `rstp`。在某些设备上，这会禁用硬件卸载，因为其交换芯片不支持该功能。支持的功能请参阅[网桥硬件卸载](../bridging-and-switching.md#bridge-hardware-offloading)。
:::

在这些示例中，**ether1** 是 trunk 端口，**ether2** 是 access 端口：

```ros
/interface/ethernet/switch/port
set ether1 vlan-header=add-if-missing
set ether2 default-vlan-id=100 vlan-header=always-strip
/interface/ethernet/switch/vlan
add ports=ether1,ether2,switch1-cpu switch=switch1 vlan-id=100
```

#### Tagged

要使设备只能从特定 VLAN 访问，请在网桥接口上创建 VLAN 接口并为其添加 IP 地址：

```ros
/interface/vlan
add name=MGMT vlan-id=99 interface=bridge1
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

Specify the interfaces from which the device can be accessed:

```ros
/interface/ethernet/switch/vlan
add ports=ether1,switch1-cpu switch=switch1 vlan-id=99
```

:::warning
仅向此 VLAN 表条目添加 trunk 端口。无法通过 access 端口对 CPU 进行带标签访问，因为 access 端口会用其 `default-vlan-id` 为所有入站流量打上标签。
:::

配置 VLAN 表后，启用 `vlan-mode=secure` 以限制对 CPU 的访问：

```ros
/interface/ethernet/switch/port
set ether1 vlan-header=add-if-missing vlan-mode=secure
set ether2 default-vlan-id=100 vlan-header=always-strip vlan-mode=secure
set switch1-cpu vlan-header=leave-as-is vlan-mode=secure
```

#### Untagged

要使设备可从 access 端口访问，请创建 VLAN ID 与 `default-vlan-id` 相同的 VLAN 接口（例如 VLAN 100），并为其添加 IP 地址：

```ros
/interface/vlan
add name=VLAN100 vlan-id=100 interface=bridge1
/ip/address
add address=192.168.100.1/24 interface=VLAN100
```

指定可访问 CPU 的 access（untagged）端口：

```ros
/interface/ethernet/switch/vlan
add ports=ether1,ether2,switch1-cpu switch=switch1 vlan-id=100
```

:::danger
access（untagged）端口通常与 trunk（tagged）端口一起使用。若要通过 untagged 方式访问 CPU，必须同时指定 access 端口和 trunk 端口，这也会让 trunk 端口获得访问 CPU 的权限。这并不总是所需的，除 VLAN filtering 外，可能还需要配置防火墙。
:::

配置好 VLAN 表后，启用 `vlan-mode=secure` 以限制对 CPU 的访问：

```ros
/interface/ethernet/switch/port
set ether1 vlan-header=add-if-missing vlan-mode=secure
set ether2 default-vlan-id=100 vlan-header=always-strip vlan-mode=secure
set switch1-cpu vlan-header=leave-as-is vlan-mode=secure
```

:::warning
在配备 **Atheros7240** switch chip 的设备上，要为管理端口设置 untagged 流量，请在 CPU 端口上设置 `vlan-header=add-if-missing`。
:::

#### 从带标签端口使用未标记流量 {#untagged-from-tagged-port}

也可以通过来自 Trunk（带标签）端口的未标记流量访问设备。为此，请为网桥接口添加 IP 地址：

```ros
/ip/address
add address=10.0.0.1/24 interface=bridge1
```

指定可访问 CPU 的端口。使用交换机 CPU 端口和 Trunk 端口在 `default-vlan-id` 中设置的 VLAN ID。默认值为 0 或 1。

```ros
/interface/ethernet/switch/vlan
add ports=ether1,switch1-cpu switch=switch1 vlan-id=1
```

配置 VLAN 表后，启用 `vlan-mode=secure` 以限制对 CPU 的访问：

```ros
/interface/ethernet/switch/port
set ether1 default-vlan-id=1 vlan-header=add-if-missing vlan-mode=secure
set switch1-cpu default-vlan-id=1 vlan-header=leave-as-is \
    vlan-mode=secure
```

:::warning
在配备 **Atheros8316** 和 **Atheros7240** 交换芯片的设备上，无法进行此配置。在配备 **QCA8337** 和 **Atheros8327** 交换芯片的设备上，任何其他 `default-vlan-id` 均可使用，只要交换机 CPU 端口和 Trunk 端口上的值相同。在配备 **Atheros8227** 交换芯片的设备上，仅 `default-vlan-id=0` 可用，并且 Trunk 端口必须使用 `vlan-header=leave-as-is`。
:::

### VLAN 间路由 {#inter-vlan-routing}

许多 MikroTik 设备内置交换芯片，正确配置后可大幅提升吞吐量。带交换芯片的设备可以同时充当路由器和交换机，因此单台设备即可替代网络中的多台设备。

![Switch-router: one device switches ports and routes between VLAN 10 and VLAN 20](/img/b6d5d8808c9eda44.webp)

为使该配置生效，将所有所需端口加入同一个网桥：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether3 hw=yes
```

为每个 VLAN ID 创建 VLAN 接口，并为其添加 IP 地址：

```ros
/interface/vlan
add interface=bridge1 name=VLAN10 vlan-id=10
add interface=bridge1 name=VLAN20 vlan-id=20
/ip/address
add address=192.168.10.1/24 interface=VLAN10
add address=192.168.20.1/24 interface=VLAN20
```

为每个 VLAN 配置 DHCP Server：

```ros
/ip/pool
add name=POOL10 ranges=192.168.10.100-192.168.10.200
add name=POOL20 ranges=192.168.20.100-192.168.20.200
/ip/dhcp-server
add address-pool=POOL10 disabled=no interface=VLAN10 name=DHCP10
add address-pool=POOL20 disabled=no interface=VLAN20 name=DHCP20
/ip/dhcp-server/network
add address=192.168.10.0/24 dns-server=8.8.8.8 gateway=192.168.10.1
add address=192.168.20.0/24 dns-server=8.8.8.8 gateway=192.168.20.1
```

在设备上启用 NAT：

```ros
/ip/firewall/nat
add action=masquerade chain=srcnat out-interface=ether1
```

将每个端口添加到 VLAN 表中，并允许这些端口访问 CPU，以使 DHCP 和路由正常工作：

```ros
/interface/ethernet/switch/vlan
add independent-learning=yes ports=ether2,switch1-cpu switch=switch1 \
    vlan-id=10
add independent-learning=yes ports=ether3,switch1-cpu switch=switch1 \
    vlan-id=20
```

将每个端口设为 access 端口，并在每个端口和 switch1-cpu 端口上启用 secure VLAN 模式：

```ros
/interface/ethernet/switch/port
set ether2 default-vlan-id=10 vlan-header=always-strip vlan-mode=secure
set ether3 default-vlan-id=20 vlan-header=always-strip vlan-mode=secure
set switch1-cpu vlan-mode=secure
```

:::warning
在 **QCA8337** 和 **Atheros8327** 交换芯片上，使用默认的 `vlan-header=leave-as-is`。交换芯片根据 `default-vlan-id` 属性确定哪些端口是 access 端口。仅可在 access 端口和 hybrid 端口上使用 `default-vlan-id`，用于选择其未标记入口流量所属的 VLAN。
:::

一旦 VLAN 接口配置了 IP 地址，设备便会在 VLAN 之间进行路由。如果设备有交换规则表，可以在硬件中限制 VLAN 之间的路由，同时 DHCP Server 和其他路由器服务仍可正常工作。使用以下规则后，VLAN 将作为相互隔离的端口组工作：

```ros
/interface/ethernet/switch/rule
add dst-address=192.168.20.0/24 new-dst-ports="" ports=ether2 \
    switch=switch1
add dst-address=192.168.10.0/24 new-dst-ports="" ports=ether3 \
    switch=switch1
```

## 另请参阅 {#see-also}

- [基础 VLAN 交换](./user-guides/basic-vlan-switching.md)
- [Bridge hardware offloading](../bridging-and-switching.md#bridge-hardware-offloading)
- [Spanning Tree Protocol](./user-guides/spanning-tree-protocol.md)
- [DHCP snooping and DHCP option 82](../bridging-and-switching.md#dhcp-snooping-and-dhcp-option-82)
- [RouterOS 中的 MTU](../hardware/mtu-in-routeros.md)
- [Layer 2 misconfiguration](./user-guides/layer2-misconfiguration.md)
