---
title: "UPS"
description: "APC UPS 设备的 UPS 监控功能支持串口/USB 连接，可通过休眠和安全重启从容处理断电。该功能监控电池状态、运行测试、记录电源变化，并需通过 ups.npk 软件包手动安装。"
tags:
  - 'ups'
source: https://manual.mikrotik.com/docs/7.25/system-information-and-utilities/ups
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:14:55.594Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

### 摘要 {#summary}

**子菜单：** `/system/ups`
**标准：**  `APC Smart Protocol`

UPS 监控功能适用于通过串行 RS232 或 USB 连接支持“智能”信号传输的 APC UPS 设备。UPS 监控服务未包含在默认软件包集合中，因此需要手动下载并安装 ups.npk 软件包。该功能使网络管理员能够监控 UPS，并将路由器设置为以“平稳”方式处理任何断电，而不会造成路由器损坏或数据损坏。该功能的基本目的是确保路由器在长时间断电后能够重新上线。为此，路由器会监控 UPS，并在市电断电且 UPS 电池剩余电量低于 10% 时，将自身设置为休眠模式。随后，路由器会（在休眠模式下）继续监控 UPS，并在市电恢复后自行重启。如果 UPS 电池耗尽且路由器完全断电，则当“市电”恢复时，路由器将重新通电并恢复正常运行。

MikroTik RouterOS 上的 UPS 监控功能支持：

- 在电源和电池故障时休眠并安全重启
- UPS 电池测试和运行时间校准测试
- 监控 UPS 支持的所有“智能”模式状态信息
- 电源变化日志记录

### 连接 UPS 设备 {#connecting-the-ups-unit}

带串口的 APC UPS（BackUPS Pro 或 SmartUPS）需要专用串口线（除非通过 USB 连接）。如果 UPS 未附带线缆，可向 APC 订购，也可“自行”制作。请使用下图：

| Router Side (DB9f) | Signal | Direction | UPS Side (DB9m) |
| --: | :-- | :-- | --: |
| 2 | Receive | IN | 2 |
| 3 | Send | OUT | 1 |
| 5 | Ground |  | 4 |
| 7 | CTS | IN | 6 |

如果使用 RouterBOARD 设备，请务必将“RouterBOOT setup key”设置为 *Delete*，而不是默认的 *Any key*。这样做是为了避免在 RouterBOARD 启动期间，因 UPS 设备向串口发送数据而意外打开设置菜单。可在启动时通过 RouterBOOT 选项完成此设置，也可通过 Winbox 中的 RouterBoard Settings 完成：

```
Select key which will enter setup on boot:
 * 1 - any key
   2 - <Delete> key only
your choice:

```

### 常规属性 {#general-properties}

| 属性 | 说明 |
| :-- | :-- |
| **alarm-setting**（*delayed \| immediate \| low-battery \| none*；默认值：**immediate**） | UPS 声音报警设置：<ul><li>delayed - 报警延迟至电池供电事件发生时</li><li>immediate - 在电池供电事件后立即报警</li><li>low-battery - 仅在电池电量低时报警</li><li>none - 不报警</li></ul> |
| **check-capabilities**（*yes \| no*；默认值：**yes**） | 读取信息前是否检查 UPS 功能。禁用此项可修复某些 UPS 型号的兼容性问题。（适用于 RouterOS 版本 6，自 v6.17 起实现） |
| **min-runtime**（*time*；默认值：**never**） | 最短剩余运行时间。市电中断后，路由器将监控剩余运行时间值。当该值达到 min-runtime 值时，路由器将进入休眠模式。 <ul><li>never - 当发送“电池电量低”信号（表示电池电量低于 10%）时，路由器将进入休眠模式</li><li>0s - 只要电池提供足够电压，路由器就会继续工作</li></ul> |
| **offline-time**（*time*；默认值：**0s**） | 使用电池供电时的工作时长。路由器等待该时长后进入休眠模式，直到 UPS 报告市电恢复 <ul><li>0s - 路由器将根据 min-runtime 设置进入休眠模式。在这种情况下，路由器将等待，直到 UPS 报告电池电量低于 10%</li></ul> |
| **port**（*string*；默认值：） | 路由器的通信端口。 |

### 只读属性 {#read-only-properties}

| 属性 | 描述 |
| :-- | :-- |
| **load** (*percent*) | UPS 的输出负载，以瓦特为单位的额定满载的百分比表示。该测量值的典型精度为最大值 105% 的 ±3%。 |
| **manufacture-date** (*string*) | UPS 的生产日期，格式为“mm/dd/yy”（月、日、年）。 |
| **model** (*string*) | 由 UPS 型号名称（即 UPS 正面上的文字）组成的、少于 32 个 ASCII 字符的字符串。 |
| **nominal-battery-voltage** (*integer*) | UPS 的额定电池电压（不是 UPS 的实际电池电压）。 |
| **offline-after** (*time*) | 路由器离线的时间。 |
| **serial** (*string*) | 直接表示出厂时设置的 UPS 序列号的、至少 8 个字符的字符串。较新的 SmartUPS 型号具有 12 个字符的序列号。 |
| **version** (*string*) | UPS 版本由三个字段组成：SKU 编号、固件版本、国家代码。国家代码可能为以下之一：<ul><li>I - 220/230/240 Vac</li><li>D - 115/120 Vac</li><li>A - 100 Vac</li><li>M - 208 Vac</li><li>J - 200 Vac</li></ul> |

:::info
**注意：** 要启用 UPS 监控，串行端口应可用。
:::

#### 示例 {#example}

为端口 serial1 启用 UPS 监控：

```
[admin@MikroTik] /system/ups> add port=serial1 disabled=no
[admin@MikroTik] /system/ups> print
Flags: X - disabled, I - invalid
 0    name="ups" port=serial1 offline-time=5m min-runtime=5m
      alarm-setting=immediate model="SMART-UPS 1000" version="60.11.I"
      serial="QS0030311640" manufacture-date="07/18/00"
      nominal-battery-voltage=24V
[admin@MikroTik] /system/ups>

```

### 运行时间校准 {#runtime-calibration}

**Command:**  `/system/ups/rtc/<id>`

rtc 命令会使 UPS 启动运行时间校准，直至电池电量降至满容量的 25% 以下。该命令用于校准返回的运行时间值。

:::info
**注意：** 只有在电池电量为 100% 时才会开始测试。
:::

### 监控 {#monitoring}

**Command:**  `/system/ups/monitor <id>`

| 属性 | 说明 |
| :-- | :-- |
| **battery-charge** () | UPS 的剩余电池容量，以完全充电状态的百分比表示 |
| **battery-voltage** () | UPS 当前的电池电压。该测量值的典型精度为最大值的 ±5%（取决于 UPS 的标称电池电压） |
| **frequency** () | 在线运行时，UPS 的内部工作频率与市电同步，偏差在标称 50 Hz 或 60 Hz 的 3 Hz 范围内。该测量值的典型精度为 63 Hz 满量程值的 ±1% |
| **line-voltage** () | 市电电压 |
| **load** () | UPS 的输出负载，以额定满载（瓦特）的百分比表示。该测量值的典型精度为最大值 105% 的 ±3% |
| **low-battery** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **on-battery** (*yes \| no*) | UPS 电池是否正在供电 |
| **on-line** (*yes \| no*) | 是否由外部市电（电力公司）供电 |
| **output-voltage** () | UPS 的输出电压 |
| **overloaded-output** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **replace-battery** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **runtime-calibration-running** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **runtime-left** (*time*) | UPS 预计的剩余运行时间，单位为分钟。可在 UPS 处于在线、旁路或电池供电模式时查询。UPS 的剩余运行时间应答基于可用电池容量和输出负载 |
| **smart-boost-mode** (*yes \| no*) | 仅在 UPS 报告此状态时显示 |
| **smart-ssdd-mode** () | 仅在 UPS 报告此状态时显示 |
| **transfer-cause** (*string*) | 最近一次切换到电池供电运行的原因（仅在设备处于电池供电状态时显示） |

#### 示例 {#example-1}

使用市电供电时：

```
[admin@MikroTik] /system/ups> monitor 0
          on-line: yes
       on-battery: no
      RTC-running: no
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

```
[admin@MikroTik] /system/ups> monitor 0
          on-line: no
       on-battery: yes
   transfer-cause: "Line voltage notch or spike"
      RTC-running: no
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
