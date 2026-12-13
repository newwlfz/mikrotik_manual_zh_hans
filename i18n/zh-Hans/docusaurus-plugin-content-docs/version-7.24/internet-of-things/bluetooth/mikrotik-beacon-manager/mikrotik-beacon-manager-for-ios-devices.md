---
title: "MikroTik Beacon Manager for iOS devices"
source: https://manual.mikrotik.com/docs/7.24/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-beacon-manager-for-ios-devices
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T15:59:39.321Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

##

## 概述 {#overview}

MikroTik Beacon Manager 应用用于配置 Bluetooth 标签（TG-BT5-XX）。由于这些标签是基于 Bluetooth 的设备，因此在继续配置前，请先在手机上启用 Bluetooth。

在 iOS 设备上，可通过[链接](https://apps.apple.com/id/app/mikrotik-beacon-manager/id1561796698)查找该应用。

![](/img/6f29fdbe1437d3b0.png)

## 我的设备 {#my-devices}

启动应用后，首先看到的是“我的设备”界面，该界面会显示附近的所有 Bluetooth 标签。

![](/img/3bbbbe7dcb472252.webp)

如果列表为空，表示附近的所有标签都处于出厂休眠模式。标签一旦进入广播或配置模式，就会显示在列表中。要将标签从出厂休眠模式唤醒，请将磁铁放在标签上（激活干簧管开关）并保持 3-10 秒。

屏幕底部有 2 个选项：留在“My devices”选项卡，或在“Settings”选项卡下更改应用设置。

## 设置 {#settings}

如果选择更改应用的“设置”，将看到以下界面：

![](/img/8c97c345ed56c27b.webp)

“设置”选项卡分为“发现”、“其他”和“关于”三部分。

在“发现”部分，可以启用“仅 MirkoTik 数据包”复选框，这样“我的设备”列表中将只显示 MikroTik 设备。禁用后，所有蓝牙设备都会显示在“我的设备”列表中。

在“其他”部分，可以更改应用语言（英语、俄语、拉脱维亚语和葡萄牙语）以及外观（系统、深色和浅色）。

“关于”部分仅显示应用的版本。

## 标签管理 {#tag-management}

当标签在列表中时，点击该标签即可进入其单独的概览页面：

![](/img/c5f4359cd479fc0d.webp)

![](/img/b40760171e0f24ca.webp)

首先应注意的是信号强度指示（标签的 RSSI 信号，即标签的距离）。当所有圆圈均填充/完成时，表示信号强度约为 -60 RSSI。当仅填充 2 个圆圈时，表示信号强度约为 -70 RSSI。当仅填充一个圆圈时，表示信号强度为 -80 RSSI。当没有圆圈被填充时，表示信号强度为 -90 RSSI 或更弱。

在信号强度指示下方，可以查看标签的电量、温度和加速度。

:::info
TG-BT5-IN 型号没有温度传感器！
:::

在“Sensor Triggers”字段中，可以查看标签上报的触发器（设备是否倾斜、被抛掷或跌落）：

![](/img/2e91939c91ff19ed.webp)

在“Display Name”字段中，可以更改标签的名称。

在“Device icon”字段中，可以为标签分配图标。

如果选择“Remove device”按钮 → 即可取消设备配对，并将其从设备列表中移除。

## 标签配置 {#tag-configuration}

要访问标签的配置菜单，需要将标签置于“Configuration mode”：

![](/img/c0dbe0bff6b22fe4.webp)

要进入设备配置，请将磁铁置于干簧管上方，直到其 LED 停止闪烁。

成功进入配置模式后，右上角的“settings/gear”图标会变为橙色，屏幕底部应显示“Configuration mode enabled”提示，如下图所示：

![](/img/ad498dd9c76fce4e.webp)

点击屏幕右上角的橙色“settings/gear”图标，即可进入标签的配置页面：

![](/img/cdc8d3a19ccce0a0.webp)

该页面将要求你同步标签的时间和日期。

![](/img/76671aace50d8565.webp)

应用会在“Device status”选项卡下显示该标签的常规信息（如上图所示）。

:::info
TG-BT5-IN 型号没有温度传感器！
:::

可在“Configuration”选项卡中更改设置：

![](/img/a239c9e844cb153f.webp)

![](/img/ef18782a567b4bf3.webp)

### “Accelerometer”设置 {#accelerometer-settings}

本节允许你修改 "Power mode"、"Measurements"、"Wakeup Threshold and Duration"、"Free Fall Threshold and Duration"、"Angle Threshold" 和 "Low noise filter" 设置。

#### 电源模式 {#power-mode}

![](/img/6dc6d8f52961c489.webp)

该菜单可在 2 种模式之间选择："Low power" 和 "High power"。在 "Low power" 模式下，精度较低，功耗也较低。在 "High power" 模式下，精度较高，功耗也较高。

"scale factor" 即测量范围（scale factor 越小，精度越好，但请注意，较大的加速度峰值将无法测量）。

#### Measurements

![](/img/6b42f60ad0eeb4ac.webp)

“Data Rate” 设置表示 1 秒窗口内的加速度测量次数（测量频率）。每秒发送的数据包越少 → 功耗越低。

“Bandwith filter” 是数字滤波截止频率（高通滤波器带宽）。

如果带宽 = “x” Hz，则标签会滤除频率低于每秒 “x” 次的加速度变化。

例如，如果设备平放在桌面上，即使地球重力存在，加速度也会显示 0g（而非 1g）→（因为地球重力恒定，其变化频率为 0 Hz，即 &lt; “x” Hz）它会被滤除。

#### Wakeup Threshold 和 Duration {#wakeup-threshold-and-duration}

![](/img/be5cdce0ca290fb7.webp)

“Wakeup Threshold”定义唤醒区域/加速度范围。“Wakeup Duration”定义加速度超过配置的 wakeup threshold 所持续的时间。当任一轴（X、Y 或 Z）上的加速度超过阈值并持续达到配置的 wakeup duration 时，将生成唤醒事件（触发唤醒条件）。为更好地理解“任一轴（X、Y 或 Z）上的加速度”的含义，可想象一个三维笛卡尔坐标系，并将标签的加速度计或标签本身置于原点（公共点）：

![](/img/13cf2251bb92b747.png) ![](/img/03b6ed29411f1e34.png)

例如，将 wakeup threshold 设为 1.0g（表示 -1.0g 至 +1.0g 之间的任何加速度都属于配置的阈值/加速度范围），并将 wakeup duration 设为 0.12s。因此，只要沿任一轴推动/抛掷设备（设备开始向任意方向移动），且加速度超过配置阈值（acceleration> +1.0g 或 acceleration&lt; -1.0g）的时间超过 0.12s → 触发唤醒条件。

#### Free Fall Threshold 和 Duration {#free-fall-threshold-and-duration}

![](/img/a1a13c13d5d2af9c.webp)

“Free Fall Threshold”定义自由落体区间/加速度范围。“Free Fall Duration”定义加速度处于所配置自由落体阈值内的时间。当全部 3 个轴（X、Y 和 Z）上的加速度在配置的自由落体持续时间内均处于自由落体区间/阈值内时，将生成自由落体事件（将触发自由落体条件）。为更好地理解“所有轴（X、Y 和 Z）上的加速度”的含义，请参阅上文“Wakeup Threshold and Duration”部分中的设备照片。

例如，自由落体阈值设置为 156.25g（表示 -156.25g 至 +156.25g 之间的任何加速度都属于所配置的阈值/加速度范围），自由落体持续时间设置为 0.2s。因此，一旦设备进入自由落体状态，且所有轴上的加速度在超过 0.2s 的时间内均处于所配置阈值（-156.25g&lt;acceleration&lt;+156.25g）内 → 就会触发自由落体条件。

#### 角度阈值 {#angle-threshold}

![](/img/39fc273ae65491c6.webp)

可在 50°...80° 之间变化。它是倾斜功能的阈值。例如，当触发值设置为 60° 且设备倾斜到该角度时，将触发倾斜操作并发送广播数据包。

#### 低噪声滤波器 {#low-noise-filter}

![](/img/1d1bbb54dc3c889e.webp)

用于启用或禁用低噪声滤波器的选项。低噪声滤波器用于降低测量中的噪声密度。启用此功能会略微增加功耗。

### “Transmission”设置 {#transmission-settings}

本节可用于配置标签的“Tx power level”。

#### Tx power level

![](/img/0c8f0f4875b2a82e.webp)

The transmit power level in decibel-milliwatts. Can vary between -28dBm...6dBm. Tx Power is simply used to increase/decrease transmit power of the tag.

### "Advertismenet" settings

In advertising mode, the tag broadcasts information about itself in Bluetooth advertising packets. Information depends on the advertising packet type (the type can be changed in the settings).

At the moment, these are all the supported types:

MikroTik, [Eddystone-TLM](https://play.google.com/store/apps/details?id=com.mikrotik.android.bt5&hl=en_US&gl=US&pli=1), [Eddystone-UID](https://github.com/google/eddystone/tree/master/eddystone-uid) and [iBeacon](https://developer.apple.com/ibeacon/).

Eddystone-TLM, Eddystone-UID and iBeacon formats have an option to configure 4 parameters. MikroTik format has an option to configure an additional parameter called "encrypt packets":

![](/img/331b16485e7ad4b4.webp)

Once the checkbox "Enable advertising" is enabled, you will be able to configure the following parameters:

| Property | Description |
| --- | --- |
| Advertisement interval (20ms...10s or disable) | the interval in milliseconds after which an advertisement packet will be broadcasted by the tag |
| Freefall detection (on/off) | whether to send an advertisement packet when the accelerometer (the tag) detects a freefall trigger |
| Tilt detection (on/off) | whether to send an advertisement when the accelerometer (the tag) detects a tilt trigger |
| Impact detection (on/off) | whether to send an advertisement when the accelerometer (the tag) detects an impact/wake up trigger |
| Encrypt packets (on/off) - only available for MikroTik format | whether to encrypt acceleration, temperature, uptime, trigger action, and battery percentage parameters in the hex payload |

- When you have only advertisement interval configured without any triggers enabled - advertisement packets will be broadcasted based on the interval time set (each **x** seconds).
- When the tilt trigger is enabled and the device is tilted - the advertisement packet will be broadcasted immediately.
- When the freefall trigger is enabled and freefall is detected, as soon as the tag detects the freefalling condition -  the packet is sent.
- When the impact trigger is enabled and the device is pushed/moved - the advertisement packet is sent at once.
- When encrypt parameter is enabled, the hex payload data (like acceleration, temperature, uptime, trigger action, and battery percentage) is encrypted with a private key. This key is known only to the tag's owner (it is obtained with the purchase).

### "System" settings

The system section allows you to reset the tag's settings and put the tag into a factory sleep mode.

#### Reset device

This option puts the tag into advertising mode (to close the settings):

![](/img/d1044761869223cf.webp)

#### Factory sleep

The option sets the device into a factory sleep mode:

![](/img/5931ae603b3e6e17.webp)
