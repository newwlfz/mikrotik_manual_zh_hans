---
sidebar_key: "hardware/poe-out"
sidebar_position: 7
title: "PoE"
description: "本页介绍 MikroTik 设备上的 PoE（以太网供电）：支持的标准和功率等级，在 RouterOS 和 SwOS 中配置与监控 PoE out（PSE）和 PoE in（PD）端口，以及日志记录、警告、示例和故障排查。"
tags:
  - 'poe'
  - 'power-over-ethernet'
source: https://manual.mikrotik.com/docs/hardware/poe-out
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:46:58.961Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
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

| Class | Standard | PSE output power | PD available power |
| :-- | :-- | :-- | :-- |
| 0-3 | 802.3af (Type 1) | 15.4 W | 12.95 W |
| 4 | 802.3at (Type 2) | 30 W | 25.5 W |
| 5 | 802.3bt (Type 3) | 45 W | 40 W |
| 6 | 802.3bt (Type 3) | 60 W | 51 W |
| 7 | 802.3bt (Type 4) | 75 W | 62 W |
| 8 | 802.3bt (Type 4) | 90 W | 71.3 W |

PSE 和 PD 使用等级来协商可提供的功率大小：PD 上报自身等级，PSE 随后分配相应的功率预算。

你可以从设备的规格页面判断它支持哪种被动 PoE 标准：如果“PoE-OUT”部分下有一个 **`Low voltage PoE-Out current limit`** 条目，就表示该设备支持 **最高 30 V 的 Passive PoE**；如果另外还有一个 **`High voltage PoE-Out current limit`** 条目，则表示它还支持 **最高 57 V 的 Passive PoE**。支持的 IEEE 标准会直接以 `PoE out` 的形式列在规格页面上（例如 802.3af/at 或 802.3bt）。

如前文列表所述，**最高 57 V 的 Passive PoE** 也可以为不需要 PoE 协商的 802.3af/at 兼容设备（PD）供电；对于 MikroTik PD，这种方式可以可靠工作。不过，第三方 PD 在未进行协商时可能会将自己归入较低的 PoE 等级，并请求比原本可用功率更低的功率；这可能表现为射频输出功率降低、外设被禁用以及类似症状。不同 PD 的行为可能不同。

## 配置 {#configuration}

所有带 PoE 接口的 MikroTik 设备均支持 PoE 配置。可在 RouterOS 和 SwOS 接口中进行编辑。

### RouterOS

**Sub-menu:** `/interface/ethernet/poe`

#### 用法 {#usage}

RouterOS 提供了通过 Winbox、Webfig 和 CLI 配置和监控 PoE 的选项。使用 CLI 的基本命令如下

| Property | Description |
| :-- | :-- |
| **print** () | Prints PoE related settings. |
| **export** () | PoE configuration is exported under the `/interface/ethernet` menu. |
| **monitor** (*string\| interface*) | Monitors the PoE status of a specified port - `poe-out-status`, voltage, current and power on PoE out ports, negotiated power-related information on PoE in ports. All ports can be monitored with `/interface/ethernet/poe/monitor [find]`. |
| **power-cycle** (*duration: 0..1m*; Default: **5s**) | Disables PoE out power on a PoE out port for a specified period of time. |

### SwOS

SwOS 界面提供基本的 PoE 输出配置和监控选项，更多详情请参阅 [SwOS 手册](/docs/bridging-and-switching/swos)。

## 监控 {#monitoring}

**Sub-menu:** `/interface/ethernet/poe/monitor`

| 属性 | 描述 |
| :-- | :-- |
| **name** () | 接口名称。 |
| **port-type** () | 显示该接口是否支持 PoE out、PoE in 或两者兼有（**poe-out**、**poe-in**、**poe-in/poe-out**）。 |
| **poe-out** () | 显示 PoE out 状态。 |
| **poe-voltage** () | 显示 PoE out 电压选择（**auto**、**low**、**high**）。 |
| **poe-out-status** () | 显示端口当前的 PoE out 状态（见下方的[状态列表](/docs/hardware/poe-out#poe-out-statuses)）。 |
| **poe-out-voltage** () | 显示施加到 PD 的电压。 |
| **poe-out-current** () | 显示 PD 汲取的端口电流（mA）。 |
| **poe-out-power** () | 显示 PD 的功耗。 |
| **poe-out-power-pair()** | 显示 PSE 通过哪些供电线对向 PD 传输电力：**a** - 1,2 (+) 3,6 (-)；**b** - 4,5 (+) 7,8 (-)；**bt** - 全部 4 个线对。 |
| **power-cycle-host-alive** (*yes \| no*) | 显示受监控主机是否可达（在启用 [power-cycle-ping](/docs/hardware/poe-out#power-cycle-settings) 功能时显示）。只读。 |
| **power-cycle-after** (*time*) | 显示端口将执行断电重启的时间（在启用 [power-cycle-ping](/docs/hardware/poe-out#power-cycle-settings) 功能时显示）。只读。 |

### PoE out 状态 {#poe-out-statuses}

- **powered-on** - 端口已供电，PoE out 正常工作。
- **waiting-for-load** - PSE 尝试检测是否可以对该端口供电。供电时，电阻应在 3kΩ 至 26.5kΩ 范围内。
- **short-circuit** - 在 PoE out 端口上检测到短路；电源已关闭，仅进行低电压检测。这也可能意味着所连接的设备不支持 PoE。
- **overload** - 超出 PoE out 电流限制，端口已关闭供电。端口限制请参阅各型号的规格。
- **voltage-too-low** - PD 无法使用 PSE 提供的电压供电（例如，Vmin =>30V，但仅提供 24V）。
- **voltage-too-high** - 所连接的设备被检测为 PoE in 设备，但 PSE 的输出电压高于 PD 支持的范围。
- **current-too-low** - PD 汲取的电流（低于 10 mA）小于正常 PoE out 设备应汲取的电流。
- **no-valid-PSU** - 未检测到有效的电源单元：PSE 没有足够或具备供电能力的电源来为该端口提供 PoE out，因此不供电。受支持的电源组合请参阅[供电要求](/docs/hardware/poe-out#powering-requirements)。
- **lldp-power-off** - 设备通过 PoE in 供电，且从上游 PSE 收到的 LLDP 批准功率预算不足以给设备自身的 PoE out 端口供电。
- **low-voltage-pd-detected** - 所连接的 PD 仅支持低电压，无法使用当前选定的电压由该 PSE 供电。为避免损坏 PD，不供电。请使用低电压 PSE 为 PD 供电，或在支持可切换电压模式的 PSE 上将端口切换为低电压（`poe-voltage=low`）。
- **voltage-on-poe-in** - 在 PoE out 端口上意外检测到电压，可能有两种情况：
  - **External power source** - 另一台设备正在向该端口供电（PoE in 电压）。
  - **Internal fault** - 端口上的 PoE out 电路可能已损坏。
- **low-voltage-too-low** - PSE 上的低输入电压过低，无法为 PD 供电；不供电。
- **disabled** - 该端口的所有检测和供电均已关闭（`poe-out=off`）。
- **power_reset** - PSE 控制器正在重置电源，例如在 PoE 控制器升级期间、执行断电重启命令时或 Ping 失败时（power-cycle-ping）。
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

```text
              name: ether1
         port-type: poe-in
```

监控还可能显示 `power-limiting port` 消息。这表示 PD（本设备）的供电受到功率限制，因为 LLDP 协商所批准的功率低于 PD 请求的功率。

### SNMP

可通过 SNMP 协议监控 PoE 输出值。PSE 上必须启用 [SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp)。

Available SNMP OIDs:

| OID | Value |
| :-- | :-- |
| 1.3.6.1.4.1.14988.1.1.15.1.1.1 | interface ID |
| 1.3.6.1.4.1.14988.1.1.15.1.1.2 | interface name |
| 1.3.6.1.4.1.14988.1.1.15.1.1.3 | PoE out status (same values as shown by [monitor](/docs/hardware/poe-out#monitoring) `poe-out-status`) |
| 1.3.6.1.4.1.14988.1.1.15.1.1.4 | voltage in dV (decivolt) |
| 1.3.6.1.4.1.14988.1.1.15.1.1.5 | current in mA |
| 1.3.6.1.4.1.14988.1.1.15.1.1.6 | power usage in dW (deciwatt) |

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

```text
2026-10-08 11:42:45 poe-out,info ether16 detected poe-out status: on
```

在 PD 因 current-too-low 而未供电的情况下，为避免不必要的日志记录，RouterOS 将过滤此类事件，并每 512 个 current-too-low 事件添加一条日志。

`poe-out` 和 `poe-in` 主题遵循标准的[日志](/docs/diagnostics-monitoring-and-troubleshooting/log)机制：可将其排除、按严重级别过滤，或像其他任何主题一样发送到单独的日志目标。

详细的 LLDP 功率协商消息使用“debug”主题，例如：

```text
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

### GUI/CLI warnings

重要的 PoE 相关问题会以警告形式显示：在 WinBox / WebFig 的接口列表（位于 Interfaces 下）中，在 CLI 的接口打印输出中作为标志注释，在[监视](/docs/hardware/poe-out#monitoring)中作为端口状态，以及在[日志](/docs/hardware/poe-out#logging-and-notifications)中。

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

**Sub-menu:** `/interface/ethernet/poe/settings`

部分 MikroTik PoE 输出设备支持全局 PoE 设置

| Property | Description |
| :-- | :-- |
| **ether1-poe-in-long-cable** (*yes \| no*) | Set it to "yes" when the device itself is powered with PoE in through a long cable. It disables strict input current monitoring (short-circuit detection) so that a long cable is not incorrectly detected as a short-circuit. **This is a potentially dangerous setting and should be used with caution.** It can also affect PoE out behavior on a PSE which is powered using a DC connector |
| <strong>psuX-max-power</strong><br/><strong>jack-max-power</strong><br/><strong>2pin-max-power</strong> | Specifies the maximum power in watts that can be drawn from the given power source (PSU, DC jack or 2-pin terminal). Default: **96W** |
| **poe-in-max-power** | Specifies the maximum power in watts that the PoE injector (for example, 802.3bt) can deliver, when the device (PSE) itself is powered with PoE in |
| **routerboard-max-self-power** | Specifies how much power the device reserves for itself for powering. Read-only. |
| **routerboard-max-total-power** | Maximum power consumption of the board itself, without PoE out. It is used to calculate the PoE out budget on devices where the budget is determined by PSU power (PoE budget = PSU power − routerboard power). Read-only. |
| **poe-out-limit-power** | Total PoE out budget limit. Read-only. |
| <strong>psuX-poe-out-max-power</strong><br/><strong>jack-poe-out-max-power</strong><br/><strong>2pin-poe-out-max-power</strong><br/><strong>poe-in-poe-out-max-power</strong> | PoE out limit in watts per power source (PSU, DC jack, 2-pin terminal or PoE in injector). Read-only. |
| **version** | PoE controller (ATtiny) firmware version. Read-only. |

#### 端口设置 {#port-settings}

**Sub-menu:** `/interface/ethernet/poe`

在此菜单中，可按端口配置 PoE 输出。每个端口均可独立控制。

| 属性 | 说明 |
| :-- | :-- |
| **name** () | 接口名称。 |
| **port-type** () | 显示端口支持 PoE 输出、PoE 输入还是两者兼有（poe-out、poe-in、poe-in/poe-out）。只读。 |
| **poe-out**（*auto-on \| forced-on \| forced-on-a \| forced-on-bt \| off*；默认：**auto-on**） | 指定 PoE 输出状态<ul><li>auto-on - 首先检查端口上的电阻，仅当电阻在 3kΩ 至 26.5kΩ 范围内时才供电</li><li>forced-on - 禁用电阻检测，并始终在 B 线对（alt）上供电</li><li>off - 关闭此端口的所有检测和供电</li></ul>对于支持 802.3bt PoE 输出的 PSE，还有以下附加状态：<ul><li>forced-on-a - 与 forced-on 相同，但在 A 线对（main）上供电</li><li>forced-on-bt - 与 forced-on 相同，但在全部 4 个线对上供电（仅可从 CLI 使用，无法在 Winbox/WebFig 中选择此状态）</li></ul><strong>注意：</strong>无论选择哪种 PoE 输出状态，短路和过载保护始终开启。 |
| **poe-priority**（*integer: 0..99*；默认：**10**） | poe-priority 指定 PoE 输出端口的重要性。当达到 PoE 输出总限制时，端口优先级最低的接口将首先断电。最高优先级为 0，最低优先级为 99。如果有 2 个或更多端口具有相同优先级，则端口号最小的端口优先级更高。<br/>每 6 秒检查一次因端口优先级而被关闭的端口能否恢复 PoE 输出。 |
| **poe-voltage**（*auto \| low \| high*；默认：**auto**） | 该功能允许在 PoE 输出端口上手动切换两种电压输出。仅对具有可切换电压模式的 PSE 生效（[CRS112-8P-4S-IN](https://mikrotik.com/product/crs112_8p_4s_in)、[CRS328-24P-4S+RM](https://mikrotik.com/product/crs328_24p_4s_rm)、[netPower 16P](https://mikrotik.com/product/netpower_16p)、[CRS354-48P-4S+2Q+RM](https://mikrotik.com/product/crs354_48p_4s_2q_rm)）。 |

从 RouterOS 7.15 开始，旧的 **poe-lldp-enabled** 端口属性已被移除。PSE 与 PD 之间的 LLDP 功率协商通过 [Neighbor Discovery](/docs/cli-reference/ip/neighbor/discovery-settings) 的 `lldp-poe-power` 属性进行配置。

#### Power-cycle settings

RouterOS 支持使用 Ping 监控 PD，并在主机无响应时对 PoE 输出端口执行断电重启。可在 `/interface/ethernet/poe` 菜单下启用 power-cycle-ping 功能。

| Property | Description |
| :-- | :-- |
| **power-cycle-ping-enabled** (*yes \| no*; Default: **no**) | Enables ping watchdog, power-cycles port if a host does not respond to ICMP or MAC-Telnet packets. |
| **power-cycle-ping-address** (*IPv4 \| IPv6 \| MAC*) | An address which will be monitored. Since RouterOS 6.46beta16, an active route towards PD is required in case an IP address is configured, so make sure PSE can reach the PD. In case the MAC address is specified, PSE will send MAC-Telnet ping requests only from a specified ethernet interface. When configuring a [bridge vlan-filtering](/docs/bridging-and-switching#bridge-vlan-filtering) or some way of [VLAN switching](/docs/bridging-and-switching/user-guides/basic-vlan-switching), it is recommended to use the IP address for monitoring your PD. |
| **power-cycle-ping-timeout** (*time: 0..1h*; Default: **5s**) | If the host does not respond for more than the timeout period of time, then PoE out port is switched off for 5s. |
| **power-cycle-interval** (*time \| none*; Default: **none**) | Periodically power-cycles the PoE out port (switches the power off for 5s and then on again) every specified interval. Not related to the power-cycle-ping feature. |

如果启用了 power-cycle-ping 功能，[监控](/docs/hardware/poe-out#monitoring)还会显示受监控主机的状态以及距离下一次断电重启的时间。

### LEDs

大多数设备通过每端口一个 LED 指示 PoE 输出状态；同一 LED 可以以不同颜色点亮：

| LED | PoE out state |
| :-- | :-- |
| Red | **Powered-on** - red regardless of voltage on models without voltage selection; on models with voltage selection and on 802.3bt models, the PD is powered with high voltage (802.3af/at) |
| Green | **Powered-on**, PD uses low voltage (models with selectable voltage output) |
| Purple | **Powered-on**, PD is powered with all 4 pairs (802.3bt) |
| Blinking (any color) | **Short-circuit** or **overload** |

#### Model-specific LED behavior

- [CRS112-8P-4S-IN](https://mikrotik.com/product/crs112_8p_4s_in)、[netPower 16P](https://mikrotik.com/product/netpower_16p) - 所有 PoE LED 闪烁：其中一个端口插入了电压不正确的 PSU。

### 工作原理 {#how-it-works}

#### PoE 输出模式 {#poe-out-modes}

- **auto-on**：设备会检查所连接端口的电阻，仅当电阻处于 3kΩ 至 26.5kΩ 范围内时才供电：
  - 供电后，PSE 会持续检查过载和短路情况；
  - 如果拔掉网线，端口会返回检测状态并保持关闭，直到再次检测到合适的 PD。
- **forced-on**：禁用电阻检测，即使未连接网线也会供电：
  - 根据配置的 `poe-out` 状态（`forced-on`、`forced-on-a` 或 `forced-on-bt`），在相应的线对上供电；
  - PSE 仍会持续检查过载和短路情况；
  - 拔掉网线后，端口仍保持供电。
- **off**：关闭端口上的 PoE 输出，不进行检测，接口的行为与普通 Ethernet 端口相同。

#### PoE 输出限制 {#poe-out-limits}

以下 PoE 输出特性因 PSE 型号而异，请查看设备的规格页面：

- **端口限制** - PoE 输出端口受特定电压下所支持最大电流的限制。低压设备（最高 30 V）与高压设备的最大电流通常不同。
- **总限制** - PSE 还有总 PoE 输出电流限制，即使单个端口限制允许，也不能超过该限制。总限制的作用范围因型号而异：在按端口组限制的板上（例如每 8 端口为一组），功率优先级也在该端口组内生效。
- **极性** - 大多数 MikroTik PSE 使用相同的 PoE 输出引脚极性，[Mode B](https://en.wikipedia.org/wiki/Power_over_Ethernet#Pinouts) - 4,5 (+) 和 7,8 (-)。具有 802.3bt 能力端口的 PSE 使用两种极性：1,2 (+) 和 3,6 (-) 作为 Mode A，4,5 (+) 和 7,8 (-) 作为 Mode B。

#### 安全性 {#safety}

PSE 具有以下安全特性：

- **兼容性检测** - 在 auto-on 模式下，首先检查端口上的电阻，只有当电阻处于 3kΩ 至 26.5kΩ 的允许范围内时才施加供电。超出该范围的非标准 PD 不会获得供电。
- **过载保护** - PoE 输出端口供电期间，会持续检查是否过载。如果检测到过载，该端口的 PoE 输出会关闭，以避免损坏 PD 或 PSE，几秒后再次开启供电，以检查情况是否已改变。
- **短路检测** - 在 PoE 输出端口施加供电期间，PSE 会持续检查是否短路。如果检测到短路，该端口会关闭供电，以避免对 PD 和 PSE 造成进一步损坏，并持续检查该端口，直到环境恢复正常。

#### Model-specific features

部分 PSE 具有独立的 8 端口分区。在此类设备上，PoE out 独立于 RouterOS 工作：可以重启或升级 RouterOS，而受电设备不会断电。例外情况是 PoE 控制器固件升级，在此期间供电会中断——此类升级始终会在 RouterOS 变更日志中说明。

PoE 预算的定义方式也因型号而异：部分设备的预算上限针对整块板设置，其他设备则按 8 端口分区设置。同样，PoE out 优先级在预算范围内生效：对于按分区设置预算的板卡，优先级按分区应用；对于采用整板预算的板卡，优先级则全局应用。

## PoE in

MikroTik 设备自身也可通过以太网供电，充当 PD（受电设备）。PoE in 端口在同一 `/interface/ethernet/poe` 菜单中管理，并可通过监控输出中的 `port-type: poe-in` 识别。

### 配置 {#configuration-1}

PoE 的相关选项属于 [Global Settings](/docs/hardware/poe-out#global-settings)，例如：

- **poe-in-max-power** - 告知设备为其供电的 PoE 注入器的最大功率（例如 802.3bt），以便正确计算 PoE 输出功率预算；
- **ether1-poe-in-long-cable** - 当设备通过长电缆供电时，禁用严格的输入/输出电流监测。

### 供电要求 {#powering-requirements}

使用 PoE in 为设备供电时，电源必须与设备输入相匹配。请查阅设备规格页面，了解支持的 PoE in 电压范围和标准：

- PSU 或 PoE 注入器的输出电压必须在设备输入电压范围内（例如，被动 PoE 型号为 8-30 V 或 12-57 V）。电压过低会导致设备无法启动或负载下重启，电压过高则可能损坏设备。
- 电源必须提供足够的功率，既要满足设备自身需求，也要满足设备为其他设备供电时的 PoE out 预算要求 - 预算的计算方法请参阅 [PoE out 限制](/docs/hardware/poe-out#poe-out-limits)和[设置](/docs/hardware/poe-out#global-settings)。
- MikroTik 设备上的被动 PoE 输入使用 Mode B 极性（引脚 4,5 (+) 和 7,8 (-)），但支持 802.3bt PoE 输入的设备除外，此类设备可通过全部四对线接受供电。
- 使用 802.3af/at PSE 或被动式 2 对线注入器为支持 PoE out 和 802.3bt（PoE++）PoE 输入的设备供电不视为有效的电源：PoE out 将无法工作，且监视器会在 PoE out 端口上显示 `no-valid-PSU` 状态。请改用 802.3bt PSE 或 4 对线被动式注入器。

当设备自身通过 PoE 供电并启用 LLDP 功率协商时（请参阅 [Neighbor Discovery](/docs/cli-reference/ip/neighbor/discovery-settings) 的 `lldp-poe-power`），设备会向上游 PSE 通报其请求的功率，由 PSE 据此批准供电。如果批准的功率低于请求的功率，监视器会显示 `power-limiting port` 消息（请参阅 [PoE in 端口](/docs/hardware/poe-out#poe-in-ports)），并且部分 PoE out 端口可能无法获得供电。

## 示例 {#examples}

### PoE out

#### Powering non-standard PDs (forced-on)

对于未提供所需电阻（3kΩ 至 26.5kΩ）的 PD，在 `auto-on` 模式下不会供电。请改用 `forced-on` 为其供电：

```ros
/interface/ethernet/poe set ether5 poe-out=forced-on
```

在支持 802.3bt 的 PSE 上，`forced-on-a` 和 `forced-on-bt` 可通过线对 A 或全部四对线为 PD 供电（仅限 CLI，详情请参阅 [端口设置](/docs/hardware/poe-out#port-settings)）。为节省电力并提高安全性，请使用 `poe-out=off` 禁用未使用端口上的 PoE 输出。

#### 端口优先级 {#port-priorities}

PoE 输出优先级决定在达到 PoE 输出总限制时哪些端口先断电。*0* 为最高优先级，*99* 为最低优先级：

```ros
/interface/ethernet/poe set ether2 poe-priority=10
/interface/ethernet/poe set ether3 poe-priority=13
/interface/ethernet/poe set ether4 poe-priority=11
/interface/ethernet/poe set ether5 poe-priority=14
```

如果超出总限制，则优先级最低的端口先被禁用（先 ether5，再 ether3）。被禁用的端口每隔几秒重新检查一次；一旦功率预算允许，就会按相反顺序重新供电。

当多个端口具有相同优先级时，端口号最小的端口优先：如果所有端口优先级相同，则先禁用 ether5，再禁用 ether4，最后禁用 ether3。

#### Scheduled power-cycle

通过 [power-cycle-interval](/docs/hardware/poe-out#power-cycle-settings) 定期对 PoE out 端口执行断电重启，例如每天重启一次所连接的设备：

```ros
/interface/ethernet/poe set ether5 power-cycle-interval=1d
```

#### Power-cycle watchdog (power-cycle-ping)

监控所连接的 PD，并在主机无响应时对该端口执行断电重启：

```ros
/interface/ethernet/poe set ether1 power-cycle-ping-enabled=yes power-cycle-ping-address=192.168.88.10 power-cycle-ping-timeout=30s
```

使用 ICMP Ping 监控 ether1 上的 PD。如果 192.168.88.10 上的主机超过 30 秒无响应，则该端口的 PoE out 将关闭 5 秒。

#### 监控 PoE out {#monitoring-poe-out}

```ros
/interface/ethernet/poe/monitor ether9
```

```text
                name: ether9
             poe-out: auto-on
      poe-out-status: powered-on
     poe-out-voltage: 54.2V
     poe-out-current: 449mA
       poe-out-power: 24.3W
  poe-out-power-pair: b
```

#### 检查功率限制 {#checking-the-power-limits}

使用全局设置查看 PoE out 预算以及设备的只读功率限制：

```ros
/interface/ethernet/poe settings print
```

```text
               jack-max-power: 96W
               2pin-max-power: 150W
   routerboard-max-self-power: 20W
  routerboard-max-total-power: 30W
          poe-out-limit-power: 240W
       jack-poe-out-max-power: 66W
       2pin-poe-out-max-power: 120W
```

在本示例中，板卡自身预留 20 W，PoE out 的总预算为 240 W；其中 66 W 在通过 DC 插孔供电时可用，而通过 2 针端子供电时为 120 W。

### PoE in

当设备自身通过 PoE 供电器（例如 802.3bt）供电时，请使用 [poe-in-max-power](/docs/hardware/poe-out#global-settings) 全局设置声明供电器的功率，以便正确计算 PoE out 的功率预算：

```ros
/interface/ethernet/poe settings set poe-in-max-power=144
```

## 故障排除 {#troubleshooting}

如果 PD 在使用 PoE 输出供电时无法上电或意外重启，请按以下清单逐项排查：

1. **首先检查端口状态。** 在端口上运行 `/interface/ethernet/poe/monitor`，`poe-out-status` 的值通常直接指出问题所在，例如 `overload`、`short-circuit`、`voltage-too-low` 或 `no-valid-PSU`。完整[状态列表](/docs/hardware/poe-out#poe-out-statuses)见链接。
2. **检查日志。** PoE 状态变化会以 `poe-out` 主题记录，见[日志](/docs/hardware/poe-out#logging)。
3. **尝试更换网线。** 在 PSE 处直接使用短且质量良好的跳线，以排除布线问题。
4. **检查 PSE 的电源。** 使用 `/interface/ethernet/poe settings print` 查看限制：
   - PSU 必须覆盖 PSE 自身、所有受电 PD 的功耗，并留出约 10% 的余量。
   - 输入电压过低可能导致 PD 出现 `voltage-too-low` 状态（例如，DC 线缆过长或 PSU 负载过大）。
   - 在支持 802.3bt PoE in 的板卡上，确保设备由有效电源供电，否则会出现 `no-valid-PSU` 状态且 PoE out 保持关闭，见[供电要求](/docs/hardware/poe-out#powering-requirements)。
5. **对照 PD 的数据手册检查兼容性：**
   - 同时检查 PSE 和 PD 的规格：无源 PoE in 设备（例如输入最高 30 V）不能由更高电压的电源供电。无源 PSE 的 PoE out 电压与 PSE 输入电压相同，因此使用 48 V PSU 供电的 PSE 也会在其 PoE out 端口输出 48 V，对于低电压 PD，应使用低电压 PSU 或具有可选电压输出的 PSE。
   - PD 支持的输入电压必须与 PSE 输出电压匹配。
   - PSE 和 PD 之间的引脚极性差异（Mode A 或反接）。
6. 对于非标准 PD，在确认 PD 支持 PSE 的电压和极性后，尝试 `forced-on`（见[示例](/docs/hardware/poe-out#powering-non-standard-pds-forced-on)）。
7. **更新 RouterOS。** PoE 功能会定期获得修复和更新，确保运行的是最新 [RouterOS 版本](https://mikrotik.com/download)。
8. **隔离 PD。** 使用匹配的无源 PoE 注入器为其供电。如果通过注入器可正常工作，但通过 PSE 端口无法工作，则问题在于该端口或其配置。

如果以上步骤都无法解决问题，请收集 monitor 的输出和日志，生成 [supout.rif 文件](/docs/cli-reference/system/sup-output)，并联系 MikroTik 支持。
