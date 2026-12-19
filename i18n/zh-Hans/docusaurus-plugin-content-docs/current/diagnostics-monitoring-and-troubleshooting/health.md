---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/health"
sidebar_position: 13
title: "健康"
description: "本页介绍 MikroTik RouterOS 硬件健康监控，涵盖温度、电压、电流、电源和功耗读数，风扇控制设置，SNMP OID，以及用于告警的 REST API 和脚本示例。"
tags:
  - 'system-health'
  - 'fan-control'
  - 'temperature'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/health
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "健康"
---

支持监控的硬件会显示硬件状态信息，例如温度、电压、电流、风扇转速、电源状态和功耗。相同的读数也可在 WinBox 的 **System → Health** 选项卡中查看。没有硬件传感器的设备不显示任何读数。在 x86 和 CHR 安装上，该菜单只有 `state` 和 `state-after-reboot` 设置，而没有传感器的板卡（例如 hAP ax²）不会输出任何内容。

CCR1072-1G-8S+ 设备上的示例：

```ros
[admin@MikroTik] > /system/health/print 
Columns: NAME, VALUE, TYPE
 #  NAME                VALUE  TYPE
 0  power-consumption   50.8   W   
 1  cpu-temperature     43     C   
 2  fan1-speed          5654   RPM 
 3  fan2-speed          5825   RPM 
 4  fan3-speed          5800   RPM 
 5  fan4-speed          5750   RPM 
 6  board-temperature1  29     C   
 7  board-temperature2  28     C   
 8  psu1-voltage        0      V   
 9  psu2-voltage        12.1   V   
10  psu1-current        0      A   
11  psu2-current        4.2    A
```

`TYPE` 列显示读数的单位：`C` 为摄氏度，`RPM` 为风扇转速，`V` 为电压，`A` 为电流，`W` 为功耗。脚本看到的数值与 CLI 显示的相同。SNMP 对温度、电压和功率使用分单位（deci-units）（23.8 V → 238），电流在旧版 OID 中单位为 mA，在动态 gauge 表中单位为 dA（请参阅下文的 SNMP 章节）。

要打印单个读数，按名称进行过滤：

```ros
[admin@MikroTik] > /system/health/print where name="cpu-temperature"
Columns: NAME, VALUE, TYPE
 #  NAME             VALUE  TYPE
 0  cpu-temperature  43     C   
```

要查看特定 RouterBOARD 产品支持哪些健康数据，请查阅 [mikrotik.com](https://mikrotik.com/products) 上的产品规格。

## Readings

| 读数 | 单位 | 说明 |
| :-- | :-- | :-- |
| `voltage` | V | 具有单个电源输入的设备上的供电电压 |
| `psuN-voltage` | V | 电源 N 的电压 |
| `psuN-input-voltage` | V | 电源 N 的输入（市电）电压 |
| `jack-voltage`、`2pin-voltage`、`poe-in-voltage` | V | 特定电源输入的电压（用于不带 PSU 的设备） |
| `poe-outN-voltage` | V | PoE-out 端口 N 上的电压 |
| `psuN-current` | A | 电源 N 汲取的电流 |
| `power-consumption` | W | 总功耗 |
| `poe-out-consumption` | W | 当前 PoE-out 功耗 |
| `psuN-power` | W | 电源 N 的功率 |
| `temperature` | C | 具有单个传感器的设备上的设备温度 |
| `cpu-temperature` | C | CPU 温度 |
| `board-temperatureN` | C | 主板温度传感器 N |
| `phy-temperature` | C | PHY 温度 |
| `sfp-temperature` | C | SFP 模块温度 |
| `switch-temperature` | C | 交换芯片温度 |
| `pcie-switch-temperature` | C | PCIe 交换芯片温度 |
| `psuN-temperature` | C | 电源 N 的温度 |
| `fan-state` | — | 风扇状态：`ok` 或 `fail` |
| `fanN-speed` | RPM | 风扇 N 的转速 |
| `psuN-fan-speed` | RPM | 电源 N 内部风扇的转速 |
| `psuN-state` | — | 电源 N 的状态（请参阅下方的状态表） |

带编号的名称（`psuN`、`fanN`、`board-temperatureN`、`poe-outN`）的索引从 1 开始，具体数量取决于设备。哪些读数会出现，取决于设备的硬件传感器。

设备温度偏高时，风扇转速读数为 0 RPM 可能表示风扇已停止或出现故障。

### Voltage

支持电压监控的路由器会显示供电电压值。在 CLI、Winbox 和脚本中，该值以伏特为单位报告；通过 SNMP 则以 dV 为单位（CLI 值乘以 10）。

具有 PEXT 和 PoE 电源输入的路由器使用 PEXT 进行校准。因此，由于额外的以太网保护链路，通过 PoE 显示的值可能低于输入电压。

```ros
[admin@MikroTik] > /system/health/print 
Columns: NAME, VALUE, TYPE
#  NAME         VALUE  TYPE
0  voltage      23.8   V   
1  temperature  39     C 
```

### Temperature

支持温度监控的路由器会显示温度读数。在 CLI、WinBox 和脚本中，该读数以摄氏度为单位；通过 SNMP 获取时，该值会乘以 10。不同设备使用不同的温度传感器，例如 `cpu-temperature`、`board-temperature1`、`sfp-temperature`、`phy-temperature` 或 `switch-temperature`。某些读数仅在相应组件存在时才出现，例如 `sfp-temperature` 仅在安装了 SFP 模块时显示。可在 [mikrotik.com](https://mikrotik.com/products) 的规格说明中查看设备经测试的环境温度范围。经测试的环境温度范围是指设备在物理上可以所处的温度范围。它**不**等同于系统健康监控器所报告的温度。

### 电源状态 {#power-supply-states}

配备冗余电源的设备会报告每个电源的状态。对于带电池备份的设备，请参阅 [UPS](/docs/system-information-and-utilities/ups) 页面。可能的取值有：

| 值 | 说明 |
| :-- | :-- |
| `ok` | 电源工作正常。 |
| `fail` | 电源发生故障。 |
| `not-present` | 该插槽中未检测到电源。 |
| `idle` | 电源存在但处于空闲状态。 |
| `no-input` | 电源无输入电力。 |

`fail` 或 `no-input` 值表示电源或其供电来源存在问题。

### 旧版设备 {#legacy-devices}

如果旧修订版本的 CRS112、CRS210 和 CRS109 设备通过 PoE 供电，Health 仅会显示最高 26.7 V 的正确电压。如果使用更高的电压，Health 将始终显示 16 V。

基于 x86（旧版 PC 硬件）的设备使用另一组读数名称，例如 `core`、`3.3v`、`5v`、`12v`、`lm87-temp`、`cpu-temp`、`board-temp`、`voltageN`、`tempN` 和 `fanN`。

## 风扇控制与行为 {#fan-control-and-behavior}

[/system/health/settings](/docs/cli-reference/system/health/settings) 菜单控制带风扇设备的风扇行为。

有三个参数可启动风扇：PoE-out 功耗、SFP 温度和 CPU 温度。当其中一个参数超过最佳值时，风扇启动。

### PoE-out consumption

如果设备具有 PoE-out，则风扇 RPM 将按下表变化：

| PoE-out load | RPM % of max fan speed |
| :-- | :-- |
| 0%..24% | Fan speed 0% |
| 25%..46% | Fan speed 25% |
| 47%..70% | Fan speed 50% |
| 71%..92% | Fan speed 75% |
| 93%.. | Fan speed 100% |

对于配备 **PWM** 风扇的设备，转速将在 9..88% 范围内线性升高或降低（低于 100 W 时风扇 RPM 为 0）。

### 手动风扇控制选项 {#manual-fan-control-option}

CRS3xx、CRS5xx 和 CCR2xxx 设备，以及修订版 CCR1036-8G-2S+-r2、CCR1036-12G-4S-r2 和 CCR1016-12S-1S+-r2 设备支持手动风扇控制。

在 [`/system/health/settings`](/docs/cli-reference/system/health/settings) 中进行设置——所有参数，包括手动风扇控制选项 `fan-mode`、`use-fan`、`use-fan2`、`fan-switch` 和 `fan-on-threshold`，以及只读的 `active-fan`/`active-fan2` 状态，均在 CLI 参考中说明。带主风扇和辅助风扇的设备（如 RB1100、CCR1016 和 CCR1036 设备）也支持手动风扇控制。

例如，要让风扇至少以其最大转速的四分之一持续运行：

```ros
/system/health/settings/set fan-min-speed-percent=25
```

当主风扇发生故障时，设备会自动切换到辅助风扇，并且 `active-fan`（或 `active-fan2`）会变为 `auxiliary`。在 CRS3xx、CRS5xx、CCR2xxx、CCR1016r2 和 CCR1036r2 设备上，风扇状态的变化也会写入日志。

使用 `/system/health/settings/detect-fans` 命令检测连接到设备的风扇，例如在安装或更换风扇后。

### 风扇控制详解 {#fan-control-in-detail}

- 如果内部测得的至少一个温度（CPU、SFP、switch、board）超过 **fan-target-temp**，风扇就会开始转动。温度越高，风扇转速越快。

- 配备 PWM 风扇的设备：风扇会线性提高 RPM，尽可能将温度保持在 **fan-target-temp**；当温度达到或超过 **fan-full-speed-temp** 时，风扇达到最大 RPM。
- 配备 DC 风扇的设备：默认情况下，风扇会以更高的最低 RPM 开始转动。这可能会使设备充分冷却，以至于当 **fan-min-speed-percent** 为 **0%** 时风扇完全停止；使用默认值 **12%** 时，风扇永远不会完全停止，从而减少噪声和启停峰值。当温度回升到 **fan-target-temp** 时，风扇会再次开启。

一个例外：S+RJ10 模块在触发风扇之前具有 65 C 的温度阈值，因此风扇会以更高的初始转速开始转动以冷却设备。上述所有功能都与 **fan-control-interval** 参数值直接相关，因为它决定了风扇控制器监控所有传感器数据并应用风扇控制更改的频率。

PWM 和 DC 风扇对风扇控制的反应不同。PWM 风扇会以线性方式提高或降低 RPM。然而，DC 风扇只有少数几个可运行的速度档位。

所有读数均为近似值。其目的是告知用户可能发生或即将发生的故障。

## 监控健康状况并获取告警 {#monitor-health-and-get-alerts}

### Fault LEDs

某些设备可以使用 LED 指示硬件故障。当风扇停止工作时，使用 `fan-fault` LED 类型点亮 LED：

```ros
/system/leds/add leds=led1 type=fan-fault
```

在 PoE out 设备上，`poe-fault` 类型与设备专用的 PoE 故障 LED 配合使用（它不像其他状态那样被分配）；当 PoE out 预算接近所支持的最大限制时，该类型会点亮 PoE 故障 LED。

有关 LED 类型和设备支持的完整列表，请参阅 [LED](/docs/hardware/leds) 页面。

### SNMP trap

如需基于 SNMP 的监控，请启用 `temp-exception` trap 生成器。温度达到 100 C 或达到 `cpu-overtemp-threshold` 设置的值时，路由器会发送 SNMP trap。详情请参阅 [SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp) 页面。

### SNMP OIDs

所有健康状态读数均以 `.1.3.6.1.4.1.14988.1.1.3.<index>.0` 的形式公开在 [MIKROTIK-MIB](https://mikrotik.com/download) 的 `1.3.6.1.4.1.14988.1.1.3` 子树下：

| 索引 | 对象名称 | 读数 |
| :-- | :-- | :-- |
| 1 | `mtxrHlCoreVoltage` | 核心电压（V） |
| 2 | `mtxrHlThreeDotThreeVoltage` | 3.3 V 电源轨电压 |
| 3 | `mtxrHlFiveVoltage` | 5 V 电源轨电压 |
| 4 | `mtxrHlTwelveVoltage` | 12 V 电源轨电压 |
| 5 | `mtxrHlSensorTemperature` | 传感器芯片温度（C） |
| 6 | `mtxrHlCpuTemperature` | CPU 温度 |
| 7 | `mtxrHlBoardTemperature` | 板卡温度 |
| 8 | `mtxrHlVoltage` | 主电压 |
| 9 | `mtxrHlActiveFan` | 活动风扇的名称 |
| 10 | `mtxrHlTemperature` | 温度 |
| 11 | `mtxrHlProcessorTemperature` | 处理器温度 |
| 12 | `mtxrHlPower` | 功耗（W） |
| 13 | `mtxrHlCurrent` | 电流（mA） |
| 14 | `mtxrHlProcessorFrequency` | CPU 频率（MHz） |
| 15 | `mtxrHlPowerSupplyState` | PSU 状态（0 = 异常，1 = 正常） |
| 16 | `mtxrHlBackupPowerSupplyState` | 备用 PSU 状态（0 = 异常，1 = 正常） |
| 17 | `mtxrHlFanSpeed1` | 风扇 1 转速（RPM） |
| 18 | `mtxrHlFanSpeed2` | 风扇 2 转速（RPM） |
| 19 | `mtxrAlarmSocketStatus` | 告警接口状态（0 = 未激活，1 = 已激活） |

温度、电压和功率值均乘以 10（除以 10 即得到实际值）。电流以 mA 报告，频率以 MHz 报告，风扇转速以 RPM 报告。哪些索引会返回值取决于设备的硬件传感器；在设备上运行 `/system/health/print oid` 可查看其实际的 OID 映射。

表中的静态 OID 是固定的旧版集合。较新的读数——例如 fan 2 之外的风扇转速、每路电源的读数（`psuN-*`）、`pcie-switch-temperature` 以及 PoE-out 电压——可在 `.1.3.6.1.4.1.14988.1.1.3.100` 的动态 gauge 表中获取。该表的每一行按名称（`mtxrGaugeName`）列出一个读数，以及其原始值（`mtxrGaugeValue`）和单位（`mtxrGaugeUnit`：`celsius(1)`、`rpm(2)`、`dV(3)`、`dA(4)`、`dW(5)` 或 `status(6)`）。`dV`、`dA` 和 `dW` 单位分别为分伏、分安和分瓦，因此需将原始值除以 10。

### REST API

使用 REST API 可以将相同的读数读取为 JSON：

```bash
curl -k -u admin https://192.168.88.1/rest/system/health
```

详情请参阅 [REST API](/docs/developer-guides/rest-api) 页面。

### 通过电子邮件发送告警 {#send-an-email-alert}

可以使用脚本配合 scheduler 定期检查读数，并在超过限值时发送电子邮件。先配置 [E-mail](/docs/system-information-and-utilities/e-mail) 设置，再添加脚本和 scheduler 条目：

```ros
/system/script/add name=temp-alert source={
    :local t [/system/health/get [find name="cpu-temperature"] value]
    :if ($t > 65) do={/tool/e-mail/send to="admin@example.com"
        subject="Router overheating" body=("CPU temperature: " . $t)}
}
/system/scheduler/add name=temp-alert start-time=startup interval=5m on-event=temp-alert
```

脚本中的值为 CLI 打印的普通数字（54 C 对应 54），因此示例与 65 进行比较。

有关所有参数，请参阅 [`/system/health`](/docs/diagnostics-monitoring-and-troubleshooting/health) 和 [`/system/health/settings`](/docs/cli-reference/system/health/settings) CLI 参考页面。
