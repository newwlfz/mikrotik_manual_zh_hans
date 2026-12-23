---
sidebar_key: "hardware/lcd-touchscreen"
sidebar_position: 3
title: "LCD 触摸屏"
description: "本页介绍 MikroTik RouterOS 上的 LCD 触摸屏功能，涵盖背光超时、配色方案和屏幕默认值等配置选项。页面说明了校准流程、屏幕截图、接口监控设置，以及用于显示网络统计信息的基于页面的图形。"
tags:
  - 'lcd'
  - 'touchscreen'
  - 'configuration'
source: https://manual.mikrotik.com/docs/hardware/lcd-touchscreen
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "LCD 触摸屏"
---

## 摘要 {#summary}

RouterBOARD 2011U 和 CCR 系列设备配备电阻式触摸屏，可快速查看设备统计信息并进行简单的配置。该触摸屏需要按压表面才能识别触摸；因此，轻扫以及快速或短促的点按可能不会被识别（这与手机上常见的电容式触摸屏不同）。如果手指操作屏幕有困难，也可以尝试使用触控笔或笔的另一端。

## 配置 {#configuration}

**子菜单：** `/lcd`

该子菜单提供 LCD 触摸屏的配置选项。

| 属性 | 说明 |
| :-- | :-- |
| **backlight-timeout**（*time interval: 30s..2h \| never*；默认值：**30m**） | 指定 LCD 触摸屏背光在无操作多长时间后关闭。设为“never”可让背光始终保持点亮。 |
| **color-scheme**（*dark \| light*；默认值：取决于 RouterBoard 型号） | 设置 LCD 显示的配色方案，可在深色或浅色背景之间选择。 |
| **default-screen**（*informative-slideshow \| interfaces \| log \| main-menu \| stat-slideshow \| stats \| stats-all \| wireless-info*；默认值：**main-menu**） | 定义路由器启动后 LCD 上默认显示的屏幕。 |
| **enabled**（*yes \| no*；默认值：**yes**） | 启用或禁用 LCD 触摸屏。禁用后，触摸屏停止工作，统计信息收集会重置，LCD 程序也会关闭。此时 `backlight`、`recalibrate`、`show` 和 `take-screenshot` 命令会失败并提示 `lcd is disabled`。 |
| **flip-screen**（*yes \| no*；默认值：**no**） | 将画面旋转 180 度。触摸输入会随画面一同旋转。 |
| **read-only-mode**（*yes \| no*；RB2011 设备上默认值：**no**） | 启用或禁用只读模式。启用后，允许更改配置的菜单会从 LCD 界面中隐藏：主菜单不显示 **Reboot** 和 **Reset Configuration**。 |
| **time-interval**（*min \| hour \| daily \| weekly*；默认值：**min**） | 设置 Stats 屏幕中显示的接口统计信息的时间间隔。轻触 Stats 屏幕右上角也可更改此设置。 |
| **touch-screen**（*enabled \| disabled*；默认值：**enabled**） | 启用或禁用触摸屏输入功能。设为 `disabled` 时，屏幕保持点亮并忽略触摸操作。 |

### 可用功能 {#available-functions}

LCD 触摸屏支持以下功能：

- **backlight** - 打开或关闭 LCD 背光。LCD 程序继续运行，再次触摸即可重新点亮背光。
- **recalibrate** - 启动 LCD 触摸屏校准过程。
- **show** - 指定 LCD 上显示哪个屏幕。
- **take-screenshot** - 截取当前显示的 LCD 屏幕画面。

### LCD 触摸屏校准 {#lcd-touchscreen-calibration}

LCD 触摸屏首次使用前需要校准。校准成功后，校准数据会存储在路由器上。如果不存在校准数据，校准流程将自动启动。

在校准或重新校准期间，必须触摸屏幕上显示的四个点。其中三个点用于计算校准变量，第四个点用于验证校准是否成功。如果校准失败，则不会保存校准变量。触摸第四个点后，会显示一条消息，告知校准结果。

### 截取 LCD 屏幕截图 {#take-lcd-screenshot}

take-screenshot 功能会将当前 LCD 屏幕截取为 BMP 图像，并按指定的文件名保存到 File List 中。文件名是必填项，文件会严格按照该名称保存：如需扩展名，请自行添加 `.bmp`。如果已存在同名文件，则会被覆盖。

Example:

```ros
[admin@MikroTik] > /lcd/take-screenshot file-name=screen-1.bmp
Screenshot taken
[admin@MikroTik] >
```

## LCD 接口 {#lcd-interface}

**子菜单：** `/lcd/interface`

Interfaces 子菜单用于配置各个接口的统计信息在 Stat Slideshow 中的显示方式。最多可向 LCD 添加 10 个额外的（非物理）接口，用于监控。

每个条目都有一个幻灯片播放时间（`timeout`，1 s 至 1 min）和一个 `max-speed`，后者用于计算 All Interface 图表和 Interface 屏幕中显示的带宽占用。物理接口的条目是内置的，无法删除。添加其他接口时，`max-speed` 为必填项。[`/lcd/interface`](../cli-reference/lcd/interface.md) 参考文档列出了属性与标志。

- **display** - 在 Stats 屏幕中显示该接口。

### 所有接口图表屏幕 {#all-interface-graph-screen}

**子菜单：** `/lcd/interface/pages`

页面是一种最多可包含 12 个接口条形图的屏幕。通过该子菜单可配置页面中显示哪些接口。“所有接口图表屏幕”最多可添加 5 个页面，每页最多 12 个接口。要将接口添加到页面，必须先在 `/lcd/interface` 子菜单下添加该接口。

[`/lcd/interface/pages`](../cli-reference/lcd/interface/pages.md) 参考文档介绍了页面属性。

## LCD 信息屏 {#lcd-informative-screens}

**子菜单：** `/lcd/screen`

Screens 菜单用于配置信息幻灯片中每张幻灯片的显示时长。

每张幻灯片都有一个 `timeout`，范围为 1 s 到 1 min（默认 10 s），也可以将其禁用，禁用后该幻灯片不会出现在幻灯片放映中。至少有一张幻灯片保持启用：RouterOS 会拒绝禁用最后一张。请参阅 [`/lcd/screen`](../cli-reference/lcd/screen.md) 参考文档。

## LCD PIN 码 {#lcd-pin-code}

**子菜单：** `/lcd/pin`

![LCD touchscreen PIN code entry keypad with digits 1 to 9, 0 and enter and backspace keys](/img/35909f17b70e255b.webp)

PIN 码用于保护 LCD 屏幕上的敏感菜单。当禁用只读模式并尝试添加 IP 地址、重置或重启路由器时，系统会要求输入 PIN。默认 PIN 为 **1234**。

PIN 恰好为四位数字。设置 `hide-pin-number=yes` 后，将显示星号而不是输入的数字。请参阅 [`/lcd/pin`](../cli-reference/lcd/pin.md) 参考文档。

## LCD 屏幕/模式 {#lcd-screensmodes}

自 v6.0 起，LCD 采用菜单结构。菜单屏幕由用于导航菜单的按钮组成。如果菜单屏幕无法完全显示在实际屏幕上，屏幕右侧会显示滚动条。可上下拖动屏幕，以访问更多可用选项。每个菜单屏幕顶部都有一个“Back”按钮，用于跳转到上一屏幕。

### 启动 {#startup}

![LCD startup screen: Secure your router message with user admin, local IP 192.168.88.1 and ether1 address](/img/b7e3dabc4313f282.webp)

如果路由器使用默认配置（用户名为“admin”且无密码），LCD 上会显示警告。此屏幕显示分配给接口的 IP 地址，这些地址可用于连接路由器。否则，启动后将显示“Main menu”屏幕。

### 接口 {#interfaces}

Interfaces 菜单显示所有以太网和无线接口。带宽使用情况的显示方式与 All 接口图形屏幕类似。在 Interfaces 屏幕中，可选择要查看的特定接口。可用选项如下：

- Info（仅限物理接口）：显示接口的相关信息。
- Registration Table（仅限无线）：显示无线接口的所有已注册客户端及其各自的信号强度。
- Addresses：列出分配给该接口的所有地址。
- Stats：可跳转到“Stats”屏幕中的所选接口。可直接选择显示 Bandwidth 或 Packets。

|  |  |  |  |
| :-- | :-- | :-- | :-- |
| ![LCD interface info screen for ether1 with port, MAC, status link-ok, negotiation done and speed 100Mbps](/img/54a0dafdc25ce2fc.jpg)  Info  | ![LCD registration table screen with a Back button and two MAC address entries](/img/24fbfa7cdb655cfe.jpg)  Registration Table  | ![LCD addresses screen with Add button, address 192.168.88.1/24 and edit and disable buttons](/img/56c1afa87b0aae11.jpg)  Addresses  | ![LCD stats screen with Back, Bandwidth and Packets buttons](/img/222dfe20247759b5.jpg)  Stats selection  |

### 统计信息 {#stats}

Stats 屏幕显示单个接口的 RX 和 TX 图表。数值从右向左更新（从最新到最旧）。显示的信息：RX/TX 速率和数据包。

![LCD graph of ether1 tx and rx bandwidth from 50Mbps to 200Mbps](/img/baabdd8d0c21d2da.webp)

接口名称显示在左上角，位于 tx 和 rx 图例之后；如果名称过长则会被截断（末尾字符被裁掉）。右上角显示数值对应的时间间隔。可用的时间值如下：

- **Min (Minute)** - 显示最近一分钟的数值。单位 = 秒。垂直线分隔前 30 秒。总数值：30 + 24。
- **Hour** - 显示最近数小时的数值。单位 = 5 分钟。垂直线分隔 1 小时。总数值：12 + 12 + 3。
- **Daily** - 显示最近数天的数值。单位 = 小时。垂直线分隔 1 天。总数值：12 + 12 + 3。
- **Weekly** - 显示最近数周的数值。单位 = 天。垂直线分隔 1 周。总数值：7 + 7 + 4。

#### Motions

- 轻点 - 手指轻触触摸屏，尽量不要移动。
  - 如果轻点落在屏幕右上角（屏幕高度 1/4 的方形区域），信息时间间隔会切换：Min -> Hour -> Daily -> Weekly -> Min... 新的时间间隔会作为 `time-interval` 保存在 `/lcd` 中。
  - 否则，轻点会在图表信息之间循环：rate -> packets -> rate...
- 滑动/拖动 - 按住手指不放，向任意方向移动。拖动过程中应高亮显示变更。
  - 向上 - 进入 Main menu。
  - 向下 - 选择 All Interface 图表屏幕。
  - 向左 - 下一个接口。
  - 向右 - 上一个接口。

### 所有接口图表屏幕 {#all-interface-graph-screen-1}

![LCD all interface graph screen with small bandwidth bars for sfp1 to sfp4 and ether1 to ether12](/img/73afe769af809f81.webp)

“所有接口图表”屏幕显示所有接口的 RX/TX 带宽使用情况。最大值按如下方式计算：对于 Ethernet 接口，为协商速率或设定速度。对于无线接口，则根据使用的频段、channel-width 和链数，使用理论值计算。此屏幕旨在查看单个接口的各项数值之间的相互关系。

#### Motions

- 滑动/拖动：
  - 向上：返回（到“统计”屏幕）。
  - 向左：下一页。
  - 向右：上一页。

### 统计幻灯片 {#stat-slideshow}

统计幻灯片屏幕与“Stats”屏幕类似，但接口超时后会被切换。幻灯片设置保存在 RouterOS 子菜单 `/lcd/interface` 中。

### 信息幻灯片 {#informative-slideshow}

子菜单 `/lcd/screen` 中的信息幻灯片屏幕会循环显示包含各种系统信息的屏幕：

- 聚合流量。
- 聚合数据包。
- 资源。
- 系统。
- 健康。
- 日期和时间。

|  |  |  |
| :-- | :-- | :-- |
| ![LCD system screen showing uptime, RouterOS version, model CR1036-12G and identity MikroTik](/img/556666c2b85fc33a.jpg)  System  | ![LCD resources screen showing storage, CPU load and memory](/img/a011c555fbd9b951.jpg)  Resources  | ![LCD health screen with voltage, current, fan speed, temperatures and power](/img/6fc018ab15574df5.jpg)  Health  |

### Log

![LCD log screen with a Back button and a router rebooted without proper shutdown entry](/img/e11d01a3e7b29812.webp)
The Log screen shows the 5 last log entries where log action=echo.

### 重启和重置配置 {#reboot-and-reset-configuration}

这些屏幕仅在只读模式已禁用时可用。要访问任一屏幕，必须输入 PIN。如果 PIN 正确，请用 **Yes** 确认操作，或用 **No** 取消。
