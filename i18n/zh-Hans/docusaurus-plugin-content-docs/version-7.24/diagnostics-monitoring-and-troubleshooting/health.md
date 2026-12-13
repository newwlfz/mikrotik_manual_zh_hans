---
title: "Health"
description: 'This page documents MikroTik RouterOS hardware health monitoring features, detailing metrics like temperature, voltage, fan speed, and CPU status for supported devices. It includes CLI examples, warnings about device limitations, and fan control parameters based on PoE-out load or temperature thresholds.'
tags:
  - 'system-health'
  - 'fan-control'
  - 'temperature'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/health
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T05:45:38.120Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

支持监控的硬件会显示不同的硬件状态信息，例如温度、电压、电流、风扇转速等。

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

:::info
有关 RouterBOARD 产品的功能可用性，请查看 [mikrotik.com](https://mikrotik.com/products)
:::

在 [CCR2004-16G-2S+PC](https://mikrotik.com/product/ccr2004_16g_2s_pc) 设备上进行高强度健康监控（从控制台、winbox 或 SNMP）会造成显著的 CPU 负载。

### Voltage

支持电压监控的路由器将显示供电电压值。在 CLI/Winbox 中显示为伏特。在 scripts/API/SNMP 中，该值为 dV，或为 CLI/Winbox 中显示的值

**注意：** 具有 PEXT 和 PoE 电源输入的路由器使用 PEXT 进行校准，因此，由于额外的以太网保护链路，通过 PoE 显示的值可能低于输入电压。

```ros
[admin@MikroTik] > /system/health/print 
Columns: NAME, VALUE, TYPE
#  NAME         VALUE  TYPE
0  voltage      23.8   V   
1  temperature  39     C 
```

:::warning
如果旧版 CRS112、CRS210 和 CRS109 设备通过 PoE 供电，则 Health 仅在最高 26.7V 时显示正确电压。如果使用更高电压，Health 将显示恒定的 16V。
:::

### Temperature

支持温度监控的路由器将显示温度读数。在 CLI/Winbox 中显示为摄氏度。使用 scripts/API/SNMP 时，该值为 CLI/Winbox 中显示值乘以 10。根据设备不同，存在多种温度传感器。这些传感器可能指：cpu-temperature、pcb-temperature、sfp-temperature。可在 [mikrotik.com](https://mikrotik.com/products) 的规格说明中查找设备的测试环境温度范围。测试环境温度范围是设备可实际放置的环境温度。它**并不**等同于系统健康监控器报告的温度！

### 风扇控制与行为 {#fan-control-and-behavior}

**子菜单：** `/system/health`

通过此菜单，用户可以控制 TILE 架构[设备](https://mikrotik.com/download)上的风扇行为。

:::info
从 6.45.5 版本开始，风扇稳定性得到改进。
:::

There are three parameters that may affect fan behaviour: PoE-out consumption, SFP temperature and CPU temperature. As soon as one of the parameters exceeds the optimal value, the fans are started.

#### PoE-out consumption

If a device has PoE-out, then the fan RPM will change as described below:

| PoE-out load | RPM % of max FAN speed |
| :-- | :-- |
| 0%..24% | FAN speed 0% |
| 25%..46% | FAN speed 25% |
| 47%..70% | FAN speed 50% |
| 71%..92% | FAN speed 75% |
| 93%.. | FAN speed 100% |

For devices with **PWM** fans, the speed will linearly increase or decrease from 9..88% (note: below 100W the fan RPM=0)

#### Limited manual fan-control option

:::info
Starting from RouterOS version 7.9 limited manual fan-control options have been added for CRS3xx, CRS5xx and CCR2xxx devices.

Starting from RouterOS version 7.14 limited manual fan-control is available for the CCR1036-8G-2S+-r2, CCR1036-12G-4S-r2 and CCR1016-12S-1S+-r2 devices.
:::

Fan behavior can be manipulated using the settings section of system health:

```
/system/health/settings/set 
```

Available properties are described below:

| Property | Description |
| :-- | :-- |
| **fan-full-speed-temp** (*integer* *[-273..65];* Default: **65**) | Sets the temperature value upon which the fan speed will be increased to the maximum possible rpm. <br/> Reads temperature from CPU, PHY, SWITCH and SFP and adjusts fan speed based on the component with the highest temperature. |
| **fan-target-temp** (*integer* *[-273..65];* Default: **58**) | Sets the target temperature for the hottest component. Based on this setting, it adjusts fan behavior to hold temperatures in target range. |
| **fan-min-speed-percent** (*integer* *[0..100];* Default: **depends on FAN controller**) | Sets the minimum percentage of fan speed thus not allowing fans to have a lower rpm than this value. **\*NOTE:** the default value may vary based on FAN controller chip and/or specific model requirements. From RouterOS version 7.14, the default value is set to **12**, and all previous versions have **0.** |
| **fan-control-interval** (*integer* *[5..30];* Default: **30**) | Sets the actual temperature data read interval to get temperature values from CPU, PHY, SWITCH and SFP. <br/><strong>*NOTE:</strong> THIS SETTING DIRECTLY AFFECTS CPU USAGE |
| **cpu-overtemp-check** *(yes \| no; Default: no)* | Enables/disables CPU overtemperature monitoring. <br/><em>(Available for ARM/ARM64 devices)</em> |
| **cpu-overtemp-threshold** *(integer [0..105]; Default: 105)* | Maximum temperature before triggering an overtemperature protection. |
| **cpu-overtemp-startup-delay** *(time; Default: 1m)* | Delay after startup before enabling overtemperature monitoring. |

#### Brief description of the fan-control

If at least one of the internal measured (CPU, SFP, Switch, Board etc.) temperatures exceeds **fan-target-temp**, the fans will start to spin. The higher the temperature, the faster the fans will spin. For devices with PWM fans, as the internal measured temperatures exceed **fan-target-temp**, the fans will linearly increase their RPM to try to keep the temperature at **fan-target-temp** if possible and will get to their Max RPM when the temperature is equal to or exceeds **fan-full-speed-temp**.  For devices with DC fans, as the internal measured temperatures exceed **fan-target-temp**, the fans will start spinning but at a higher minimum RPM by default. This may result in cooling the device to the point where the fans turn off completely if **fan-min-speed-percent** is set to **0%**, while with the default value of **12%** fans will never go to a full stop therefore reducing the noise and On/Off peaks that may occur. The temperature then may slowly increase to **fan-target-temp** and the fans will turn on again. Currently, there is one exception. The S+RJ10 modules have a temperature threshold of 65C before they trigger the fans. Since it's a higher temperature threshold, the fans will start spinning at a higher initial speed to cool the device. All the above mentioned functionality is directly related to the **fan-control-interval** parameter value as it will determine how often the FAN controller monitors all sensor data and triggers changes in fan-control.

:::warning
PWM and DC fans react to fan-control differently. While PWM fans will increase/decrease their RPM in a linear way the DC fans have only a few possible speed ratings at which they may operate.
All readings are approximate and may not be 100% precise. Their purpose is to ~inform users about possible/upcoming failures.
:::
