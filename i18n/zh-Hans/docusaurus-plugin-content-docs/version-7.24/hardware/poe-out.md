---
title: "PoE"
description: 'This page documents PoE (Power over Ethernet) on MikroTik devices: supported standards and power classes, configuring and monitoring PoE out (PSE) and PoE in (PD) ports in RouterOS and SwOS, logging, warnings, examples and troubleshooting.'
tags:
  - 'poe'
  - 'power-over-ethernet'
source: https://manual.mikrotik.com/docs/7.24/hardware/poe-out
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T15:02:38.837Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

本页介绍 MikroTik 设备上的 PoE（Power over Ethernet）：通过 **PoE out** 端口为其他设备供电（设备充当 PSE，即供电设备），以及在某些型号上通过 **PoE in** 端口接受供电（设备充当 PD，即受电设备）。MikroTik 设备采用 RJ45 mode B 引脚排列进行供电，PoE 通过引脚 4 和 5（+）以及引脚 7 和 8（-）提供。

## MikroTik 支持的 PoE 标准 {#mikrotik-supported-poe-standards}

MikroTik 设备可支持以下 PoE 标准中的部分或全部——既可为其他设备供电（PoE out，设备充当 PSE），在某些型号上也可自身受电（PoE in，设备充当 PD）：

- **Passive PoE（最高 30 V）**：PSE（Power Sourcing Equipment，供电设备）与 PD（Powered Device，受电设备）之间不进行协商的 PoE。PoE out 端口输出的电压与提供给 PSE 自身的电压相同。适用于支持最高 30 V 输入电压的设备。（例如 [hEX PoE lite](https://mikrotik.com/product/RB750UPr2)、[RB3011UiAS-RM](https://mikrotik.com/product/RB3011UiAS-RM)、[RB2011iL-IN](https://mikrotik.com/product/RB2011iL-IN)。）

- **最高 57 V 的 Passive PoE** - 与低压（最高 30 V）Passive PoE 的工作方式相同，但还可以通过 PoE 端口输出或接受更高的电压。对于 PoE out，输出电压取决于连接到 PSE 的电源。它还可以为兼容 af/at 的 PD 供电，这些 PD 通过 4,5 (+) 和 7,8 (-) 线对取电，且不需要 PoE 协商。（例如 [cAP ac](https://mikrotik.com/product/cap_ac)、[hAP ac](https://mikrotik.com/product/RB962UiGS-5HacT2HnT)、[wsAP ac lite](https://mikrotik.com/product/wsap_ac_lite)。）

- **IEEE Standards 802.3af/at** - 也称为 PoE（802.3af，Type 1）和 PoE+（802.3at，Type 2），这些 IEEE 标准可确保不同厂商之间的兼容性。支持这些标准的 PSE 可以为 Type 1 和 Type 2 的 PD 供电，而支持这些标准的 PD 也可由任何兼容的 PSE 供电。（例如 [CRS112-8P-4S-IN](https://mikrotik.com/product/crs112_8p_4s_in)、[CRS328-24P-4S+RM](https://mikrotik.com/product/crs328_24p_4s_rm)、[CRS354-48P-4S+2Q+RM](https://mikrotik.com/product/crs354_48p_4s_2q_rm)。）

- **IEEE Standards 802.3bt** - 802.3bt 标准也称为 PoE++，它扩展了早期的 PoE 标准，并引入了“Type 3”（Class 5-6）和“Type 4”（Class 7-8）。该标准使用千兆以太网线缆中的全部四对导线传输电力，因此得名 4PPoE/802.3bt（“4-pair Power over Ethernet”）。根据型号的不同，802.3bt 可用于 PoE out、PoE in 或两者兼有。（例如 [CRS320-8P-8B-4S+RM](https://mikrotik.com/product/crs320_8p_8b_4s_rm)）

每种 PoE out 实现都支持过载和短路检测。

### 功率等级 {#power-classes}

802.3 PoE 标准定义了功率等级，用于描述 PSE 向 PD 提供的最大功率：

| 等级 | 标准 | PSE 输出功率 | PD 可用功率 |
| :-- | :-- | :-- | :-- |
| 0-3 | 802.3af（Type 1） | 15.4 W | 12.95 W |
| 4 | 802.3at（Type 2） | 30 W | 25.5 W |
| 5 | 802.3bt（Type 3） | 45 W | 40 W |
| 6 | 802.3bt（Type 3） | 60 W | 51 W |
| 7 | 802.3bt（Type 4） | 75 W | 62 W |
| 8 | 802.3bt（Type 4） | 90 W | 71.3 W |

PSE 和 PD 使用等级来协商可提供的功率大小：PD 上报自身等级，PSE 随后分配相应的功率预算。

你可以从设备的规格页面判断它支持哪种被动 PoE 标准：如果“PoE-OUT”部分下有一个 **`Low voltage PoE-Out current limit`** 条目，就表示该设备支持 **最高 30 V 的 Passive PoE**；如果另外还有一个 **`High voltage PoE-Out current limit`** 条目，则表示它还支持 **最高 57 V 的 Passive PoE**。支持的 IEEE 标准会直接以 `PoE out` 的形式列在规格页面上（例如 802.3af/at 或 802.3bt）。

如前文列表所述，**最高 57 V 的 Passive PoE** 也可以为不需要 PoE 协商的 802.3af/at 兼容设备（PD）供电；对于 MikroTik PD，这种方式可以可靠工作。不过，第三方 PD 在未进行协商时可能会将自己归入较低的 PoE 等级，并请求比原本可用功率更低的功率；这可能表现为射频输出功率降低、外设被禁用以及类似症状。不同 PD 的行为可能不同。

## 配置 {#configuration}

所有带 PoE 接口的 MikroTik 设备均支持 PoE 配置。可在 RouterOS 和 SwOS 接口中进行编辑。

### RouterOS

**子菜单：** `/interface/ethernet/poe`

#### 用法 {#usage}

RouterOS 提供了通过 Winbox、Webfig 和 CLI 配置和监控 PoE 的选项。使用 CLI 的基本命令如下

| 属性 | 说明 |
| :-- | :-- |
| **print** () | 打印 PoE 相关设置。 |
| **export** () | PoE 配置在 `/interface/ethernet` 菜单下导出。 |
| **monitor** (*string\| interface*) | 监控指定端口的 PoE 状态：PoE 输出端口上的 `poe-out-status`、电压、电流和功率，以及 PoE 输入端口上协商的功率相关信息。可使用 `/interface/ethernet/poe/monitor [find]` 监控所有端口。 |
| **power-cycle** (*duration: 0..1m*；默认：**5s**) | 在指定时间段内禁用 PoE 输出端口的供电。 |

### SwOS

SwOS 界面提供基本的 PoE 输出配置和监控选项，更多详情请参阅 [SwOS 手册](/docs/bridging-and-switching/swos)。

## 监控 {#monitoring}

**子菜单：** `/interface/ethernet/poe/monitor`

| 属性 | 说明 |
| :-- | :-- |
| **name** () | 接口名称。 |
| **port-type** () | 显示接口是否支持 PoE 输出、PoE 输入或两者（**poe-out**、**poe-in**、**poe-in/poe-out**）。 |
| **poe-out** () | 显示 PoE 输出状态。 |
| **poe-voltage** () | 显示 PoE 输出电压选择（**auto**、**low**、**high**）。 |
| **poe-out-status** () | 显示端口当前的 PoE 输出状态（请参阅下方的[状态列表](#poe-out-statuses)）。 |
| **poe-out-voltage** () | 显示施加到 PD 的电压。 |
| **poe-out-current** () | 显示 PD 抽取的端口电流（mA）。 |
| **poe-out-power** () | 显示 PD 的功耗。 |
| **poe-out-power-pair()** | 显示 PSE 通过哪些供电线对向 PD 供电：**a** - 1,2 (+) 3,6 (-)；**b** - 4,5 (+) 7,8 (-)；**bt** - 全部 4 对。 |
| **power-cycle-host-alive** (*yes \| no*) | 显示受监控主机是否可达（启用 [power-cycle-ping](#power-cycle-settings) 功能时显示）。只读。 |
| **power-cycle-after** (*time*) | 显示端口将在多长时间后进行电源循环（启用 [power-cycle-ping](#power-cycle-settings) 功能时显示）。只读。 |

#### PoE 输出状态 {#poe-out-statuses}

- **powered-on** - 已向端口供电，PoE 输出正常工作。
- **waiting-for-load** - PSE 尝试检测是否可向端口供电。要成功供电，电阻应在 3kΩ 至 26.5kΩ 范围内。
- **short-circuit** - 在 PoE 输出端口检测到短路；电源已关闭，仅进行低电压检测。这也可能表示连接的设备不支持 PoE。
- **overload** - 超过 PoE 输出电流限制，端口电源已关闭。端口限制请参阅各型号的规格。
- **voltage-too-low** - PD 无法使用 PSE 提供的电压供电（例如，Vmin =>30V，但仅提供 24V）。
- **voltage-too-high** - 连接的设备被检测为 PoE 输入设备，但 PSE 的输出电压高于 PD 支持的范围。
- **current-too-low** - PD 抽取的电流低于正常 PoE 输出设备应有的值（低于 10 mA）。
- **no-valid-PSU** - 未检测到有效的电源单元：PSE 没有足够或具备供电能力的电源来为端口提供 PoE 输出，因此未供电。支持的电源组合请参阅[供电要求](#powering-requirements)。
- **lldp-power-off** - 设备通过 PoE 输入供电，且从上游 PSE 收到的经 LLDP 批准的功率预算不足以给设备自身的 PoE 输出端口供电。
- **voltage-on-poe-in** - 在 PoE 输出端口意外检测到电压，这可能有两种情况：
  - **外部电源** - 另一台设备正在向端口供电（PoE 输入电压）。
  - **内部故障** - 端口上的 PoE 输出电路可能已损坏。
- **low-voltage-too-low** - PSE 的低输入电压过低，无法为 PD 供电；未供电。
- **disabled** - 该端口的所有检测和供电均已关闭（`poe-out=off`）。
- **power_reset** - PSE 控制器正在重置电源，例如在 PoE 控制器升级期间、执行电源循环命令时或 Ping 失败时（power-cycle-ping）。
- **controller-init** - PSE 控制器初始化。
- **controller-upgrade** - PSE 控制器正在升级。
- **controller-error** - PSE 控制器无响应。

### PoE in 端口 {#poe-in-ports}

:::note
PoE in 监控仅在支持带 LLDP 的 PoE in 的设备上可用。较旧的设备不会在监控中显示 PoE in 端口。
:::

监控 **PoE in** 端口（`port-type: poe-in`）时，监控会显示设备通过 PoE 获得供电的相关信息，例如在支持 802.3bt PoE in 的板卡上：

```ros
/interface/ethernet/poe/monitor ether1
```

```
              name: ether1
         port-type: poe-in
```

监控还可能显示 `power-limiting port` 消息。这表示 PD（本设备）的供电受到功率限制，因为 LLDP 协商所批准的功率低于 PD 请求的功率。

### SNMP

可通过 SNMP 协议监控 PoE 输出值。PSE 上必须启用 [SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp)。

可用的 SNMP OID：

| OID | 值 |
| :-- | :-- |
| 1.3.6.1.4.1.14988.1.1.15.1.1.1 | 接口 ID |
| 1.3.6.1.4.1.14988.1.1.15.1.1.2 | 接口名称 |
| 1.3.6.1.4.1.14988.1.1.15.1.1.3 | PoE 输出状态（与 [monitor](#monitoring) `poe-out-status` 显示的值相同） |
| 1.3.6.1.4.1.14988.1.1.15.1.1.4 | 电压，单位 dV（分伏） |
| 1.3.6.1.4.1.14988.1.1.15.1.1.5 | 电流，单位 mA |
| 1.3.6.1.4.1.14988.1.1.15.1.1.6 | 功耗，单位 dW（分瓦） |

也可以从 RouterOS 请求 SNMP 值，例如，`snmp-walk` 将输出所有可用 PoE 输出端口的电流值（mA）：

```ros
/tool/snmp-walk address=10.155.149.252 oid=1.3.6.1.4.1.14988.1.1.15.1.1.5
```

要获取非常具体的 OID 值，请使用 `snmp-get` 工具（显示 ether3 接口上的当前 mA）：

```ros
/tool/snmp-get address=10.155.149.252 oid=1.3.6.1.4.1.14988.1.1.15.1.1.5.3
```

## 日志记录与通知 {#logging-and-notifications}

### Logging

PoE 事件默认会[记录](/docs/diagnostics-monitoring-and-troubleshooting/log)日志。PoE 输出状态变化使用 `poe-out` 主题，PoE 输入事件（例如，在通过 PoE 供电的板卡上进行 LLDP 功率协商）使用 `poe-in` 主题。重要事件（例如过载或短路）使用 “warning” 主题记录，信息性状态变化使用 “info” 主题记录，例如：

```
2026-10-08 11:42:45 poe-out,info ether16 detected poe-out status: on
```

在 PD 因 current-too-low 而未供电的情况下，为避免不必要的日志记录，RouterOS 将过滤此类事件，并每 512 个 current-too-low 事件添加一条日志。

`poe-out` 和 `poe-in` 主题遵循标准的[日志](/docs/diagnostics-monitoring-and-troubleshooting/log)机制：可将其排除、按严重级别过滤，或像其他任何主题一样发送到单独的日志目标。

详细的 LLDP 功率协商消息使用“debug”主题，例如：

```
06:56:50 poe-out,debug ether4 LLDP TLV 25.0W request denied : hw-limit
```

LLDP 功率请求被拒绝的可能原因：

| 原因 | 说明 |
| :-- | :-- |
| **budget** | 请求的功率超过 PSE 总预算。 |
| **hw-limit** | 请求的功率超过硬件支持的上限（PSU 会影响该上限）。 |
| **low-voltage** | 向低压端口发起了 LLDP 请求。 |
| **off** | 端口已关闭。 |
| **class-limit** | LLDP 所需的功率超过该等级可提供的上限。 |
| **cmd-failed** | RouterOS 无法向控制器发起请求。 |

### GUI/CLI 警告 {#guicli-warnings}

重要的 PoE 相关问题会以警告形式显示：在 Winbox / WebFig 的接口列表中（位于 Interfaces 下）、在 CLI 接口打印输出中作为标志注释、在[监控](#monitoring)中显示为端口状态，以及在[日志](#logging-and-notifications)中。

触发警告的 PoE 输出状态：

| 状态 | 说明 |
| :-- | :-- |
| **overload** | 超出 PoE 输出电流限制。 |
| **short-circuit** | 在端口上检测到短路。 |
| **current-too-low** | 已连接的 PD 消耗的电流低于应有值。 |
| **voltage-on-poe-in** | 在端口上检测到意外电压（例如，另一台设备正在向其供电）。 |

## PoE out

### 如何选择 PoE PSE {#how-to-choose-your-poe-pse}

下表可帮助您选择最适合自身需求的 PSE 设备。

<WideTable>

| 设备名称 | 软件 | PoE 输出端口数 | PoE 类型 | 电源输入 | 低压 PoE 输出电流限制，A | 高压 PoE 输出电流限制，A | 最大总输出功率，W |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **OmniTIK 5 PoE** | RouterOS | 4 | Passive | 仅 PoE 输入（11-30 V） | 1 |  | 60 |
| **RB260GSP** | SwOS | 4 | Passive | DC 插孔 / PoE 输入（11-30 V） | 1 |  | 60 |
| **hEX PoE lite / PowerBox** | RouterOS | 4 | Passive | DC 插孔 / PoE 输入（8-30 V） | 1 | - | 60 |
| **OmniTIK 5 PoE ac** | RouterOS | 4 | Passive, af/at | 仅 PoE 输入（12-57 V） | 1 | 0.45 | 102 |
| **hEX PoE / PowerBox Pro** | RouterOS | 4 | Passive, af/at | DC 插孔 / PoE 输入（12-57 V） | 1 | 0.45 | 102 |
| **RB5009UPr+S+** | RouterOS | 8 | Passive, af/at | DC 插孔 / 2-pin / PoE 输入（24-57 V） | 0.9 | 0.44 | 130 |
| **netPower Lite 8P** | SwOS | 8 | Passive, af/at | 3× 2-pin 端子（24-57 V） | 1 | 0.64 | 120 |
| **CRS112-8P-4S-IN** | RouterOS | 8 | Passive, af/at | 2× DC 插孔（18-28 V / 48-57 V） | 1 | 0.45 | 150 |
| **CRS418-8P-8G-2S+RM** | RouterOS | 8 | Passive, af/at | AC（2 个 PSU 插槽） | 1.1 | 0.56 | 150 |
| **CSS610-8P-2S+IN** | SwOS | 8 | Passive, af/at | AC &amp; DC 48-57 V | 1 | 0.625 | 140 |
| **CRS320-8P-8B-4S+RM** | RouterOS / SwOS | 16 | Passive, af/at, bt | AC（2 个 PSU 插槽） | - | 0.56（af/at）/ 1.67（bt） | 963 |
| **netPower 16P** | RouterOS / SwOS | 16 | Passive, af/at | 2× DC 插孔（18-30 V / 48-57 V） | 1.1 | 0.6 | 160 |
| **CRS328-24P-4S+RM** | RouterOS / SwOS | 24 | Passive, af/at | AC | 1 | 0.45 | 450 |
| **CRS354-48P-4S+2Q+RM** | RouterOS / SwOS | 48 | Passive, af/at | AC | 1 | 0.57 | 700 |

</WideTable>

:::tip
使用 PoE 输出为其他设备供电时，请使用至少 18V 的输入电压。
:::

### 设置 {#settings}

#### 全局设置 {#global-settings}

**子菜单：** `/interface/ethernet/poe/settings`

部分 MikroTik PoE 输出设备支持全局 PoE 设置

| 属性 | 说明 |
| :-- | :-- |
| **ether1-poe-in-long-cable**（*yes \| no*） | 当设备本身通过长线缆以 PoE 输入供电时，将其设置为 "yes"。该设置会关闭严格的输入电流监测（短路检测），以免长线缆被误判为短路。**该设置具有潜在危险，请谨慎使用。** 它还可能影响由直流电源接头供电的 PSE 上的 PoE 输出行为 |
| <strong>psuX-max-power</strong><br/><strong>jack-max-power</strong><br/><strong>2pin-max-power</strong> | 指定可从给定电源（PSU、直流电源接头或 2 针端子）获取的最大功率，单位为瓦特。默认值：**96W** |
| **poe-in-max-power** | 当设备（PSE）本身通过 PoE 输入供电时，指定 PoE 注入器（例如 802.3bt）可提供的最大功率，单位为瓦特 |
| **routerboard-max-self-power** | 指定设备为自身供电所预留的功率。只读。 |
| **poe-out-limit-power** | PoE 输出总预算上限。只读。 |
| <strong>psuX-poe-out-max-power</strong><br/><strong>jack-poe-out-max-power</strong><br/><strong>2pin-poe-out-max-power</strong><br/><strong>poe-in-poe-out-max-power</strong> | 按电源（PSU、直流电源接头、2 针端子或 PoE 输入注入器）指定的 PoE 输出上限，单位为瓦特。只读。 |
| **version** | PoE 控制器（ATtiny）固件版本。只读。 |

#### 端口设置 {#port-settings}

**子菜单：** `/interface/ethernet/poe`

在此菜单中，可按端口配置 PoE 输出。每个端口均可独立控制。

| 属性 | 说明 |
| :-- | :-- |
| **name** () | 接口名称。 |
| **port-type** () | 显示端口支持 PoE 输出、PoE 输入还是两者兼有（poe-out、poe-in、poe-in/poe-out）。只读。 |
| **poe-out**（*auto-on \| forced-on \| forced-on-a \| forced-on-bt \| off*；默认：**auto-on**） | 指定 PoE 输出状态<ul><li>auto-on - 首先检查端口上的电阻，仅当电阻在 3kΩ 至 26.5kΩ 范围内时才供电</li><li>forced-on - 禁用电阻检测，并始终在 B 线对（alt）上供电</li><li>off - 关闭此端口的所有检测和供电</li></ul>对于支持 802.3bt PoE 输出的 PSE，还有以下附加状态：<ul><li>forced-on-a - 与 forced-on 相同，但在 A 线对（main）上供电</li><li>forced-on-bt - 与 forced-on 相同，但在全部 4 个线对上供电（仅可从 CLI 使用，无法在 Winbox/WebFig 中选择此状态）</li></ul><strong>注意：</strong>无论选择哪种 PoE 输出状态，短路和过载保护始终开启。 |
| **poe-priority**（*integer: 0..99*；默认：**10**） | poe-priority 指定 PoE 输出端口的重要性。当达到 PoE 输出总限制时，端口优先级最低的接口将首先断电。最高优先级为 0，最低优先级为 99。如果有 2 个或更多端口具有相同优先级，则端口号最小的端口优先级更高。<br/>每 6 秒检查一次因端口优先级而被关闭的端口能否恢复 PoE 输出。 |
| **poe-voltage**（*auto \| low \| high*；默认：**auto**） | 该功能允许在 PoE 输出端口上手动切换两种电压输出。仅对具有可切换电压模式的 PSE 生效（[CRS112-8P-4S-IN](https://mikrotik.com/product/crs112_8p_4s_in)、[CRS328-24P-4S+RM](https://mikrotik.com/product/crs328_24p_4s_rm)、[netPower 16P](https://mikrotik.com/product/netpower_16p)、[CRS354-48P-4S+2Q+RM](https://mikrotik.com/product/crs354_48p_4s_2q_rm)）。 |

从 RouterOS 7.15 开始，旧的 **poe-lldp-enabled** 端口属性已被移除。PSE 与 PD 之间的 LLDP 功率协商通过 [Neighbor Discovery](/docs/system-information-and-utilities/neighbor-discovery) 的 `lldp-poe-power` 属性进行配置。

#### 电源循环设置 {#power-cycle-settings}

RouterOS provides a possibility to monitor PD using a ping, and power-cycle a PoE out port when the host does not respond. The power-cycle-ping feature can be enabled under the `/interface/ethernet/poe` menu.

| Property | Description |
| :-- | :-- |
| **power-cycle-ping-enabled** (*yes \| no*; Default: **no**) | Enables ping watchdog, power-cycles port if a host does not respond to ICMP or MAC-Telnet packets. |
| **power-cycle-ping-address** (*IPv4 \| IPv6 \| MAC*) | An address which will be monitored. Since RouterOS 6.46beta16, an active route towards PD is required in case an IP address is configured, so make sure PSE can reach the PD. In case the MAC address is specified, PSE will send MAC-Telnet ping requests only from a specified ethernet interface. When configuring a [bridge vlan-filtering](/docs/bridging-and-switching#bridge-vlan-filtering) or some way of [VLAN switching](/docs/bridging-and-switching/user-guides/basic-vlan-switching), it is recommended to use the IP address for monitoring your PD. |
| **power-cycle-ping-timeout** (*time: 0..1h*; Default: **5s**) | If the host does not respond for more than the timeout period of time, then PoE out port is switched off for 5s. |
| **power-cycle-interval** (*time \| none*; Default: **none**) | Periodically power-cycles the PoE out port (switches the power off for 5s and then on again) every specified interval. Not related to the power-cycle-ping feature. |

If the power-cycle-ping feature is enabled, [monitoring](#monitoring) will also show the status of the monitored host and the time until the next power cycle.

### LEDs

Most devices indicate the PoE out state with one LED per port - the same LED can light up in different colors:

| LED | PoE out state |
| :-- | :-- |
| Red | **Powered-on** - red regardless of voltage on models without voltage selection; on models with voltage selection and on 802.3bt models, the PD is powered with high voltage (802.3af/at) |
| Green | **Powered-on**, PD uses low voltage (models with selectable voltage output) |
| Purple | **Powered-on**, PD is powered with all 4 pairs (802.3bt) |
| Blinking (any color) | **Short-circuit** or **overload** |

#### Model-specific LED behavior

- [CRS112-8P-4S-IN](https://mikrotik.com/product/crs112_8p_4s_in), [netPower 16P](https://mikrotik.com/product/netpower_16p) - All PoE LEDs flashing: wrong voltage PSU plugged into one of the ports.

### How it works

#### PoE out Modes

- **auto-on** - the board checks the resistance on the connected port and applies power only if it is in the range from 3kΩ to 26.5kΩ:
  - when power is applied, the PSE continuously checks for overload and short circuit;
  - if the cable is unplugged, the port returns to the detection state and remains off until a suitable PD is detected again.
- **forced-on** - resistance detection is disabled and power is applied even without a cable attached:
  - power is applied on the pairs depending on the configured `poe-out` state (`forced-on`, `forced-on-a` or `forced-on-bt`);
  - the PSE still continuously checks for overload and short circuit;
  - after the cable is unplugged, power remains enabled on the port.
- **off** - PoE out on the port is turned off, no detection takes place, and the interface behaves like a simple Ethernet port.

#### PoE out limits

The following PoE out characteristics differ between PSE models - check the specification page of the device:

- **Port limit** - PoE out ports are limited by the maximum current which is supported at a particular voltage. The maximum current usually differs for low voltage devices (up to 30 V) and for high voltage devices.
- **Total limit** - the PSE also has a total PoE out current limitation, which cannot be exceeded even if the individual port limit allows it. The total limit scope differs between models: on boards where the limit is per port group (for example, per 8-port section), power priorities also apply within that port group.
- **Polarity** - most MikroTik PSEs use the same PoE out pin polarity, [Mode B](https://en.wikipedia.org/wiki/Power_over_Ethernet#Pinouts) - 4,5 (+) and 7,8 (-). PSEs with 802.3bt capable ports use both polarities: 1,2 (+) and 3,6 (-) as Mode A, and 4,5 (+) and 7,8 (-) as Mode B.

#### Safety

PSE has the following safety features:

- **Compatibility detection** - in auto-on mode, the resistance on the port is checked first and power is applied only if it is within the allowed range of 3kΩ to 26.5kΩ. Non-standard PDs that are outside of this range are not powered.
- **Overload protection** - while a PoE out port is powered on, it is constantly checked for overload. If an overload is detected, PoE out is turned off on the port to avoid damage to the PD or PSE, and powered on again after a few seconds to check if the situation has changed.
- **Short circuit detection** - while power is applied on a PoE out port, the PSE continuously checks for a short circuit. If it is detected, power is turned off on that port to avoid additional damage to the PD and PSE, and the port continues to be checked until the environment returns to normal.

#### Model-specific features

Some PSEs have independent 8-port sections. On such devices PoE out works independently of RouterOS: you can reboot or upgrade RouterOS and the powered devices will not lose power. An exception is a PoE controller firmware upgrade, during which the power is interrupted - such upgrades are always mentioned in the RouterOS changelog.

The way the PoE budget is defined also differs between models: on some devices the budget limit is set for the whole board, on others it is set per 8-port section. In the same way, PoE out priorities work within the scope of the budget: on boards with a per-section budget, priorities are applied per section, on boards with a board-wide budget, they are applied globally.

## PoE in

MikroTik devices can also be powered over Ethernet themselves, acting as a PD (Powered Device). PoE in ports are managed in the same `/interface/ethernet/poe` menu and can be identified by `port-type: poe-in` in the monitor output.

### Configuration {#configuration-1}

PoE in related options are a part of the [Global Settings](#global-settings), for example:

- **poe-in-max-power** - informs the device about the maximum power of the PoE injector (for example, 802.3bt) powering it, so the PoE out budget can be calculated correctly;
- **ether1-poe-in-long-cable** - disables strict input/output current monitoring when the device is powered over a long cable.

### Powering requirements

When powering a device with PoE in, the power source must match the device input. Check the specification page of the device for the supported PoE in voltage range and standards:

- The PSU or PoE injector output voltage must be within the device input voltage range (for example, 8-30 V or 12-57 V on passive PoE models). Too low a voltage can prevent the device from starting or cause restarts under load, and too high a voltage can damage the device.
- The power source must deliver enough power for the device itself and, if the device powers other equipment, for the PoE out budget as well - see [PoE out limits](#poe-out-limits) and the [settings](#global-settings) for how the budget is calculated.
- Passive PoE in on MikroTik devices uses Mode B polarity (pins 4,5 (+) and 7,8 (-)), except devices with 802.3bt PoE in, which accept power over all four pairs.
- Powering devices that support PoE out and 802.3bt (PoE++) PoE in with an 802.3af/at PSE or a passive 2-pair injector is not considered a valid power source: PoE out will not work and the monitor shows the `no-valid-PSU` status on the PoE out ports. Use an 802.3bt PSE or a 4-pair passive injector instead.

When the device itself is powered with PoE and LLDP power negotiation is used (see [Neighbor Discovery](/docs/system-information-and-utilities/neighbor-discovery) `lldp-poe-power`), the device communicates its requested power to the upstream PSE, which approves power accordingly. If the approved power is below the requested power, the monitor displays the `power-limiting port` message (see [PoE in ports](#poe-in-ports)) and some PoE out ports may not be powered.

## Examples

### PoE out

#### Powering non-standard PDs (forced-on)

PDs that do not present the required resistance (3kΩ to 26.5kΩ) are not powered in `auto-on` mode. Power them with `forced-on` instead:

```ros
/interface/ethernet/poe set ether5 poe-out=forced-on
```

On PSEs with 802.3bt, `forced-on-a` and `forced-on-bt` power the PD over pair A or all four pairs (CLI only, see [Port Settings](#port-settings)). To save power and improve safety, disable PoE out on unused ports with `poe-out=off`.

#### Port priorities

PoE out priorities define which ports lose power first when the total PoE out limit is reached. The priority of *0* is the highest, *99* is the lowest:

```ros
/interface/ethernet/poe set ether2 poe-priority=10
/interface/ethernet/poe set ether3 poe-priority=13
/interface/ethernet/poe set ether4 poe-priority=11
/interface/ethernet/poe set ether5 poe-priority=14
```

If the total limit is exceeded, the port with the lowest priority is disabled first (ether5, then ether3). Disabled ports are re-checked every few seconds and powered up again in the reverse order once the budget allows it.

When several ports have the same priority, the port with the lowest port number is favored: with equal priorities on all ports, ether5 is disabled first, then ether4, then ether3.

#### Scheduled power-cycle

Periodically power-cycle a PoE out port, for example, to reboot the connected device once a day, with [power-cycle-interval](#power-cycle-settings):

```ros
/interface/ethernet/poe set ether5 power-cycle-interval=1d
```

#### Power-cycle watchdog (power-cycle-ping)

Monitor the connected PD and power-cycle the port when the host does not respond:

```ros
/interface/ethernet/poe set ether1 power-cycle-ping-enabled=yes power-cycle-ping-address=192.168.88.10 power-cycle-ping-timeout=30s
```

The PD on ether1 is monitored with ICMP pings. If the host at 192.168.88.10 does not respond for more than 30s, PoE out on the port is switched off for 5s.

#### Monitoring PoE out

```ros
/interface/ethernet/poe/monitor ether9
```

```
                name: ether9
             poe-out: auto-on
      poe-out-status: powered-on
     poe-out-voltage: 54.2V
     poe-out-current: 449mA
       poe-out-power: 24.3W
  poe-out-power-pair: b
```

#### Checking the power limits

Review the PoE out budget and the read-only power limits of the device with the global settings:

```ros
/interface/ethernet/poe settings print
```

```
               jack-max-power: 96W
               2pin-max-power: 150W
   routerboard-max-self-power: 20W
          poe-out-limit-power: 240W
       jack-poe-out-max-power: 66W
       2pin-poe-out-max-power: 120W
```

In this example, the board itself reserves 20 W and the total budget for PoE out is 240 W, 66 W of which is available when powered through the DC jack, or 120 W when powered through the 2-pin terminal.

### PoE in

When the device itself is powered with a PoE injector (for example, 802.3bt), declare the power of the injector with the [poe-in-max-power](#global-settings) global setting so the PoE out budget is calculated correctly:

```ros
/interface/ethernet/poe settings set poe-in-max-power=144
```

## Troubleshooting

If a PD does not power up or restarts unexpectedly when powered with PoE out, work through this checklist:

1. **Check the port status first.** Run `/interface/ethernet/poe/monitor` on the port - the value of `poe-out-status` usually points directly at the problem, for example `overload`, `short-circuit`, `voltage-too-low` or `no-valid-PSU`. See the full [status list](#poe-out-statuses).
2. **Check the logs.** PoE state changes are recorded with the `poe-out` topic, see [Logging](#logging).
3. **Try a different cable.** Use a short, good-quality patch cable directly at the PSE to rule out cabling problems.
4. **Check the power supply of the PSE.** Review the limits with `/interface/ethernet/poe settings print`:
   - The PSU must cover the power consumption of the PSE itself, all powered PDs, and about 10% of headroom.
   - Too low an input voltage can cause the `voltage-too-low` status on the PDs (for example, with a long DC cable or an oversized load on the PSU).
   - On boards with 802.3bt PoE in, make sure the device is powered from a valid power source, otherwise the `no-valid-PSU` status occurs and PoE out stays off - see [Powering requirements](#powering-requirements).
5. **Check PD compatibility against its datasheet:**
   - Check the specifications of the PSE and the PD together: a passive PoE in device (for example, with input up to 30 V) cannot be powered from a higher voltage source. On passive PSEs the PoE out voltage matches the PSE input voltage, so a PSE powered with a 48 V PSU also outputs 48 V on its PoE out ports - use a low voltage PSU or a PSE with selectable voltage output for low voltage PDs.
   - The PD supported input voltage must match the PSE output voltage.
   - Pin polarity differences (Mode A or reversed) between the PSE and the PD.
6. **Try `forced-on`** for non-standard PDs, after verifying that the PD supports the PSE voltage and polarity (see [examples](#powering-non-standard-pds-forced-on)).
7. **Update RouterOS.** PoE functionality receives regular fixes and updates, make sure you are running the latest [RouterOS version](https://mikrotik.com/download).
8. **Isolate the PD.** Power it from a matching passive PoE injector. If it works from the injector but not from the PSE port, the problem is the port or its configuration.

If none of these steps solve the issue, collect the monitor output and logs, generate a [supout.rif file](/docs/cli-reference/system/sup-output), and contact MikroTik support.
