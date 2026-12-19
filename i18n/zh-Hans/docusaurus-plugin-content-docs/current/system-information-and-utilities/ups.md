---
sidebar_key: "system-information-and-utilities/ups"
sidebar_position: 16
title: "UPS"
description: "APC UPS 设备的 UPS 监控功能支持串口/USB 连接，可通过休眠和安全重启从容处理断电。该功能监控电池状态、运行测试、记录电源变化，并需通过 ups.npk 软件包手动安装。"
tags:
  - 'ups'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/ups
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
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

启动电池自检。测试期间，UPS 依靠电池运行，同时市电保持连接。

| Argument | Description |
| :-- | :-- |
| **hid-test-type** (*quick \| deep \| abort*) | Type of test to run. <ul><li>quick - short battery test</li><li>deep - full battery test</li><li>abort - stop a running test</li></ul> |

```ros
/system/ups/self-test ups hid-test-type=quick
```

结果由 `/system/ups/monitor` 中的 `hid-self-test` 属性报告；测试完成时，该属性会从 `no-test-initiated` 变为 `done-and-passed`。

## 蜂鸣 {#beep}

**Command:**  `/system/ups/beep <id>`

使 UPS 发出蜂鸣声。

```ros
/system/ups/beep ups
```

## 监控 {#monitoring}

**Command:**  `/system/ups/monitor <id>`

| Property | Description |
| :-- | :-- |
| **battery-charge** () | UPS 剩余电池容量占满电状态的百分比 |
| **battery-voltage** () | UPS 当前电池电压。该测量值的典型精度为最大值的 ±5%（取决于 UPS 的标称电池电压） |
| **frequency** () | 在线运行时，UPS 内部工作频率与电网同步，偏差在标称 50 Hz 或 60 Hz 的 3 Hz 范围内。该测量值的典型精度为满量程值 63 Hz 的 ±1% |
| **hid-self-test** (*string*) | 仅在 UPS 报告此状态时显示 |
| **line-voltage** () | 市电输入电压 |
| **load** () | UPS 输出负载占额定满载功率（单位为瓦特）的百分比。该测量值的典型精度为最大值 105% 的 ±3% |
| **low-battery** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **on-battery** (*yes \| no*) | UPS 电池是否正在供电 |
| **on-line** (*yes \| no*) | 是否由外部市电（电力公司）供电 |
| **output-voltage** () | UPS 输出电压 |
| **overload** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **replace-battery** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **rtc-running** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **runtime-left** (*time*) | UPS 预计剩余运行时间，单位为分钟。可在 UPS 处于在线、旁路或电池供电模式时查询该信息。UPS 的剩余运行时间回复基于可用电池容量和输出负载 |
| **smart-boost** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **smart-trim** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **temperature** () | |
| **transfer-cause** (*string*) | 最近一次切换到电池供电模式的原因（仅当设备处于电池供电模式时显示） |

### 示例 {#example-1}

使用市电供电时：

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

使用电池供电时：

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

当安装 `ups` 软件包并配置了 UPS 条目后，UPS 状态会通过 SNMP 以 UPS-MIB（`1.3.6.1.2.1.33`，定义于 RFC 1628）导出。使用 `/snmp/set enabled=yes` 启用代理，并通过 `/snmp/community` 授予读取权限。

导出的对象：

| OID | 对象 | 说明 |
| :-- | :-- | :-- |
| `.1.3.6.1.2.1.33.1.1.1.0` | upsIdentManufacturer | 制造商，从 UPS 读取 |
| `.1.3.6.1.2.1.33.1.1.2.0` | upsIdentModel | 型号和固件字符串 |
| `.1.3.6.1.2.1.33.1.1.3.0` | upsIdentUPSSoftwareVersion | UPS 固件版本 |
| `.1.3.6.1.2.1.33.1.2.1.0` | upsBatteryStatus | 2 - batteryNormal，3 - batteryLow |
| `.1.3.6.1.2.1.33.1.2.2.0` | upsSecondsOnBattery | 自上次切换到电池供电以来的秒数，在线供电时为 0 |
| `.1.3.6.1.2.1.33.1.2.3.0` | upsEstimatedMinutesRemaining | 预计剩余运行时间，分钟 |
| `.1.3.6.1.2.1.33.1.2.4.0` | upsEstimatedChargeRemaining | 剩余电池电量，百分比 |
| `.1.3.6.1.2.1.33.1.2.5.0` | upsBatteryVoltage | 电池电压，0.1 V |
| `.1.3.6.1.2.1.33.1.3.2.0` | upsInputLineBads | 输入线路异常的累计次数 |
| `.1.3.6.1.2.1.33.1.3.3.1.3.x` | upsInputVoltage | 输入电压，按输入线路分别给出 |
| `.1.3.6.1.2.1.33.1.4.1.0` | upsOutputSource | 3 - normal，5 - battery |
| `.1.3.6.1.2.1.33.1.4.3.0` | upsOutputNumLines | 输出线路数量 |
| `.1.3.6.1.2.1.33.1.4.4.1.5.x` | upsOutputPercentLoad | 输出负载，按线路分别给出，百分比 |
| `.1.3.6.1.2.1.33.1.6.1.0` | upsAlarmsPresent | 活动告警数量 |

已配置 UPS 的完整 OID 列表（包括每线路表索引）可通过以下命令查看：

```ros
/system/ups/print oid
```

`upsOutputSource` 告知 RFC 1628 客户端 UPS 当前使用的是市电还是电池供电。NUT 的 `snmp-ups` 驱动程序在 `mibs=ietf` 时从该对象中获取 `OL`/`OB` 状态，Synology 和 TrueNAS 等 NAS 系统正是以此作为判断依据。

### 示例 {#example-2}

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
**注意：** RFC 1628 的配置组和控制组不会被导出，告警表也不会填充数据，因此 `upsAlarmsPresent` 始终报告为 0。仅使用电池和输出对象的客户端（例如 NUT `snmp-ups`）不受影响。
:::

## Logging

交流电源变化会记录到 `ups` 主题，每次状态转变记录一次：

```text
ups,info USB UPS AC power off
ups,info USB UPS AC power on
```

由电池自检引起的切换到电池供电不会产生这些消息，因为测试期间市电仍然存在。
