---
sidebar_key: "hardware/poe-out"
sidebar_position: 7
title: "PoE"
description: "本页介绍 MikroTik 设备上的 PoE（以太网供电）：支持的标准和功率等级，在 RouterOS 和 SwOS 中配置与监控 PoE out（PSE）和 PoE in（PD）端口，以及日志记录、警告、示例和故障排查。"
tags:
  - 'poe'
  - 'power-over-ethernet'
source: https://manual.mikrotik.com/docs/hardware/poe-out
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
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

RouterOS 在 WinBox、WebFig 和 CLI 中配置和监视 PoE，菜单位于 `/interface/ethernet/poe`：

- `print` 显示端口的 PoE 设置。
- `monitor` 显示端口的 PoE 状态：`poe-out-status`、PoE out 端口上的电压、电流和功率，以及 PoE in 端口上协商的功率信息。`/interface/ethernet/poe/monitor [find]` 监视所有端口。
- `power-cycle` 在 `duration`（0 到 1 分钟，默认 5 秒）时间内关闭 PoE out 端口的 PoE 输出供电，然后重新开启。
- `export` 显示 `/interface ethernet poe` 部分中已更改的 PoE 设置。

### SwOS

SwOS 界面提供基本的 PoE 输出配置和监控选项，更多详情请参阅 [SwOS 手册](../bridging-and-switching/swos.md)。

## 监视 PoE 端口 {#monitor-poe-ports}

`/interface/ethernet/poe/monitor` 显示每个端口的 PoE 状态：端口类型（`poe-out`、`poe-in` 或 `poe-in/poe-out`）、配置的 `poe-out` 模式和 `poe-voltage`，以及 `poe-out-status`。当端口为 PD 供电时，还会显示施加到 PD 的电压、PD 消耗的电流（mA）和功率，并在 `poe-out-power-pair` 中显示 PSE 通过哪些线对供电：`a` - 1,2 (+) 3,6 (-)；`b` - 4,5 (+) 7,8 (-)；`bt` - 全部 4 对。启用 power-cycle ping watchdog 后，监视结果还会显示被监视主机是否可达（`power-cycle-host-alive`），以及端口在多长时间后执行电源循环（`power-cycle-after`）。在电压不可切换的 PSE 上（例如 hAP ac³），不显示 `poe-voltage` 字段。

### PoE out 状态 {#poe-out-statuses}

- **powered-on** - 已向端口供电，PoE out 按预期工作。
- **waiting-for-load** - PSE 尝试检测是否可以向端口供电。供电时，电阻应在 3kΩ 至 26.5kΩ 范围内。
- **short-circuit** - 在 PoE out 端口检测到短路；电源被切断，仅进行低电压检测。这也可能表示所连接的设备不支持 PoE。
- **overload** - 超出 PoE out 电流限制，端口的电源被切断。各型号的端口限制请参阅对应规格。
- **voltage-too-low** - PD 无法使用 PSE 提供的电压供电（例如，Vmin =>30V，但仅提供 24V）。
- **voltage-too-high** - 所连接设备被检测为 PoE in 设备，但 PSE 的输出电压高于 PD 支持的范围。
- **current-too-low** - PD 消耗的电流（低于 10 mA）低于 PD 应有的电流。
- **no-valid-PSU** - 未检测到有效的电源单元：PSE 没有足够或具备供电能力的电源来为该端口提供 PoE out，因此不供电。支持的电源组合请参阅电源要求。
- **lldp-power-off** - 板卡通过 PoE in 供电，且从上游 PSE 收到的经 LLDP 批准的功率预算不足以给板卡自身的 PoE out 端口供电。
- **low-voltage-pd-detected** - 所连接的 PD 仅支持低电压，无法在所选电压下由此 PSE 供电。为避免损坏 PD，不供电。请使用低电压 PSE 为 PD 供电，或在支持可切换电压模式的 PSE 上将端口切换为低电压（`poe-voltage=low`）。
- **voltage-on-poe-in** - 在 PoE out 端口意外检测到电压，可能有两种情况：
  - **External power source** - 另一台设备正在向该端口供电（PoE in 电压）。
  - **Internal fault** - 该端口的 PoE out 电路可能已损坏。
- **low-voltage-too-low** - PSE 上的低输入电压过低，无法为 PD 供电；不供电。
- **disabled** - 该端口的所有检测和供电均已关闭（`poe-out=off`）。
- **power-cycle** - PSE 控制器正在重置电源，例如在 PoE 控制器升级期间、运行 power-cycle 命令时，或 Ping 失败时（power-cycle-ping）。日志和接口注释将此状态称为 `power_reset`。
- **controller-init** - PSE 控制器初始化。
- **controller-upgrade** - PSE 控制器正在升级。
- **controller-error** - PSE 控制器无响应。

### PoE in 端口 {#poe-in-ports}

:::note
PoE in 监控仅在支持带 LLDP 的 PoE in 的设备上可用。较旧的设备不会在监控中显示 PoE in 端口。
:::

监控 **PoE in** 端口（`port-type: poe-in`）时，monitor 会显示设备通过 PoE 接收的电源信息，例如在支持 802.3bt PoE in 的板卡上：

```ros
/interface/ethernet/poe/monitor ether1
```

```text
              name: ether1
         port-type: poe-in
```

监控还可能显示 `power-limiting port` 消息。这表示 PD（本设备）的供电受到功率限制，因为 LLDP 协商所批准的功率低于 PD 请求的功率。

### SNMP

PoE out 值也可以通过 SNMP 监控。必须在 PSE 上启用 [SNMP](../diagnostics-monitoring-and-troubleshooting/snmp.md)。

可用的 SNMP OID：

| OID | Value |
| :-- | :-- |
| 1.3.6.1.4.1.14988.1.1.15.1.1.1 | interface ID |
| 1.3.6.1.4.1.14988.1.1.15.1.1.2 | interface name |
| 1.3.6.1.4.1.14988.1.1.15.1.1.3 | PoE out status (same values as `poe-out-status` in the monitor) |
| 1.3.6.1.4.1.14988.1.1.15.1.1.4 | voltage in dV (decivolt) |
| 1.3.6.1.4.1.14988.1.1.15.1.1.5 | current in mA |
| 1.3.6.1.4.1.14988.1.1.15.1.1.6 | power usage in dW (deciwatt) |

也可以从 RouterOS 请求 SNMP 值，例如，`snmp-walk` 将输出所有可用 PoE 输出端口的电流值（mA）：

```ros
/tool/snmp-walk address=192.168.99.2 oid=1.3.6.1.4.1.14988.1.1.15.1.1.5
```

要获取非常具体的 OID 值，请使用 `snmp-get` 工具（显示 ether3 接口上的当前 mA）：

```ros
/tool/snmp-get address=192.168.99.2 oid=1.3.6.1.4.1.14988.1.1.15.1.1.5.3
```

## 日志和通知 {#logs-and-notifications}

### Logs

PoE 事件默认会被[记录](../diagnostics-monitoring-and-troubleshooting/log.md)。PoE out 状态变化使用 `poe-out` 主题，PoE in 事件（例如在使用 PoE 供电的板卡上进行的 LLDP 功率协商）使用 `poe-in` 主题。重要事件（例如过载、短路或电源重置）使用 “warning” 主题记录，信息性状态变化使用 “info” 主题记录。日志中的状态名称以下划线表示，例如：

```text
 2026-12-17 20:28:23 poe-out,info ether2 detected poe-out status: powered_on
 2026-12-18 15:34:27 poe-out,warning ether20 detected poe-out status: power_reset
```

为避免 PD 因 current-too-low 而未供电时产生不必要的日志，RouterOS 会过滤此类事件，并且每 512 次 current-too-low 事件添加一条日志记录。

`poe-out` 和 `poe-in` 主题遵循标准的[日志](../diagnostics-monitoring-and-troubleshooting/log.md)机制：可将其排除、按严重级别过滤，或像其他任何主题一样发送到单独的日志目标。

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

### GUI/CLI 警告 {#guicli-warnings}

重要的 PoE 相关问题以警告形式显示：在 WinBox 和 WebFig 的接口列表中（位于 Interfaces 下）、在 CLI 打印输出中作为注释（例如 `/interface/ethernet/poe/print` 中的 `;;; poe-out status: power_reset`）、在 monitor 中作为端口状态，以及在日志中。

触发警告的 PoE 输出状态：

| 状态 | 说明 |
| :-- | :-- |
| **overload** | 超出 PoE out 电流限制。 |
| **short-circuit** | 在端口上检测到短路。 |
| **current-too-low** | 连接的 PD 汲取的电流低于应有的值。 |
| **voltage-on-poe-in** | 在端口上检测到意外电压（例如其他设备正在为其供电）。 |
| **power-cycle** | PoE out 被关闭后再次开启，例如通过 `power-cycle` 或 power-cycle ping。注释和日志将其显示为 `power_reset`。 |

## PoE out

### 如何选择 PoE PSE {#how-to-choose-your-poe-pse}

下表可帮助您选择适合需求的 PSE 设备。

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

部分 MikroTik PoE out 设备在 `/interface/ethernet/poe/settings` 中提供全局 PoE 设置；在其他设备（例如 CRS328-24P-4S+ 和 hAP ac³）上，该菜单不存在。根据设备不同，该菜单包含：

- 每个电源（PSU、DC 插孔或 2 针端子；默认 96 W）可提供的最大功率（单位：瓦），以及为设备供电的 PoE 注入器的最大功率（`poe-in-max-power`）。
- `ether1-poe-in-long-cable`：当设备通过长线缆以 PoE in 供电时，该参数会禁用严格的输入电流监控。
- 只读功率限制：板卡自身预留的功率、板卡在无 PoE out 时的最大功耗、PoE out 总预算，以及每个电源的 PoE out 限制。在由 PSU 功率决定预算的设备上，PoE 预算 = PSU 功率 − RouterBOARD 功耗。
- PoE 控制器（ATtiny）的固件版本。

:::warning
`ether1-poe-in-long-cable` 是一项潜在危险的设置：请谨慎使用。它还可能影响通过 DC 连接器供电的 PSE 上的 PoE out 行为。
:::

#### 端口设置 {#port-settings}

PoE out 在 `/interface/ethernet/poe` 中按端口配置，每个端口独立控制：

- `poe-out` - PoE out 模式：`auto-on`（默认）、`forced-on` 或 `off`，请参阅 PoE out 模式。支持 802.3bt PoE out 的 PSE 还有两个状态：`forced-on-a`（与 `forced-on` 相同，但在 A 线对上供电）和 `forced-on-bt`（在所有 4 个线对上供电，仅可通过 CLI 使用）。无论何种模式，短路和过载保护始终启用。
- `poe-priority` - 端口的重要性，从 0（最高）到 99（最低），默认 10。达到 PoE out 总限制时，优先级最低的端口最先断电。优先级相同时，端口号较小的端口优先级更高。每 6 秒重新检查一次因优先级而被关闭的端口。
- `poe-voltage` - `auto`（默认）、`low` 或 `high`：在具有可切换电压模式的 PSE 上切换两种输出电压（[CRS112-8P-4S-IN](https://mikrotik.com/product/crs112_8p_4s_in)、[CRS328-24P-4S+RM](https://mikrotik.com/product/crs328_24p_4s_rm)、[netPower 16P](https://mikrotik.com/product/netpower_16p)、[CRS354-48P-4S+2Q+RM](https://mikrotik.com/product/crs354_48p_4s_2q_rm)）。其他 PSE 没有此设置。

当 PSE 与 PD 之间通过 LLDP 协商供电时，使用 [Neighbor Discovery](../cli-reference/ip/neighbor/discovery-settings.md) 的 `lldp-poe-power` 属性进行配置；端口没有 `poe-lldp-enabled` 属性。

#### 电源循环设置 {#power-cycle-settings}

RouterOS 可以使用 Ping 监控 PD，并在主机无响应时对 PoE out 端口执行断电重启。断电重启 Ping Watchdog 在 `/interface/ethernet/poe` 中按端口启用：

- `power-cycle-ping-enabled` - 启用 Watchdog（默认 `no`）。如果主机未响应 ICMP 或 MAC-Telnet 数据包，端口将断电重启。
- `power-cycle-ping-address` - 要监控的 IPv4、IPv6 或 MAC 地址。使用 IP 地址时，PSE 需要有一条到达 PD 的活动路由。使用 MAC 地址时，PSE 仅从该以太网接口发送 MAC-Telnet Ping 请求。使用 [bridge VLAN filtering](../bridging-and-switching.md#bridge-vlan-filtering) 或其他 [基础 VLAN 交换](../bridging-and-switching/user-guides/basic-vlan-switching.md) 时，请通过 IP 地址监控 PD。
- `power-cycle-ping-timeout` - 当主机无响应的时长超过该时间（0 到 1 小时，默认 5 秒）时，端口上的 PoE out 会关闭 5 秒。
- `power-cycle-interval` - 按此间隔周期性地对端口执行断电重启（关闭电源 5 秒后再开启）。默认 `none`。与 Ping Watchdog 无关。

启用 Watchdog 后，监控项还会显示被监控主机的状态以及距离下一次断电重启的时间。

### LEDs

大多数设备通过每端口一个 LED 指示 PoE 输出状态；同一 LED 可以以不同颜色点亮：

| LED | PoE 输出状态 |
| :-- | :-- |
| 红色 | **已通电**：在无电压选择的型号上，无论电压为何均显示红色；在具有电压选择的型号以及 802.3bt 型号上，PD 以高电压（802.3af/at）供电 |
| 绿色 | **已通电**，PD 使用低电压（具有可选电压输出的型号） |
| 紫色 | **已通电**，PD 由全部 4 对线对供电（802.3bt） |
| 闪烁（任意颜色） | **短路**或**过载** |

#### 特定型号的 LED 行为 {#model-specific-led-behavior}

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

- **兼容性检测** - 在 auto-on 模式下，先检查端口上的电阻，仅当电阻处于 3kΩ 至 26.5kΩ 的允许范围内时才供电。超出该范围的非标准 PD 不会供电。
- **过载保护** - PoE 输出端口供电期间，会持续检查是否过载。如果检测到过载，则关闭该端口的 PoE 输出，以避免损坏 PD 或 PSE，并在几秒后重新供电以检查情况是否发生变化。
- **短路检测** - PoE 输出端口供电期间，PSE 会持续检查是否短路。如果检测到短路，则关闭该端口的供电，以避免对 PD 和 PSE 造成进一步损坏，并继续检查该端口，直到故障消除。

#### 型号特定功能 {#model-specific-features}

部分 PSE 具有独立的 8 端口分区。在此类设备上，PoE out 独立于 RouterOS 工作：可以重启或升级 RouterOS，而受电设备不会断电。例外情况是 PoE 控制器固件升级，在此期间供电会中断——此类升级始终会在 RouterOS 变更日志中说明。

PoE 预算的定义方式也因型号而异：部分设备的预算上限针对整块板设置，其他设备则按 8 端口分区设置。同样，PoE out 优先级在预算范围内生效：对于按分区设置预算的板卡，优先级按分区应用；对于采用整板预算的板卡，优先级则全局应用。

## PoE in

MikroTik 设备自身也可通过以太网供电，充当 PD（受电设备）。PoE in 端口在同一 `/interface/ethernet/poe` 菜单中管理，并可通过监控输出中的 `port-type: poe-in` 识别。

### 配置 {#configuration-1}

PoE 输入相关选项属于全局设置的一部分，例如：

- **poe-in-max-power** - 告知设备为其供电的 PoE 注入器的最大功率（例如 802.3bt），以便正确计算 PoE 输出功率预算；
- **ether1-poe-in-long-cable** - 当设备通过长电缆供电时，禁用严格的输入/输出电流监测。

### 电源要求 {#power-requirements}

使用 PoE in 为设备供电时，电源必须与设备输入相匹配。请查阅设备规格页面，了解支持的 PoE in 电压范围和标准：

- PSU 或 PoE 注入器输出电压必须在设备输入电压范围内（例如，无源 PoE 型号上为 8-30 V 或 12-57 V）。电压过低可能导致设备无法启动或在负载下重启，电压过高则可能损坏设备。
- 电源必须为设备本身提供足够功率；如果设备还为其他设备供电，则还必须满足 PoE out 预算——有关预算的计算方式，请参阅 PoE out 限制和全局设置。
- MikroTik 设备上的无源 PoE in 使用 Mode B 极性（引脚 4,5 (+) 和 7,8 (-)），但支持 802.3bt PoE in 的设备除外，这些设备可通过全部四对线接受供电。
- 使用 802.3af/at PSE 或无源 2 对 PoE 注入器为支持 PoE out 和 802.3bt（PoE++）PoE in 的设备供电，不视为有效电源：PoE out 将无法工作，并且监视器会在 PoE out 端口上显示 `no-valid-PSU` 状态。请改用 802.3bt PSE 或 4 对无源注入器。

当设备本身通过 PoE 供电并使用 LLDP 功率协商时（请参阅 [Neighbor Discovery](../cli-reference/ip/neighbor/discovery-settings.md) `lldp-poe-power`），设备会将其请求的功率告知上游 PSE，后者据此批准功率。如果批准的功率低于请求的功率，监视器会显示 `power-limiting port` 消息（请参阅 PoE in 端口），并且部分 PoE out 端口可能无法供电。

## 示例 {#examples}

### PoE out

#### 为非标准 PD 供电（forced-on） {#power-non-standard-pds-forced-on}

对于未提供所需电阻（3kΩ 至 26.5kΩ）的 PD，在 `auto-on` 模式下不会供电。请改用 `forced-on` 为其供电：

```ros
/interface/ethernet/poe/set ether5 poe-out=forced-on
```

在支持 802.3bt 的 PSE 上，`forced-on-a` 和 `forced-on-bt` 通过 A 对或全部四对线为 PD 供电（`forced-on-bt` 仅可通过 CLI 使用）。其他 PSE 会拒绝这些值。为节省功率并提高安全性，请使用 `poe-out=off` 禁用未使用端口上的 PoE out。

#### 端口优先级 {#port-priorities}

PoE 输出优先级决定在达到 PoE 输出总限制时哪些端口先断电。*0* 为最高优先级，*99* 为最低优先级：

```ros
/interface/ethernet/poe/set ether2 poe-priority=10
/interface/ethernet/poe/set ether3 poe-priority=13
/interface/ethernet/poe/set ether4 poe-priority=11
/interface/ethernet/poe/set ether5 poe-priority=14
```

如果超出总限制，则优先级最低的端口先被禁用（先 ether5，再 ether3）。被禁用的端口每隔几秒重新检查一次；一旦功率预算允许，就会按相反顺序重新供电。

当多个端口具有相同优先级时，端口号最小的端口优先：如果所有端口优先级相同，则先禁用 ether5，再禁用 ether4，最后禁用 ether3。

#### 定时断电重启 {#scheduled-power-cycle}

使用 `power-cycle-interval` 定期对 PoE out 端口执行断电重启，例如每天重启一次连接的设备：

```ros
/interface/ethernet/poe/set ether5 power-cycle-interval=1d
```

要执行一次端口断电重启，请运行 `/interface/ethernet/poe/power-cycle ether5`。断电重启期间，监视器显示状态 `power-cycle`。

#### 电源循环 Watchdog（power-cycle-ping） {#power-cycle-watchdog-power-cycle-ping}

监控所连接的 PD，并在主机无响应时对该端口执行断电重启：

```ros
/interface/ethernet/poe/set ether1 power-cycle-ping-enabled=yes \
    power-cycle-ping-address=192.168.99.10 power-cycle-ping-timeout=30s
```

ether1 上的 PD 通过 ICMP Ping 进行监控。如果 192.168.99.10 上的主机超过 30 秒无响应，则该端口的 PoE out 会关闭 5 秒。

#### 监控 PoE out {#monitor-poe-out}

监控为 PD 供电的 CRS328-24P-4S+ 端口：

```ros
/interface/ethernet/poe/monitor ether2 once
```

```text
                name: ether2    
           port-type: poe-out   
             poe-out: auto-on   
         poe-voltage: auto      
      poe-out-status: powered-on
     poe-out-voltage: 52.3V     
     poe-out-current: 118mA     
       poe-out-power: 6.1W      
  poe-out-power-pair: b         
```

#### 检查功率限制 {#check-the-power-limits}

使用全局设置查看 PoE out 预算以及设备的只读功率限制：

```ros
/interface/ethernet/poe/settings/print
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

当设备本身通过 PoE 供电器（例如 802.3bt）供电时，使用 `poe-in-max-power` 全局设置声明供电器的功率，以便正确计算 PoE 输出预算：

```ros
/interface/ethernet/poe/settings/set poe-in-max-power=144
```

## 故障排除 {#troubleshooting}

如果 PD 在使用 PoE 输出供电时无法上电或意外重启，请按以下清单逐项排查：

1. **先检查端口状态。** 对该端口运行 `/interface/ethernet/poe/monitor`，`poe-out-status` 的值通常直接指向问题所在，例如 `overload`、`short-circuit`、`voltage-too-low` 或 `no-valid-PSU`。查看 PoE 输出状态的完整列表。
2. **检查日志。** PoE 状态变化会记录在 `poe-out` 主题下，请参阅日志。
3. **尝试使用其他网线。** 直接在 PSE 处使用短而优质的跳线，以排除布线问题。
4. **检查 PSE 的电源。** 使用 `/interface/ethernet/poe/settings/print` 查看限制：
   - PSU 必须覆盖 PSE 自身的功耗、所有已供电 PD 的功耗，以及约 10% 的余量。
   - 输入电压过低会导致 PD 上出现 `voltage-too-low` 状态（例如，DC 线缆过长或 PSU 负载过大）。
   - 在具有 802.3bt PoE 输入的板卡上，确保设备由有效电源供电，否则会出现 `no-valid-PSU` 状态且 PoE 输出保持关闭 - 请参阅电源要求。
5. **对照 PD 的数据表检查兼容性：**
   - 同时检查 PSE 和 PD 的规格：被动 PoE 输入设备（例如输入电压最高 30 V）不能由更高电压的电源供电。在被动 PSE 上，PoE 输出电压与 PSE 输入电压相同，因此由 48 V PSU 供电的 PSE 也会在其 PoE 输出端口上输出 48 V - 对于低电压 PD，请使用低电压 PSU 或具有可选输出电压的 PSE。
   - PD 支持的输入电压必须与 PSE 输出电压匹配。
   - PSE 与 PD 之间的引脚极性差异（Mode A 或反接）。
6. **尝试使用 `forced-on`** 以支持非标准 PD，但需先确认 PD 支持 PSE 的电压和极性（请参阅为非标准 PD 供电）。
7. **更新 RouterOS。** PoE 功能会定期获得修复和更新，请确保运行最新的 [RouterOS 版本](https://mikrotik.com/download)。
8. **隔离 PD。** 使用匹配的被动 PoE 供电器为其供电。如果通过供电器可以正常工作，但通过 PSE 端口不能正常工作，则问题出在该端口或其配置。

如果以上步骤都无法解决问题，请收集 monitor 的输出和日志，生成 [supout.rif 文件](../cli-reference/system/sup-output.md)，并联系 MikroTik 支持。
