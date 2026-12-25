---
title: "时钟"
description: "本页介绍 MikroTik RouterOS 的时钟配置，详细说明时区设置，包括自动检测与手动调整、GMT 偏移、夏令时规则，以及有关内部时钟可靠性的警告。"
tags:
  - 'time-zone'
  - 'clock'
  - 'ntp'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/clock
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "时钟"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

RouterOS 使用 TZ 数据库中的数据。该数据库中的大多数时区均已包含，且名称相同。由于路由器上的本地时间主要用于生成时间戳和执行依赖时间的配置，而不是用于历史日期计算，因此不包含过去年份的时区信息。目前仅包含从 2005 年开始的信息。

以下设置可在 `/system/clock` 控制台路径以及 WinBox 的“System > Clock”窗口的“Time”选项卡中找到。

启动日期和时间为 **1970-01-02 00:00:00** [+|-]gmt-offset。

## 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **time** (*HH:MM:SS);* | 其中 *HH* 表示小时 00..23，*MM* 表示分钟 00..59，*SS* 表示秒 00..59。 |
| **date** (*YYYY-MM-DD);* | 其中 *YYYY* 表示年份，1970..2037，*MM* 表示月份，01..12，*DD* 表示日期，01..31：**date** 和 **time** 显示路由器当前的本地时间。可使用 **set** 命令调整这些值。但是，本地时间无法导出，也不会随其余配置一起存储。 |
| **time-zone-name** (*manual*，或时区名称；默认值：*manual*)； | 时区名称。与 RouterOS 中的大多数文本值一样，此值区分大小写。特殊值 *manual* 表示手动配置的 GMT 偏移，默认情况下为 *00:00*，且不启用夏令时。 |
| **time-zone-autodetect** (*yes* 或 *no*；默认：yes)； | 自 v6.27 起可用的功能。如果启用，将自动设置时区。 |

:::warning
全新安装 RouterOS 以及重置配置后，Time-zone-autodetect 默认启用。时区根据路由器的公网 IP 地址和 Cloud 服务器数据库进行检测。自 RouterOS v6.43 起，设备将使用 cloud2.mikrotik.com 与 MikroTik 的 Cloud 服务器通信。较旧版本将使用 cloud.mikrotik.com 与 MikroTik 的 Cloud 服务器通信。

**重要：** 请注意，路由器的内部 CPU 时钟并非用于精确计时操作的可靠时间源，因为其频率可能因电源管理、温度条件和硬件差异而变化，即使是相同型号之间也可能不同。这种变化是预期内的，不会影响路由器的正常性能。为了准确计时，建议使用基于网络的时间同步，例如 NTP（Network Time Protocol）。
:::

Configuration

### 当前生效的时区信息 {#active-time-zone-information}

- **dst-active**（*yes* 或 *no*；只读属性）：当前时区的夏令时生效时，此属性的值为 *yes*。
- **gmt-offset**（[*+*|*-*]*HH:MM*，以小时和分钟表示的偏移；只读属性）：这是系统使用的 GMT 偏移的当前值，即应用基本时区偏移和当前生效的夏令时偏移后的值。

### 手动时区配置 {#manual-time-zone-configuration}

这些设置位于 `/system/clock/manual` 控制台路径中，以及 WinBox 的“System > Clock”窗口的“Manual Time Zone”选项卡中。仅当 **time-zone-name**=*manual* 时，这些设置才会生效。只能手动配置一个夏令时时段。

- **time-zone**、**dst-delta**（[*+*|*-*]*HH:MM* - 以小时和分钟表示的时间偏移，前导加号可省略；默认值：*+00:00*）：当夏令时未生效时，使用 GMT 偏移 **time-zone**。当夏令时生效时，使用 GMT 偏移 **time-zone** + **dst-delta**。
- **dst-start**、**dst-end**（*YYYY-MM-DD HH:MM:SS* - 日期和时间，在 **set** 命令中可省略日期或时间；默认值：*1970-01-01 00:00:00*）：夏令时开始和结束时的本地时间。
