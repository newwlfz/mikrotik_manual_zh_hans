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
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "以太网"
---

MikroTik RouterOS 支持多种类型的以太网接口，包括从 10Mbps 到 10Gbps 的铜质双绞线以太网、1Gbps、10Gbps、25Gbps SFP/SFP+/SFP28 接口以及 40Gbps、100Gbps、200Gbps、400Gbps QSFP+/QSFP28/QSFP56/QSFP56-DD 接口。部分 RouterBOARD 设备配有 combo 接口，该接口同时包含两种接口类型（例如铜质双绞线以太网和 SFP/SFP+ 接口），可选择最合适的类型，或建立物理链路故障转移。RouterOS 可控制链路速率、自动协商和双工模式等以太网属性，并显示收发器诊断信息和大量以太网统计信息。

:::info
有关 MikroTik SFP 和 QSFP 接口及其兼容性，请参阅 [MikroTik 有线接口兼容性](./mikrotik-wired-interface-compatibility.md)。
:::

## 自动协商与强制链路模式 {#auto-negotiation-and-forced-link-mode}

自动协商使链路两端就链路模式达成一致：速率和双工模式，某些链路还包括流量控制和前向纠错（FEC）。`advertise` 属性列出接口提供的链路模式。设置 `auto-negotiation=no`（强制模式）时，接口仅使用 `speed` 中设置的链路模式，另一端必须使用相同的链路模式。

两端如何达成一致取决于接口以及线缆或模块：

- **铜质双绞线以太网（RJ45）：** 两端交换各自通告的链路模式，并使用双方都支持的最快速率模式。
- **CRS8xx 交换机上 25 Gbit/s 及更高速率的直连铜缆（DAC）：** 端口使用 IEEE 802.3 Clause 73 自动协商。两端交换各自通告的链路模式和 FEC 模式，使用双方都通告的最快链路模式，然后通过链路训练调整链路。两端不必具有相同的最快模式。使用 `fec-mode=auto` 时，两端还会就 FEC 模式达成一致。这些端口仅协商 25 Gbit/s 及更高速率的链路模式：如需 10 Gbit/s 链路，请在两端使用强制模式（参见[强制模式](./ethernet.md#forced-mode)）。
- **其他 SFP 和 QSFP 链路以及光模块：** 两端不交换通告的链路模式。每一端都会尝试其通告的最快链路模式，因此只有当两端通告的最快模式相同时链路才会建立。

在 CRS8xx DAC 链路上，协商和链路训练需要几秒钟，对于每通道 50 Gbit/s 的链路模式（如 `200G-baseCR4`）需要更长时间。如果未能建立链路，端口会自动重新开始自动协商。

### 自动协商示例 {#auto-negotiation-examples}

CRS804 的一个端口通过 200G DAC 连接到服务器的 200 Gbit/s 网络适配器。该适配器通告了其支持的所有链路模式，最高至 `200G-baseCR4`。若要以 100 Gbit/s 运行链路，请在交换机端口上仅通告较低的模式：

```routeros
/interface/ethernet
set qsfp56-dd-1-1 advertise=25G-baseCR,100G-baseCR4
```

链路会以 `100G-baseCR4` 建立，这是两端均通告的最快模式。`/interface/ethernet/monitor qsfp56-dd-1-1` 显示 `auto-negotiation: done`、`rate: 100Gbps` 和 `fec: fec91`。

在不支持 Clause 73 自动协商的交换机的 SFP28 接口上，设备 A 通告 `10G-baseCR` 和 `25G-baseCR`，设备 B 仅通告 `10G-baseCR`。链路无法建立：设备 A 尝试 25 Gbit/s，而设备 B 仅支持 10 Gbit/s。请为两端设置相同的最快通告模式，例如在设备 B 上也设置 `25G-baseCR`，或在设备 A 上仅保留 `10G-baseCR`。

### Advertise

启用自动协商时，`advertise` 属性设置接口提供的链路模式。禁用自动协商时，`speed` 属性设置接口使用的单一链路模式。每个链路模式都包含双工模式，如下表所示。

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

**传输速率**：第一个数字后跟 “M” 或 “G”（例如 10M、100M、1G），表示以兆比特每秒或吉比特每秒为单位的数据传输速率。

**接口类型**：“base” 之后的符号表示接口类型：

- **T**：表示双绞线布线，其后为双工模式（half 或 full）。
- **SR-LR**：表示“短距离”和“长距离”光模块，还包括 LRM、ER 和 ZR 等其他变体。这些链路模式应与光模块配合使用。
- **CR**：表示双轴铜缆，与直接连接电缆（DAC）配合使用。对于 1Gbps DAC，适用的链路模式为 1G-baseX。
- **FX：** 表示基于光纤电缆的快速以太网。还包括 LX——长波长标准。

**线路数量**：

- **SR2-LR2/CR2**：表示两条线路。
- **SR4-LR4/CR4**：表示四条线路。
- **SR8-LR8/CR8：** 表示八条线路。
:::

手动设置 `advertise` 之前，请使用 `/interface/ethernet/monitor` 检查接口支持哪些链路模式：`supported` 列出接口的链路模式，`sfp-supported` 列出模块的链路模式。`advertising` 显示 RouterOS 自动设置的链路模式，即接口和模块都支持的链路模式。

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
多通道链路模式（`50G-baseCR2`、`50G-baseSR2-LR2`）无法在单通道接口（SFP28/SFP56）上配置。

所有 MikroTik 产品均禁用了 IEEE 802.3az 节能以太网（EEE），且没有可用于启用它的设置。
:::

### 以太网 LED 行为 {#ethernet-led-behavior}

#### 绿色 LED（链路/速度） {#green-led-linkspeed}

- 常亮 – 最高速率

#### 黄色/琥珀色 LED（活动/速率） {#yellowamber-led-activityspeed}

- 常亮 - 链路已建立。
- 熄灭 – 无链路。
- 闪烁 – 正在传输数据。

### 强制模式 {#forced-mode}

当 `auto-negotiation=no` 时，接口仅使用 `speed` 中设置的链路模式和 `fec-mode` 中设置的 FEC 模式。在两端设置相同的链路模式和 FEC 模式。当两端无法协商链路模式时（例如 CRS8xx 交换机端口上的 10 Gbit/s DAC 链路），或自动配置因线缆或模块而失败时，使用强制模式。

不要只在一端强制设置链路模式。在以下示例中，`ether2` 被强制设置为 100 Mbit/s 全双工，而网线的另一端 `ether3` 仍使用自动协商：

```ros
/interface/ethernet/set ether2 auto-negotiation=no speed=100M-baseT-full
```

链路以 100 Mbit/s 建立，但 `ether3` 以半双工运行（`full-duplex: no`）：

```ros
[admin@MikroTik] > /interface/ethernet/monitor ether3 once
                      name: ether3
                    status: link-ok
          auto-negotiation: done
                      rate: 100Mbps
               full-duplex: no
           tx-flow-control: no
           rx-flow-control: no
                 supported: 10M-baseT-half
                            10M-baseT-full
                            100M-baseT-half
                            100M-baseT-full
                            1G-baseT-half
                            1G-baseT-full
               advertising: 10M-baseT-half
                            10M-baseT-full
                            100M-baseT-half
                            100M-baseT-full
                            1G-baseT-half
                            1G-baseT-full
  link-partner-advertising: 100M-baseT-half
```

在两端设置相同的链路模式，或在两端都保留自动协商并使用 `advertise` 限制速率，例如 `advertise=100M-baseT-full`。禁用自动协商时不支持千兆和 NBASE-T 双绞线链路。

连接 DAC 线缆或光模块后，如果日志中出现如下警告：

```ros
10:20:47 interface,warning sfp-sfpplus1 module auto-initialization failed, try forced-mode
```

这可能表明已连接的线缆或模块的 EEPROM 校验和损坏或无效，从而导致自动连接配置失败。

在此类情况下，手动设置链路模式有助于建立可用链路。强制端口设置示例：

- 用于 DAC 线缆以及 1G/10G/25G 的连接速度。

```ros
/interface/ethernet
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=1G-baseX
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=10G-baseCR
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=25G-baseCR
```

:::info
请选择 DAC 线缆支持的链路模式，并参阅线缆规格。
:::

- 适用于光模块及 1G/10G/25G 连接速率。

```ros
/interface/ethernet
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=1G-baseX
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=10G-baseSR-LR
set [ find default-name=sfp-sfpplus1 ] auto-negotiation=no speed=25G-baseSR-LR
```

:::warning
请选择光模块支持的链路模式，并参阅模块规格。

EEPROM 校验和错误的模块在 Ethernet monitor 中不显示 EEPROM 信息，因此也不显示其 DDM 值。
:::

### FEC

FEC（Forward Error Correction）是一种数字信号处理方法，它通过在发送端的数据中添加信息（校验位）来改善 SFP28、QSFP+ 和 QSFP28 链路的误码率。接收端随后利用这些信息检测并纠正传输过程中可能引入的错误。

为确保链路成功建立，请在链路两端使用相同的 `fec-mode`。默认值 `auto` 会禁用 FEC，但两端协商 FEC 模式的情况除外：在 CRS8xx 交换机上速率达到 25 Gbit/s 及以上的 DAC 链路（请参阅[自动协商和强制链路模式](./ethernet.md#auto-negotiation-and-forced-link-mode)）。可将其改为 `fec74`（也称为 FC-FEC）或 `fec91`（也称为 RS-FEC）。有关 FEC 模式选项的更多信息，请参阅 [`/interface/ethernet` CLI 参考](./ethernet.md)中的 `fec-mode`。下表列出链路模式和支持的 FEC 模式：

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
CCR2004-1G-2XS-PCIe 不支持在 SFP28 接口上使用 `fec91`。
:::

## Monitor

要查看当前链路速率和其他以太网属性，或查看收发器的详细诊断信息，请使用 `/interface/ethernet/monitor` 命令。不同接口类型（例如双绞线以太网或 SFP 接口）和不同收发器（例如 SFP 和 QSFP）显示的信息有所不同。

各值的含义请参阅 [`/interface/ethernet/monitor` CLI 参考](/docs/wired-connections/docs/cli-reference/interface/ethernet/monitor)。

以太网状态示例输出：

```ros
[admin@MikroTik] > /interface/ethernet/monitor ether2 once
                      name: ether2
                    status: link-ok
          auto-negotiation: done
                      rate: 1Gbps
               full-duplex: yes
           tx-flow-control: no
           rx-flow-control: no
                 supported: 10M-baseT-half
                            10M-baseT-full
                            100M-baseT-half
                            100M-baseT-full
                            1G-baseT-half
                            1G-baseT-full
               advertising: 10M-baseT-half
                            10M-baseT-full
                            100M-baseT-half
                            100M-baseT-full
                            1G-baseT-half
                            1G-baseT-full
  link-partner-advertising: 10M-baseT-half
                            10M-baseT-full
                            100M-baseT-half
                            100M-baseT-full
                            1G-baseT-half
                            1G-baseT-full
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

在其他一端拔出时同样有效：此时显示的是电缆总长度。

以下是一个示例输出：

```ros
[admin@CCR] > interface ethernet cable-test ether2 
name: ether2 
status: no-link 
cable-pairs: open:4,open:4,open:4,open:4
```

在此示例中，电缆未短路，而是在 4 米处“断路”；所有线对在与交换芯片距离相同的位置出现相同故障。

`cable-test` 在以下设备上实现：

| 设备 |  |  |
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
`cable-test` 在 combo 端口上不受支持。
:::

## 统计信息 {#stats}

`/interface/ethernet/print stats` 命令显示大量以太网统计信息。由于以太网驱动程序不同，各设备的统计信息列表也有所差异。大多数以太网统计信息可通过 [SNMP](../diagnostics-monitoring-and-troubleshooting/snmp.md) 和 MIKROTIK-MIB 远程监控。

计数器在 [`/interface/ethernet` CLI 参考](./ethernet.md) 的只读参数中说明。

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

有关所有参数，请参阅 [`/interface/ethernet` CLI 参考](./ethernet.md)。
