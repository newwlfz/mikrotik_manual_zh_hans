---
sidebar_key: "internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-beacon-manager-android-devices"
sidebar_position: 1
title: "MikroTik Beacon Manager：面向 Android 设备"
source: https://manual.mikrotik.com/docs/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-beacon-manager-android-devices
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T07:46:40.859Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "MikroTik Beacon Manager：面向 Android 设备"
---

##

## 概述 {#overview}

MikroTik Beacon Manager 应用用于配置 Bluetooth 标签（TG-BT5-XX）。由于这些标签是基于 Bluetooth 的设备，因此在继续配置前，请先在手机上启用 Bluetooth。

对于 Android 设备，该应用可在 [Google Play](https://play.google.com/store/apps/details?id=com.mikrotik.android.bt5&hl=en_US&gl=US&pli=1) 上获取。

![QR code linking to the MikroTik Beacon Manager app](/img/6f29fdbe1437d3b0.png)

## Beacon manager 界面 {#beacon-manager-screen}

启动应用后看到的第一个界面是“MikroTik Beacon Manager”界面，其中显示附近的所有蓝牙标签。

![Beacon Manager for Android main screen listing nearby Bluetooth tags with battery and temperature](/img/f58035e23befaa90.webp)

如果列表为空，表示附近的所有标签都处于出厂休眠模式。标签一旦进入广播或配置模式，就会显示在列表中。要将标签从出厂休眠模式唤醒，请将磁铁放在标签上（激活干簧管开关）并保持 3-10 秒。

:::info
如果列表没有捕获任何标签，但你确定手机范围内有标签 → 请尝试在手机的 GPS 设置中开启“Location=ON”。
:::
屏幕右上角有 3 个按钮：

![Beacon Manager title bar with the QR code scanner, order and menu buttons, QR icon highlighted](/img/b392db8146318769.webp)

### 二维码读取器 {#or-code-reader}

“QR Code reader”按钮，可通过二维码添加标签（MAC 地址用作标签的 ID）：

![Beacon Manager QR code reader pointed at a TG-BT5-OUT tag, prompt to add the tag](/img/e466c601df2ce7fa.webp)

#### NFC support

:::info
本节仅适用于 TG-BT5-OUT 型号
:::

你还可以使用 NFC 查找标签（与 QR code reader 功能类似，MAC 地址用作标签的 ID）。

只需在手机设置中启用 NFC，然后打开 MikroTik Beacon Manager 应用即可。

看到初始界面（标签列表）后，将标签靠近手机的 NFC 天线，系统会提供打开设备设置的选项：

![Beacon Manager prompt asking whether to open the device after an NFC tap](/img/4f2a44b0e3b0399f.webp)

如果按“YES”，将跳转到下方所示的页面。在菜单中，可以从列表中删除设备，也可以通过“Configure”按钮进入配置模式。

![Beacon Manager tag screen with signal rings, Configure and Delete buttons and Display Name, Sensors and Sensor Triggers](/img/9588ae77a34e8d75.webp)

### 排序依据 {#order-by}

“Order by” 按钮可用于更改设备列表的顺序，或通过勾选“Show only MikroTik beacons” 复选框，将列表筛选为仅显示 MikroTik 信标：

![Beacon Manager Order by dialog with Show only MikroTik beacons checkbox and sort options](/img/85e3eca466822a0e.webp)

### 设置与批量配置 {#settings-and-batch-configuration}

“⋮” 选项卡分为 2 个子选项卡：“Settings” 和 “Batch Configuration”。

#### 设置 {#settings}

本选项卡中的第一个选项用于设置“Discovery refresh interval”，即扫描附近标签的间隔时间。

![Beacon Manager Settings dialog with discovery refresh interval slider and Save triggers switch](/img/d014ba1eb333003e.webp)

第二个选项用于启用或禁用“Save triggers”设置。启用后，应用会将检测到的触发器保存到数据库中。可在“Sensor Triggers”菜单中查看触发器（“Sensor Triggers”菜单见本指南的“**Tag Management**”部分）。如果禁用此选项，应用关闭后“Sensor Triggers”数据会立即被清除。

最后，“App version”字段显示当前应用的版本/构建号。

#### 批量配置 {#batch-configuration}

此选项可用于对多个标签批量配置相同的设置。

为此，需要从其中一个标签导出配置文件。标签配置的导出与导入见本指南的“**标签配置**”部分。

保存配置文件后，点击“批量配置”按钮，即可进入文件菜单，你需要在其中选择文件。选择要应用到多台设备的配置文件，应用便会显示包含所有附近检测到的标签的界面：

![Beacon Manager list of tag addresses, all marked Not configured](/img/76fec7b838576b5b.webp)

最后一步是将这些标签置于配置模式（将磁铁放在标签上 5-10 秒）。设备进入配置模式后，你将看到“正在上传配置”提示。配置成功应用后，该提示将变为“配置已更新”。

![Beacon Manager list during batch configuration, one tag Uploading configuration and one Configuration updated](/img/d8b8d8832e0eb2d0.webp)

## 标签管理 {#tag-management}

当标签出现在列表中时，单击其 MAC 地址，将显示以下选项：

![Beacon Manager dialog asking to save the device, with CONFIG ONLY, CANCEL and SAVE buttons](/img/3bdcf336e67b4308.webp)

要“SAVE”标签，或通过“CONFIG ONLY”按钮立即进入标签的配置菜单。

首先，详细说明“SAVE”选项。标签的配置菜单将在后文“**标签配置**”一节中说明。

点击之前保存的 tag 后，将看到以下菜单：

![Beacon Manager saved tag screen with Configure and Delete buttons, display name, sensors and triggers](/img/4a21fd05985dd1e2.webp)

首先要注意的是信号强度指示（tag 的 RSSI 信号值，即 tag 的距离）。当所有圆圈均为绿色时，表示信号强度约为 -60 RSSI。当只有 2 个圆圈为绿色时，表示信号强度约为 -70 RSSI。当只有 1 个圆圈为绿色时，表示信号强度为 -80 RSSI。当没有圆圈为绿色时，表示信号强度为 -90 RSSI 或更弱。

在信号强度指示下方有 2 个选项：进入 tag 的配置菜单（“Configure”按钮）或删除该设备（“Delete”按钮）。

在“Name/Display Name”字段中，可以修改 tag 的名称：

![Beacon Manager Set display name dialog with the tag MAC address as the name](/img/3cc42b102dc2b60d.webp)

在“Sensors”字段中，可以查看标签的电量或温度。

:::info
TG-BT5-IN 型号没有温度传感器
:::

在“Sensor Triggers”字段中，可以查看标签上报的触发器：

![Beacon Manager list of sensor triggers reported by the tag](/img/5e1aecb3bba33a48.webp)

## 标签配置 {#tag-configuration}

要访问标签的配置菜单，需要按下“CONFIG ONLY”按钮或“Configure”按钮，如下所示：

![Beacon Manager Would You like to save device dialog with CONFIG ONLY, CANCEL and SAVE](/img/d4ba1819e5f99163.webp)

![Beacon Manager tag screen with the Configure button before entering configuration mode](/img/a1fcdbe850a16ab4.webp)

随后，需要将磁铁置于磁簧开关上方 5-10 秒：

![Beacon Manager Connecting screen asking to hold a magnet over the tag until the LED blinks](/img/7ed4d27347a1a08e.webp)

经过短暂的启动时间后，设备应进入配置模式：

![Beacon Manager Status tab with manufacturer, model, serial, firmware, battery level, uptime and temperature](/img/9a63e10fcf7d8ca4.webp)

应用将在“Status”选项卡中显示标签的常规信息（如上方截图所示）。

可在“设置”选项卡中更改配置：

![Beacon Manager Settings tab with Eddystone, MikroTik and iBeacon states and accelerometer settings](/img/55935bfe7099a80f.webp)

![Beacon Manager Settings tab with free fall, angle threshold, low noise filter, temperature offset, Tx power and logging](/img/b8dae72f15a18872.webp)

![Beacon Manager Settings tab with temperature offset, Tx power, data logs, Unix time, logs, factory sleep and firmware upgrade](/img/23344769cc22ccd2.webp)

### 写保护 {#write-protection}

此菜单允许使用长度为 6 个字符的密码锁定标签的设置：

![Beacon Manager Set password dialog for write protection with new password and confirm fields](/img/15657717c80f4f1f.webp)

设置密码后，将无法移除密码保护（只能编辑密码）。

下次尝试配置该标签时，系统会提示其处于“write protected”状态，此时您可以选择继续停留在“READ-ONLY”模式（该模式允许浏览/查看设置，但限制进行配置更改），或者输入已配置的密码来“UNLOCK”设置：

![Beacon Manager dialog Device is write protected with READ-ONLY and UNLOCK buttons](/img/6b272eaa0494ef13.webp)

### 信标设置 {#beacon-settings}

在广播模式下，标签通过蓝牙广播数据包广播自身的信息。具体信息取决于广播数据包的类型（该类型可在设置中更改）。

目前支持的类型如下：

DeviceName, MikroTik, [Eddystone-TLM](https://play.google.com/store/apps/details?id=com.mikrotik.android.bt5&hl=en_US&gl=US&pli=1), [Eddystone-UID](https://github.com/google/eddystone/tree/master/eddystone-uid) and [iBeacon](https://developer.apple.com/ibeacon/).

![Beacon Manager MikroTik settings page with advertisement interval and free-fall, tilt, impact and encrypt switches](/img/8a4ae96eb079e028.webp)

![Beacon Manager Eddystone-TLM settings page with advertisement interval and trigger switches](/img/30ae17907a6d9e72.webp)

![Beacon Manager Eddystone-UID settings page with trigger switches, namespace and instance](/img/9bcaf537ad2f7fcd.webp)

![Beacon Manager iBeacon settings page with trigger switches, UUID, major and minor](/img/52d8f01aa1ffdb6e.webp)

| Property | Description |
| --- | --- |
| **Advertisement interval** (20ms...24h or disable) | The interval in milliseconds after which an advertisement packet will be broadcasted by the tag. When you have only advertisement interval configured without any triggers enabled → advertisement packets are broadcasted based on the interval time set (each **x** seconds). |
| **Freefall detect** (on/off) | Whether to send an advertisement packet when the tag detects a freefall trigger. When the freefall trigger is enabled and the freefalling state is detected → the packet is sent. |
| **Tilt detect** (on/off) | Whether to send an advertisement when the tag detects a tilt trigger. When the tilt trigger is enabled and the device is tilted → the advertisement packet is broadcasted immediately. |
| **Impact detec**t (on/off) | Whether to send an advertisement when the tag detects an impact/wake up trigger. When the impact trigger is enabled and the device is pushed/moved → the advertisement packet is sent. |
| **Encrypt** (on/off) - only available for MikroTik format  | Whether to encrypt the broadcasted hex payload with an "AES" key. When the "Encrypt" parameter is enabled, the hex payload data (acceleration, temperature, uptime, trigger action, and battery percentage) is encrypted with a private key. This key is known only to the tag's owner (it is obtained with the purchase). |
| **Namespace** - only available for Eddystone-UID format  | Set up a unique 10-byte long beacon Namespace ID. |
| **Instance** - only available for Eddystone-UID format  | Set up a unique 6-byte long beacon Instance ID. |
| **UUID** - only available for iBeacon format  | Set up a universally unique identifier (UUID) in the following format: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx |
| **Major** - only available for iBeacon format  | Set up a 16-bit integer secondary identifier, in the hex format or a decimal number (from 0 to 65 535). |
| **Minor** - only available for iBeacon format  | Set up a 16-bit integer secondary identifier, in the hex format or a decimal number (from 0 to 65 535). |

### 广告属性 {#advertisment-properties}

| Property | Description |
| --- | --- |
| **Connectable advertisements** (on/off) | 启用可连接广告。 |
| **Channel 37** (on/off) | 在指定信道上启用广告。 |
| **Channel 38**(on/off) | 在指定信道上启用广告。 |
| **Channel 39** (on/off) | 在指定信道上启用广告。 |

### 预计电池寿命 {#estimated-battery-life}

本节显示预计电池寿命：

![Beacon Manager estimated battery life field showing 235,8 days](/img/05ff3932b3c4fbe8.webp)

预计电池寿命在很大程度上取决于发送（配置为发送）的广播数据包数量。应用会计算预计每天广播的数据包数量、标签保持活动状态的时长，以及日均功耗的估算值。

### 加速度计设置 {#accelerometer-settings}

加速度计可以完全关闭，并可通过“Use Accelerometer”切换按钮开启。

本节用于修改下方截图中显示的参数：

![Beacon Manager accelerometer settings list: mode, full scale, filters, thresholds and low noise filter](/img/fa46dd072ad19a43.webp)

#### 模式和数据速率 {#mode-and-data-rate}

![Beacon Manager Mode and Data Rate dialog with Low power and High power options and a data rate slider](/img/7117984b7a85b0cd.webp)

该菜单可在 2 种模式之间选择："Low power" 和 "High power"。在 "Low power" 模式下，精度较低，功耗也较低。在 "High power" 模式下，精度较高，功耗也较高。

“Data Rate” 设置表示 1 秒窗口内的加速度测量次数（测量频率）。每秒发送的数据包越少 → 功耗越低。

#### 满量程 {#full-scale}

![Beacon Manager Full Scale dialog with a slider set to 2g](/img/8a82bf78367c9341.webp)

可在 (2g...16g) 之间变化。该测量范围用于计算唤醒阈值。满量程定义加速度计能够测量的加速度范围（范围越大，测得加速度的精度越低）。

#### 带宽过滤 {#bandwith-filter}

![Beacon Manager Bandwidth Filter dialog with a cutoff slider](/img/5d4bc1fdc9a6be12.webp)

是数字滤波截止频率（高通滤波器带宽）。

如果带宽 = “x” Hz，则标签会滤除频率低于每秒 “x” 次的加速度变化。

例如，如果设备平放在桌面上，即使地球重力存在，加速度也会显示 0g（而非 1g）→（因为地球重力恒定，其变化频率为 0 Hz，即 &lt; “x” Hz）它会被滤除。

#### Wakeup Threshold 和 Duration {#wakeup-threshold-and-duration}

![Beacon Manager Wakeup Threshold and Wakeup Duration dialog with two sliders](/img/1f8377968b5b1f1d.webp)

“Wakeup Threshold”定义唤醒区域/加速度范围。“Wakeup Duration”定义加速度超过配置的 wakeup threshold 所持续的时间。当任一轴（X、Y 或 Z）上的加速度超过阈值并持续达到配置的 wakeup duration 时，将生成唤醒事件（触发唤醒条件）。为更好地理解“任一轴（X、Y 或 Z）上的加速度”的含义，可想象一个三维笛卡尔坐标系，并将标签的加速度计或标签本身置于原点（公共点）：

![MikroTik TG-BT5-IN tag with the X, Y and Z acceleration axes drawn on it](/img/13cf2251bb92b747.png) ![MikroTik TG-BT5-OUT tag with the X, Y and Z acceleration axes drawn on it](/img/03b6ed29411f1e34.png)

例如，将 wakeup threshold 设为 1.0g（表示 -1.0g 至 +1.0g 之间的任何加速度都属于配置的阈值/加速度范围），并将 wakeup duration 设为 0.12s。因此，只要沿任一轴推动/抛掷设备（设备开始向任意方向移动），且加速度超过配置阈值（acceleration> +1.0g 或 acceleration&lt; -1.0g）的时间超过 0.12s → 触发唤醒条件。

#### Free Fall Threshold 和 Duration {#free-fall-threshold-and-duration}

![Beacon Manager Free Fall Threshold and Free Fall Duration dialog with two sliders](/img/1b4f6496b95e6782.webp)

“Free Fall Threshold”定义自由落体区/加速度范围。“Free Fall Duration”定义加速度处于所配置自由落体阈值内的时间。当全部 3 个轴（X、Y 和 Z）上的加速度在配置的自由落体时长内始终处于自由落体区/阈值内时，将生成自由落体事件（触发自由落体条件）。为了更好地理解“全部轴（X、Y 和 Z）上的加速度”的含义，请参阅上文“Wakeup Threshold and Duration”部分中的设备图片。

例如，自由落体阈值设置为 156.25g（表示 -156.25g 至 +156.25g 之间的任何加速度都属于所配置的阈值/加速度范围），自由落体持续时间设置为 0.2s。因此，一旦设备进入自由落体状态，且所有轴上的加速度在超过 0.2s 的时间内均处于所配置阈值（-156.25g&lt;acceleration&lt;+156.25g）内 → 就会触发自由落体条件。

#### 角度阈值 {#angle-threshold}

![Beacon Manager Angle Threshold dialog with a slider set to 60 degrees](/img/24b22a76d2d2e7e8.webp)

可在 50°...80° 之间变化。这是倾斜功能的阈值。例如，当阈值设为 60° 且设备倾斜到该角度时，将触发倾斜动作并发送广播数据包。

#### 低噪声滤波器 {#low-noise-filter}

![Beacon Manager Low noise filter switch turned on](/img/a00ac2855c2db0e7.webp)

用于启用或禁用低噪声滤波器的选项。低噪声滤波器用于降低测量中的噪声密度。启用此功能会略微增加功耗。

#### 温度偏移 {#temperature-offset}

:::info
TG-BT5-IN 型号没有温度传感器！
:::

![Beacon Manager Temperature Offset dialog with value 0.0 in °C](/img/1cc4ecf08cb17427.webp)

可在 -10°C...+10°C 之间变化。应用于原始温度测量值的偏移量，单位为百分之一摄氏度。

#### 发射功率 {#tx-power}

![Beacon Manager Tx Power dialog with a slider and Save button](/img/f41c183a7fd2b7d4.webp)

发射功率电平，单位为 dBm（分贝毫瓦）。可在 -28dBm...6dBm 之间变化。Tx Power 仅用于增大或减小标签的发射功率。

### 数据日志 {#data-logs}

:::info
本节仅适用于 TG-BT5-OUT 型号。
:::

本节用于配置/查看日志（这些日志只能通过应用访问）：

![Beacon Manager Data logs section with Configure logging and Data Logs entries](/img/6ce97a2795400a43.webp)

#### 配置日志 {#configure-logging}

在“Configure logging”菜单中，可以设置日志记录选项：

![Beacon Manager Configure logging page with periodic interval, Tilt, Free fall and Impact triggers and field config](/img/fa4784b5151a54cd.webp)

可以设置“Periodic logging interval (s)”（也可以将其禁用）。启用后，数据日志将每隔“x”秒自动保存：

![Beacon Manager periodic logging interval dialog showing an error that the interval must be between 300 and 3600 seconds](/img/5b7488c3eb97c510.webp)

另一个选项是启用 “Log Triggers”（定期日志记录和触发日志记录可以同时使用）。使用日志触发器时，只要检测到 tilt、free fall 和/或 impact 动作，就会保存日志。

例如，启用 tilt 触发器并由标签检测到时，该消息会被记录。

可以在 “Field config” 部分设置要记录哪些参数：

![Beacon Manager Battery level logging field enabled, minimum 0, maximum 100](/img/254acf4fa68bf455.webp)

![Beacon Manager Temperature logging field enabled, minimum -40.0, maximum 120.0](/img/366c81f7cd5d818a.webp)

![Beacon Manager Acceleration logging field enabled, minimum -100.0, maximum 100.0](/img/7452cf1b74ee0cd9.webp)

可选择记录 3 个参数：1）电池电量；2）温度；3）加速度。

如果不需要某个参数，可以将其禁用；也可以为这些参数设置阈值。

如果只关心电池电量低于 40% 时的日志，可将阈值设置为从 minimum=0% 到 maximum=40%。这样，只有当电池电量（电池电量百分比）处于所配置的范围内时，才会在日志中显示。其余 2 个参数也遵循相同的原则。

#### 数据日志 {#data-logs-1}

记录的日志消息将显示在“Data Logs”选项卡中：

![Beacon Manager Data Logs table with uptime, battery, temperature and acceleration columns](/img/236d8ff71c774a82.webp)

可通过“Export as .csv”按钮将日志导出为 .csv 文件：

![Beacon Manager Data Logs menu with Reload, Export as .csv and Delete logs](/img/0fbcd98eaa207fb4.webp)

### 系统 {#system}

在“System”选项卡中，您可以同步时间、查看系统日志、将 tag 置于出厂休眠模式，并升级固件：

![Beacon Manager System section with Unix Time, Logs, Factory sleep and Upgrade firmware](/img/868402679294ec95.webp)

#### Unix 时间 {#unix-time}

使用该设置，可以为 tag 同步当前时间和日期：

![Beacon Manager prompt Synchronise date and time with NO and YES buttons](/img/049ff4f3464d32b7.webp)

#### Logs

菜单，可在此查看系统日志：

![Beacon Manager log screen with the entry sleep factory sleep over](/img/8c9c6e6aba6f4ac5.webp)

#### 出厂休眠 {#factory-sleep}

该选项可为标签启动出厂休眠模式：

![Beacon Manager Are you sure dialog for entering factory sleep mode with CANCEL and YES](/img/09bb3ed977d0102d.webp)

#### 升级固件 {#upgrade-firmware}

此菜单用于升级 Tag 的固件版本：

![Beacon Manager Firmware upgrade screen with a new version available and Download and install button](/img/df88c003a9455902.webp)

##### 自动升级 {#automatic-upgrade}

点击“Download and install”，等待设备重启。

##### 手动升级 {#manual-upgrade}

要手动下载 tag 的固件文件，请访问 https://download.mikrotik.com/firmware/bt-tag/latest。该页面允许你下载 “latest” 文件，可用记事本或任意其他文本编辑器打开。文件内容会列出最新的可用 TG-BT5-XX 版本：

```text
2.3.1 1638358509
1326c554c18340a41e79fd88abbea193dc53b99931eddecd018e33cff577f6d3 bt-tag_HT_app_2.3.1-0rr.gbl
9dc21eb980e8bd36732ec4db8e4b03a8177885fccdbbd87122f7d9bf76410b8b bt-tag_HT_apploader_3.2.3-0rr.gbl
9e4f30d9006f24063ac96d0fb1181d135929d86d0e243d3b3985cc5e43d6b448 bt-tag_IN_app_2.3.1-0rr.gbl
e03fa2987b874463e9a5c686303f4d75fef0c0f8d89dde14f8c4b04be4838a93 bt-tag_IN_apploader_3.2.3-0rr.gbl
54e959dd9cc1da3a5408b5dc7c797c52ae1a1685122e14d966cbe433ec1d1b3c bt-tag_OUT_app_2.3.1-0rr.gbl
e0bc2e8a1a9de6a1974c201a48cfea2276465414e07efc07816400abca91aa14 bt-tag_OUT_apploader_3.2.3-0rr.gbl
5257a1b06cb8d57d06ae10ef2c87abf0df0a3ab8a9ac7f9229a9a421b8a0c0fc bt-tag_HT_app_2.3.1-000.gbl
caf3e333721852077945c8a766db32ee5e478f1e7844dcb3e0e3d700dbab009f bt-tag_HT_apploader_3.2.3-000.gbl
0f6603d97df5fc4b3f260b410628b3c62fb2562f26e85e44b6cdfdf1b58d04f8 bt-tag_IN_app_2.3.1-000.gbl
caf3e333721852077945c8a766db32ee5e478f1e7844dcb3e0e3d700dbab009f bt-tag_IN_apploader_3.2.3-000.gbl
3235db7bb9a9cca0d5e59ae774c3cd004be4e58b44c1ae40e6e3bb84feb077a6 bt-tag_OUT_app_2.3.1-000.gbl
caf3e333721852077945c8a766db32ee5e478f1e7844dcb3e0e3d700dbab009f bt-tag_OUT_apploader_3.2.3-000.gbl
```

请使用 app 再次确认当前 tag 的固件版本：

![Beacon Manager System section with Logs, Factory sleep and Upgrade firmware, current version 1.6.1-000](/img/14a184e0b741ea78.webp)

已知该 tag 例如为 **TG-BT5-IN** 型号，且当前版本为 **1.6.1-000**，即可推断最新发布版本为 “bt-tag_IN_app_2.3.1-000.gbl”。

请注意，对于大多数 tag，固件版本会显示为 1.6.1-**0rr**（而不是 1.6.1-**000**）。此时你需要改用 x.x.x-**0rr** 文件。

要下载实际的固件文件，请将链接中的“latest”部分改为“bt-tag_IN_app_2.3.1-000.gbl”。

因此，如果当前版本为“1.6.1-000”（TG-BT5-IN 标签），可通过以下链接下载固件：

https://download.mikrotik.com/firmware/bt-tag/bt-tag_IN_app_2.3.1-000.gbl

如果当前版本为“1.6.1-0rr”（TG-BT5-OUT 标签），可通过以下链接下载固件：

https://download.mikrotik.com/firmware/bt-tag/bt-tag_OUT_app_2.3.1-0rr.gbl

##### 升级设置 {#upgrade-settings}

:::warning
**如果标签更新时出现问题，即标签一直停留在 OTA/update 模式 → 请尝试启用“Reliable write”！**

当标签“卡在”OTA/upgrade 模式时，可能出现两种情况：
a) Beacon Manager 标签列表仍会显示该标签，但不会提示该标签“可配置”。即使没有“齿轮”图标，你仍可在列表中点击该标签，并在不激活磁开关的情况下查看其设置；

b) 该标签可能会从可管理标签列表中消失。此时，请尝试使用 QR 码读取功能手动添加该标签，并批准该“配置”。
:::

要进入附加升级设置菜单，请点击“Upgrade settings”按钮：

![Beacon Manager Firmware upgrade screen: Device is up to date, Upgrade settings and Manual upgrade button](/img/5932d0f0e68843b5.webp)

这样即可修改“Reliable write”配置：

![Beacon Manager Upgrade settings dialog with the Reliable write switch and a slider set to 250](/img/e7f10488893d6926.webp)

启用后，该复选框可使 Bluetooth 升级过程“更慢”但“更可靠”（此时手机与标签之间会进行额外的交换和验证步骤）。

### Import/Export

在屏幕右上角，可以选择导入/导出当前设置：

![Beacon Manager settings page with the Import and Export menu open](/img/06e3cc23cc4cd1b4.webp)

按下导出按钮后，应用会打开手机的文件菜单，你可以在其中命名配置文件并保存。

按下导入按钮后，应用会打开手机的文件菜单，你可以在其中选择配置文件并应用。
