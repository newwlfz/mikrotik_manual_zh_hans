---
sidebar_key: "system-information-and-utilities/ups"
sidebar_position: 16
title: "UPS"
description: 'UPS monitor feature for APC UPS units supports serial/USB connections, enabling graceful power outage handling with hibernate and safe reboot capabilities. It monitors battery status, runs tests, logs power changes, and requires manual installation via ups.npk package.'
tags:
  - 'ups'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/ups
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## 摘要 {#summary}

**子菜单：** `/system/ups`
**标准：**  `APC Smart Protocol`

UPS 监控功能适用于通过串行 RS232 或 USB 连接支持“智能”信号传输的 APC UPS 设备。UPS 监控服务未包含在默认软件包集合中，因此需要手动下载并安装 ups.npk 软件包。该功能使网络管理员能够监控 UPS，并将路由器设置为以“平稳”方式处理任何断电，而不会造成路由器损坏或数据损坏。该功能的基本目的是确保路由器在长时间断电后能够重新上线。为此，路由器会监控 UPS，并在市电断电且 UPS 电池剩余电量低于 10% 时，将自身设置为休眠模式。随后，路由器会（在休眠模式下）继续监控 UPS，并在市电恢复后自行重启。如果 UPS 电池耗尽且路由器完全断电，则当“市电”恢复时，路由器将重新通电并恢复正常运行。

MikroTik RouterOS 上的 UPS 监控功能支持：

- 在电源和电池故障时休眠并安全重启
- UPS 电池测试和运行时间校准测试
- 监控 UPS 支持的所有“智能”模式状态信息
- 电源变化日志记录

## 连接 UPS 设备 {#connecting-the-ups-unit}

UPS 可以通过串行 RS232 线缆或 USB 线缆连接到路由器。

### USB connection

USB 设备通过 HID 端口进行寻址。端口名称为 `usbhidX`，例如 `usbhid1`：

```ros
/system/ups/add port=usbhid1 name=ups disabled=no
```

在 `/port/print` 中显示为 `usb1` 的 USB 端口不是 USB UPS 的有效端口。使用该端口将导致失败：

```text
[admin@MikroTik] > /system/ups/add port=usb1 name=ups
failure: port is inactive
```

### 串行连接 {#serial-connection}

串行 APC UPS（BackUPS Pro 或 SmartUPS）需要专用串行线缆。如果 UPS 未附带线缆，可从 APC 订购，或按图示自制。请使用以下接线图：

| Router Side (DB9f) | Signal | Direction | UPS Side (DB9m) |
| --: | :-- | :-- | --: |
| 2 | Receive | IN | 2 |
| 3 | Send | OUT | 1 |
| 5 | Ground |  | 4 |
| 7 | CTS | IN | 6 |

如果使用 RouterBOARD 设备，请务必将“RouterBOOT setup key”设置为 *Delete*，而不是默认的 *Any key*。这样做是为了避免在 RouterBOARD 启动期间，因 UPS 设备向串口发送数据而意外打开设置菜单。可在启动时通过 RouterBOOT 选项完成此设置，也可通过 Winbox 中的 RouterBoard Settings 完成：

```text
Select key which will enter setup on boot:
 * 1 - any key
   2 - <Delete> key only
your choice:

```

## 常规属性 {#general-properties}

| 属性 | 描述 |
| :-- | :-- |
| **alarm-setting** (*delayed \| immediate \| low-battery \| none*; Default: **immediate**) | UPS 声音报警设置：<ul><li>delayed - 延迟报警</li><li>immediate - UPS 切换到电池供电时立即报警</li><li>low-battery - 仅在电池电量低时报警</li><li>none - 不报警</li></ul> |
| **check-capabilities** (*yes \| no*; Default: **yes**) | 读取信息前是否检查 UPS 能力。禁用该项有助于解决兼容性问题。 |
| **min-runtime** (*time*; Default: **never**) | 最小剩余运行时间。市电故障后，路由器监视 runtime-left 值，并在达到该值时休眠：<ul><li>never - 当 UPS 发出“battery low”信号（表示电池电量低于 10%）时休眠</li><li>0s - 只要电池提供足够电压就继续运行</li></ul> |
| **name** (*string*) | UPS 条目的名称。 |
| **offline-time** (*time*; Default: **0s**) | 在休眠前使用电池运行的时间：<ul><li>0s - 根据 min-runtime 设置休眠，即等待 UPS 报告电池电量低于 10%</li></ul> |
| **port** (*string*) | 路由器的通信端口。USB 连接的 UPS 使用 `usbhidX`，RS232 使用串行端口。 |

## Read-only properties

| 属性 | 描述 |
| :-- | :-- |
| **load** (*percent*) | UPS 的输出负载占额定满载功率（瓦特）的百分比。该测量的典型精度为满量程 105% 的 ±3% |
| **manufacture-date** (*string*) | UPS 的制造日期，格式为“mm/dd/yy”（月/日/年）。 |
| **model** (*string*) | 由少于 32 个 ASCII 字符组成的字符串，内容为 UPS 型号名称（UPS 正面的文字）。 |
| **nominal-battery-voltage** (*integer*) | UPS 的标称电池电压额定值（不是 UPS 的实际电池电压）。 |
| **offline-after** (*time*) | 路由器离线的时间。 |
| **on-line** (*yes \| no*) | UPS 当前是否正在接收市电供电。 |
| **serial** (*string*) | 直接表示 UPS 出厂时设置的序列号的字符串，至少包含 8 个字符。较新的 SmartUPS 型号具有 12 个字符的序列号。 |
| **version** (*string*) | UPS 版本由三个字段组成：SKU 编号、固件修订版本、国家/地区代码。国家/地区代码可能为以下之一：<ul><li>I - 220/230/240 Vac</li><li>D - 115/120 Vac</li><li>A - 100 Vac</li><li>M - 208 Vac</li><li>J - 200 Vac</li></ul> |

:::info
**注意：** 要启用 UPS 监控，串行端口应可用。
:::

### 示例 {#example}

为端口 serial1 启用 UPS 监控：

```ros
[admin@MikroTik] /system/ups> add port=serial1 disabled=no
[admin@MikroTik] /system/ups> print
Flags: X - disabled, I - invalid
 0    name="ups" port=serial1 offline-time=5m min-runtime=5m
      alarm-setting=immediate model="SMART-UPS 1000" version="60.11.I"
      serial="QS0030311640" manufacture-date="07/18/00"
      nominal-battery-voltage=24V
[admin@MikroTik] /system/ups>

```

## 运行时间校准 {#runtime-calibration}

**Command:**  `/system/ups/rtc/<id>`

启动运行时间校准。UPS 将使用电池供电，直至剩余容量低于 25%，并根据测量结果重新校准其报告的运行时间值。

:::info
**注意：** 仅在电池完全充满时才会启动校准。
:::

## 自检 {#self-test}

**Command:**  `/system/ups/self-test <id>`

Starts a battery self test. During the test the UPS runs on its battery while utility power remains connected.

| Argument | Description |
| :-- | :-- |
| **hid-test-type** (*quick \| deep \| abort*) | Type of test to run. <ul><li>quick - short battery test</li><li>deep - full battery test</li><li>abort - stop a running test</li></ul> |

```ros
/system/ups/self-test ups hid-test-type=quick
```

The result is reported by the `hid-self-test` property in `/system/ups/monitor`, which changes from `no-test-initiated` to `done-and-passed` when the test completes.

## Beep

**Command:**  `/system/ups/beep <id>`

Makes the UPS sound its beeper.

```ros
/system/ups/beep ups
```

## Monitoring

**Command:**  `/system/ups/monitor <id>`

| Property | Description |
| :-- | :-- |
| **battery-charge** () | the UPS's remaining battery capacity as a percent of the fully charged condition |
| **battery-voltage** () | the UPS's present battery voltage. The typical accuracy of this measurement is ±5% of the maximum value (depending on the UPS's nominal battery voltage) |
| **frequency** () | when operating on-line, the UPS's internal operating frequency is synchronized to the line within variations of 3 Hz of the nominal 50 or 60 Hz. The typical accuracy of this measurement is ±1% of the full scale value of 63 Hz |
| **hid-self-test** (*string*) | only shown when the UPS reports this status |
| **line-voltage** () | the in-line utility power voltage |
| **load** () | the UPS's output load as a percentage of full rated load in Watts. The typical accuracy of this measurement is ±3% of the maximum of 105% |
| **low-battery** (*yes \| no*) | only shown when the UPS reports this status |
| **on-battery** (*yes \| no*) | Whether the UPS battery is supplying power |
| **on-line** (*yes \| no*) | whether power is being provided by the external utility (power company) |
| **output-voltage** () | the UPS's output voltage |
| **overload** (*yes \| no*) | only shown when the UPS reports this status |
| **replace-battery** (*yes \| no*) | only shown when the UPS reports this status |
| **rtc-running** (*yes \| no*) | only shown when the UPS reports this status |
| **runtime-left** (*time*) | the UPS's estimated remaining run time in minutes. You can query the UPS when it is operating in the on-line, bypass, or on-battery modes of operation. The UPS's remaining run time reply is based on available battery capacity and output load |
| **smart-boost** (*yes \| no*) | only shown when the UPS reports this status |
| **smart-trim** (*yes \| no*) | only shown when the UPS reports this status |
| **temperature** () | |
| **transfer-cause** (*string*) | the reason for the most recent transfer to on-battery operation (only shown when the unit is on-battery) |

### Example {#example-1}

When running on utility power:

```ros
[admin@MikroTik] /system/ups> monitor 0
          on-line: yes
       on-battery: no
      rtc-running: no
     runtime-left: 20m
   battery-charge: 100%
  battery-voltage: 27V
     line-voltage: 226V
   output-voltage: 226V
             load: 45%
      temperature: 39C
        frequency: 50Hz
  replace-battery: no
      smart-boost: no
       smart-trim: no
         overload: no
      low-battery: no

[admin@MikroTik] /system/ups>

```

When running on battery:

```ros
[admin@MikroTik] /system/ups> monitor 0
          on-line: no
       on-battery: yes
   transfer-cause: "Line voltage notch or spike"
      rtc-running: no
     runtime-left: 19m
    offline-after: 4m46s
   battery-charge: 94%
  battery-voltage: 24V
     line-voltage: 0V
   output-voltage: 228V
             load: 42%
      temperature: 39C
        frequency: 50Hz
  replace-battery: no
      smart-boost: no
       smart-trim: no
         overload: no
      low-battery: no

      [admin@MikroTik] /system/ups>

```

## SNMP

UPS state is exported over SNMP as UPS-MIB (`1.3.6.1.2.1.33`, defined in RFC 1628) when the `ups` package is installed and a UPS entry is configured. Enable the agent with `/snmp/set enabled=yes` and grant read access with `/snmp/community`.

Exported objects:

| OID | Object | Description |
| :-- | :-- | :-- |
| `.1.3.6.1.2.1.33.1.1.1.0` | upsIdentManufacturer | manufacturer, read from the UPS |
| `.1.3.6.1.2.1.33.1.1.2.0` | upsIdentModel | model and firmware string |
| `.1.3.6.1.2.1.33.1.1.3.0` | upsIdentUPSSoftwareVersion | UPS firmware version |
| `.1.3.6.1.2.1.33.1.2.1.0` | upsBatteryStatus | 2 - batteryNormal, 3 - batteryLow |
| `.1.3.6.1.2.1.33.1.2.2.0` | upsSecondsOnBattery | seconds since the last transfer to battery, 0 while on line |
| `.1.3.6.1.2.1.33.1.2.3.0` | upsEstimatedMinutesRemaining | estimated remaining runtime, minutes |
| `.1.3.6.1.2.1.33.1.2.4.0` | upsEstimatedChargeRemaining | remaining battery charge, percent |
| `.1.3.6.1.2.1.33.1.2.5.0` | upsBatteryVoltage | battery voltage, 0.1 V |
| `.1.3.6.1.2.1.33.1.3.2.0` | upsInputLineBads | number of times the input line was bad |
| `.1.3.6.1.2.1.33.1.3.3.1.3.x` | upsInputVoltage | input voltage, per input line |
| `.1.3.6.1.2.1.33.1.4.1.0` | upsOutputSource | 3 - normal, 5 - battery |
| `.1.3.6.1.2.1.33.1.4.3.0` | upsOutputNumLines | number of output lines |
| `.1.3.6.1.2.1.33.1.4.4.1.5.x` | upsOutputPercentLoad | output load, per line, percent |
| `.1.3.6.1.2.1.33.1.6.1.0` | upsAlarmsPresent | number of active alarms |

The full list of OIDs for a configured UPS, including the per-line table indexes, is shown by:

```ros
/system/ups/print oid
```

`upsOutputSource` tells an RFC 1628 client whether the UPS is running on utility power or on battery. NUT's `snmp-ups` driver with `mibs=ietf` takes the `OL`/`OB` status from this object, which is what NAS systems such as Synology and TrueNAS use.

### Example {#example-2}

```bash
snmpwalk -v2c -c public 192.0.2.1 1.3.6.1.2.1.33
```

```text
SNMPv2-SMI::mib-2.33.1.1.1.0 = STRING: "American Power Conversion"
SNMPv2-SMI::mib-2.33.1.1.2.0 = STRING: "Back-UPS RS 900G FW:879.L4 .I USB FW:L4"
SNMPv2-SMI::mib-2.33.1.2.1.0 = INTEGER: 2
SNMPv2-SMI::mib-2.33.1.2.2.0 = INTEGER: 0
SNMPv2-SMI::mib-2.33.1.2.3.0 = INTEGER: 24
SNMPv2-SMI::mib-2.33.1.2.4.0 = INTEGER: 100
SNMPv2-SMI::mib-2.33.1.2.5.0 = INTEGER: 272
SNMPv2-SMI::mib-2.33.1.4.1.0 = INTEGER: 3
```

:::info
**Note:** The configuration and control groups of RFC 1628 are not exported, and the alarm table is not populated, so `upsAlarmsPresent` always reports 0. Clients that use only the battery and output objects, such as NUT `snmp-ups`, are not affected.
:::

## Logging

AC power changes are logged to the `ups` topic, once per transition:

```text
ups,info USB UPS AC power off
ups,info USB UPS AC power on
```

A transfer to battery caused by a battery self test does not produce these messages, because utility power is still present during the test.
