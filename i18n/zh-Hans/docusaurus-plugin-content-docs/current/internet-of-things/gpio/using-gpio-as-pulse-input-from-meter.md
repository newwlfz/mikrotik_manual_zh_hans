---
sidebar_key: "internet-of-things/gpio/using-gpio-as-pulse-input-from-meter"
sidebar_position: 1
title: "将 GPIO 用作计量设备的脉冲输入"
description: "使用 MikroTik 设备的 GPIO 作为脉冲输入，读取水表、电表或其他仪表，并通过 RouterOS 脚本对脉冲进行计数。"
source: https://manual.mikrotik.com/docs/internet-of-things/gpio/using-gpio-as-pulse-input-from-meter
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "将 GPIO 用作计量设备的脉冲输入"
---

有些水表、电能表或其他仪表具有脉冲输出。仪表规格说明中会描述多少个脉冲代表一个整数计量单位。例如，用于编写本手册的电能表每 1kWh 产生 1000 个脉冲，因此每个脉冲为 1Wh。可以使用 KNOT 的数字 GPIO 输入（pin5）读取这些脉冲，并统计电能表后端的电能消耗。为此，需要绘制一个简单的 MOSFET 电路图，并按下图连接所有部件：

![Circuit diagram connecting the meter pulse output to the KNOT GPIO pin5 through resistors and a transistor, with +24V and GND pin1](/img/bede935d660039e3.png)

下一步是编写一个 RouterOS 脚本，在每次收到脉冲时执行：

```bash
/iot gpio digital
set pin5 script=":global scriptRunning; :global pulse;\
:if (\$scriptRunning!=true) do={\
:set \$scriptRunning true;\
:set \$pulse (\$pulse+1);\
:log info message=(\"GPIO pulse No. \".\$pulse);\
:delay 1s;\
:set \$scriptRunning false;\
}"
```

配置 GPIO 后，上述脚本会在每次脉冲时创建一条日志条目：

```bash
15:32:22 script,info GPIO pulse No. 1 
15:38:01 script,info GPIO pulse No. 2 
15:43:38 script,info GPIO pulse No. 3 
15:49:15 script,info GPIO pulse No. 4 
15:54:51 script,info GPIO pulse No. 5 
16:00:27 script,info GPIO pulse No. 6 
16:06:02 script,info GPIO pulse No. 7 
16:11:37 script,info GPIO pulse No. 8 
16:17:12 script,info GPIO pulse No. 9 
16:22:48 script,info GPIO pulse No. 10 
```
