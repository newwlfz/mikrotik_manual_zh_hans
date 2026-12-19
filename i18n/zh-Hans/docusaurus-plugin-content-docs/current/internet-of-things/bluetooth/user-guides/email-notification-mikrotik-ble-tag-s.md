---
sidebar_key: "internet-of-things/bluetooth/user-guides/email-notification-mikrotik-ble-tag-s"
sidebar_position: 2
title: "MikroTik BLE 标签加速度计触发时的电子邮件通知"
source: https://manual.mikrotik.com/docs/internet-of-things/bluetooth/user-guides/email-notification-mikrotik-ble-tag-s
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "MikroTik BLE 标签加速度计触发时的电子邮件通知"
---

## 简介 {#introduction}

本指南将简要分步演示：如何将 KNOT 设置为在检测到 [TG-BT5-IN](https://mikrotik.com/product/tg_bt5_in) 或 [TG-BT5-OUT](https://mikrotik.com/product/tg_bt5_out) 标签上报的“已触发”状态时，发送电子邮件通知。

两个标签均内置加速度计，可检测自由落体、唤醒/移动以及倾斜状态。当标签配置为广播 [MikroTik format](/docs/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-tag-advertisement-formats) 数据负载，并启用加速度计触发（通过 MikroTik Beacon Manager 应用）时 → 一旦检测到触发条件，标签将立即广播一个广播数据负载/报告。

对于 [iOS](/docs/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-beacon-manager-for-ios-devices)，触发设置如下所示（处于禁用状态/默认设置）：

![Beacon Manager for iOS advertising settings with Tilt, Freefall and Impact detection switches highlighted](/img/bc61dd8531591e00.webp)

对于 [Android](/docs/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-beacon-manager-android-devices)，触发设置如下所示（处于禁用状态/默认设置）：

![Beacon Manager for Android MikroTik settings with Free-fall, Tilt and Impact detect switches highlighted](/img/afeda0f2e01597f6.webp)

要激活触发检测，只需启用相应的“checkbox”。

标签广播 Bluetooth 载荷后 → 载荷的第 21 个八位组将指示检测到的具体触发类型。可在 **IoT>Bluetooth>Advertisng reports** 选项卡下查看载荷：

![WinBox Bluetooth Advertising reports with the 04 octet highlighted in the advertisement hex](/img/5e0d840a80057596.webp)

如上图所示，第 21 个八位组为“04”，表示该载荷是在标签检测到自由落体状态时发送的（这些载荷是在我们“不小心”掉落或抛出标签时广播的）。

完成全部配置后，将发生以下情况：

- KNOT 将按计划运行脚本。
- 该脚本将“读取/扫描” **IoT>Bluetooth>Advertising reports** 标签页中显示的负载。
- 如果存储/捕获的负载的第 21 个八位字节值等于任一“触发”值 → 将发送电子邮件通知。

换言之，当 KNOT 扫描各负载并找到某个负载的第 21 个八位字节表明触发器已激活时 → 你将收到一封电子邮件通知，告知检测到该触发器。

## TG-BT5 标签配置 {#tg-bt5-tag-configuration}

在此示例中，我们需要将标签设置为在 **MikroTik 格式** 下工作。在 MikroTik 格式中，每个负载的第 21 个八位字节将指示其被触发的原因。

有关如何启用触发器的说明，可参阅 [iOS](/docs/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-beacon-manager-for-ios-devices) 和/或 [Android](/docs/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-beacon-manager-android-devices) 指南（**“Advertisement”/Beacon settings** 部分）。

为更轻松地“激活”触发器，还可按照 iOS 和/或 Android 指南（**Free Fall Threshold and Duration** 部分）修改触发器的设置。为便于测试，并更快地“触发”检测，可将 **Free Fall Duration** 参数改为“0”秒（这样可确保，任何在所有轴上均处于阈值内的加速度都会被立即检测为“freefalling”事件）。

## RouterOS configuration

:::info
需要 **iot** 软件包。可从下载页面的“Extra packages”中获取。
:::
配置可通过 4 个步骤完成：

- 启用扫描器（最好在检测到触发器时确认标签正在广播数据负载）；
- 设置电子邮件服务器；
- 导入脚本（并根据需求修改少量脚本行）；
- 设置计划任务。

### 蓝牙扫描器 {#bluetooth-scanner}

转到 [IoT>Bluetooth>Scanners](/docs/internet-of-things/bluetooth/user-guides/docs/internet-of-things/bluetooth) 选项卡，并确保其已启用：

![WinBox Bluetooth window on the Scanners tab with the bt1 passive scanner](/img/0f166b184bb52a00.webp)

前往 **Advertising reports** 选项卡，使用 MAC 地址过滤选项筛选列表（MikroTik 标签的 MAC 地址印在标签本身的铭牌上）。

尝试“触发”已配置的检测，并通过检查第 21 个八位字节的值来确认。

在示例中，我们为标签配置了“freefalling”检测，然后**将其掉落**。我们从标签收到了指示“falling”状态的上报（第 21 个八位字节 = **04**）：

![WinBox Bluetooth Advertising reports filtered by address, payloads with octet 04 highlighted](/img/d60ecc0f246ac416.webp)

已确认标签能够正确上报该触发。

### Email

转到 [Tools>Email](/docs/system-information-and-utilities/e-mail) 部分，并设置一个您选择的电子邮件服务器。

本指南将使用所示的 **GMAIL** 示例。

![WinBox Email Settings dialog with server, port 587, start TLS yes, VRF main, from, user and password](/img/b0b11d0862735ec3.webp)

尝试发送一封测试电子邮件，以确保配置正确。

### Scripts

#### Option (a)

转到 [System>Scripts](/docs/developer-guides/scripting) 菜单，并在其中添加一个新脚本。

你可以复制下面的脚本。将下面的脚本复制到“记事本”中，然后再复制到脚本的“**Source:**”字段中。

```ros
## Input MAC address of the tag within ""
:local addressRegex "2C:C8:1B:E2:15:29"

#enter the subject for the email within the ""
:local emailsubject "RouterOS report!"

#enter the email address wthin the ""
:local emailaddress "YOUR_EMAIL@gmail.com"

#Script:
################################## Bluetooth ##################################
:local flagStr do={
    :local str ""

    :if ($1 & 0x01) do={ :set $str " switch" }
    :if ($1 & 0x02) do={ :set $str "$str tilt" }
    :if ($1 & 0x04) do={ :set $str "$str free_fall" }
    :if ($1 & 0x08) do={ :set $str "$str impact_x" }
    :if ($1 & 0x10) do={ :set $str "$str impact_y" }
    :if ($1 & 0x20) do={ :set $str "$str impact_z" }

    :if ([:len $str] = 0) do={ :return "" }

    :return [:pick $str 1 [:len $str]]
}

:local triggernameF "free_fall"
:local triggernameT "tilt"
:local triggernameX "impact_x"
:local triggernameY "impact_y"
:local triggernameZ "impact_z"
:local triggernameS "switch"

## Find fresh Bluetooth advertisements
:global btOldestAdvertisementTimestamp
:if ([:typeof $btOldestAdvertisementTimestamp] = "nothing") do={
    # First time this script has been run since booting, need to initialize
    # persistent variables
    :set $btOldestAdvertisementTimestamp 0
}
:local advertisements [/iot bluetooth scanners advertisements print detail \
    as-value where \
        epoch > $btOldestAdvertisementTimestamp and \
        address ~ $addressRegex
]
:local advCount 0
:local lastAdvTimestamp 0
:local triggerlist ""

:local triggerF
:local triggerT
:local triggerX
:local triggerY
:local triggerZ
:local triggerS

:local messageF ""
:local messageT ""
:local messageX ""
:local messageY ""
:local messageZ ""
:local messageS ""

:local 21st ""

:foreach adv in=$advertisements do={
    :local address ($adv->"address")
    :local rssi ($adv->"rssi")
    :local epoch ($adv->"epoch")
    :local rtime ($adv->"time")
    :local ad ($adv->"data")
    :local flags [:tonum "0x$[:pick $ad 40 42]"]
    :local obj "$[$flagStr $flags]"

    :set $advCount ($advCount + 1)
    :set $lastAdvTimestamp $epoch
    :set $triggerlist "$triggerlist$obj"

:set triggerF [:pick $triggerlist ([find $triggerlist "free_fall"]-0) ([find $triggerlist "free_fall"]+9)]
:if ($triggerF=$triggernameF) do={:set messageF "$triggernameF";:set 21st "not00";}
:set triggerT [:pick $triggerlist ([find $triggerlist "tilt"]-0) ([find $triggerlist "tilt"]+4)]
:if ($triggerT=$triggernameT) do={:set messageT "$triggernameT";:set 21st "not00";}
:set triggerX [:pick $triggerlist ([find $triggerlist "impact_x"]-0) ([find $triggerlist "impact_x"]+8)]
:if ($triggerX=$triggernameX) do={:set messageX "$triggernameX";:set 21st "not00";}
:set triggerY [:pick $triggerlist ([find $triggerlist "impact_y"]-0) ([find $triggerlist "impact_y"]+8)]
:if ($triggerY=$triggernameY) do={:set messageY "$triggernameY";:set 21st "not00";}
:set triggerZ [:pick $triggerlist ([find $triggerlist "impact_z"]-0) ([find $triggerlist "impact_z"]+8)]
:if ($triggerZ=$triggernameZ) do={:set messageZ "$triggernameZ";:set 21st "not00";}
:set triggerS [:pick $triggerlist ([find $triggerlist "switch"]-0) ([find $triggerlist "switch"]+6)]
:if ($triggerS=$triggernameS) do={:set messageS "$triggernameS";:set 21st "not00";}

}
:if ($advCount > 0) do={
    :set $btOldestAdvertisementTimestamp $lastAdvTimestamp
}

#Message structure:
:local message "$messageF
$messageT
$messageX
$messageY
$messageZ
$messageS
--trigger(s) reported by the tag!"

:if ($21st="not00") do={/tool e-mail send to=$emailaddress subject="$emailsubject" body="$message"} else={:put "21st octet does not have triggers detected!"}
```

需要注意以下 3 行：

```ros
:local addressRegex "2C:C8:1B:E2:15:29"
```

该行用于输入你要监控的标签的 MAC 地址；

```ros
:local emailsubject "RouterOS report!"
```

该行用于修改电子邮件的主题；

```ros
:local emailaddress "YOUR_EMAIL@gmail.com"
```

电子邮件地址行，在此处输入电子邮件地址。即报告要发送到的位置。

也可以使用以下行更改电子邮件正文的结构：

```ros
#Message structure:
:local message "$messageF
$messageT
$messageX
$messageY
$messageZ
$messageS
--trigger(s) reported by the tag!"
```

脚本名称可任意指定，例如 **triggernotification**。点击 **Apply** 和 **OK**。

:::info
AdditionallyIn this example, we are specifically showcasing an e-mail notification scenario. **But!** in case you want to use other methods for sending a notification, you can just alter the line below:

```ros
:if ($21st="not00") do={/tool e-mail send to=$emailaddress subject="$emailsubject" body="$message"}
```

可以更改该行中的 `do={/tool e-mail...` 部分，例如改为 `do={/tool fetch...` 或 `do={/iot mqtt publish...`。这样即可改为发送 HTTP POST 请求或 MQTT 发布消息。

如果希望在检测到触发器时收到手机通知，也可以使用 IFTTT 服务（通过 HTTP POST 发送到 IFTTT webhook），具体方法请参阅 [BLE 标签出现时的 IFTTT 应用通知](/docs/internet-of-things/bluetooth/user-guides/ifttt-app-notifications-ble-tag)。
:::
可以通过命令“**/system script run triggernotification**”手动运行脚本，也可以在 **Script List** 部分下点击“**Run Script**”按钮。

手动启动脚本后，应确认已收到电子邮件通知。

启动脚本 **(a)** 时，RouterOS 会检查每个已接收/已存储的 Bluetooth 有效载荷，如果在该有效载荷的列表中发现任何触发器 → 就会构建并发送一封电子邮件。该电子邮件只会指出列表中检测到了哪些触发器，不包含其他信息。

#### Option (b)

```ros
## Input MAC address of the tag within ""
:local addressRegex "2C:C8:1B:E2:15:29"

## POSIX regex for filtering Bluetooth advertisements based on their data. Same
## usage as with 'addressRegex'.
:local advertisingDataRegex ""

## Signal strength filter. E.g. -40 would only include Bluetooth advertisements
## whose signal strength is stronger than -40dBm.
## To disable this filter, set it to ""
:local rssiThreshold ""

#enter the subject for the email within the ""
:local emailsubject "RouterOS report!"

#enter the email address wthin the ""
:local emailaddress "YOUR_GMAIL@gmail.com"

#Script:
################################## Bluetooth ##################################
:local flagStr do={
    :local str ""

    :if ($1 & 0x01) do={ :set $str " switch" }
    :if ($1 & 0x02) do={ :set $str "$str tilt" }
    :if ($1 & 0x04) do={ :set $str "$str free_fall" }
    :if ($1 & 0x08) do={ :set $str "$str impact_x" }
    :if ($1 & 0x10) do={ :set $str "$str impact_y" }
    :if ($1 & 0x20) do={ :set $str "$str impact_z" }

    :if ([:len $str] = 0) do={ :return "" }

    :return [:pick $str 1 [:len $str]]
}

:local triggernameF "free_fall"
:local triggernameT "tilt"
:local triggernameX "impact_x"
:local triggernameY "impact_y"
:local triggernameZ "impact_z"
:local triggernameS "switch"

## Find fresh Bluetooth advertisements
:global btOldestAdvertisementTimestamp
:if ([:typeof $btOldestAdvertisementTimestamp] = "nothing") do={
    # First time this script has been run since booting, need to initialize
    # persistent variables
    :set $btOldestAdvertisementTimestamp 0
}
:local advertisements [/iot bluetooth scanners advertisements print detail \
    as-value where \
        epoch > $btOldestAdvertisementTimestamp and \
        address ~ $addressRegex and \
        data ~ $advertisingDataRegex and \
        rssi > $rssiThreshold
]
:local advCount 0
:local lastAdvTimestamp 0
:local triggerlist ""

:local triggerF
:local triggerT
:local triggerX
:local triggerY
:local triggerZ
:local triggerS

:local messageF ""
:local messageT ""
:local messageX ""
:local messageY ""
:local messageZ ""
:local messageS ""

:local 21st ""

:foreach adv in=$advertisements do={
    :local address ($adv->"address")
    :local rssi ($adv->"rssi")
    :local epoch ($adv->"epoch")
    :local rtime ($adv->"time")
    :local ad ($adv->"data")
    :local flags [:tonum "0x$[:pick $ad 40 42]"]
    :local fflags "$[$flagStr $flags]"
    :if ($fflags="") do={:set $fflags "none - periodically broadcasted payload"}

    :local obj "# $advCount:
                             time: $rtime
                             trigger: $fflags

"
    :set $advCount ($advCount + 1)
    :set $lastAdvTimestamp $epoch
    :set $triggerlist "$triggerlist$obj"

:set triggerF [:pick $triggerlist ([find $triggerlist "free_fall"]-0) ([find $triggerlist "free_fall"]+9)]
:if ($triggerF=$triggernameF) do={:set messageF "$triggernameF";:set 21st "not00";}
:set triggerT [:pick $triggerlist ([find $triggerlist "tilt"]-0) ([find $triggerlist "tilt"]+4)]
:if ($triggerT=$triggernameT) do={:set messageT "$triggernameT";:set 21st "not00";}
:set triggerX [:pick $triggerlist ([find $triggerlist "impact_x"]-0) ([find $triggerlist "impact_x"]+8)]
:if ($triggerX=$triggernameX) do={:set messageX "$triggernameX";:set 21st "not00";}
:set triggerY [:pick $triggerlist ([find $triggerlist "impact_y"]-0) ([find $triggerlist "impact_y"]+8)]
:if ($triggerY=$triggernameY) do={:set messageY "$triggernameY";:set 21st "not00";}
:set triggerZ [:pick $triggerlist ([find $triggerlist "impact_z"]-0) ([find $triggerlist "impact_z"]+8)]
:if ($triggerZ=$triggernameZ) do={:set messageZ "$triggernameZ";:set 21st "not00";}
:set triggerS [:pick $triggerlist ([find $triggerlist "switch"]-0) ([find $triggerlist "switch"]+6)]
:if ($triggerS=$triggernameS) do={:set messageS "$triggernameS";:set 21st "not00";}

}
:if ($advCount > 0) do={
    :set $btOldestAdvertisementTimestamp $lastAdvTimestamp
}

:if ($21st="not00") do={/tool e-mail send to=$emailaddress subject="$emailsubject" body="$triggerlist"} else={:put "21st octet does not have triggers detected!"}
```

启动脚本 **(b)** 时，RouterOS 会检查每个已接收/已存储的 Bluetooth 有效载荷，如果在该有效载荷的列表中发现任何触发器 → 就会构建并发送一封电子邮件。与脚本 **(a)** 相比，该电子邮件包含的信息会更详细一些。在这种情况下，邮件会指出每个有效载荷的接收时间。

### 调度器 {#scheduler}

要自动化该流程，请在 **System>Scheduler** 选项卡下新增一个 scheduler：

![WinBox New Schedule dialog with interval 00:00:10 and the script /system script run triggernotification](/img/46ba140217f063f1.webp)

在“**On Event:**”字段中输入“**/system script run triggernotification**”，并设置运行该脚本以检查/扫描广播报告的 **interval**（例如 10 秒）。

单击 **Apply** 和 **OK**。

### 验证结果 {#result-verification}

1) 确认标签会广播广播报告，并且标签的触发器会被检测到：

![WinBox Bluetooth Advertising reports filtered by address, payloads with octet 04 highlighted](/img/d60ecc0f246ac416.webp)

1) 确认电子邮件服务器已正确配置，并且能够从 KNOT（RouterOS）发送电子邮件。

2) 手动运行脚本或将调度器应用到脚本后，电子邮件通知应能发送成功，如下所示：

     Script **(a)**:

![Gmail inbox with one RouterOS report email about a free fall trigger from the tag](/img/50b59795a8f27586.webp)

     Script **(b)**:

![Gmail inbox with two RouterOS report emails about the free fall trigger](/img/9e3705cb3b496f35.webp)
