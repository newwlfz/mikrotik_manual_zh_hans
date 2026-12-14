---
title: "Switch Chip Features"
description: 'This page introduces MikroTik RouterOS switch chip features, detailing supported functionalities like Port Switching and Mirroring across various models, along with limitations in bandwidth controls and VLAN configurations.'
tags:
  - 'switch-chip'
  - 'port-mirroring'
  - 'vlan'
source: https://manual.mikrotik.com/docs/7.25/bridging-and-switching/switch-chip-features
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T15:33:58.663Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

---

RouterBOARD 设备上有多种类型的交换芯片，它们支持的功能各不相同。

:::info
Cloud Router Switch（CRS）系列设备内置高性能交换芯片，支持多种功能。对于搭载 Marvell Prestera 交换芯片的 MikroTik 设备（例如 CRS3xx），请参阅 [Marvell Prestera 交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features) 手册。有关 CRS1xx/CRS2xx 系列设备交换芯片功能的详细信息，请参阅 [CRS1xx/CRS2xx 系列交换机](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples) 手册。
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
| PIPE 98PX1012, QCA8386 | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |

1. 对于 RTL8367、88E6393X、88E6191X、88E6190、MT7621、MT7531 和 EN7523，可通过 `/interface/ethernet/switch/port` 菜单中的 `egress-rate` 和 `ingress-rate` 属性更改 Tx/Rx 速率限制。对于 QCA8337、Atheros8327、Atheros8316、Atheros8227 和 Atheros7240，可通过 `/interface/ethernet` 菜单中的 `bandwidth` 属性更改 Tx/Rx 速率限制。详情请参阅 [Ethernet 手册](/docs/wired-connections/ethernet)。
2. 对于 88E6393X、88E6191X、88E6190、MT7621、MT7531、EN7523、RTL8367 交换芯片，可使用 `/interface/bridge` 菜单通过 [bridge HW vlan-filtering](/docs/bridging-and-switching/switch-chip-features#bridge-vlan-filtering) 配置 VLAN 表。对于支持 VLAN 表的其他交换机，请参阅 [VLAN 表](/docs/bridging-and-switching/switch-chip-features#vlan-table)，并使用 `/interface/ethernet/switch/vlan` 菜单配置 VLAN 表。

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

命令行配置位于 switch 菜单下。该菜单包含系统中所有交换芯片的列表，以及若干子菜单。

```ros
[admin@MikroTik] > /interface/ethernet/switch/print 
Flags: I - invalid 
 #   NAME         TYPE             MIRROR-SOURCE       MIRROR-TARGET       SWITCH-ALL-PORTS
 0   switch1      Atheros-8327     none                none               
 1   switch2      Atheros-8227     none                none               
```

根据交换芯片类型的不同，可用的配置功能也有所不同。

## 功能 {#features}

---

### 端口交换 {#port-switching}

要在非 CRS 系列设备上配置端口交换，请参阅[网桥硬件加速](/docs/bridging-and-switching/switch-chip-features#bridge-hardware-offloading)页面。

:::warning
RouterOS v6.41 及更高版本中的端口交换通过网桥配置完成。在 RouterOS v6.41 之前，端口交换通过 master-port 属性完成。
:::

#### 全端口交换功能 {#switch-all-ports-feature}

RB450G/RB435G/RB850Gx2 设备的 ether1 端口具有一项功能，可将其从默认交换机组中移除或重新添加。此设置位于 `/interface/ethernet/switch` 菜单中。默认情况下，ether1 端口会包含在交换机组中。

![Switch 4](/img/913fb84cea71ea81.webp)

| 属性 | 说明 |
| :-- | :-- |
| **switch-all-ports**（no*\| yes*；默认：**yes**） | 仅在 RB450G/RB435G/RB850Gx2 设备上更改 ether1 交换机组。<br/><ul><li><code>yes</code> - ether1 属于交换机的一部分，支持交换机分组以及 Atheros8316/Atheros8327 的所有其他高级功能，包括扩展统计信息（<code><code>/interface/ethernet/print</code> stats</code>）。</li><li><code>no</code> - ether1 不属于交换机，实际上成为一个独立的以太网端口，从而在桥接和路由模式下提高其与其他端口之间的吞吐量，但会移除此端口上的交换功能。</li></ul> |

### 端口镜像 {#port-mirroring}

端口镜像让交换机复制进出某个端口（`mirror-source`）的全部流量，并将这些复制的帧发送到另一个端口（`mirror-target`）。此功能可用于轻松设置一个“tap”设备，该设备接收进出某个特定端口的全部流量。注意，`mirror-source` 和 `mirror-target` 端口必须属于同一台交换机（可在 `/interface/ethernet` 菜单中查看哪个端口属于哪台交换机）。此外，mirror-target 可以具有特殊的 `cpu` 值，这意味着镜像数据包应发送到交换机芯片的 CPU 端口。端口镜像独立于已设置或未设置的交换组。

**子菜单：** `/interface/ethernet/switch`

| 属性 | 说明 |
| :-- | :-- |
| **mirror-source**（*name \| none*；默认值：**none**） | 选择单个镜像源端口。入向和出向流量将被发送到 `mirror-target` 端口。注意，`mirror-target` 端口必须属于同一台交换机（可在 `/interface/ethernet` 菜单中查看哪个端口属于哪台交换机）。 |
| **mirror-target**（*name \| none \| cpu*；默认值：**none**） | 选择单个镜像目标端口。来自 `mirror-source` 和 `mirror` 的镜像数据包（参见规则表和主机表中的该属性）将被发送到选定的端口。 |
| **mirror-egress-target**（*name \| none*；默认值：**none**） | 选择单个镜像出向目标端口，仅在 **88E6393X**、**88E6191X** 和 **88E6190** 交换芯片上可用。来自 `mirror-egress` 的镜像数据包（参见端口菜单中的该属性）将被发送到选定的端口。 |

**子菜单：** `/interface/ethernet/switch/rule`

| 属性 | 说明 |
| :-- | :-- |
| **mirror**（*no \| yes*；默认值：**no**） | 是否将数据包副本发送到 `mirror-target` 端口。 |
| **mirror-ports**（*name*；默认值：） | 选择多个镜像目标端口，仅在 **88E6393X** 交换芯片上可用。ACL 规则中匹配的数据包将被复制并发送到选定的端口。 |

**子菜单：** `/interface/ethernet/switch/host`

| 属性 | 描述 |
| :-- | :-- |
| **mirror**（*no \| yes*；默认值：**no**） | 是否将 MAC 目标地址匹配的帧副本发送到 `mirror-target` 端口（对于 CRS3xx 系列交换机，匹配目标地址或源地址） |

**子菜单：** `/interface/ethernet/switch/port`

| 属性 | 说明 |
| :-- | :-- |
| **mirror-egress** (*no \| yes*；默认值：**no**) | 是否将出方向数据包副本发送到 `mirror-egress-target` 端口，仅在 **88E6393X**、**88E6191X** 和 **88E6190** 交换芯片上可用。 |
| **mirror-ingress** (*no \| yes*；默认值：**no**) | 是否将入方向数据包副本发送到 `mirror-ingress-target` 端口，仅在 **88E6393X**、**88E6191X** 和 **88E6190** 交换芯片上可用。 |
| **mirror-ingress-target** (*name \| none*；默认值：**none**) | 选择单个镜像入方向目标端口，仅在 **88E6393X**、**88E6191X** 和 **88E6190** 交换芯片上可用。来自 `mirror-ingress` 的镜像数据包将发送到所选端口。 |

端口镜像配置示例：

```ros
/interface/ethernet/switch
set switch1 mirror-source=ether2 mirror-target=ether3
```

:::danger
如果将具有至少两个交换芯片的设备的 mirror-source 设置为以太网端口，并且这些 mirror-source 端口位于同一个网桥中，同时两个交换芯片的 mirror-target 都设置为将数据包发送到 CPU，那么这将导致环路，可能使设备无法访问。
:::

### 端口设置 {#port-settings}

该菜单下的属性用于为支持 VLAN Table 的交换芯片配置 VLAN 交换和过滤选项。这些属性仅适用于支持 VLAN Table 的交换芯片。请查阅 [交换芯片功能](/docs/bridging-and-switching/switch-chip-features) 表，以确认设备支持该功能。

:::danger
入向流量指发送 **IN** 某个端口的流量；该端口有时称为 **ingress port**（入端口）。出向流量指从某个端口发送 **OUT** 的流量；该端口有时称为 **egress port**（出端口）。正确区分二者对于正确设置 VLAN 过滤非常重要，因为某些属性仅适用于入向或出向流量。
:::

| 属性 | 描述 |
| :-- | :-- |
| **vlan-mode** (*check \| disabled \| fallback \| secure*；默认：**disabled**) | 更改入方向流量针对 <a href="/docs/bridging-and-switching/switch-chip-features#vlan-table">VLAN 表</a> 的 VLAN 查找机制。<ul><li><code>disabled</code> - 完全禁用入方向流量对 VLAN 表的检查。设置在入方向端口时，不丢弃任何流量。</li><li><code>fallback</code> - 对入方向流量的带标签流量按 VLAN 表进行检查，并转发所有不带标签的流量。如果入方向流量带有标签，且出方向端口未在对应 VLAN ID 的 VLAN 表中找到，则丢弃该流量。如果某个 VLAN ID 未在 VLAN 表中找到，则转发该流量。用于仅在特定端口上允许已知的 VLAN。</li><li><code>check</code> - 对入方向流量的带标签流量按 VLAN 表进行检查，并丢弃所有不带标签的流量。如果入方向流量带有标签，且出方向端口未在对应 VLAN ID 的 VLAN 表中找到，则丢弃该流量。</li><li><code>secure</code> - 对入方向流量的带标签流量按 VLAN 表进行检查，并丢弃所有不带标签的流量。入方向端口和出方向端口都必须在对应 VLAN ID 的 VLAN 表中找到，否则丢弃该流量。</li></ul> |
| **vlan-header** (*add-if-missing \| always-strip \| leave-as-is*；默认：**leave-as-is**) | 设置对端口出方向流量执行的操作。<ul><li><code>add-if-missing</code> - 为出方向流量添加 VLAN 标签，并使用入方向端口的 default-vlan-id。应将该选项用于 trunk 端口。</li><li><code>always-strip</code> - 移除出方向流量上的 VLAN 标签。应将该选项用于接入端口。</li><li><code>leave-as-is</code> - 不添加也不移除出方向流量上的 VLAN 标签。应将该选项用于混合端口。</li></ul> |
| **default-vlan-id** (*auto \| integer: 0..4095*；默认：**auto**) | 为端口上所有不带标签的入方向流量添加指定 VLAN ID 的 VLAN 标签。应将端口的 vlan-header 设置为 `always-strip` 一并使用，从而将该端口配置为接入端口。对于混合端口，default-vlan-id 用于为不带标签的流量添加标签。如果两个端口的 default-vlan-id 相同，则不添加 VLAN 标签，因为交换芯片会认为流量正在接入端口之间转发。 |

:::warning
在 **QCA8337** 和 **Atheros8327** 交换芯片上，应使用默认的 `vlan-header=leave-as-is` 属性。交换芯片将通过 `default-vlan-id` 属性确定哪些端口是接入端口。`default-vlan-id` 仅应在接入/混合端口上使用，以指定未打标签的入站流量分配到哪个 VLAN。
:::

### VLAN 表 {#vlan-table}

VLAN 表为具有特定 802.1Q 标签的数据包指定转发规则。这些规则的优先级高于使用[网桥硬件卸载](/docs/bridging-and-switching/switch-chip-features#bridge-hardware-offloading)功能配置的交换机组。该表包含条目，将特定 VLAN 标签 ID 映射到一个或多个端口组成的组。带有 VLAN 标签的数据包通过对应表条目中设置的一个或多个端口离开交换芯片。带有 VLAN 标签的数据包的具体处理逻辑由 `vlan-mode` 参数控制，该参数可针对每个交换机端口单独更改。

基于 VLAN ID 的转发会考虑主机表中动态学习或手动添加的 MAC 地址。QCA8337 和 Atheros8327 交换芯片还支持独立 VLAN 学习（IVL），即同时基于 MAC 地址和 VLAN ID 进行学习，从而允许同一 MAC 地址在多个 VLAN 中使用。

不带 VLAN 标记的数据包会被视为带有端口 `default-vlan-id` 的 VLAN 标记。如果配置了 `vlan-mode=check` 或 `vlan=mode=secure`，要转发不带 VLAN 标记的数据包，必须根据 `default-vlan-id` 向 VLAN 表添加具有相同 VLAN ID 的条目。

| 属性 | 描述 |
| :-- | :-- |
| **disabled** (*no \| yes*; 默认值：**no**) | 启用或禁用交换机 VLAN 条目。 |
| **independent-learning** (no*\| yes*; 默认值：**yes**) | 使用共享 VLAN 学习（SVL）还是独立 VLAN 学习（IVL）。 |
| **ports** (*name*; 默认值：**none**) | 相应 VLAN 的接口成员列表。该设置接受逗号分隔的值，例如 `ports=ether1,ether2`。 |
| **switch** (*name*; 默认值：**none**) | 相应 VLAN 条目所属的交换机名称。 |
| **vlan-id** (*integer: 0..4095*; 默认值：) | 用于特定交换机端口配置的 VLAN ID。 |

:::warning
搭载 **MT7621**、**MT7531**、**EN7523, RTL8367**、**88E6393X**、**88E6191X**、**88E6190** 交换芯片的设备在 RouterOS v7 中支持 [HW 卸载 vlan-filtering](/docs/bridging-and-switching/switch-chip-features#bridge-vlan-filtering) 功能。VLAN 相关配置在 `/interface/ethernet/switch` 菜单中不可用。
:::

#### VLAN 转发 {#vlan-forwarding}

`vlan-mode` 和 `vlan-header` 以及 VLAN 表均可用于配置 VLAN 的标记、去标记和过滤。可以组合出多种搭配，每种搭配都会得到不同的结果。下表说明在每种 VLAN 模式下，当入口端口收到特定流量时，出口端口将发出哪类流量。

**NOTES:**

- **L** - `vlan-header` 设为 `leave-as-is`
- **S** - `vlan-header` 设为 `always-strip`
- **A** - `vlan-header` 设为 `add-if-missing`
- **U** - 发出不带标签的流量
- **T** - 发出带标签的流量，入口端口上已存在标签
- **TA** - 发出带标签的流量，标签是在入口端口上添加的
- **DI** - 由于在 vlan-mode 中选择的模式，流量在入口端口被丢弃
- **DE** - 由于在 VLAN 表中找不到出口端口，流量在出口端口被丢弃
- **VID match** - 入口流量的 VLAN 标签中的 VLAN ID 存在于 VLAN 表中
- **Port match** - 入口端口存在于 VLAN 表中相应的 VLAN ID 下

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
上方的表格面向更高级的配置，并可用于复查您对各 VLAN 相关属性下数据包处理方式的理解。
:::

### 主机表 {#host-table}

主机表表示交换机芯片内部的 MAC 地址到端口映射。它可以包含两类条目：动态条目和静态条目。动态条目会自动添加。这也称为学习过程：当交换机芯片从某个端口收到数据包时，会将数据包的源 MAC 地址以及接收该数据包的端口添加到主机表中，这样当具有相同目的 MAC 地址的数据包到达时，它便知道应将数据包转发到哪个端口。如果目的 MAC 地址不在主机表中（即所谓的 unknown-unicast 流量），则会将数据包转发到该组内的所有端口。动态条目大约 5 分钟后超时。仅在配置为交换机组成员的端口上启用学习功能，因此如果尚未配置端口交换，就不会看到动态条目。此外，如果已存在相同 MAC 地址的动态条目，您也可以添加静态条目来接管该动态条目。由于端口交换是通过带硬件卸载的网桥配置的，因此在其中一个表（bridge host 或 switch host）上创建的静态条目，会以动态条目的形式出现在另一个表上。在 switch host 表上添加静态条目后，即可使用由以下参数控制的更多功能：

| 属性 | 说明 |
| :-- | :-- |
| **copy-to-cpu** (*no \| yes*; 默认：**no**) | 是否将匹配 MAC 目的地址的帧复制一份发送到交换机 CPU 端口（对于 CRS3xx 系列交换机，则匹配目的地址或源地址） |
| **drop** (*no \| yes*; 默认：**no**) | 是否丢弃在特定端口上收到的、MAC 源地址匹配的帧（对于 CRS3xx 系列交换机，则匹配目的地址或源地址） |
| **mac-address** (*MAC;* 默认：**00:00:00:00:00:00**) | 主机的 MAC 地址 |
| **mirror** (*no \| yes*; 默认：**no**) | 是否将匹配 MAC 目的地址的帧复制一份发送到 `mirror-target` 端口（对于 CRS3xx 系列交换机，则匹配目的地址或源地址） |
| **ports** (*name*; 默认：**none**) | 接口名称；静态 MAC 地址可以映射到多个端口，包括交换机 CPU 端口 |
| **redirect-to-cpu** (*no \| yes*; 默认：**no**) | 是否将匹配 MAC 目的地址的帧重定向到交换机 CPU 端口（对于 CRS3xx 系列交换机，则匹配目的地址或源地址） |
| **share-vlan-learned**(*no \| yes*; 默认：**no**) | 静态主机 MAC 地址查找是使用共享 VLAN 学习（SVL）还是独立 VLAN 学习（IVL）。对于不支持 IVL 或已禁用 IVL（independent-learning=no）的 VLAN 条目，将使用 SVL 模式 |
| **switch** (*name*; 默认：**none**) | 该 MAC 地址将要分配到的交换机的名称 |
| **vlan-id** (*integer: 0..4095*; 默认：) | 静态添加的 MAC 地址条目的 VLAN ID |

:::warning
每块交换机芯片可存储的 MAC 地址数量都是有限的，具体的主机表大小请参阅“简介”中的表格。主机表满后，可采用不同方法来应对：例如，交换机可以删除较旧的条目，为较新的 MAC 地址腾出空间（用于 QCA-8337 和 Atheros-8327 交换机芯片）；另一种选择是直接忽略新的 MAC 地址，仅在超时后删除条目（用于 Atheros8316、Atheros8227、Atheros-7240、ICPlus175D 和 Realtek-RTL8367 交换机芯片）；最后一种选择是结合前两种方法，只允许更新一定数量的条目，并保持其余主机部分不变，直到超时（用于 MediaTek-MT7621、MT7531、EN7523 交换机芯片）。这些方法无法通过配置更改。
:::

:::warning
对于 Atheros8316、Atheros8227 和 Atheros-7240 交换机芯片，只要交换组中至少有一个硬件卸载的网桥端口处于活动状态，switch-cpu 端口就会始终参与主机学习过程。这会导致 switch-cpu 端口从非硬件卸载接口学习 MAC 地址。当同一个网桥同时包含硬件卸载和非硬件卸载接口时，可能会造成数据包丢失。此外，无论主机是否位于不同的逻辑网络，只要在同一交换组中使用重复的 MAC 地址，也可能出现数据包丢失。建议仅在所有网桥端口都能使用硬件卸载时启用硬件卸载；当一个或多个网桥端口无法配置硬件卸载时，应在所有交换机端口上保持禁用。
:::

:::note
当使用 `forward-reserved-addresses=no` 和 `protocol-mode=stp/rstp` 创建硬件卸载网桥时，交换机芯片 **QCA-8337** 和 **Atheros-8327** 会自动将保留组播 MAC 地址（01:80:C2:00:00:0x）添加到主机表。802.1Q 兼容网桥不应转发这些 MAC 地址，它们对于 R/STP 的正确运行至关重要。由于交换机的主机表条目数量有限，这些 MAC 地址只会分配给 VLAN 1。
:::

:::info
为确保带有这些目标 MAC 地址的数据包得到正确处理：

- 交换机端口应设置为默认 VLAN 1（`default-vlan-id=auto` 或 `default-vlan-id=1`）。
- 如果显式配置了 VLAN 1，则必须使用独立 VLAN 学习（`independent-learning=yes`）。
:::

### 规则表 {#rule-table}

规则表是一个非常强大的工具，可基于 L2、L3 和 L4 协议头字段条件，以线速进行数据包过滤、转发和 VLAN 标记。该菜单包含一个有序的规则列表，与 `/ip/firewall/filter` 中的一样，因此会针对每个数据包逐条检查 ACL 规则，直到找到匹配项。如果有多条规则都能匹配，则只会触发第一条规则。不带任何动作参数的规则即为接受该数据包的规则。

每条规则都包含条件部分和动作部分。动作部分由以下参数控制：

| 属性 | 描述 |
| :-- | :-- |
| **copy-to-cpu** (*no \| yes*；默认值：**no**) | 是否将数据包副本发送到交换机 CPU 端口 |
| **mirror** (*no \| yes*；默认值：**no**) | 是否将数据包副本发送到 `mirror-target` 端口 |
| **new-dst-ports** (*name*；默认值：**none**) | 按指定内容更改目的端口，允许多个端口，包括交换机 CPU 端口。设置为空将丢弃该数据包。未使用该参数时，数据包将被接受 |
| **new-vlan-id** (*integer: 0..4095*) | 将 VLAN ID 更改为指定值，若尚不存在 VLAN 标签则添加一个新的 VLAN 标签（该属性仅适用于 **Atheros8316** 和 **88E6393X** 交换机芯片（**注意**：对于 88E6393X 交换机芯片，还需要 vlan-filtering=yes）） |
| **new-vlan-priority** (*integer: 0..7*) | 更改 VLAN 优先级字段（优先级代码点；该属性仅适用于 **Atheros8327**、**QCA8337** 和 **Atheros8316** 交换机芯片） |
| **rate** (*integer: 0..4294967295*) | 为匹配的流量设置入向流量限制（比特/秒），且只能应用于前 32 个规则槽位（该属性仅适用于 **Atheros8327/QCA8337** 交换机芯片） |
| **redirect-to-cpu** (*no \| yes*；默认值：**no**) | 将匹配数据包的目的端口更改为交换机 CPU |

conditions 部分由其余参数控制：

| 属性 | 说明 |
| :-- | :-- |
| **disabled** (*no \| yes*; 默认：**no**) | 启用或禁用交换机规则 |
| **dscp** (*integer: 0..63*) | 匹配数据包的 DSCP 字段 |
| **dst-address** (*IP address/Mask*) | 匹配目的 IP 地址和掩码 |
| **dst-address6** (*IPv6 address/Mask*) | 匹配目的 IPv6 地址和掩码 |
| **dst-mac-address** (*MAC address/Mask*) | 匹配目的 MAC 地址和掩码 |
| **dst-port** (*integer:* *0..65535*) | 匹配目的协议端口号或端口范围 |
| **flow-label** (*integer:* *0..1048575*) | 匹配 IPv6 流标签 |
| **mac-protocol** (*802.2 \| arp \| capsman \| dot1x \| homeplug-av \| ip \| ipv6 \| ipx \| lacp \| lldp \| loop-protect \| macsec \| mpls-multicast \| mpls-unicast \| mvrp \| packing-compr \| packing-simple \| pppoe \| pppoe-discovery \| rarp \| romon \| service-vlan \| vlan \| 或 0..65535 \| 或 0x0000-0xffff*) | 匹配按协议名称或编号指定的特定 MAC 协议（如有 VLAN 标签则跳过） |
| **ports** (*name*) | 接收流量时规则所应用的接口名称，允许多个端口。如果 ports 属性留空，则该规则应用于所有交换机接口 |
| **protocol** (*dccp \| ddp \| egp \| encap \| etherip \| ggp \| gre \| hmp \| icmp \| icmpv6 \| idpr-cmtp \| igmp \| ipencap \| ipip \| ipsec-ah \| ipsec-esp \| ipv6 \| ipv6-frag \| ipv6-nonxt \| ipv6-opts \| ipv6-route \| iso-tp4 \| l2tp \| ospf \| pim \| pup \| rdp \| rspf \| rsvp \| sctp \| st \| tcp \| udp \| udp-lite \| vmtp \| vrrp \| xns-idp \| xtp \| 或 0..255*) | 匹配按协议名称或编号指定的特定 IP 协议 |
| **src-address** (*IP address/Mask*) | 匹配源 IP 地址和掩码 |
| **src-address6** (*IPv6 address/Mask*) | 匹配源 IPv6 地址和掩码 |
| **src-mac-address** (*MAC address/Mask*) | 匹配源 MAC 地址和掩码 |
| **src-port** (*0..65535*) | 匹配源协议端口号或端口范围 |
| **switch** (*switch group*) | 匹配该规则将应用的交换机组 |
| **traffic-class** (*0..255*) | 匹配 IPv6 流量类别 |
| **vlan-id** (*0..4095*) | 匹配 VLAN ID（该属性仅适用于 Atheros8316、Atheros8327、QCA8337、88E6393X 交换机芯片） |
| **vlan-header** (*not-present \| present*) | 匹配 VLAN 头，无论 VLAN 头是否存在（该属性仅适用于 Atheros8316、Atheros8327、QCA8337、88E6393X 交换机芯片。对于 **88E6393X** 交换机芯片，还需要 vlan-filtering=yes） |
| **vlan-priority** (*0..7*) | 匹配 VLAN 优先级（优先级代码点） |

:::warning
同一规则中不能同时包含 IPv4 和 IPv6 特定条件。
:::

:::warning
由于规则表完全在交换机芯片硬件中处理，因此可拥有的规则数量存在限制。根据规则中使用的条件数量（MAC 层、IP 层、IPv6、L4 层），活动规则的数量可能有所不同：Atheros8316 交换机芯片为 8 到 32 条，Atheros8327/QCA8337 交换机芯片为 8 到 92 条，88E6393X 交换机芯片为 42 到 256 条。修改规则集后，始终可以执行 `/interface/ethernet/switch/rule/print`，查看列表末尾没有规则显示为“invalid”，这意味着这些规则未能放入交换机芯片。
:::

### 端口隔离 {#port-isolation}

端口隔离可用于划分（隔离）网络中的特定部分。当需要确保某些设备无法访问其他设备时，该功能会很有用。可以通过隔离交换端口来实现。端口隔离仅在属于同一交换机的端口之间生效。自 RouterOS v6.43 起，所有交换芯片均支持交换端口隔离。

| 属性 | 说明 |
| :-- | :-- |
| **forwarding-override** (*interface*; 默认值：) | 强制将入向流量转发到特定接口。可用逗号分隔以指定多个接口。 |

:::info
(R/M)STP 仅在 PVLAN 配置中正常工作。(R/M)STP 在存在多个隔离交换机组的配置中不能正常工作，因为交换机组可能无法正确接收 BPDU，从而无法检测网络环路。
:::

:::warning
`forwarding-override` 属性仅影响入站流量。未指定 `forwarding-override` 的交换机端口可将数据包发送到所有交换机端口。
:::

:::warning
支持 VLAN 表的交换芯片（**QCA8337**、**Atheros8327**、**Atheros8316**、**Atheros8227** 和 **Atheros7240**）在交换机端口上启用 VLAN 查找时（`vlan-mode` 设置为 `fallback`、`check` 或 `secure`），可以覆盖端口隔离配置。如果同一 VLAN 上的端口之间需要额外的端口隔离，可使用带有 new-dst-ports 属性的交换机规则实现。其他不支持交换机规则的设备无法克服此限制。
:::

#### Private VLAN

在某些场景中，您可能需要将所有流量转发到上行端口，同时使其他所有端口彼此隔离。这种配置称为 **Private VLAN** 配置。**Switch** 会将所有以太网帧直接转发到上行端口，使 **Router** 能够过滤不需要的数据包，并限制位于交换机端口之后的设备之间的访问。

![Port Isolation](/img/ae49133a966da305.webp)

要配置交换机端口隔离，需要切换所有必需的端口：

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
网桥接口的 `protocol-mode` 默认设置为 `rstp`。在某些设备上，此配置可能禁用硬件卸载，因为特定交换机芯片不支持此功能。支持的功能请参阅 [网桥硬件卸载](/docs/bridging-and-switching/switch-chip-features#bridge-hardware-offloading) 章节。
:::

为每个需要隔离的交换机端口覆盖出口端口（不包括上行链路端口）：

```ros
/interface/ethernet/switch/port-isolation
set ether1 forwarding-override=sfp1
set ether2 forwarding-override=sfp1
set ether3 forwarding-override=sfp1
```

:::warning
可为单个交换机芯片设置多个上行链路端口，只需指定多个接口并用逗号分隔即可。
:::

#### 隔离的交换机分组 {#isolated-switch-groups}

在某些场景中，您可能需要将一组设备与其他组隔离。这可以通过交换机端口隔离功能实现。当您有多个网络但希望使用单台交换机时，该功能很有用。借助端口隔离，您可以只允许某些交换机端口通过一组指定的交换机端口进行通信。在本示例中，**ether1-3** 上的设备只能与 **ether1-3** 上的设备通信，而 **ether4-5** 上的设备只能与 **ether4-5** 上的设备通信（**ether1-3** 无法与 **ether4-5** 通信）。

:::warning
端口隔离仅在属于同一交换机的端口之间可用。
:::

![Port Isolation 2](/img/af23c24ae48bc2f6.webp)

要配置隔离的交换机端口组，必须先将所有端口切换为交换机端口：

```ros
/interface/bridge
add name=bridge
/interface/bridge/port
add bridge=bridge1 interface=ether1 hw=yes
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether3 hw=yes
add bridge=bridge1 interface=ether4 hw=yes
add bridge=bridge1 interface=ether5 hw=yes
```

:::warning
默认情况下，网桥接口的 `protocol-mode` 设置为 `rstp`。对于某些设备，由于特定交换芯片不支持此功能，此设置可能会禁用硬件卸载。请参阅 [网桥硬件卸载](/docs/bridging-and-switching/switch-chip-features#bridge-hardware-offloading) 章节，了解支持的功能。
:::

然后，在 `forwarding-override` 属性中指定所有希望位于同一隔离交换机组的端口（应用该属性的端口除外）。例如，要为 **A** 设备创建隔离交换机组：

```ros
/interface/ethernet/switch/port-isolation
set ether1 forwarding-override=ether2,ether3
set ether2 forwarding-override=ether1,ether3
set ether3 forwarding-override=ether1,ether2
```

要为 **B** 设备创建隔离交换机组：

```ros
/interface/ethernet/switch/port-isolation
set ether4 forwarding-override=ether5
set ether5 forwarding-override=ether4
```

### CPU 流控 {#cpu-flow-control}

所有交换芯片都有一个名为 **switchX-cpu** 的特殊端口。这是交换芯片的 CPU 端口，用于将流量从交换芯片转发至 CPU。管理流量和路由功能都需要此类端口。默认情况下，交换芯片会确保该特殊 CPU 端口不发生拥塞，并在流量超过链路容量时发送 Pause 帧，以确保该端口不会过载。此功能称为 **CPU 流控**。如果没有此功能，对路由或管理至关重要的数据包可能会被丢弃。

自 RouterOS v6.43 起，在部分使用以下交换机芯片的设备上可以禁用 CPU 流控功能：QCA8337、Atheros8227、Atheros8327、Atheros7240、Atheros8316、88E6191X 和 88E6393X。其他交换机芯片默认启用此功能，且无法更改。要禁用 CPU 流控，请使用以下命令：

```ros
/interface/ethernet/switch/set switch1 cpu-flow-control=no
```

### 统计信息 {#statistics}

部分交换机芯片支持统计信息上报，这有助于监控内置交换机芯片向 CPU 发送的数据包数量。这些统计信息也可用于监控 CPU 流控。交换机芯片统计信息示例如下：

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

部分设备具有多个 CPU 核心，它们通过独立的数据通道直接连接到内置交换机芯片。此类设备可报告交换机芯片使用哪条数据通道在 CPU 端口之间转发数据包。对于这类设备，每一行都会额外增加一行内容：第一行表示通过第一条数据通道发送的数据，第二行表示通过第二条数据通道发送的数据，依此类推。以下示例展示了 CPU 与内置交换机芯片之间有多条数据通道的设备的交换机芯片统计信息：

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

## 配置示例 {#setup-examples}

---

:::info
使用安全 `vlan-mode` 时，请确保已将所有所需接口添加到 VLAN 表中。若要通过使用安全 `vlan-mode` 的端口在同一设备上正常使用路由功能，需要允许这些端口访问 CPU；可将 switchX-cpu 接口本身添加到 VLAN 表中。示例请参阅 [管理端口](/docs/bridging-and-switching/switch-chip-features#management-access-configuration) 一节。
:::

:::note
可同时使用内置交换芯片和 CPU 创建 Switch-Router 配置，使设备同时充当交换机和路由器。配置示例请参阅 [Switch-Router](/docs/bridging-and-switching/switch-chip-features#inter-vlan-routing) 一节。
:::

:::warning
允许访问 CPU 时，即允许从某个端口访问实际的路由器/交换机。这并不总是符合需求。当允许从特定 VLAN ID 和端口访问 CPU 时，请确保实施适当的防火墙过滤规则以保护设备。使用防火墙过滤规则仅允许访问特定服务。
:::

:::warning
搭载 **MT7621**，**MT7531**，**EN7523, RTL8367**，**88E6393X**，**88E6191X**，**88E6190** 交换芯片的设备在 RouterOS v7 中支持 [硬件卸载的 vlan-filtering](/docs/bridging-and-switching/switch-chip-features#bridge-vlan-filtering)。VLAN 相关配置在 `/interface/ethernet/switch` 菜单中不可用。
:::

:::warning
要使 VLAN 相关匹配器或 VLAN 相关操作参数在 **88E6393X** 交换芯片上生效，需要在网桥接口上启用 vlan-filtering，并确保这些端口已启用硬件卸载；否则，这些参数将不会生效。
:::

### VLAN 示例 1（Trunk 和 Access 端口） {#vlan-example-1-trunk-and-access-ports}

配备 Atheros 交换芯片的 RouterBOARD 设备可用于 802.1Q Trunking。在 RouterOS v6 中，此功能受 **QCA8337, Atheros8316, Atheros8327, Atheros8227** 和 **Atheros7240** 交换芯片支持。在此示例中，**ether3**、**ether4,** 和 **ether5** 接口为 Access 端口，而 **ether2** 为 Trunk 端口。各 Access 端口的 VLAN ID：ether3 - 200、ether4 - 300、ether5 - 400。

![Access Ports](/img/d235e6fd5caac3d6.webp)

将所需端口组合到同一交换机中：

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
By default, the bridge interface is configured with `protocol-mode` set to `rstp`. For some devices, this can disable hardware offloading because specific switch chips do not support this feature. See the [Bridge Hardware Offloading](/docs/bridging-and-switching/switch-chip-features#bridge-hardware-offloading) section with supported features.
:::

Add VLAN table entries to allow frames with specific VLAN IDs between ports:

```ros
/interface/ethernet/switch/vlan
add ports=ether2,ether3 switch=switch1 vlan-id=200
add ports=ether2,ether4 switch=switch1 vlan-id=300
add ports=ether2,ether5 switch=switch1 vlan-id=400
```

Assign `vlan-mode` and `vlan-header` mode for each port and also `default-vlan-id` on ingress for each access port:

```ros
/interface/ethernet/switch/port
set ether2 vlan-mode=secure vlan-header=add-if-missing
set ether3 vlan-mode=secure vlan-header=always-strip default-vlan-id=200
set ether4 vlan-mode=secure vlan-header=always-strip default-vlan-id=300
set ether5 vlan-mode=secure vlan-header=always-strip default-vlan-id=400
```

- Setting `vlan-mode=secure` ensures strict use of the VLAN table.
- Setting `vlan-header=always-strip` for access ports removes the VLAN header from the frame when it leaves the switch chip.
- Setting `vlan-header=add-if-missing` for trunk port adds VLAN header to untagged frames.
- `default-vlan-id` specifies what VLAN ID is added for untagged ingress traffic of the access port.

:::warning
On **QCA8337** and **Atheros8327** switch chips, a default `vlan-header=leave-as-is` property should be used. The switch chip will determine which ports are access ports by using the `default-vlan-id` property. The `default-vlan-id` should only be used on access/hybrid ports to specify which VLAN the untagged ingress traffic is assigned to.
:::

### VLAN Example 2 (Trunk and Hybrid Ports)

VLAN Hybrid ports can forward both tagged and untagged traffic. This configuration is supported only by some Gigabit switch chips (**QCA8337, Atheros8327**).

![Hybrid Ports](/img/238fa201dac1535f.webp)

Switch together the required ports:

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
By default, the bridge interface is configured with `protocol-mode` set to `rstp`. For some devices, this can disable hardware offloading because specific switch chips do not support this feature. See the [Bridge Hardware Offloading](/docs/bridging-and-switching/switch-chip-features#bridge-hardware-offloading) section with supported features.
:::

Add VLAN table entries to allow frames with specific VLAN IDs between ports.

```ros
/interface/ethernet/switch/vlan
add ports=ether2,ether3,ether4,ether5 switch=switch1 vlan-id=200
add ports=ether2,ether3,ether4,ether5 switch=switch1 vlan-id=300
add ports=ether2,ether3,ether4,ether5 switch=switch1 vlan-id=400
```

In the switch port menu set `vlan-mode` on all ports and also `default-vlan-id` on planned hybrid ports:

```ros
/interface/ethernet/switch/port
set ether2 vlan-mode=secure vlan-header=leave-as-is
set ether3 vlan-mode=secure vlan-header=leave-as-is default-vlan-id=200
set ether4 vlan-mode=secure vlan-header=leave-as-is default-vlan-id=300
set ether5 vlan-mode=secure vlan-header=leave-as-is default-vlan-id=400
```

- `vlan-mode=secure` will ensure strict use of the VLAN table.
- `default-vlan-id` will define VLAN for untagged ingress traffic on the port.
- In QCA8337 and Atheros8327 chips when `vlan-mode=secure` is used, it ignores switch port `vlan-header` options. VLAN table entries handle all the egress tagging/untagging and work as `vlan-header=leave-as-is` on all ports. It means what comes in tagged, goes out tagged as well, only `default-vlan-id` frames are untagged at the egress port.

### Management access configuration

In these examples, there will be shown examples for multiple scenarios, but each of these scenarios requires you to have switched ports. Below you can find how to switch multiple ports:

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add interface=ether1 bridge=bridge1 hw=yes
add interface=ether2 bridge=bridge1 hw=yes
```

:::warning
By default, the bridge interface is configured with `protocol-mode` set to `rstp`. For some devices, this can disable hardware offloading because specific switch chips do not support this feature. See the [Bridge Hardware Offloading](/docs/bridging-and-switching/switch-chip-features#bridge-hardware-offloading) section with supported features.
:::

In these examples, it will be assumed that **ether1** is the trunk port and **ether2** is the access port, for configuration as follows:

```ros
/interface/ethernet/switch/port
set ether1 vlan-header=add-if-missing
set ether2 default-vlan-id=100 vlan-header=always-strip
/interface/ethernet/switch/vlan
add ports=ether1,ether2,switch1-cpu switch=switch1 vlan-id=100
```

#### Tagged

To make the device accessible only from a certain VLAN, you need to create a new VLAN interface on the bridge interface and assign an IP address to it:

```ros
/interface/vlan
add name=MGMT vlan-id=99 interface=bridge1
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

Specify from which interfaces it is allowed to access the device:

```ros
/interface/ethernet/switch/vlan
add ports=ether1,switch1-cpu switch=switch1 vlan-id=99
```

:::warning
Only specify trunk ports in this VLAN table entry. It is not possible to allow access to the CPU with tagged traffic through an access port since the access port will tag all ingress traffic with the specified `default-vlan-id` value.
:::

When the VLAN table is configured, you can enable `vlan-mode=secure` to limit access to the CPU:

```ros
/interface/ethernet/switch/port
set ether1 vlan-header=add-if-missing vlan-mode=secure
set ether2 default-vlan-id=100 vlan-header=always-strip vlan-mode=secure
set switch1-cpu vlan-header=leave-as-is vlan-mode=secure
```

#### Untagged

To make the device accessible from the access port, create a VLAN interface with the same VLAN ID as set in `default-vlan-id`, for example, VLAN 100, and add an IP address to it:

```ros
/interface/vlan
add name=VLAN100 vlan-id=100 interface=bridge1
/ip/address
add address=192.168.100.1/24 interface=VLAN100
```

Specify which access (untagged) ports are allowed to access the CPU:

```ros
/interface/ethernet/switch/vlan
add ports=ether1,ether2,switch1-cpu switch=switch1 vlan-id=100
```

:::danger
Most commonly an access (untagged) port is accompanied by a trunk (tagged) port. In case of untagged access to the CPU, you are forced to specify both the access port and the trunk port. This gives access to the CPU from the trunk port as well. This is not always desired and a Firewall might be required on top of VLAN filtering.
:::

When the VLAN table is configured, you can enable `vlan-mode=secure` to limit access to the CPU:

```ros
/interface/ethernet/switch/port
set ether1 vlan-header=add-if-missing vlan-mode=secure
set ether2 default-vlan-id=100 vlan-header=always-strip vlan-mode=secure
set switch1-cpu vlan-header=leave-as-is vlan-mode=secure
```

:::warning
To set up the management port using untagged traffic on a device with the **Atheros7240** switch chip, you will need to set `vlan-header=add-if-missing` for the CPU port.
:::

#### Untagged from tagged port

It is possible to allow access to the device from the trunk (tagged) port with untagged traffic. To do so, assign an IP address to the bridge interface:

```ros
/ip/address
add address=10.0.0.1/24 interface=bridge1
```

Specify which ports are allowed to access the CPU. Use the `vlan-id` that is used in `default-vlan-id` for switch-cpu and trunk ports, by default it is set to 0 or 1.

```ros
/interface/ethernet/switch/vlan
add ports=ether1,switch1-cpu switch=switch1 vlan-id=1
```

When the VLAN table is configured, you can enable `vlan-mode=secure` to limit access to the CPU:

```ros
/interface/ethernet/switch/port
set ether1 default-vlan-id=1 vlan-header=add-if-missing vlan-mode=secure
set switch1-cpu default-vlan-id=1 vlan-header=leave-as-is vlan-mode=secure
```

:::warning
This configuration example is not possible for devices with the **Atheros8316** and **Atheros7240** switch chips. For devices with **QCA8337** and **Atheros8327** switch chips, it is possible to use any other `default-vlan-id` as long as it stays the same on switch-cpu and trunk ports. For devices with **Atheros8227** switch chip, only `default-vlan-id=0` can be used and the trunk port must use `vlan-header=leave-as-is`.
:::

### Inter-VLAN routing

Many MikroTik devices come with a built-in switch chip that can be used to greatly improve overall throughput when configured properly. Devices with a switch chip can be used as a router and a switch at the same time. This gives you the possibility to use a single device instead of multiple devices for your network.

![Switch Router](/img/b6d5d8808c9eda44.webp)

For this type of setup to work, you must switch all required ports together

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 hw=yes
add bridge=bridge1 interface=ether3 hw=yes
```

Create a VLAN interface for each VLAN ID and assign an IP address to it:

```ros
/interface/vlan
add interface=bridge1 name=VLAN10 vlan-id=10
add interface=bridge1 name=VLAN20 vlan-id=20
/ip/address
add address=192.168.10.1/24 interface=VLAN10
add address=192.168.20.1/24 interface=VLAN20
```

Setup a DHCP Server for each VLAN:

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

Enable NAT on the device:

```ros
/ip/firewall/nat
add action=masquerade chain=srcnat out-interface=ether1
```

Add each port to the VLAN table and allow these ports to access the CPU to make DHCP and routing work:

```ros
/interface/ethernet/switch/vlan
add independent-learning=yes ports=ether2,switch1-cpu switch=switch1 vlan-id=10
add independent-learning=yes ports=ether3,switch1-cpu switch=switch1 vlan-id=20
```

Specify each port to be an access port, and enable secure VLAN mode on each port and on the switch1-cpu port:

```ros
/interface/ethernet/switch/port
set ether2 default-vlan-id=10 vlan-header=always-strip vlan-mode=secure
set ether3 default-vlan-id=20 vlan-header=always-strip vlan-mode=secure
set switch1-cpu vlan-mode=secure
```

:::warning
On **QCA8337** and **Atheros8327** switch chips, a default `vlan-header=leave-as-is` property should be used. The switch chip will determine which ports are access ports by using the `default-vlan-id` property. The `default-vlan-id` should only be used on access/hybrid ports to specify which VLAN the untagged ingress traffic is assigned to.
:::

If your device has a switch rule table, then you can limit access between VLANs on a hardware level. As soon as you add an IP address on the VLAN interface, you enable inter-VLAN routing, but this can be limited on a hardware level while preserving DHCP Server and other router-related services. To do so, use these ACL rules. With this type of configuration, you can achieve isolated port groups using VLANs.

```ros
/interface/ethernet/switch/rule
add dst-address=192.168.20.0/24 new-dst-ports="" ports=ether2 switch=switch1
add dst-address=192.168.10.0/24 new-dst-ports="" ports=ether3 switch=switch1
```

## See also

- [Switch Router](/docs/bridging-and-switching/switch-chip-features#inter-vlan-routing)
- [Basic VLAN Switching](/docs/bridging-and-switching/user-guides/basic-vlan-switching)
- [Bridge Hardware Offloading](/docs/bridging-and-switching/switch-chip-features#bridge-hardware-offloading)
- [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol)
- [DHCP Snooping and Option 82](/docs/bridging-and-switching/switch-chip-features#dhcp-snooping-and-dhcp-option-82)
- [MTU on RouterBOARD](/docs/hardware/mtu-in-routeros)
- [Layer2 misconfiguration](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)
