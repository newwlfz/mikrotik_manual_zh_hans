---
sidebar_key: "internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-beacon-manager-for-ios-devices"
sidebar_position: 2
title: "适用于 iOS 设备的 MikroTik Beacon Manager"
source: https://manual.mikrotik.com/docs/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-beacon-manager-for-ios-devices
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "适用于 iOS 设备的 MikroTik Beacon Manager"
---

##

## 概述 {#overview}

MikroTik Beacon Manager 应用用于配置 Bluetooth 标签（TG-BT5-XX）。由于这些标签是基于 Bluetooth 的设备，因此在继续配置前，请先在手机上启用 Bluetooth。

对于 iOS 设备，该应用位于 [App Store](https://apps.apple.com/id/app/mikrotik-beacon-manager/id1561796698)。

![QR code linking to the MikroTik Beacon Manager app](/img/6f29fdbe1437d3b0.png)

## 我的设备 {#my-devices}

启动应用后，首先看到的是“我的设备”界面，该界面会显示附近的所有 Bluetooth 标签。

![Beacon Manager for iOS My devices screen listing saved tags with battery and signal strength](/img/3bbbbe7dcb472252.webp)

如果列表为空，表示附近的所有标签都处于出厂休眠模式。标签一旦进入广播或配置模式，就会显示在列表中。要将标签从出厂休眠模式唤醒，请将磁铁放在标签上（激活干簧管开关）并保持 3-10 秒。

屏幕底部有 2 个选项：留在“My devices”选项卡，或在“Settings”选项卡下更改应用设置。

## 设置 {#settings}

如果选择更改应用的“设置”，将看到以下界面：

![Beacon Manager for iOS Settings screen with discovery, language, appearance and application version](/img/8c97c345ed56c27b.webp)

“设置”选项卡分为“发现”、“其他”和“关于”三部分。

在“发现”部分，可以启用“仅 MirkoTik 数据包”复选框，这样“我的设备”列表中将只显示 MikroTik 设备。禁用后，所有蓝牙设备都会显示在“我的设备”列表中。

在“其他”部分，可以更改应用语言（英语、俄语、拉脱维亚语和葡萄牙语）以及外观（系统、深色和浅色）。

“关于”部分仅显示应用的版本。

## 标签管理 {#tag-management}

当标签在列表中时，点击该标签即可进入其单独的概览页面：

![Beacon Manager for iOS tag overview with signal rings, battery, temperature and sensor trigger entries](/img/c5f4359cd479fc0d.webp)

![Beacon Manager for iOS tag overview with sensor triggers, display name, serial number and Remove device](/img/b40760171e0f24ca.webp)

首先应注意的是信号强度指示（标签的 RSSI 信号，即标签的距离）。当所有圆圈均填充/完成时，表示信号强度约为 -60 RSSI。当仅填充 2 个圆圈时，表示信号强度约为 -70 RSSI。当仅填充一个圆圈时，表示信号强度为 -80 RSSI。当没有圆圈被填充时，表示信号强度为 -90 RSSI 或更弱。

在信号强度指示下方，可以查看标签的电量、温度和加速度。

:::info
TG-BT5-IN 型号没有温度传感器！
:::

在“Sensor Triggers”字段中，可以查看标签上报的触发器（设备是否倾斜、被抛掷或跌落）：

![Beacon Manager for iOS Trigger events list with impact, tilt and free fall flag entries](/img/2e91939c91ff19ed.webp)

在“Display Name”字段中，可以更改标签的名称。

在“Device icon”字段中，可以为标签分配图标。

如果选择“Remove device”按钮 → 即可取消设备配对，并将其从设备列表中移除。

## 标签配置 {#tag-configuration}

要访问标签的配置菜单，需要将标签置于“Configuration mode”：

![Beacon Manager for iOS Configuration mode dialog asking to hold a magnet over the reed switch](/img/c0dbe0bff6b22fe4.webp)

要进入设备配置，请将磁铁置于干簧管上方，直到其 LED 停止闪烁。

成功进入配置模式后，右上角的“settings/gear”图标会变为橙色，屏幕底部应显示“Configuration mode enabled”提示，如下图所示：

![Beacon Manager for iOS tag overview with Configuration mode enabled message and the orange gear icon](/img/ad498dd9c76fce4e.webp)

点击屏幕右上角的橙色“settings/gear”图标，即可进入标签的配置页面：

![Beacon Manager for iOS dialog Time and date is not set asking to sync, with No and Yes](/img/cdc8d3a19ccce0a0.webp)

该页面将要求你同步标签的时间和日期。

![Beacon Manager for iOS device status with battery, temperature, acceleration, Unix time, uptime and device info](/img/76671aace50d8565.webp)

应用会在“Device status”选项卡下显示该标签的常规信息（如上图所示）。

:::info
TG-BT5-IN 型号没有温度传感器！
:::

可在“Configuration”选项卡中更改设置：

![Beacon Manager for iOS Configuration tab with write protection and accelerometer settings](/img/a239c9e844cb153f.webp)

![Beacon Manager for iOS Configuration tab with Eddystone, MikroTik, iBeacon, Reset device and Factory sleep](/img/ef18782a567b4bf3.webp)

### “Accelerometer”设置 {#accelerometer-settings}

本节允许你修改 "Power mode"、"Measurements"、"Wakeup Threshold and Duration"、"Free Fall Threshold and Duration"、"Angle Threshold" 和 "Low noise filter" 设置。

#### 电源模式 {#power-mode}

![Beacon Manager for iOS Power mode screen with High power and Low power, and scale factor 2g to 16g](/img/6dc6d8f52961c489.webp)

该菜单可在 2 种模式之间选择："Low power" 和 "High power"。在 "Low power" 模式下，精度较低，功耗也较低。在 "High power" 模式下，精度较高，功耗也较高。

"scale factor" 即测量范围（scale factor 越小，精度越好，但请注意，较大的加速度峰值将无法测量）。

#### Measurements

![Beacon Manager for iOS Measurements screen with data rate and bandwidth filter sliders](/img/6b42f60ad0eeb4ac.webp)

“Data Rate” 设置表示 1 秒窗口内的加速度测量次数（测量频率）。每秒发送的数据包越少 → 功耗越低。

“Bandwith filter” 是数字滤波截止频率（高通滤波器带宽）。

如果带宽 = “x” Hz，则标签会滤除频率低于每秒 “x” 次的加速度变化。

例如，如果设备平放在桌面上，即使地球重力存在，加速度也会显示 0g（而非 1g）→（因为地球重力恒定，其变化频率为 0 Hz，即 &lt; “x” Hz）它会被滤除。

#### Wakeup Threshold 和 Duration {#wakeup-threshold-and-duration}

![Beacon Manager for iOS Wakeup Threshold and Duration screen with threshold and duration sliders](/img/be5cdce0ca290fb7.webp)

“Wakeup Threshold”定义唤醒区域/加速度范围。“Wakeup Duration”定义加速度超过配置的 wakeup threshold 所持续的时间。当任一轴（X、Y 或 Z）上的加速度超过阈值并持续达到配置的 wakeup duration 时，将生成唤醒事件（触发唤醒条件）。为更好地理解“任一轴（X、Y 或 Z）上的加速度”的含义，可想象一个三维笛卡尔坐标系，并将标签的加速度计或标签本身置于原点（公共点）：

![MikroTik TG-BT5-IN tag with the X, Y and Z acceleration axes drawn on it](/img/13cf2251bb92b747.png) ![MikroTik TG-BT5-OUT tag with the X, Y and Z acceleration axes drawn on it](/img/03b6ed29411f1e34.png)

例如，将 wakeup threshold 设为 1.0g（表示 -1.0g 至 +1.0g 之间的任何加速度都属于配置的阈值/加速度范围），并将 wakeup duration 设为 0.12s。因此，只要沿任一轴推动/抛掷设备（设备开始向任意方向移动），且加速度超过配置阈值（acceleration> +1.0g 或 acceleration&lt; -1.0g）的时间超过 0.12s → 触发唤醒条件。

#### Free Fall Threshold 和 Duration {#free-fall-threshold-and-duration}

![Beacon Manager for iOS Free Fall Threshold and Duration screen with two sliders](/img/a1a13c13d5d2af9c.webp)

“Free Fall Threshold”定义自由落体区间/加速度范围。“Free Fall Duration”定义加速度处于所配置自由落体阈值内的时间。当全部 3 个轴（X、Y 和 Z）上的加速度在配置的自由落体持续时间内均处于自由落体区间/阈值内时，将生成自由落体事件（将触发自由落体条件）。为更好地理解“所有轴（X、Y 和 Z）上的加速度”的含义，请参阅上文“Wakeup Threshold and Duration”部分中的设备照片。

例如，自由落体阈值设置为 156.25g（表示 -156.25g 至 +156.25g 之间的任何加速度都属于所配置的阈值/加速度范围），自由落体持续时间设置为 0.2s。因此，一旦设备进入自由落体状态，且所有轴上的加速度在超过 0.2s 的时间内均处于所配置阈值（-156.25g&lt;acceleration&lt;+156.25g）内 → 就会触发自由落体条件。

#### 角度阈值 {#angle-threshold}

![Beacon Manager for iOS Angle Threshold screen with 50, 60, 70 and 80 degree options, 60 selected](/img/39fc273ae65491c6.webp)

可在 50°...80° 之间变化。它是倾斜功能的阈值。例如，当触发值设置为 60° 且设备倾斜到该角度时，将触发倾斜操作并发送广播数据包。

#### 低噪声滤波器 {#low-noise-filter}

![Beacon Manager for iOS Low noise filter screen with Enabled and Disabled options, Disabled selected](/img/1d1bbb54dc3c889e.webp)

用于启用或禁用低噪声滤波器的选项。低噪声滤波器用于降低测量中的噪声密度。启用此功能会略微增加功耗。

### “Transmission”设置 {#transmission-settings}

本节可用于配置标签的“Tx power level”。

#### 发射功率级别 {#tx-power-level}

![Beacon Manager for iOS Tx power level screen with a slider at 0dBm](/img/0c8f0f4875b2a82e.webp)

发射功率电平，单位为 dBm（分贝毫瓦）。可在 -28dBm...6dBm 之间变化。Tx Power 仅用于增大或减小标签的发射功率。

### “Advertismenet” 设置 {#advertismenet-settings}

在广播模式下，标签通过蓝牙广播数据包广播自身的信息。具体信息取决于广播数据包的类型（该类型可在设置中更改）。

目前支持的类型如下：

MikroTik、[Eddystone-TLM](https://play.google.com/store/apps/details?id=com.mikrotik.android.bt5&hl=en_US&gl=US&pli=1)、[Eddystone-UID](https://github.com/google/eddystone/tree/master/eddystone-uid) 和 [iBeacon](https://developer.apple.com/ibeacon/)。

Eddystone-TLM、Eddystone-UID 和 iBeacon 格式可配置 4 个参数。MikroTik 格式还可配置一个名为“encrypt packets”的附加参数：

![Beacon Manager for iOS advertising settings with Enable advertising, interval slider and trigger switches](/img/331b16485e7ad4b4.webp)

启用“Enable advertising”复选框后，即可配置以下参数：

| 属性 | 说明 |
| --- | --- |
| Advertisement interval (20ms...10s or disable) | 标签发送广播数据包的间隔，单位为毫秒 |
| Freefall detection (on/off) | 当加速度计（标签）检测到自由落体触发时，是否发送广播数据包 |
| Tilt detection (on/off) | 当加速度计（标签）检测到倾斜触发时，是否发送广播 |
| Impact detection (on/off) | 当加速度计（标签）检测到撞击/唤醒触发时，是否发送广播 |
| Encrypt packets (on/off) ——仅适用于 MikroTik 格式 | 是否加密十六进制有效载荷中的加速度、温度、运行时间、触发动作和电池百分比参数 |

- 当仅配置了 advertisement interval 而未启用任何触发器时，advertisement 数据包将按设定的间隔时间广播（每 **x** 秒一次）。
- 启用 tilt 触发器且设备处于倾斜状态时，advertisement 数据包将立即广播。
- 启用 freefall 触发器并检测到自由落体时，标签一旦检测到自由落体状态，数据包即被发送。
- 启用 impact 触发器且设备被推动或移动时，advertisement 数据包立即发送。
- 启用 encrypt 参数后，hex 负载数据（如加速度、温度、运行时间、触发器动作和电池电量百分比）将使用私钥加密。该密钥仅标签所有者知晓（在购买时获得）。

### “System”设置 {#system-settings}

system 部分可用于重置标签的设置，并将标签置于出厂休眠模式。

#### 重置设备 {#reset-device}

此选项将标签置于广播模式（以关闭设置）：

![Beacon Manager for iOS Reset device confirmation dialog with Cancel and Reset](/img/d1044761869223cf.webp)

#### 出厂休眠 {#factory-sleep}

该选项将设备设置为出厂休眠模式：

![Beacon Manager for iOS Factory sleep mode confirmation dialog with Cancel and Sleep](/img/5931ae603b3e6e17.webp)
