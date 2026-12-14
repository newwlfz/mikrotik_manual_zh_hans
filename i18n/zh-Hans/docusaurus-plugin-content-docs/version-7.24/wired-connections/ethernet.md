---
title: "Ethernet"
description: 'MikroTik RouterOS supports diverse Ethernet interfaces from 10Mbps to 100Gbps, including copper and fiber options with combo interfaces. It enables control over link speed, duplex mode, auto-negotiation, and SFP/QSFP interface configuration with manual advertise settings for precise link mode specification.'
tags:
  - 'ethernet'
  - 'auto-negotiation'
  - 'link-modes'
source: https://manual.mikrotik.com/docs/7.24/wired-connections/ethernet
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T04:00:57.402Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MikroTik RouterOS 支持多种类型的以太网接口，涵盖铜双绞线上的 10Mbps 至 10Gbps 以太网、1Gbps、10Gbps、25Gbps 的 SFP/SFP+/SFP28 接口，以及 40Gbps、100Gbps、200Gbps、400Gbps 的 QSFP+/QSFP28/QSFP56/QSFP56-DD 接口。某些 RouterBoard 设备配备 combo 接口，该接口同时包含两种接口类型（例如双绞线以太网和 SFP/SFP+ 接口），允许选择最合适的选项或创建物理链路故障切换。通过 RouterOS，可以控制链路速率、自动协商、双工模式等各种以太网相关属性，监控收发器诊断信息，并查看大量以太网相关统计信息。

:::info
有关 MikroTik SFP 和 QSFP 类型接口及其兼容性的更多信息，请参阅[有线接口兼容性](/docs/wired-connections/mikrotik-wired-interface-compatibility)页面。
:::

## 自动协商与强制链路模式 {#auto-negotiation-and-forced-link-mode}

自动协商是一种通信方法，也是通过双绞线连接的以太网设备所采用的一组步骤。它使这些设备能够就关键传输设置达成一致，包括速率、双工模式和流量控制。在此过程中，连接的设备首先交换有关这些设置的能力信息。随后，双方共同选择两个设备都能有效支持的最佳传输模式。

但是，在 RouterOS 中，自动协商在 SFP/QSFP 端口上的行为与标准 RJ45 以太网端口不同。对于 SFP/QSFP 接口，协商过程不涉及通告能力的交换（不共享通告位）。相反，RouterOS 会尝试使用每一侧支持的最高模式来建立链路。要成功连接，两台设备必须通告相同的最高公共模式。

## 示例 {#for-example}

- 设备 A 通告 `10G-baseCR` 和 `25G-baseCR`。
- 设备 B 仅通告 `10G-baseCR`。

在这种情况下，链路将无法建立，因为设备 A 优先使用 25G，而设备 B 仅通告 10G。

## 确保链路成功建立 {#to-ensure-a-successful-link}

- 设备 A 和设备 B 必须具有相同的最高通告模式。  
  因此，如果设备 B 通告 `25G-baseCR`，并且设备 A 也将 `25G-baseCR` 作为其最高通告，则会建立链路。

总之，配置 SFP/QSFP 接口时，请确保两端支持的最高模式相匹配，以确保链路正常建立。

### Advertise

在 RouterOS 7.12 版本之前，启用自动协商时，接口会尝试推测对端接口的最大可用速率（使 advertise 设置对 SFP/QSFP 接口不适用）。

从 RouterOS 7.12 起，可以手动设置 advertise 位，以指定要使用的链路模式。speed 参数也已修订，以提供更清晰的表示，因为旧值过于含糊。此外，已移除 full-duplex 设置，因为新的链路模式已经涵盖双工选项（见下表）。

| 链路模式（用于 advertise 和 speed 属性） | 描述 |
| :-- | :-- |
| 10M-baseT-half | 10M 双绞线半双工 |
| 10M-baseT-full | 10M 双绞线全双工 |
| 100M-baseT-half | 100M 双绞线半双工 |
| 100M-baseT-full | 100M 双绞线全双工 |
| 100M-baseFX-full | 100M 光纤 |
| 1G-baseT-half | 1G 双绞线半双工 |
| 1G-baseT-full | 1G 双绞线全双工 |
| 1G-baseX | 1G 光纤 |
| 2.5G-baseT | 2.5G 双绞线全双工 |
| 2.5G-baseX | 2.5G 光纤 |
| 5G-baseT | 5G 双绞线全双工 |
| 10G-baseT | 10G 双绞线全双工 |
| 10G-baseSR-LR | 10G 光纤 |
| 10G-baseCR | 10G 双轴铜缆 |
| 40G-baseSR4-LR4 | 4x10G 光纤 |
| 40G-baseCR4 | 4x10G 双轴铜缆 |
| 25G-baseSR-LR | 25G 光纤 |
| 25G-baseCR | 25G 双轴铜缆 |
| 50G-baseSR2-LR2 | 2x25G 光纤 |
| 50G-baseCR2 | 2x25G 双轴铜缆 |
| 100G-baseSR4-LR4 | 4x25G 光纤 |
| 100G-baseCR4 | 4x25G 双轴铜缆 |
| 50G-baseSR-LR | 50G 光纤 |
| 50G-baseCR | 50G 双轴铜缆 |
| 100G-baseSR2-LR2 | 2x50G 光纤 |
| 100G-baseCR2 | 2x50G 双轴铜缆 |
| 200G-baseSR4-LR4 | 4x50G 光纤 |
| 200G-baseCR4 | 4x50G 双轴铜缆 |
| 400G-baseSR8-LR8 | 8x50G 光纤 |
| 400G-baseCR8 | 8x50G 双轴铜缆 |

:::info
**链路模式命名规则**

**传输速率**：第一个数字后跟 “M” 或 “G”（例如 10M、100M、1G），表示以兆比特每秒或千兆比特每秒为单位的数据传输速率。

**接口类型**：“base” 之后的符号表示接口类型：

- **T**：表示双绞线电缆，后面跟双工模式（半双工或全双工）。
- **SR-LR**：表示“短距离”和“长距离”光模块，还包括 LRM、ER、ZR 等其他变体。这些链路模式应与光模块配合使用。
- **CR**：表示双轴铜缆，用于直连铜缆（DAC）。对于 1Gbps DAC，合适的链路模式是 1G-baseX。
- **FX：**表示基于光纤电缆的快速以太网。这还包括 LX——长波长标准。

**线路数量**：

- **SR2-LR2/CR2**：表示两条线路。
- **SR4-LR4/CR4**：表示四条线路。
- **SR8-LR8/CR8：**表示八条线路。
:::

在手动为接口配置 advertise 位之前，请先执行命令 `/interface/ethernet/monitor` 并查看 “supported” 列表，以确定支持哪些位。您也可以在 “sfp-supported” 字段下查看收发器支持的 advertise 位。此外，“advertising” 将显示 RouterOS 已自动设置的位。该列表是通过比较接口和收发器上可用的最大链路模式值并选择匹配项生成的。

```ros
[admin@MikroTik] > /interface/ethernet/monitor qsfp28-1-1
                      name: qsfp28-1-1
                 supported: 10M-baseT-half,10M-baseT-full,100M-baseT-half,100M-baseT-full,1G-baseT-half,1G-baseT-full,
                            1G-baseX,2.5G-baseT,2.5G-baseX,5G-baseT,10G-baseT,10G-baseSR-LR,10G-baseCR,40G-baseSR4-LR4,
                            40G-baseCR4,25G-baseSR-LR,25G-baseCR,50G-baseSR2-LR2,50G-baseCR2,100G-baseSR4-LR4,100G-baseCR4
             sfp-supported: 10G-baseSR-LR,25G-baseSR-LR,100G-baseSR4-LR4
               advertising: 10G-baseSR-LR,25G-baseSR-LR,100G-baseSR4-LR4
... 
```

手动设置 advertise 参数的一个应用场景是 QSFP 下的所有子接口。整体配置流程从最上层已启用的端口开始。如果所选模式有效且受支持，则会应用该模式。如果该特定链路模式需要多个通道，则会忽略下一个接口的 advertise 和 speed 配置，但该接口应保持 **enabled**。下一个可用的空闲通道或端口遵循类似流程。

```ros
/interface/ethernet
set [ find default-name=qsfp28-1-1 ] advertise=50G-baseCR2
set [ find default-name=qsfp28-1-3 ] advertise=25G-baseCR
set [ find default-name=qsfp28-1-4 ] advertise=25G-baseCR
```

:::warning
**注意**：多通道接口链路模式（50G-baseCR2、50G-baseSR2-LR2）无法在单通道接口（SFP28/SFP56）上配置。

所有产品均禁用了 IEEE 802.3az Energy Efficient Ethernet（EEE）功能。无法手动启用或禁用 EEE 设置。
:::

### 以太网 LED 行为 {#ethernet-led-behavior}

#### 绿色 LED（链路/速度） {#green-led-linkspeed}

- 常亮 – 最高速率

#### 黄色/琥珀色 LED（活动/速率） {#yellowamber-led-activityspeed}

- 常亮 - 链路已建立。
- 熄灭 – 无链路。
- 闪烁 – 正在传输数据。

### 强制模式 {#forced-mode}

当连接 DAC 线缆或光模块后，日志记录中出现警告消息时，例如：

```ros
10:20:47 interface,warning sfp-sfpplus1 module auto-initialization failed, try forced-mode
```

这可能表示所连接的线缆或模块的 EEPROM 校验和已损坏或错误，从而导致自动连接配置失败。此功能在 RouterOS 7.12 版本中引入，可能会影响一些过去因错误假定模块/线缆属性而误工作的链路，这可能导致与链路连接和设备功能相关的各种问题。

在这种情况下，可以尝试手动设置链路模式，这可能有助于建立可用的链路。下面提供了强制端口设置的示例：

- 用于 DAC 线缆以及 1G/10G/25G 的连接速度。

```ros
/interface/ethernet
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=1G-baseX
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=10G-baseCR
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=25G-baseCR
```

:::info
注意：选择接口速率设置时，请注意 DAC 线缆支持的速率（查看线缆规格数据）
:::

- 适用于光模块及 1G/10G/25G 连接速率。

```ros
/interface/ethernet
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=1G-baseX
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=10G-baseSR-LR
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=25G-baseSR-LR
```

:::warning
注意：选择接口速率设置时，请注意光模块支持的速率（查看模块规格数据）

EEPROM 校验和有误的模块不会向以太网监控输出任何 EEPROM 信息，这也意味着 SFP DDM 监控对这类模块不起作用。
:::

### FEC

FEC（Forward Error Correction）是一种数字信号处理方法，它通过在发送端的数据中添加信息（校验位）来改善 SFP28、QSFP+ 和 QSFP28 链路的误码率。接收端随后利用这些信息检测并纠正传输过程中可能引入的错误。

为确保链路成功建立，链路两端应使用相同的 *fec-mode*。RouterOS 默认将 *fec-mode* 设为禁用，但可将其更改为 *fec74*（也称为 FC-FEC）或 *fec91*（也称为 RS-FEC）。有关 FEC 模式选项的详细信息，请参阅[属性](/docs/wired-connections/ethernet#properties-1)说明。下表列出了链路模式及支持的 FEC 模式：

| 链路模式（用于 advertise 和 speed 属性） | 支持的 FEC 模式 |
| :-- | :-- |
| 40G-baseSR4-LR4 | fec74 |
| 40G-baseCR4 | fec74 |
| 25G-baseSR-LR | fec74, fec91\* |
| 25G-baseCR | fec74, fec91\* |
| 50G-baseSR2-LR2 | fec74, fec91 |
| 50G-baseCR2 | fec74, fec91 |
| 100G-baseSR4-LR4 | fec91 |
| 100G-baseCR4 | fec91 |
| 50G-baseSR-LR | fec91（必需） |
| 50G-baseCR | fec91（必需） |
| 100G-baseSR2-LR2 | fec91（必需） |
| 100G-baseCR2 | fec91（必需） |
| 200G-baseSR4-LR4 | fec91（必需） |
| 200G-baseCR4 | fec91（必需） |
| 400G-baseSR8-LR8 | fec91（必需） |
| 400G-baseCR8 | fec91（必需） |

:::warning
**注意**：CCR2004-1G-2XS-PCIe 设备不支持在 SFP28 接口上使用 fec91。
:::

## 属性 {#properties}

**子菜单：** `/interface/ethernet`

本节介绍以太网接口的配置选项。

| 属性 | 描述 |
| :-- | :-- |
| <strong>advertise</strong>（自 RouterOS v7.12 起：<em>10M-baseT-half &#124; 10M-baseT-full&#124; 100M-baseT-half &#124; 100M-baseT-full &#124; 1G-baseT-half &#124; 1G-baseT-full &#124; 1G-baseX &#124; 2.5G-baseT &#124; 2.5G-baseX &#124; 5G-baseT &#124; 10G-baseT &#124; 10G-baseSR-LR &#124; 10G-baseCR &#124; 40G-baseSR4-LR4 &#124; 40G-baseCR4 &#124; 25G-baseSR-LR &#124; 25G-baseCR &#124; 50G-baseSR2-LR2 &#124; 50G-baseCR2 &#124; 100G-baseSR4-LR4 &#124; 100G-baseCR4;</em> 默认值：） <br/>（较早的 RouterOS：<em>10M-full &#124; 10M-half &#124; 100M-full &#124; 100M-half &#124; 1000M-full &#124; 1000M-half &#124; 2500M-full &#124; 5000M-full &#124; 10000M-full</em>；默认值：） | 通告的链路模式，仅在启用自动协商时生效。通告高于接口实际支持速度的速率可能导致未定义行为。允许多个选项。 |
| **arp**（*disabled \| enabled \| local-proxy-arp \| proxy-arp \| reply-only*；默认值：**enabled**） | 地址解析协议模式：<ul><li>disabled - 接口不使用 ARP</li><li>enabled - 接口使用 ARP</li><li>local-proxy-arp - 路由器在接口上执行代理 ARP，并向同一接口发送应答</li><li>proxy-arp - 路由器在接口上执行代理 ARP，并向其他接口发送应答</li><li>reply-only - 接口仅应答来自匹配 IP 地址/MAC 地址组合的请求，这些组合是在 <a href="/docs/network-management/arp" rel="nofollow">ARP</a> 表中作为静态条目输入的。不会有动态条目自动存储到 ARP 表中。因此，为使通信成功，必须已存在有效的静态条目。</li></ul> |
| **arp-timeout**（*auto \| integer*；默认值：**auto**） | 在未收到来自 IP 的数据包后，ARP 记录在 ARP 表中保留的时长。值 `auto` 等于 IP/Settings 中 `arp-timeout` 的值，默认为 30s。 |
| **auto-negotiation**（*yes \| no*；默认值：**yes**） | 启用后，接口会“通告”其最大能力，以实现尽可能最佳的连接。<ul><li><strong>注意 1：</strong>不应仅在一端禁用自动协商，否则以太网接口可能无法正常工作。</li><li><strong>注意 2：</strong>千兆以太网和 NBASE-T 以太网链路在禁用自动协商时无法工作。</li></ul> |
| **bandwidth**（*integer/integer*；默认值：**unlimited/unlimited**） | 设置接口将处理的最大 rx/tx 带宽（单位 kbps）。TX 限制在所有 Atheros [switch-chip](/docs/bridging-and-switching/switch-chip-features) 端口上受支持。RX 限制仅在 Atheros8327/QCA8337 switch-chip 端口上受支持。 |
| **cable-setting**（*default \| short \| standard*；默认值：**default**） | 更改线缆长度设置（仅适用于 NS DP83815/6 网卡） |
| **combo-mode**（*auto \| copper \| sfp*；默认值：**auto**） | 选择 auto 模式时，最先连接的端口将建立链路。如果该链路失败，另一个端口将尝试建立新链路。重启后，两个端口中任意一个都可能运行，取决于哪个端口先成功建立链路。选择 sfp 模式时，接口仅通过 SFP/SFP+ 插槽工作。选择 copper 模式时，接口仅通过 RJ45 以太网端口工作。 |
| **comment**（*string*；默认值：） | 条目的描述性名称 |
| **disable-running-check**（*yes \| no*；默认值：**yes**） | 禁用运行检查。若将该值设为 'no'，路由器会自动检测网卡是否与网络中的设备相连。默认值为 'yes'，因为较旧的网卡不支持该功能。（仅与 CHR 和 x86 相关） |
| **fec-mode**（*auto \| fec74 \| fec91 \| off;* 默认值：**auto**） | 更改 SFP28、QSFP+ 和 QSFP28 接口的前向纠错（FEC）模式。链路两端应使用相同的模式，否则 FEC 不匹配可能导致链路无法工作，甚至出现虚假的链路连通。<br/><strong>建议启用 FEC，尤其是在 CRS3xx、CRS5xx 系列交换机之间创建链路时。某些光模块可能依赖 MAC 中的 FEC 功能。</strong><br/><ul><li>auto - 与 off 相同</li><li>fec74 - 启用 IEEE 802.3 第 74 条 FEC（即 FC-FEC），可用于 25Gbps、40Gbps 和 50Gbps 链路模式</li><li>fec91 - 启用 IEEE 802.3 第 91 条 FEC（即 RS-FEC），可用于 25Gbps、50Gbps、100Gbps、200Gbps 和 400Gbps 链路模式</li><li>off - 禁用 FEC。</li></ul> |
| **tx-flow-control**（*on \| off \| auto*；默认值：**off**） | 设为 on 时，端口会向上游设备生成暂停帧，以暂时停止数据包传输。仅当路由器的某个输出接口拥塞且数据包无法再传输时，才会生成暂停帧。**auto** 与 **on** 相同，区别在于当 auto-negotiation=yes 时，流控状态通过考虑对端通告的内容来确定。 |
| **rx-flow-control**（*on \| off \| auto*；默认值：**off**） | 设为 on 时，端口会处理收到的暂停帧，并在需要时暂停传输。**auto** 与 **on** 相同，区别在于当 auto-negotiation=yes 时，流控状态通过考虑对端通告的内容来确定。 |
| **full-duplex**（*yes \| no*；默认值：**yes**） | 定义数据是否同时双向传输，仅在禁用自动协商时生效。自 RouterOS v7.12 起，该设置已被新的速率链路模式取代。 |
| **l2mtu**（*integer [0..65536]*；默认值：） | 二层最大传输单元。[了解更多](/docs/hardware/mtu-in-routeros)。 |
| **mac-address**（*MAC*；默认值：） | 接口的媒体访问控制（MAC）地址。 |
| **mdix-enable**（*yes \| no*；默认值：**yes**） | 端口的 MDI/X 自动交叉线缆校正功能是否启用（与硬件相关，例如 RB500 上的 ether1 可设为 yes/no。在其他硬件上固定为 'yes'。） |
| **mtu**（*integer [0..65536]*；默认值：**1500**） | 三层最大传输单元 |
| **name**（*string*；默认值：） | 接口的名称 |
| **orig-mac-address**（*只读：MAC*；默认值：） | 接口的原始媒体访问控制地址。 |
| **passthrough-interface**（*interface*；默认值：） | 在 CCR2004-1G-2XS-PCIe 设备上将某个接口设置为直通模式。默认情况下，PCIe 接口会显示为四个虚拟以太网接口。其中两个接口以直通模式连接到 25G SFP28 插槽。其余两个虚拟 Ethernet-PCIe 接口与千兆以太网端口桥接，用于管理访问。 |
| **poe-out**（*auto-on \| forced-on \| off*；默认值：**off**） | PoE 输出设置。[`Read more`](/docs/hardware/poe-out)。 |
| **poe-priority**（*integer [0..99]*；默认值：） | PoE 输出设置。[`Read more`](/docs/hardware/poe-out)。 |
| **sfp-shutdown-temperature**（*integer*；默认值：**95** \| **80**） | 当检测到的 SFP 模块温度过高时，接口将被临时关闭的温度（摄氏度）（v6.48 引入）。SFP/SFP+/SFP28 接口的默认值为 95，QSFP+/QSFP28 接口为 80（v7.6 引入）。 |
| **sfp-rate-select**（*high \| low*；默认值：**high**） | 允许控制 SFP 端口的速率选择引脚。 |
| <strong>speed</strong>（自 RouterOS v7.12 起：<em>10M-baseT-half &#124; 10M-baseT-full&#124; 100M-baseT-half &#124; 100M-baseT-full &#124; 1G-baseT-half &#124; 1G-baseT-full &#124; 1G-baseX &#124; 2.5G-baseT &#124; 2.5G-baseX &#124; 5G-baseT &#124; 10G-baseT &#124; 10G-baseSR-LR &#124; 10G-baseCR &#124; 40G-baseSR4-LR4 &#124; 40G-baseCR4 &#124; 25G-baseSR-LR &#124; 25G-baseCR &#124; 50G-baseSR2-LR2 &#124; 50G-baseCR2 &#124; 100G-baseSR4-LR4 &#124; 100G-baseCR4;</em> 默认值：） <br/>（较早的 RouterOS：<em>10Mbps &#124; 10Gbps &#124; 100Mbps &#124; 1Gbps &#124; 2.5Gbps &#124; 5Gbps &#124; 25Gbps &#124; 40Gbps &#124; 100Gbps</em>；默认值：） | 设置接口数据传输速度，仅在禁用自动协商时生效。设置高于接口实际支持速度的速率可能导致未定义行为。仅允许单个选项。 |

**只读属性**

| Property | Description |
| :-- | :-- |
| **running** (*yes \| no*) | Whether the interface is running. Note that some interfaces do not have running check and they are always reported as "running". |
| **slave** (*yes \| no*) | Whether the interface is configured as a slave of another interface (for example [Bonding](/docs/high-availability-solutions/bonding) or [Bridge](/docs/bridging-and-switching) |
| **switch** (*integer*) | ID to which the switch chip interface belongs. |

## Menu specific commands

| Property | Description |
| :-- | :-- |
| **blink** (*[id, name]*) | Blink Ethernet leds |
| **monitor** (*[id, name]*) | Monitor ethernet status. [Read more](/docs/wired-connections/ethernet#monitor). |
| **reset-counters** (*[id, name]*) | Reset stats counters. [Read more](/docs/wired-connections/ethernet#stats). |
| **reset-mac-address** (*[id, name]*) | Reset MAC address to manufacturer's default. |
| **cable-test** (*string*) | Shows detected problems with cable pairs. [`Read More`](/docs/wired-connections/ethernet#detect-cable-problems). |

## Monitor

To print out the current link rate and other Ethernet-related properties or to see detailed diagnostic information for transceivers, use the `/interface/ethernet/monitor` command. The provided information can differ for different interface types (e.g. Ethernet over twisted pair or SFP interface) or for different transceivers (e.g. SFP and QSFP).

### Properties {#properties-1}

| Property | Description |
| :-- | :-- |
| **advertising** (since RouterOS v7.12: *10M-baseT-half \| 10M-baseT-full\| 100M-baseT-half \| 100M-baseT-full \| 1G-baseT-half \| 1G-baseT-full \| 1G-baseX \| 2.5G-baseT \| 2.5G-baseX \| 5G-baseT \| 10G-baseT \| 10G-baseSR-LR \| 10G-baseCR \| 40G-baseSR4-LR4 \| 40G-baseCR4 \| 25G-baseSR-LR \| 25G-baseCR \| 50G-baseSR2-LR2 \| 50G-baseCR2 \| 100G-baseSR4-LR4 \| 100G-baseCR4*) (older RouterOS: *10M-full \| 10M-half \| 100M-full \| 100M-half \| 1000M-full \| 1000M-half \| 2500M-full \| 5000M-full \| 10000M-full*) | Advertised link modes only apply when auto-negotiation is enabled |
| **auto-negotiation** (*disabled \| done \| failed \| incomplete*) | Current auto-negotiation status:<ul><li>disabled - negotiation disabled</li><li>done - negotiation completed</li><li>failed - negotiation failed</li><li>incomplete - negotiation not completed yet</li></ul> |
| **default-cable-settings** (*short \| standard*) | Default cable length setting (only applicable to NS DP83815/6 cards)<ul><li>short - supports short cables</li><li>standard - supports standard cables</li></ul> |
| **fec** (*fec74 \| fec91 \| off*) | Current FEC mode. |
| **full-duplex** (*yes \| no*) | Whether transmission of data occurs in two directions simultaneously |
| **link-partner-advertising** (since RouterOS v7.12: *10M-baseT-half \| 10M-baseT-full\| 100M-baseT-half \| 100M-baseT-full \| 1G-baseT-half \| 1G-baseT-full \| 1G-baseX \| 2.5G-baseT \| 2.5G-baseX \| 5G-baseT \| 10G-baseT \| 10G-baseSR-LR \| 10G-baseCR \| 40G-baseSR4-LR4 \| 40G-baseCR4 \| 25G-baseSR-LR \| 25G-baseCR \| 50G-baseSR2-LR2 \| 50G-baseCR2 \| 100G-baseSR4-LR4 \| 100G-baseCR4*) (older RouterOS: *10M-full \| 10M-half \| 100M-full \| 100M-half \| 1000M-full \| 1000M-half \| 2500M-full \| 5000M-full \| 10000M-full*) | Link partner advertised link modes only apply when auto-negotiation is enabled |
| **rate** (*10Mbps \| 100Mbps \| 1Gbps \| 2.5Gbps \| 5Gbps \| 10Gbps \| 25Gbps \| 40Gbps \| 50Gbps \| 100Gbps \| 200Gbps \| 400Gbps*) | Actual data rate of the connection. |
| **status** (*link-ok \| no-link \| unknown*) | Current link status of an interface<ul><li>link-ok - the card is connected to the network</li><li>no-link - the card is not connected to the network</li><li>unknown - the connection is not recognized (if the card does not report connection status)</li></ul> |
| **tx-flow-control** (*yes \| no*) | Whether TX flow control is used |
| **rx-flow-control** (*yes \| no*) | Whether RX flow control is used |
| **combo-state** (*copper \| sfp*) | Used combo-mode for combo interfaces |
| **sfp-module-present** (*yes \| no*) | Whether a transceiver is in the cage |
| **sfp-rx-loss** (*yes \| no*) | Whether a receiver signal is lost |
| **sfp-tx-fault** (*yes \| no*) | Whether a transceiver transmitter is in fault state |
| **sfp-type** (*SFP/SFP+/SFP28/SFP56 \| DWDM-SFP/SFP+ \| QSFP \| QSFP+ \| QSFP28/QSFP56 \| QSFPDD*) | Used transceiver type |
| **sfp-cmis-revision** *(string)* | Transceiver CMIS revision number |
| **sfp-connector-type** (*SC \| LC \| optical-pigtail \| copper-pigtail \| multifiber-parallel-optic-1x12 \| multifiber-parallel-optic-1x16 \| no-separable-connector \| RJ45*) | Used transceiver connector type |
| **sfp-link-length-9um** (*m*) | Transceiver supported link length for single mode 9/125um fiber |
| **sfp-link-length-sm** *(km)* | Transceiver supported link length for single mode fiber |
| **sfp-link-length-om3** *(m)* | Transceiver supported link length for multi mode (OM3) |
| **sfp-link-length-om4** *(m)* | Transceiver supported link length for multi mode (OM4) |
| **sfp-link-length-om5** *(m)* | Transceiver supported link length for multi mode (OM5) |
| **sfp-link-length-om2** *(m)* | Transceiver supported link length for multi mode 50/125um fiber (OM2) |
| **sfp-link-length-om1** *(m)* | Transceiver supported link length for multi mode 62.5/125um fiber (OM1) |
| **sfp-link-length-copper** *(m)* | Supported link length of copper transceiver |
| **sfp-vendor-name** (*string*) | Transceiver manufacturer |
| **sfp-vendor-part-number** (*string*) | Transceiver part number |
| **sfp-vendor-revision** (*string*) | Transceiver revision number |
| **sfp-vendor-serial** (*string*) | Transceiver serial number |
| **sfp-manufacturing-date** (*date*) | Transceiver manufacturing date |
| **sfp-power-class** *(string)* | Transceiver power class |
| **sfp-max-power** *(W)* | Transceiver maximum power consumption |
| **sfp-wavelength** (*nm*) | Transceiver transmitter optical signal wavelength |
| **sfp-temperature***(C)* | Transceiver temperature |
| **sfp-supply-voltage** *(V)* | Transceiver supply voltage |
| **sfp-tx-bias-current** *(mA)* | Transceiver Tx bias current |
| **sfp-tx-power** *(dBm)* | Transceiver transmitted optical power |
| **sfp-rx-power** *(dBm)* | Transceiver received optical power |
| **sfp-supported**(*10M-baseT-half \| 10M-baseT-full\| 100M-baseT-half \| 100M-baseT-full \| 1G-baseT-half \| 1G-baseT-full \| 1G-baseX \| 2.5G-baseT \| 2.5G-baseX \| 5G-baseT \| 10G-baseT \| 10G-baseSR-LR \| 10G-baseCR \| 40G-baseSR4-LR4 \| 40G-baseCR4 \| 25G-baseSR-LR \| 25G-baseCR \| 50G-baseSR2-LR2 \| 50G-baseCR2 \| 100G-baseSR4-LR4 \| 100G-baseCR4 \| 50G-baseSR-LR \| 50G-baseCR \| 100G-baseSR2-LR2 \| 100G-baseCR2 \| 200G-baseSR4-LR4 \| 200G-baseCR4 \| 400G-baseSR8-LR8 \| 400G-baseCR8*) | Module supported link modes. This property only applies to certain devices. |
| **supported** (*10M-baseT-half \| 10M-baseT-full\| 100M-baseT-half \| 100M-baseT-full \| 1G-baseT-half \| 1G-baseT-full \| 1G-baseX \| 2.5G-baseT \| 2.5G-baseX \| 5G-baseT \| 10G-baseT \| 10G-baseSR-LR \| 10G-baseCR \| 40G-baseSR4-LR4 \| 40G-baseCR4 \| 25G-baseSR-LR \| 25G-baseCR \| 50G-baseSR2-LR2 \| 50G-baseCR2 \| 100G-baseSR4-LR4 \| 100G-baseCR4 \| 50G-baseSR-LR \| 50G-baseCR \| 100G-baseSR2-LR2 \| 100G-baseCR2 \| 200G-baseSR4-LR4 \| 200G-baseCR4 \| 400G-baseSR8-LR8 \| 400G-baseCR8*) | Shows the supported interface hardware link mode capabilities. |
| **eeprom-checksum** *(good \| bad)* | Whether EEPROM checksum is correct |
| **eeprom** *(hex dump)* | Raw EEPROM of the transceiver |

Example output of an Ethernet status:

```ros
[admin@MikroTik] > /interface/ethernet/monitor ether2 
                      name: ether2
                    status: link-ok
          auto-negotiation: done
                      rate: 1Gbps
               full-duplex: yes
           tx-flow-control: no
           rx-flow-control: no
                 supported: 10M-baseT-half,10M-baseT-full,100M-baseT-half,100M-baseT-full,1G-baseT-half,1G-baseT-full
               advertising: 10M-baseT-half,10M-baseT-full,100M-baseT-half,100M-baseT-full,1G-baseT-half,1G-baseT-full
  link-partner-advertising: 10M-baseT-half,10M-baseT-full,100M-baseT-half,100M-baseT-full,1G-baseT-half,1G-baseT-full
```

Example output of an SFP status:

```ros
[admin@MikroTik] > /interface/ethernet/monitor sfp3
                      name: sfp3
                    status: link-ok
          auto-negotiation: done
                       rate: 1Gbps
                full-duplex: yes
            tx-flow-control: no
           rx-flow-control: no
                 supported: 10M-baseT-half,10M-baseT-full,100M-baseT-half,100M-baseT-full,1G-baseT-half,1G-baseT-full,1G-baseX
             sfp-supported: 1G-baseX
               advertising: 1G-baseX
  link-partner-advertising: 
        sfp-module-present: yes
               sfp-rx-loss: no
              sfp-tx-fault: no
                  sfp-type: SFP/SFP+/SFP28/SFP56
        sfp-connector-type: LC
       sfp-link-length-om1: 500m
       sfp-link-length-om2: 550m
           sfp-vendor-name: Mikrotik
    sfp-vendor-part-number: S-85DLC05D
         sfp-vendor-serial: SG85M31401687
    sfp-manufacturing-date: 13-04-24
            sfp-wavelength: 850nm
           sfp-temperature: 33C
        sfp-supply-voltage: 3.237V
       sfp-tx-bias-current: 2mA
              sfp-tx-power: -5.792dBm
              sfp-rx-power: -5.22dBm
           eeprom-checksum: good
                    eeprom: 0000: 03 04 07 00 00 00 01 00  00 00 00 03 0d 00 00 00  ........ ........
                            0010: 37 32 00 00 4d 69 6b 72  6f 74 69 6b 20 20 20 20  72..Mikr otik    
                            0020: 20 20 20 20 00 00 00 00  53 2d 38 35 44 4c 43 30      .... S-85DLC0
                            0030: 35 44 20 20 20 20 20 20  00 00 00 00 03 52 00 50  5D       .....R.P
                            0040: 00 1a 00 00 53 47 38 35  4d 33 31 34 30 31 36 38  ....SG85 M3140168
                            0050: 37 20 20 20 31 33 30 34  32 34 20 20 68 b0 01 f3  7   1304 24  h...
                            0060: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  ........ ........
                            *
                            0080: 64 00 d2 ff 5a 00 d7 ff  8c a0 75 30 88 b8 79 18  d...Z... ..u0..y.
                            0090: 75 30 00 fa 61 a8 01 f4  1f 07 03 1a 18 a5 03 e7  u0..a... ........
                            00a0: 31 2e 00 13 27 12 00 27  00 00 00 00 00 00 00 00  1...'..' ........
                            00b0: 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  ........ ........
                            00c0: 00 00 00 00 3f 80 00 00  00 00 00 00 01 00 00 00  ....?... ........
                            00d0: 01 00 00 00 01 00 00 00  01 00 00 00 00 00 00 23  ........ .......#
                            00e0: 21 7c 7e 72 05 27 0a 4b  0b be 00 00 00 00 00 94  !|~r.'.K ........
                            00f0: 00 00 00 00 00 00 00 00  20 21 2a ff ff ff ff 00  ........  !*.....

```

## Detect Cable Problems

A cable test can detect problems or measure the approximate cable length if the cable is unplugged on the other end and there is, therefore, "no-link". RouterOS will show:

- which cable pair is damaged
- the distance to the problem
- how exactly the cable is broken - short-circuited or open-circuited

This also works if the other end is simply unplugged - in that case, the total cable length will be shown.

Here is an example output:

```ros
[admin@CCR] > interface ethernet cable-test ether2 
name: ether2 
status: no-link 
cable-pairs: open:4,open:4,open:4,open:4
```

In the above example, the cable is not shorted but “open” at 4 meters distance; all cable pairs are equally faulty at the same distance from the switch chip.

Currently `cable-test` is implemented on the following devices:

| Devices |  |  |
| :-- | :-- | :-- |
| CCR1xxx series | RB952Ui-5ac2nD | RBLHGG-5acD |
| CRS1xx series | RB962UiGS-5HacT2HnT | RB5009 series (eth1) |
| CRS2xx series | RB1100AHx2 | C52iG-5HaxD2HaxD |
| OmniTIK series | RB1100x4 | C53UiG+5HPaxD2HPaxD |
| RB450G series | RBD52G-5HacD2HnD | S53UG+5HaxD2HaxD series |
| RB951 series | RBD53G-5HacD2HnD series | H53UiG-5HaxQ2HaxQ |
| RB2011 series | RBcAPGi-5acD2nD |  |
| RB4011 series | RBmAPL-2nD |  |
| RB750Gr2 | RBmAP2nD |  |
| RB750UPr2 | RBwsAP-5Hac2nD |  |
| RB751U-2HnD | RB3011UiAS-RM |  |
| RB850Gx2 | RBMetal 2SHPn |  |
| RB931-2nD | RBDynaDishG-5HacD |  |
| RB941-2nD | RBLDFG-5acD |  |

:::warning
Currently `cable-test` is not supported on Combo ports.
:::

## Stats

Using the `/interface/ethernet/print stats` command, it is possible to see a wide range of Ethernet-related statistics. The list of statistics can differ between RouterBoard devices due to different Ethernet drivers. The list below contains all available counters across all RouterBoard devices. Most of the Ethernet statistics can be remotely monitored using [SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp) and MIKROTIK-MIB.

| Property | Description |
| :-- | :-- |
| **driver-rx-byte** (*integer*) | Total count of received bytes on device CPU |
| **driver-rx-packet** (*integer*) | Total count of received packets on device CPU |
| **driver-tx-byte** (*integer*) | Total count of transmitted bytes by device CPU |
| **driver-tx-packet** (*integer*) | Total count of transmitted packets by device CPU |
| **fc-fec-block-corrected** (*integer*) | Total count of FC-FEC corrected blocks. Applies only when fec74 mode is used. |
| **fc-fec-block-uncorrected** (*integer*) | Total count of FC-FEC uncorrected blocks. Applies only when fec74 mode is used. |
| **fc-fec-rx-block** (*integer*) | Total count of FC-FEC received blocks. Applies only when fec74 mode is used. |
| **rs-fec-corrected** (*integer*) | Total count of RS-FEC corrected codewords. Applies only when fec91 mode is used. |
| **rs-fec-symbol-error** (*integer*) | Total count of RS-FEC symbol errors. Applies only when fec91 mode is used. |
| **rs-fec-uncorrected** (*integer*) | Total count of RS-FEC uncorrected codewords. Applies only when fec91 mode is used. |
| **rx-64** (*integer*) | Total count of received 64 byte frames |
| **rx-65-127** (*integer*) | Total count of received 65 to 127 byte frames |
| **rx-128-255** (*integer*) | Total count of received 128 to 255 byte frames |
| **rx-256-511** (*integer*) | Total count of received 256 to 511 byte frames |
| **rx-512-1023** (*integer*) | Total count of received 512 to 1023 byte frames |
| **rx-1024-1518** (*integer*) | Total count of received 1024 to 1518 byte frames |
| **rx-1519-max** (*integer*) | Total count of received frames larger than 1519 bytes |
| **rx-align-error** (*integer*) | Total count of received align error events - packets where bits are not aligned along octet boundaries |
| **rx-broadcast** (*integer*) | Total count of received broadcast frames |
| **rx-bytes** (*integer*) | Total count of received bytes |
| **rx-carrier-error** (*integer*) | Total count of received frames with carrier sense error |
| **rx-code-error** (*integer*) | Total count of received frames with code error |
| **rx-control** (*integer*) | Total count of received control or pause frames |
| **rx-error-events** (*integer*) | Total count of received frames with the active error event |
| **rx-fcs-error** (*integer*) | Total count of received frames with incorrect checksum |
| **rx-fragment** (*integer*) | Total count of received fragmented frames (not related to IP fragmentation) |
| **rx-ip-header-checksum-error** (*integer*) | Total count of received frames with IP header checksum error |
| **rx-jabber** (*integer*) | Total count of received jabbed packets - a packet that is transmitted longer than the maximum packet length |
| **rx-length-error** (*integer*) | Total count of received frames with frame length error |
| **rx-multicast** (*integer*) | Total count of received multicast frames |
| **rx-overflow** (*integer*) | Total count of received overflowed frames that can be caused when device resources are insufficient to receive a certain frame |
| **rx-pause** (*integer*) | Total count of received pause frames |
| **rx-runt** (*integer*) | Total count of received frames shorter than the minimum 64 bytes, usually caused by collisions |
| **rx-tcp-checksum-error** (*integer*) | Total count of received frames with TCP header checksum error |
| **rx-too-long** (*integer*) | Total count of received frames that were larger than the maximum supported frame size by the network device, see the max-l2mtu property |
| **rx-too-short** (*integer*) | Total count of received frames shorter than the minimum 64 bytes |
| **rx-udp-checksum-error** (*integer*) | Total count of received frames with UDP header checksum error |
| **rx-unicast** (*integer*) | Total count of received unicast frames |
| **rx-unknown-op** (*integer*) | Total count of received frames with unknown Ethernet protocol |
| **tx-64** (*integer*) | Total count of transmitted 64 byte frames |
| **tx-65-127** (*integer*) | Total count of transmitted 65 to 127 byte frames |
| **tx-128-255** (*integer*) | Total count of transmitted 128 to 255 byte frames |
| **tx-256-511** (*integer*) | Total count of transmitted 256 to 511 byte frames |
| **tx-512-1023** (*integer*) | Total count of transmitted 512 to 1023 byte frames |
| **tx-1024-1518** (*integer*) | Total count of transmitted 1024 to 1518 byte frames |
| **tx-1519-max** (*integer*) | Total count of transmitted frames larger than 1519 bytes |
| **tx-align-error** (*integer*) | Total count of transmitted align error events - packets where bits are not aligned along octet boundaries |
| **tx-broadcast** (*integer*) | Total count of transmitted broadcast frames |
| **tx-bytes** (*integer*) | Total count of transmitted bytes |
| **tx-collision** (*integer*) | Total count of transmitted frames that made collisions |
| **tx-control** (*integer*) | Total count of transmitted control or pause frames |
| **tx-deferred** (*integer*) | Total count of transmitted frames that were delayed on their first transmit attempt due to already busy medium |
| **tx-drop** (*integer*) | Total count of transmitted frames that were dropped due to the already full output queue |
| **tx-excessive-collision** (*integer*) | Total count of transmitted frames that already made multiple collisions and never got successfully transmitted |
| **tx-excessive-deferred** (*integer*) | Total count of transmitted frames that were deferred for an excessive period of time due to an already busy medium |
| **tx-fcs-error** (*integer*) | Total count of transmitted frames with incorrect checksum |
| **tx-fragment** (*integer*) | Total count of transmitted fragmented frames (not related to IP fragmentation) |
| **tx-carrier-sense-error** (*integer*) | Total count of transmitted frames with carrier sense error |
| **tx-late-collision** (*integer*) | Total count of transmitted frames that made a collision after being already halfway transmitted |
| **tx-multicast** (*integer*) | Total count of transmitted multicast frames |
| **tx-multiple-collision** (*integer*) | Total count of transmitted frames that made more than one collision and were subsequently transmitted successfully |
| **tx-overflow** (*integer*) | Total count of transmitted overflowed frames |
| **tx-pause** (*integer*) | Total count of transmitted pause frames |
| **tx-all-queue-drop-byte** (*integer*) | Total count of transmitted bytes dropped by all output queues |
| **tx-all-queue-drop-packet** (*integer*) | Total count of transmitted packets dropped by all output queues |
| **tx-queueX-byte** (*integer*) | Total count of transmitted bytes on a certain queue, the **X** should be replaced with a queue number |
| **tx-queueX-packet** (*integer*) | Total count of transmitted frames on a certain queue, the **X** should be replaced with a queue number |
| **tx-runt** (*integer*) | Total count of transmitted frames shorter than the minimum 64 bytes, usually caused by collisions |
| **tx-too-short** (*integer*) | Total count of transmitted frames shorter than the minimum 64 bytes |
| **tx-rx-64** (*integer*) | Total count of transmitted and received 64 byte frames |
| **tx-rx-64-127** (*integer*) | Total count of transmitted and received 64 to 127 byte frames |
| **tx-rx-128-255** (*integer*) | Total count of transmitted and received 128 to 255 byte frames |
| **tx-rx-256-511** (*integer*) | Total count of transmitted and received 256 to 511 byte frames |
| **tx-rx-512-1023** (*integer*) | Total count of transmitted and received 512 to 1023 byte frames |
| **tx-rx-1024-max** (*integer*) | Total count of transmitted and received frames larger than 1024 bytes |
| **tx-single-collision** (*integer*) | Total count of transmitted frames that made only a single collision and were subsequently transmitted successfully |
| **tx-too-long** (*integer*) | Total count of transmitted packets that were larger than the maximum packet size |
| **tx-underrun** (*integer*) | Total count of underrun frames which can be caused when device resources are insufficient to transmit a certain frame |
| **tx-unicast** (*integer*) | Total count of transmitted unicast frames |

For example, the output of Ethernet stats on the hAP ac2 device:

```ros
[admin@MikroTik] > /interface/ethernet/print stats
                      name:           ether1 ether2         ether3        ether4 ether5
            driver-rx-byte:  182 334 805 898      0  5 836 927 820    24 895 692      0
          driver-rx-packet:    4 449 562 546      0  4 320 155 362       259 449      0
            driver-tx-byte:   15 881 099 971      0 70 502 669 211    60 498 056     53
          driver-tx-packet:       52 724 428      0     54 231 229       106 498      1
                  rx-bytes:  178 663 398 808      0  5 983 590 739 1 358 140 795      0
              rx-too-short:                0      0              0             0      0
                     rx-64:       12 749 144      0        362 459       125 917      0
                 rx-65-127:        9 612 406      0     20 366 513       292 189      0
                rx-128-255:        6 259 883      0      1 672 588       261 013      0
                rx-256-511:        2 950 578      0        211 380       278 147      0
               rx-512-1023:        3 992 258      0        185 666       163 241      0
              rx-1024-1518:      119 034 611      0      2 796 559       696 254      0
               rx-1519-max:                0      0              0             0      0
               rx-too-long:                0      0              0             0      0
              rx-broadcast:       12 025 189      0      1 006 377        64 178      0
                  rx-pause:                0      0              0             0      0
              rx-multicast:        4 687 869      0         36 188       220 136      0
              rx-fcs-error:                0      0              0             0      0
            rx-align-error:                0      0              0             0      0
               rx-fragment:                0      0              0             0      0
               rx-overflow:                0      0              0             0      0
                  tx-bytes:   16 098 535 973      0 72 066 425 886   225 001 772      0
                     tx-64:        1 063 375      0        924 855        37 877      0
                 tx-65-127:       26 924 514      0      2 442 200       959 209      0
                tx-128-255:       14 588 113      0        924 746       295 961      0
                tx-256-511:        1 323 733      0      1 036 515        33 252      0
               tx-512-1023:        1 287 464      0      2 281 554         3 625      0
              tx-1024-1518:        7 537 154      0     48 212 304        64 659      0
               tx-1519-max:                0      0              0             0      0
               tx-too-long:                0      0              0             0      0
              tx-broadcast:              590      0        145 800       823 038      0
                  tx-pause:                0      0              0             0      0
              tx-multicast:                0      0      1 039 243        41 716      0
               tx-underrun:                0      0              0             0      0
              tx-collision:                0      0              0             0      0
    tx-excessive-collision:                0      0              0             0      0
     tx-multiple-collision:                0      0              0             0      0
       tx-single-collision:                0      0              0             0      0
     tx-excessive-deferred:                0      0              0             0      0
               tx-deferred:                0      0              0             0      0
         tx-late-collision:                0      0              0             0      0
```
