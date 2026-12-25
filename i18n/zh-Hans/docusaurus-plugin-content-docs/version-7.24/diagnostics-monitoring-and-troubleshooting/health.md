---
title: "健康"
description: "本页介绍 MikroTik RouterOS 的硬件健康监控功能，详细说明受支持设备上的温度、电压、风扇转速和 CPU 状态等指标。文中包含 CLI 示例、关于设备限制的警告，以及基于 PoE-out 负载或温度阈值的风扇控制参数。"
tags:
  - 'system-health'
  - 'fan-control'
  - 'temperature'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/health
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "健康"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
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

有三个参数可能影响风扇运行：PoE-out 功耗、SFP 温度和 CPU 温度。只要其中一个参数超过最佳值，风扇就会启动。

#### PoE-out 功耗 {#poe-out-consumption}

如果设备具有 PoE-out，则风扇 RPM 将按下表变化：

| PoE-out 负载 | RPM 占最大风扇转速的百分比 |
| :-- | :-- |
| 0%..24% | 风扇转速 0% |
| 25%..46% | 风扇转速 25% |
| 47%..70% | 风扇转速 50% |
| 71%..92% | 风扇转速 75% |
| 93%.. | 风扇转速 100% |

对于配备 **PWM** 风扇的设备，转速将从 9..88% 线性升高或降低（注意：低于 100W 时风扇 RPM=0）

#### 有限的手动风扇控制选项 {#limited-manual-fan-control-option}

:::info
从 RouterOS 7.9 版本开始，为 CRS3xx、CRS5xx 和 CCR2xxx 设备增加了有限的手动风扇控制选项。

从 RouterOS 7.14 版本开始，CCR1036-8G-2S+-r2、CCR1036-12G-4S-r2 和 CCR1016-12S-1S+-r2 设备可支持有限的手动风扇控制。
:::

风扇行为可通过 system health 的 settings 部分进行调整：

```
/system/health/settings/set 
```

可用属性说明如下：

| 属性 | 说明 |
| :-- | :-- |
| **fan-full-speed-temp** (*integer* *[-273..65];* 默认值：**65**) | 设置风扇转速提升至最大可能 rpm 的温度值。<br/> 从 CPU、PHY、SWITCH 和 SFP 读取温度，并根据温度最高的组件调整风扇转速。 |
| **fan-target-temp** (*integer* *[-273..65];* 默认值：**58**) | 设置最热组件的目标温度。风扇行为将依据该设置进行调整，以将温度保持在目标范围内。 |
| **fan-min-speed-percent** (*integer* *[0..100];* 默认值：**取决于 FAN 控制器**) | 设置风扇转速的最低百分比，使风扇的 rpm 不会低于该值。**\*注意：**默认值可能因 FAN 控制器芯片和/或特定型号的要求而异。从 RouterOS 7.14 版本起，默认值设为 **12**，此前所有版本均为 **0**。 |
| **fan-control-interval** (*integer* *[5..30];* 默认值：**30**) | 设置从 CPU、PHY、SWITCH 和 SFP 获取温度值的实际温度数据读取间隔。<br/><strong>*注意：</strong>此设置直接影响 CPU 使用率 |
| **cpu-overtemp-check** *(yes \| no; 默认值：no)* | 启用/禁用 CPU 过温监控。<br/><em>（适用于 ARM/ARM64 设备）</em> |
| **cpu-overtemp-threshold** *(integer [0..105]; 默认值：105)* | 触发过温保护前的最高温度。 |
| **cpu-overtemp-startup-delay** *(time; 默认值：1m)* | 启动后启用过温监控前的延迟时间。 |

#### 风扇控制简要说明 {#brief-description-of-the-fan-control}

如果内部测得的温度（CPU、SFP、Switch、Board 等）中至少有一项超过 **fan-target-temp**，风扇就会开始转动。温度越高，风扇转速越快。对于配备 PWM 风扇的设备，当内部测得的温度超过 **fan-target-temp** 时，风扇会线性提高转速，尽可能将温度维持在 **fan-target-temp**；当温度等于或超过 **fan-full-speed-temp** 时，风扇将达到最大转速。对于配备 DC 风扇的设备，当内部测得的温度超过 **fan-target-temp** 时，风扇会开始转动，但默认以较高的最低转速运行。如果 **fan-min-speed-percent** 设为 **0%**，可能会将设备冷却到风扇完全停止的程度；而在默认值 **12%** 下，风扇永远不会完全停转，从而降低可能出现的噪声和启停峰值。随后温度可能缓慢回升至 **fan-target-temp**，风扇会再次启动。目前有一个例外：S+RJ10 模块的温度阈值为 65C，达到该温度后才会触发风扇。由于该温度阈值较高，风扇会以较高的初始转速启动来为设备降温。上述所有功能都与 **fan-control-interval** 参数值直接相关，因为它决定了 FAN 控制器多久监控一次所有传感器数据并触发风扇控制的变化。

:::warning
PWM 风扇和 DC 风扇对风扇控制的响应方式不同。PWM 风扇会线性地提高或降低转速，而 DC 风扇只能在少数几个转速档位上运行。
所有读数均为近似值，可能并非 100% 精确。其用途是向用户提示可能发生或即将发生的故障。
:::
