---
sidebar_key: "wired-connections/ethernet"
sidebar_position: 1
title: "以太网"
description: "MikroTik RouterOS 支持从 10Mbps 到 100Gbps 的多种以太网接口，包括铜缆和光纤选项以及 combo 接口。它可用于控制链路速率、双工模式、自动协商，并可通过手动 advertise 设置配置 SFP/QSFP 接口，以精确指定链路模式。"
tags:
  - 'ethernet'
  - 'auto-negotiation'
  - 'link-modes'
source: https://manual.mikrotik.com/docs/wired-connections/ethernet
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:40:13.013Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "以太网"
---

MikroTik RouterOS 支持多种类型的以太网接口，涵盖铜双绞线上的 10Mbps 至 10Gbps 以太网、1Gbps、10Gbps、25Gbps 的 SFP/SFP+/SFP28 接口，以及 40Gbps、100Gbps、200Gbps、400Gbps 的 QSFP+/QSFP28/QSFP56/QSFP56-DD 接口。某些 RouterBoard 设备配备 combo 接口，该接口同时包含两种接口类型（例如双绞线以太网和 SFP/SFP+ 接口），允许选择最合适的选项或创建物理链路故障切换。通过 RouterOS，可以控制链路速率、自动协商、双工模式等各种以太网相关属性，监控收发器诊断信息，并查看大量以太网相关统计信息。

:::info
有关 MikroTik SFP 和 QSFP 类型接口及其兼容性的更多信息，请参阅[有线接口兼容性](/docs/wired-connections/mikrotik-wired-interface-compatibility)页面。
:::

## 自动协商与强制链路模式 {#auto-negotiation-and-forced-link-mode}

自动协商使链路两端就链路模式达成一致：速率和双工模式，某些链路还包括流量控制和前向纠错（FEC）。`advertise` 属性列出接口提供的链路模式。设置 `auto-negotiation=no`（强制模式）时，接口仅使用 `speed` 中设置的链路模式，另一端必须使用相同的链路模式。

两端如何达成一致取决于接口以及线缆或模块：

- **双绞线以太网（RJ45）：** 两端交换各自通告的链路模式，并使用双方都支持的最快速率模式。
- **CRS8xx 交换机上 25 Gbit/s 及更快速的直连铜缆（DAC）：** 端口使用 IEEE 802.3 Clause 73 自动协商。两端交换各自通告的链路模式和 FEC 模式，使用双方都通告的最快速链路模式，然后通过链路训练对链路进行调优。两端不需要具有相同的最快速模式。使用 `fec-mode=auto` 时，两端还会就 FEC 模式达成一致。这些端口仅协商 25 Gbit/s 及更快速的链路模式：对于 10 Gbit/s 链路，请在两端使用强制模式（参见[强制模式](/docs/wired-connections/ethernet#forced-mode)）。
- **其他 SFP 和 QSFP 链路以及光模块：** 两端不交换通告的链路模式。每一端都会尝试其通告的最快速链路模式，因此只有当两端具有相同的最快速通告模式时，链路才会建立。

在 CRS8xx DAC 链路上，协商和链路训练需要几秒钟，对于每通道 50 Gbit/s 的链路模式（如 `200G-baseCR4`）需要更长时间。如果未能建立链路，端口会自动重新开始自动协商。

### Auto-negotiation examples

CRS804 的一个端口通过 200G DAC 连接到服务器的 200 Gbit/s 网络适配器。该适配器通告了其支持的所有链路模式，最高至 `200G-baseCR4`。若要以 100 Gbit/s 运行链路，请在交换机端口上仅通告较低的模式：

```routeros
/interface/ethernet
set qsfp56-dd-1-1 advertise=25G-baseCR,100G-baseCR4
```

链路会以 `100G-baseCR4` 建立，这是两端均通告的最快模式。`/interface/ethernet/monitor qsfp56-dd-1-1` 显示 `auto-negotiation: done`、`rate: 100Gbps` 和 `fec: fec91`。

在不支持 Clause 73 自动协商的交换机的 SFP28 接口上，设备 A 通告 `10G-baseCR` 和 `25G-baseCR`，设备 B 仅通告 `10G-baseCR`。链路无法建立：设备 A 尝试 25 Gbit/s，而设备 B 仅支持 10 Gbit/s。请为两端设置相同的最快通告模式，例如在设备 B 上也设置 `25G-baseCR`，或在设备 A 上仅保留 `10G-baseCR`。

### Advertise

启用自动协商时，`advertise` 属性设置接口提供的链路模式。禁用自动协商时，`speed` 属性设置接口使用的单一链路模式。每个链路模式都包含双工模式，如下表所示。

| Link Modes (for advertise and speed properties) | Description |
| :-- | :-- |
| 10M-baseT-half | 10M twisted-pair half-duplex |
| 10M-baseT-full | 10M twisted-pair full-duplex |
| 100M-baseT-half | 100M twisted-pair half-duplex |
| 100M-baseT-full | 100M twisted-pair full-duplex |
| 100M-baseFX-full | 100M optical-fiber |
| 1G-baseT-half | 1G twisted-pair half-duplex |
| 1G-baseT-full | 1G twisted-pair full-duplex |
| 1G-baseX | 1G optical-fiber |
| 2.5G-baseT | 2.5G twisted-pair full-duplex |
| 2.5G-baseX | 2.5G optical-fiber |
| 5G-baseT | 5G twisted-pair full-duplex |
| 10G-baseT | 10G twisted-pair full-duplex |
| 10G-baseSR-LR | 10G optical-fiber |
| 10G-baseCR | 10G twinaxial-copper |
| 40G-baseSR4-LR4 | 4x10G optical-fiber |
| 40G-baseCR4 | 4x10G twinaxial-copper |
| 25G-baseSR-LR | 25G optical-fiber |
| 25G-baseCR | 25G twinaxial-copper |
| 50G-baseSR2-LR2 | 2x25G optical-fiber |
| 50G-baseCR2 | 2x25G twinaxial-copper |
| 100G-baseSR4-LR4 | 4x25G optical-fiber |
| 100G-baseCR4 | 4x25G twinaxial-copper |
| 50G-baseSR-LR | 50G optical-fiber |
| 50G-baseCR | 50G twinaxial-copper |
| 100G-baseSR2-LR2 | 2x50G optical-fiber |
| 100G-baseCR2 | 2x50G twinaxial-copper |
| 200G-baseSR4-LR4 | 4x50G optical-fiber |
| 200G-baseCR4 | 4x50G twinaxial-copper |
| 400G-baseSR8-LR8 | 8x50G optical-fiber |
| 400G-baseCR8 | 8x50G twinaxial-copper |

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

#### Green LED (Link/Speed)  

- 常亮 – 最高速率

#### Yellow/Amber LED (Activity/Speed)

- 常亮 - 链路已建立。
- 熄灭 – 无链路。
- 闪烁 – 正在传输数据。

### 强制模式 {#forced-mode}

当 `auto-negotiation=no` 时，接口仅使用 `speed` 中设置的链路模式和 `fec-mode` 中设置的 FEC 模式。在两端设置相同的链路模式和 FEC 模式。当两端无法协商链路模式时（例如 CRS8xx 交换机端口上的 10 Gbit/s DAC 链路），或自动配置因线缆或模块而失败时，使用强制模式。

当连接 DAC 线缆或光模块后，日志记录中出现警告消息时，例如：

```ros
10:20:47 interface,warning sfp-sfpplus1 module auto-initialization failed, try forced-mode
```

这可能表明已连接的线缆或模块的 EEPROM 校验和损坏或无效，从而导致自动连接配置失败。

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

为确保链路成功建立，链路两端应使用相同的 *fec-mode*。默认值为 *auto*，会禁用 FEC，但在两端协商 FEC 模式的情况除外：即 CRS8xx 交换机上速率达到 25 Gbit/s 及以上的 DAC 链路（参见[自动协商与强制链路模式](/docs/wired-connections/ethernet#auto-negotiation-and-forced-link-mode)）。可将其改为 *fec74*（也称为 FC-FEC）或 *fec91*（也称为 RS-FEC）。有关 FEC 模式选项的详细信息，请参阅[属性](/docs/wired-connections/ethernet#properties)说明。下表列出各链路模式及其支持的 FEC 模式：

| Link Modes (for advertise and speed properties) | Supported FEC modes |
| :-- | :-- |
| 40G-baseSR4-LR4 | fec74 |
| 40G-baseCR4 | fec74 |
| 25G-baseSR-LR | fec74, fec91\* |
| 25G-baseCR | fec74, fec91\* |
| 50G-baseSR2-LR2 | fec74, fec91 |
| 50G-baseCR2 | fec74, fec91 |
| 100G-baseSR4-LR4 | fec91 |
| 100G-baseCR4 | fec91 |
| 50G-baseSR-LR | fec91 (required) |
| 50G-baseCR | fec91 (required) |
| 100G-baseSR2-LR2 | fec91 (required) |
| 100G-baseCR2 | fec91 (required) |
| 200G-baseSR4-LR4 | fec91 (required) |
| 200G-baseCR4 | fec91 (required) |
| 400G-baseSR8-LR8 | fec91 (required) |
| 400G-baseCR8 | fec91 (required) |

:::warning
**注意**：CCR2004-1G-2XS-PCIe 设备不支持在 SFP28 接口上使用 fec91。
:::

## 属性 {#properties}

**Sub-menu:** `/interface/ethernet`

本节介绍以太网接口的配置选项。

| Property | Description |
| :-- | :-- |
| **advertise** (*link modes, see [Advertise](/docs/wired-connections/ethernet#advertise)*; Default: ) | Link modes that the interface offers, only applies when auto-negotiation is enabled. How the two ends use them depends on the interface and the cable or module (see [Auto-negotiation and Forced Link Mode](/docs/wired-connections/ethernet#auto-negotiation-and-forced-link-mode)). Advertising higher speeds than the actual interface supported speed can result in undefined behavior. Multiple options are allowed. |
| **arp** (*disabled \| enabled \| local-proxy-arp \| proxy-arp \| reply-only*; Default: **enabled**) | Address Resolution Protocol mode:<ul><li>disabled - the interface will not use ARP</li><li>enabled - the interface will use ARP</li><li>local-proxy-arp - the router performs proxy ARP on the interface and sends replies to the same interface</li><li>proxy-arp - the router performs proxy ARP on the interface and sends replies to other interfaces</li><li>reply-only - the interface will only reply to requests originated from matching IP address/MAC address combinations which are entered as static entries in the <a href="/docs/wired-connections/network-management/arp" rel="nofollow">ARP</a> table. No dynamic entries will be automatically stored in the ARP table. Therefore for communications to be successful, a valid static entry must already exist.</li></ul> |
| **arp-timeout** (*auto \| integer*; Default: **auto**) | How long the ARP record is kept in the ARP table after no packets are received from IP. Value `auto` equals the value of `arp-timeout` in IP/Settings, default is 30s. |
| **arp-accept** (*yes \| no*; Default: **no**) | Defines the behavior for accepting gratuitous ARP (GARP) frames received from devices that are not already present in the ARP table:<ul><li>no - new entries are not created in the ARP table</li><li>yes - new entries are created in the ARP table</li></ul> The setting is available since RouterOS version 7.25.1. |
| **auto-negotiation** (*yes \| no*; Default: **yes**) | When enabled, the interface agrees on a link mode with the other end from the modes in <code>advertise</code> (see <a href="#auto-negotiation-and-forced-link-mode">Auto-negotiation and Forced Link Mode</a>). When disabled, the interface uses only the link mode set in <code>speed</code>.<ul><li><strong>Note1:</strong> Auto-negotiation should not be disabled on one end only, otherwise Ethernet Interfaces may not work properly.</li><li><strong>Note2:</strong> Gigabit Ethernet and NBASE-T Ethernet links cannot work with auto-negotiation disabled.</li></ul> |
| **bandwidth** (*integer/integer*; Default: **unlimited/unlimited**) | Sets max rx/tx bandwidth in kbps that will be handled by an interface. TX limit is supported on all Atheros [switch-chip](/docs/bridging-and-switching/switch-chip-features) ports. RX limit is supported only on Atheros8327/QCA8337 switch-chip ports. |
| **cable-setting** (*default \| short \| standard*; Default: **default**) | Changes the cable length setting (only applicable to NS DP83815/6 cards) |
| **combo-mode** (*auto \| copper \| sfp*; Default: **auto**) | When auto mode is selected, the port that was first connected will establish the link. In case this link fails, the other port will try to establish a new link. In case of a reboot, any of the two ports can be running, it depends on which port will successfully establish the link first. When sfp mode is selected, the interface will only work through SFP/SFP+ cage. When copper mode is selected, the interface will only work through RJ45 Ethernet port. |
| **comment** (*string*; Default: ) | Descriptive name of an item |
| **disable-running-check** (*yes \| no*; Default: **yes**) | Disable running check. If this value is set to 'no', the router automatically detects whether the NIC is connected with a device in the network or not. The default value is 'yes' because older NICs do not support it. (relevant only to CHR and x86) |
| **fec-mode**(*auto \| fec74 \| fec91 \| off;* Default: **auto**) | Changes Forward Error Correction (FEC) mode for SFP28, QSFP+ and QSFP28 interfaces. The same mode should be used on both link ends, otherwise FEC mismatch could result in non-working link or even false link-ups. <br/><strong>It is recommended to enable FEC, particularly when creating a link between CRS3xx, CRS5xx series switches. Some optical modules might rely on FEC functionality in MACs.</strong><br/><ul><li>auto - the two ends negotiate the FEC mode on DAC links at 25 Gbit/s and faster on CRS8xx switches. Elsewhere, the same as off</li><li>fec74 - enables IEEE 802.3 clause 74 FEC (aka FC-FEC), can be used with 25Gbps, 40Gbps and 50Gbps link modes</li><li>fec91 - enables IEEE 802.3 clause 91 FEC (aka RS-FEC), can be used with 25Gbps, 50Gbps, 100Gbps, 200Gbps and 400Gbps link modes</li><li>off - disables FEC.</li></ul> |
| **tx-flow-control** (*on \| off \| auto*; Default: **off**) | When set to on, the port will generate pause frames to the upstream device to temporarily stop the packet transmission. Pause frames are only generated when some router's output interface is congested and packets cannot be transmitted anymore. **auto** is the same as **on** except when auto-negotiation=yes flow control status is resolved by taking into account what the other end advertises. |
| **rx-flow-control** (*on \| off \| auto*; Default: **off**) | When set to on, the port will process received pause frames and suspend transmission if required. **auto** is the same as **on** except when auto-negotiation=yes flow control status is resolved by taking into account what other end advertises. |
| **l2mtu** (*integer [0..65536]*; Default: ) | Layer2 Maximum transmission unit. [Read more](/docs/hardware/mtu-in-routeros). |
| **mac-address** (*MAC*; Default: ) | Media Access Control number of an interface. |
| **mdix-enable** (*yes \| no*; Default: **yes**) | Whether the MDI/X auto cross over cable correction feature is enabled for the port (Hardware specific, e.g. ether1 on RB500 can be set to yes/no. Fixed to 'yes' on other hardware.) |
| **mtu** (*integer [0..65536]*; Default: **1500**) | Layer3 Maximum transmission unit |
| **name** (*string*; Default: ) | Name of an interface |
| **orig-mac-address** (*read-only: MAC*; Default: ) | Original Media Access Control number of an interface. |
| **passthrough-interface** (*interface*; Default: ) | Sets an interface in passthrough mode on the CCR2004-1G-2XS-PCIe device. By default, the PCIe interface will show up as four virtual Ethernet interfaces. Two interfaces in passthrough mode to the 25G SFP28 cages. The remaining two virtual Ethernet-PCIe interfaces are bridged with the Gigabit Ethernet port for management access. |
| **poe-out** (*auto-on \| forced-on \| off*; Default: **off**) | Poe Out settings. [`Read more`](/docs/hardware/poe-out). |
| **poe-priority** (*integer [0..99]*; Default: ) | Poe Out settings. [`Read more`](/docs/hardware/poe-out). |
| **sfp-shutdown-temperature** (*integer*; Default: **95** \| **80**) | The temperature in Celsius at which the interface will be temporarily turned off due to too high detected SFP module temperature (introduced v6.48). The default value for SFP/SFP+/SFP28 interfaces is 95, and for QSFP+/QSFP28 interfaces 80 (introduced v7.6). |
| **sfp-rate-select**(*high \| low*; Default: **high**) | Allows control of the rate select pin for SFP ports. |
| **speed** (*link mode, see [Advertise](/docs/wired-connections/ethernet#advertise)*; Default: ) | Sets the link mode of the interface, only applies when auto-negotiation is disabled. Setting higher speeds than the actual interface supported speed can result in undefined behavior. Single option is allowed. |

**Read-only properties**

| 属性 | 说明 |
| :-- | :-- |
| **running** (*yes \| no*) | 接口是否正在运行。注意，某些接口没有 running 检查，它们始终报告为“running”。 |
| **slave** (*yes \| no*) | 接口是否配置为另一个接口的从属接口（例如 [Bonding](/docs/high-availability-solutions/bonding) 或 [Bridge](/docs/bridging-and-switching)） |
| **switch** (*integer*) | 交换机芯片接口所属的 ID。 |

## 菜单专用命令 {#menu-specific-commands}

| 属性 | 说明 |
| :-- | :-- |
| **blink**（*[id, name]*） | 使以太网 LED 闪烁 |
| **monitor**（*[id, name]*） | 监控以太网状态。[了解更多](/docs/wired-connections/ethernet#monitor)。 |
| **reset-counters**（*[id, name]*） | 重置统计计数器。[了解更多](/docs/wired-connections/ethernet#stats)。 |
| **reset-mac-address**（*[id, name]*） | 将 MAC 地址重置为厂商默认值。 |
| **cable-test**（*string*） | 显示检测到的线对问题。[`Read More`](/docs/wired-connections/ethernet#detect-cable-problems)。 |

## Monitor

要查看当前链路速率及其他以太网相关属性，或查看收发器的详细诊断信息，请使用 `/interface/ethernet/monitor` 命令。不同类型接口（例如双绞线以太网接口或 SFP 接口）或不同收发器（例如 SFP 和 QSFP）显示的信息可能有所不同。

### 属性 {#properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **advertising**（*链路模式*） | 接口通告的链路模式。仅当启用自动协商时生效。 |
| **auto-negotiation**（*disabled \| done \| failed \| incomplete*） | 当前自动协商状态：<ul><li>disabled - 已禁用协商</li><li>done - 协商已完成</li><li>failed - 协商失败</li><li>incomplete - 协商尚未完成</li></ul> |
| **default-cable-settings**（*short \| standard*） | 默认线缆长度设置（仅适用于 NS DP83815/6 网卡）<ul><li>short - 支持短线缆</li><li>standard - 支持标准线缆</li></ul> |
| **fec**（*fec74 \| fec91 \| off*） | 当前 FEC 模式。 |
| **full-duplex**（*yes \| no*） | 数据是否同时双向传输 |
| **link-partner-advertising**（*链路模式*） | 链路对端通告的链路模式。仅当启用自动协商时生效。 |
| **rate**（*10Mbps \| 100Mbps \| 1Gbps \| 2.5Gbps \| 5Gbps \| 10Gbps \| 25Gbps \| 40Gbps \| 50Gbps \| 100Gbps \| 200Gbps \| 400Gbps*） | 连接的实际数据速率。 |
| **status**（*link-ok \| no-link \| unknown*） | 接口的当前链路状态<ul><li>link-ok - 网卡已连接到网络</li><li>no-link - 网卡未连接到网络</li><li>unknown - 无法识别连接状态（网卡不上报连接状态时）</li></ul> |
| **tx-flow-control**（*yes \| no*） | 是否使用 TX 流控 |
| **rx-flow-control**（*yes \| no*） | 是否使用 RX 流控 |
| **combo-state**（*copper \| sfp*） | combo 接口使用的 combo 模式 |
| **sfp-module-present**（*yes \| no*） | 笼中是否插有收发器 |
| **sfp-rx-loss**（*yes \| no*） | 是否丢失接收信号 |
| **sfp-tx-fault**（*yes \| no*） | 收发器发射端是否处于故障状态 |
| **sfp-type**（*SFP/SFP+/SFP28/SFP56 \| DWDM-SFP/SFP+ \| QSFP \| QSFP+ \| QSFP28/QSFP56 \| QSFPDD*） | 所使用的收发器类型 |
| **sfp-cmis-revision** *(string)* | 收发器 CMIS 修订号 |
| **sfp-connector-type**（*SC \| LC \| optical-pigtail \| copper-pigtail \| multifiber-parallel-optic-1x12 \| multifiber-parallel-optic-1x16 \| no-separable-connector \| RJ45*） | 所使用的收发器连接器类型 |
| **sfp-link-length-9um**（*m*） | 收发器支持的单模 9/125um 光纤链路长度 |
| **sfp-link-length-sm** *(km)* | 收发器支持的单模光纤链路长度 |
| **sfp-link-length-om3** *(m)* | 收发器支持的多模（OM3）链路长度 |
| **sfp-link-length-om4** *(m)* | 收发器支持的多模（OM4）链路长度 |
| **sfp-link-length-om5** *(m)* | 收发器支持的多模（OM5）链路长度 |
| **sfp-link-length-om2** *(m)* | 收发器支持的多模 50/125um 光纤（OM2）链路长度 |
| **sfp-link-length-om1** *(m)* | 收发器支持的多模 62.5/125um 光纤（OM1）链路长度 |
| **sfp-link-length-copper** *(m)* | 铜缆收发器支持的链路长度 |
| **sfp-vendor-name**（*string*） | 收发器制造商 |
| **sfp-vendor-part-number**（*string*） | 收发器部件号 |
| **sfp-vendor-revision**（*string*） | 收发器修订号 |
| **sfp-vendor-serial**（*string*） | 收发器序列号 |
| **sfp-manufacturing-date**（*date*） | 收发器生产日期 |
| **sfp-power-class** *(string)* | 收发器功率等级 |
| **sfp-max-power** *(W)* | 收发器最大功耗 |
| **sfp-wavelength**（*nm*） | 收发器发射端光信号波长 |
| **sfp-temperature***(C)* | 收发器温度 |
| **sfp-supply-voltage** *(V)* | 收发器供电电压 |
| **sfp-tx-bias-current** *(mA)* | 收发器 TX 偏置电流 |
| **sfp-tx-power** *(dBm)* | 收发器发射光功率 |
| **sfp-rx-power** *(dBm)* | 收发器接收光功率 |
| **sfp-supported**(*10M-baseT-half \| 10M-baseT-full\| 100M-baseT-half \| 100M-baseT-full \| 1G-baseT-half \| 1G-baseT-full \| 1G-baseX \| 2.5G-baseT \| 2.5G-baseX \| 5G-baseT \| 10G-baseT \| 10G-baseSR-LR \| 10G-baseCR \| 40G-baseSR4-LR4 \| 40G-baseCR4 \| 25G-baseSR-LR \| 25G-baseCR \| 50G-baseSR2-LR2 \| 50G-baseCR2 \| 100G-baseSR4-LR4 \| 100G-baseCR4 \| 50G-baseSR-LR \| 50G-baseCR \| 100G-baseSR2-LR2 \| 100G-baseCR2 \| 200G-baseSR4-LR4 \| 200G-baseCR4 \| 400G-baseSR8-LR8 \| 400G-baseCR8*) | 模块支持的链路模式。该属性仅适用于部分设备。 |
| **supported**（*10M-baseT-half \| 10M-baseT-full\| 100M-baseT-half \| 100M-baseT-full \| 1G-baseT-half \| 1G-baseT-full \| 1G-baseX \| 2.5G-baseT \| 2.5G-baseX \| 5G-baseT \| 10G-baseT \| 10G-baseSR-LR \| 10G-baseCR \| 40G-baseSR4-LR4 \| 40G-baseCR4 \| 25G-baseSR-LR \| 25G-baseCR \| 50G-baseSR2-LR2 \| 50G-baseCR2 \| 100G-baseSR4-LR4 \| 100G-baseCR4 \| 50G-baseSR-LR \| 50G-baseCR \| 100G-baseSR2-LR2 \| 100G-baseCR2 \| 200G-baseSR4-LR4 \| 200G-baseCR4 \| 400G-baseSR8-LR8 \| 400G-baseCR8*） | 显示接口硬件支持的链路模式能力。 |
| **eeprom-checksum** *(good \| bad)* | EEPROM 校验和是否正确 |
| **eeprom** *(hex dump)* | 收发器的原始 EEPROM 数据 |

以太网状态示例输出：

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

SFP 状态示例输出：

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

## 检测线缆问题 {#detect-cable-problems}

如果电缆另一端未插接，因而处于“no-link”状态，电缆测试可以检测问题或测量大致电缆长度。RouterOS 将显示：

- 哪一对电缆线对损坏
- 到问题点的距离
- 电缆具体如何损坏——短路还是断路

如果另一端只是未插接，这也同样有效——在这种情况下，将显示电缆总长度。

以下是一个示例输出：

```ros
[admin@CCR] > interface ethernet cable-test ether2 
name: ether2 
status: no-link 
cable-pairs: open:4,open:4,open:4,open:4
```

在上面的示例中，线缆并未短路，而是在 4 米处“开路”；所有线缆对在距交换芯片相同距离处均存在相同故障。

目前，`cable-test` 已在以下设备上实现：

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
目前，Combo 端口不支持 `cable-test`。
:::

## 统计信息 {#stats}

使用 `/interface/ethernet/print stats` 命令，可以查看各种与以太网相关的统计信息。由于以太网驱动不同，RouterBoard 设备之间的统计信息列表可能有所差异。下表列出了所有 RouterBoard 设备上可用的全部计数器。大多数以太网统计信息可通过 [SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp) 和 MIKROTIK-MIB 远程监控。

| 属性 | 说明 |
| :-- | :-- |
| **driver-rx-byte** (*integer*) | 设备 CPU 接收到的字节总数 |
| **driver-rx-packet** (*integer*) | 设备 CPU 接收到的数据包总数 |
| **driver-tx-byte** (*integer*) | 设备 CPU 发送的字节总数 |
| **driver-tx-packet** (*integer*) | 设备 CPU 发送的数据包总数 |
| **fc-fec-block-corrected** (*integer*) | FC-FEC 纠正块总数。仅在使用 fec74 模式时适用。 |
| **fc-fec-block-uncorrected** (*integer*) | FC-FEC 未纠正块总数。仅在使用 fec74 模式时适用。 |
| **fc-fec-rx-block** (*integer*) | FC-FEC 接收块总数。仅在使用 fec74 模式时适用。 |
| **rs-fec-corrected** (*integer*) | RS-FEC 纠正码字总数。仅在使用 fec91 模式时适用。 |
| **rs-fec-symbol-error** (*integer*) | RS-FEC 符号错误总数。仅在使用 fec91 模式时适用。 |
| **rs-fec-uncorrected** (*integer*) | RS-FEC 未纠正码字总数。仅在使用 fec91 模式时适用。 |
| **rx-64** (*integer*) | 接收到的 64 字节帧总数 |
| **rx-65-127** (*integer*) | 接收到的 65 至 127 字节帧总数 |
| **rx-128-255** (*integer*) | 接收到的 128 至 255 字节帧总数 |
| **rx-256-511** (*integer*) | 接收到的 256 至 511 字节帧总数 |
| **rx-512-1023** (*integer*) | 接收到的 512 至 1023 字节帧总数 |
| **rx-1024-1518** (*integer*) | 接收到的 1024 至 1518 字节帧总数 |
| **rx-1519-max** (*integer*) | 接收到的大于 1519 字节的帧总数 |
| **rx-align-error** (*integer*) | 接收到的对齐错误事件总数 - 位未按八位组边界对齐的数据包 |
| **rx-broadcast** (*integer*) | 接收到的广播帧总数 |
| **rx-bytes** (*integer*) | 接收到的字节总数 |
| **rx-carrier-error** (*integer*) | 接收到的带载波侦听错误的帧总数 |
| **rx-code-error** (*integer*) | 接收到的带编码错误的帧总数 |
| **rx-control** (*integer*) | 接收到的控制帧或暂停帧总数 |
| **rx-error-events** (*integer*) | 接收到的带活动错误事件的帧总数 |
| **rx-fcs-error** (*integer*) | 接收到的校验和错误的帧总数 |
| **rx-fragment** (*integer*) | 接收到的分片帧总数（与 IP 分片无关） |
| **rx-ip-header-checksum-error** (*integer*) | 接收到的 IP 头校验和错误的帧总数 |
| **rx-jabber** (*integer*) | 接收到的超长包总数 - 传输长度超过最大数据包长度的数据包 |
| **rx-length-error** (*integer*) | 接收到的帧长度错误的帧总数 |
| **rx-multicast** (*integer*) | 接收到的组播帧总数 |
| **rx-overflow** (*integer*) | 接收到的溢出帧总数，当设备资源不足以接收某个帧时可能发生 |
| **rx-pause** (*integer*) | 接收到的暂停帧总数 |
| **rx-runt** (*integer*) | 接收到的短于最小 64 字节的帧总数，通常由冲突引起 |
| **rx-tcp-checksum-error** (*integer*) | 接收到的 TCP 头校验和错误的帧总数 |
| **rx-too-long** (*integer*) | 接收到的超过网络设备支持的最大帧大小的帧总数，请参阅 max-l2mtu 属性 |
| **rx-too-short** (*integer*) | 接收到的短于最小 64 字节的帧总数 |
| **rx-udp-checksum-error** (*integer*) | 接收到的 UDP 头校验和错误的帧总数 |
| **rx-unicast** (*integer*) | 接收到的单播帧总数 |
| **rx-unknown-op** (*integer*) | 接收到的未知以太网协议的帧总数 |
| **tx-64** (*integer*) | 发送的 64 字节帧总数 |
| **tx-65-127** (*integer*) | 发送的 65 至 127 字节帧总数 |
| **tx-128-255** (*integer*) | 发送的 128 至 255 字节帧总数 |
| **tx-256-511** (*integer*) | 发送的 256 至 511 字节帧总数 |
| **tx-512-1023** (*integer*) | 发送的 512 至 1023 字节帧总数 |
| **tx-1024-1518** (*integer*) | 发送的 1024 至 1518 字节帧总数 |
| **tx-1519-max** (*integer*) | 发送的大于 1519 字节的帧总数 |
| **tx-align-error** (*integer*) | 发送的对齐错误事件总数 - 位未按八位组边界对齐的数据包 |
| **tx-broadcast** (*integer*) | 发送的广播帧总数 |
| **tx-bytes** (*integer*) | 发送的字节总数 |
| **tx-collision** (*integer*) | 发生冲突的发送帧总数 |
| **tx-control** (*integer*) | 发送的控制帧或暂停帧总数 |
| **tx-deferred** (*integer*) | 由于介质已被占用而在首次发送尝试时延迟的发送帧总数 |
| **tx-drop** (*integer*) | 由于输出队列已满而被丢弃的发送帧总数 |
| **tx-excessive-collision** (*integer*) | 已发生多次冲突且始终未能成功发送的发送帧总数 |
| **tx-excessive-deferred** (*integer*) | 由于介质已被占用而延迟过长时间的发送帧总数 |
| **tx-fcs-error** (*integer*) | 发送的校验和错误的帧总数 |
| **tx-fragment** (*integer*) | 发送的分片帧总数（与 IP 分片无关） |
| **tx-carrier-sense-error** (*integer*) | 发送的带载波侦听错误的帧总数 |
| **tx-late-collision** (*integer*) | 在已发送一半之后发生冲突的发送帧总数 |
| **tx-multicast** (*integer*) | 发送的组播帧总数 |
| **tx-multiple-collision** (*integer*) | 发生一次以上冲突并随后成功发送的帧总数 |
| **tx-overflow** (*integer*) | 发送的溢出帧总数 |
| **tx-pause** (*integer*) | 发送的暂停帧总数 |
| **tx-all-queue-drop-byte** (*integer*) | 被所有输出队列丢弃的发送字节总数 |
| **tx-all-queue-drop-packet** (*integer*) | 被所有输出队列丢弃的发送数据包总数 |
| **tx-queueX-byte** (*integer*) | 某个队列上的发送字节总数，**X** 应替换为队列编号 |
| **tx-queueX-packet** (*integer*) | 某个队列上的发送帧总数，**X** 应替换为队列编号 |
| **tx-runt** (*integer*) | 发送的短于最小 64 字节的帧总数，通常由冲突引起 |
| **tx-too-short** (*integer*) | 发送的短于最小 64 字节的帧总数 |
| **tx-rx-64** (*integer*) | 发送和接收的 64 字节帧总数 |
| **tx-rx-64-127** (*integer*) | 发送和接收的 64 至 127 字节帧总数 |
| **tx-rx-128-255** (*integer*) | 发送和接收的 128 至 255 字节帧总数 |
| **tx-rx-256-511** (*integer*) | 发送和接收的 256 至 511 字节帧总数 |
| **tx-rx-512-1023** (*integer*) | 发送和接收的 512 至 1023 字节帧总数 |
| **tx-rx-1024-max** (*integer*) | 发送和接收的大于 1024 字节的帧总数 |
| **tx-single-collision** (*integer*) | 仅发生一次冲突并随后成功发送的帧总数 |
| **tx-too-long** (*integer*) | 发送的超过最大数据包长度的数据包总数 |
| **tx-underrun** (*integer*) | 欠载运行帧总数，当设备资源不足以发送某个帧时可能发生 |
| **tx-unicast** (*integer*) | 发送的单播帧总数 |

例如，hAP ac2 设备上的以太网统计信息输出：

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
