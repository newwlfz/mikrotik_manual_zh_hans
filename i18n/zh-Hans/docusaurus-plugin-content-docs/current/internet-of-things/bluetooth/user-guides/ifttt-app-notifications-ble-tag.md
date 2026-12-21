---
sidebar_key: "internet-of-things/bluetooth/user-guides/ifttt-app-notifications-ble-tag"
sidebar_position: 4
title: "当 BLE 标签出现在 KNOT 范围内时发送 IFTTT 应用通知"
source: https://manual.mikrotik.com/docs/internet-of-things/bluetooth/user-guides/ifttt-app-notifications-ble-tag
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "当 BLE 标签出现在 KNOT 范围内时发送 IFTTT 应用通知"
---

## 简介 {#introduction}

我们的 Bluetooth 标签和 KNOT 可用于 IoT 资产追踪的不同场景。

本指南将展示的场景是：一旦标签进入 KNOT 的 Bluetooth 范围，以及一旦标签离开 Bluetooth 工作范围，就在手机上收到通知。

该场景可借助 [IFTTT](https://ifttt.com/explore) 服务实现。IFTTT 将为你生成一个 URL。然后，你可以从 RouterOS 使用 [/tool fetch](/docs/system-information-and-utilities/fetch) 向 IFTTT 生成的 URL 发送 HTTP/Web 请求，这将触发手机上的应用通知。

一旦 IFTTT 服务设置完成且 KNOT 已相应配置，你可以将 Bluetooth 标签（[TG-BT5-IN](https://mikrotik.com/product/tg_bt5_in) 或 [OUT](https://mikrotik.com/product/tg_bt5_out) 型号）附加到任何你希望追踪的设备上。

假设你把标签贴在一台昂贵的机器上，或者只是……挂在钥匙上。然后安装并放置 KNOT，使标签处于 KNOT 的蓝牙范围内。接下来会发生什么，又是如何工作的？

KNOT 会按计划运行脚本（间隔由你选择）。脚本根据在其中配置的标签 MAC 地址 → 检查最近收到的蓝牙数据包的接收时间（即最近一个数据包被接收的时间）。具体情形如下：

- 数据包的接收时间与 **/system clock** 时间相差在 1 分钟以内（例如，**/system clock** 时间为 **16:02:00**，而标签的载荷在 **16:01:50** 收到）→ 将触发“TAG IS WITHIN RANGE”通知，并发送到你的手机。
- 数据包的接收时间比 **/system clock** 时间早 1 分钟以上（例如，**/system clock** 时间为 **16:02:00**，而标签的载荷在 **16:00:50** 收到）→ 将触发“TAG IS NOT IN RANGE”通知，并发送到你的手机。

由于没有其他方式可以判断标签究竟在工作范围内还是范围外，脚本使用“time”参数来确认。因此，当载荷的接收时间不断刷新 → 说明标签就在附近，KNOT 能够成功收到数据包。当 KNOT 收到最后一个数据包后已过去 1 分钟 → 说明 KNOT 整整一分钟都没有收到标签的任何更新，这即可确认标签不在范围内。

## IFTTT 配置 {#ifttt-setup}

第一步是注册 [IFTTT 账户](https://ifttt.com/join)，或登录现有账户。

下载手机端 IFTTT 应用后，你可以通过 APP 或浏览器配置后续步骤。

登录后，点击右上角的“Create”按钮：

![IFTTT Explore page with the Create button in the upper right corner](/img/8718c2b859fc9059.webp)

这将打开 Applet 创建界面：

![IFTTT Create your own applet screen with If This and Then That blocks](/img/e7da398226841fc0.webp)

在“**If This**”字段中选择“**Add**”按钮。选择名为“**Webhooks**”的服务。然后，选择名为“**Receive a web request**”的选项。

输入“**Event Name**”，例如 `**{The_tag_IS_within_range}**`，然后选择“**Create trigger**”。随后将返回：

![IFTTT applet with the If trigger Receive a web request and an empty Then That block](/img/8a2ccef59e60aa1f.webp)

在“**Then That**”字段中选择“**Add**”按钮，并找到名为“**Notifications**”的操作。选择名为“**Send a notification from the IFTTT app**”的选项，然后单击“**Create Action**”确认该选择。

单击“**Continue**”并查看该小程序。单击“**Finish**”。

现在，重复相同的步骤创建第二个小程序，但对于第二个小程序，请输入另一个“**Event Name**”，例如 `**{The_tag_is_NOT_in_range}**`。

创建两个 applet 后 → 查看为你生成的 Web 请求 URL。转到 [IFTTT Webhooks 页面](https://ifttt.com/maker_webhooks)，点击“**Documentation**”按钮：

![IFTTT Webhooks integrations page with Create and Documentation buttons](/img/e2277dbb2090d7d3.webp)

页面将显示你需要使用的 URL：

![IFTTT Webhooks documentation page showing the maker.ifttt.com trigger URL with the key hidden](/img/b3c3c04ebaffc7cb.webp)

复制此 URL——稍后在脚本中将会用到它。

## 蓝牙标签配置 {#bluetooth-tag-configuration}

有关标签配置指南（iOS 和 Android），请参阅 [MikroTik Beacon Manager](/docs/internet-of-things/bluetooth/mikrotik-beacon-manager)。

在此特定用例中，KNOT 将检查所接收 Bluetooth 载荷的时间，因此标签配置为哪种数据包类型并不重要。

唯一重要的设置是“Advertisement interval”。确保已配置此参数。

或者，您可以**直接让标签保持默认设置**，无需更改任何内容。

## RouterOS 配置 {#routeros-configuration}

:::info
注意，需要 **iot** 软件包。可从[下载页面](https://mikrotik.com/download)获取。
:::
请确保已配置互联网访问，以便 KNOT 能够访问 IFTTT webhooks。

### Bluetooth 扫描器 {#bluetooth-scanner}

导航到 **IoT>Bluetooth>Scanners**。如果扫描器已禁用，请务必先启用它，然后编辑扫描器设置：

![WinBox Bluetooth Scanner dialog with filter duplicates set to keep-newest](/img/6ee0035443c5a8b8.webp)

选择 **Filter duplicates**=**keep-newest**。

**keep-newest** 设置可确保仅在“Advertising reports”部分保留最新报告。扫描器捕获的新数据包（针对每个单独的 MAC 地址）将覆盖旧数据包。

### 脚本 {#script}

导航到 **System>Scripts** 菜单，并在其中添加一个新脚本。

你可以复制下面的脚本。将下面的脚本复制到“记事本”中，然后再复制到脚本的“**Source:**”字段中。

```ros
#### User params
:local addressRegex    "DC:2C:6E:91:D6:F3"
:local urlNotInRange   "https://maker.ifttt.com/trigger/{The_tag_is_NOT_in_range}/json/with/key/-xxxx"
:local urlInRange      "https://maker.ifttt.com/trigger/{The_tag_IS_within_range}/json/with/key/-xxxx"
:local missingInterval 60000

###Time

:local realtime [/system clock get time]
:local realdate [/system clock get date]
:local tonumtime [:tonum [:totime "$realdate $realtime"]];
:local gmt ([system/clock/print as-value]->"gmt-offset")

###to offset epoch with curretn GMT
:global tonumtimeoffset ($tonumtime-$gmt)

:global Epomili
:set Epomili ([$tonumtimeoffset]."000")

###Bluetooth
:local adver
:local adver2
:local ts
:local clockmin

:set adver [/iot bluetooth scanners advertisements print detail as-value where address ~ $addressRegex]
:set adver2 ($adver->0)
:set ts ($adver2 -> "epoch")
:set clockmin ($Epomili-$missingInterval)

:local counterIN
:local counterOUT

:if ($ts<=$clockmin) do={
    :set $counterIN 0;
    :if ($counterOUT=0 or $counterOUT=null) do={
        :set $counterOUT 0;
        /tool fetch http-method=get output=user url=$urlNotInRange;
        :set counterOUT ($counterOUT+1);
        :log info "IFTTT notification - the tag is OUT OF range!"
    } else={
        :log info "Tag is OUT of range! Notification was already sent before!"
    }
} else={
    :set $counterOUT 0;
    :if ($counterIN=0 or $counterIN=null) do={
        :set $counterIN 0;
        /tool fetch http-method=get output=user url=$urlInRange;
        :set $counterIN ($counterIN+1);
        :log info "IFTTT notification - tag IS WITHIN range!"
    } else={
        :log info "Tag is WITHIN the range! Notification was already sent before!"
    }
}
```

需要注意 3 行（位于脚本的 **### User parameters** 部分）。

1) MAC 地址行：

```ros
:local addressRegex "DC:2C:6E:91:D6:F3"
```

即上面这一行，需要在此处输入标签的 MAC 地址（标签的 MAC 地址印在标签的贴纸上）。

1) 超出范围通知 URL 行：

```ros
:local urlNotInRange "https://maker.ifttt.com/trigger/{The_tag_is_NOT_in_range}/json/with/key/-xxxx"
```

在这一行中，输入由 IFTTT 服务为你生成的 URL。该 URL 应如下所示 → `https://maker.ifttt.com/trigger/{event}/json/with/key/-xxxxx`。将 URL 中的 `{event}` 部分改为在 IFTTT 门户中创建 applet 时选择的 `Event Name`，并将 URL 中的 -**xxxxx** 部分改为由 IFTTT 门户为你生成的密钥。

1) 在范围内通知 URL 行中：

```ros
:local urlInRange "https://maker.ifttt.com/trigger/{The_tag_IS_within_range}/json/with/key/-xxxx"
```

在这一行中，输入由 IFTTT 服务为你生成的 URL。该 URL 应如下所示 → `https://maker.ifttt.com/trigger/{event}/json/with/key/-xxxxx`。将 URL 中的 `{event}` 部分改为在 IFTTT 门户中创建第二个 applet 时选择的第二个 `Event Name`，并将 URL 中的 -**xxxxx** 部分改为由 IFTTT 门户为你生成的密钥。

例如，将脚本命名为 **ifttt**，然后保存（“Apply”和“OK”）。

**脚本将如何运行？**

为脚本应用调度器后，脚本将按设定的间隔运行。调度器设置将在本指南后面展示。

脚本的 **###Time** 部分获取 **/system clock** 时间并计算“**epoch**”时间。获得当前 **/system clock** 时间的“**epoch**”值后，即可从中减去 1 分钟。“减去一分钟”后的 epoch 时间值可帮助脚本将数据包的接收时间与之比较，从而判断数据包是延迟 1 分钟以上，还是处于当前时间的 1 分钟区间内。

如果标签移出范围（数据包的时间已超过 1 分钟）→ KNOT 将向 IFTTT webhook 发送 HTTP post（带有表示超出范围的“**Event Name**”），并在 **System>Log** 中记录该事件。

如果收到标签的有效载荷，且其时间不超过 1 分钟 → KNOT 将向 IFTTT webhook 发送 HTTP POST 请求（带有表示处于范围内的“**Event Name**”），并在 **System>Log** 中记录该操作。

“counter” 参数可确保调度器每次运行脚本时不会重复发送通知，并确保标签进入范围时只收到 1 条通知，标签离开范围时也只收到 1 条通知。

### 计划任务 {#scheduler}

转到 **System>Scheduler**，并在其中添加新的调度任务。

将其命名为，例如 **scheduler1**，然后应用一个间隔，即希望 KNOT 检查数据包的间隔。

![WinBox New Schedule dialog with interval 00:00:15 and the script /system script run ifttt](/img/d6caa5f3fcc3d481.webp)

在“**On Event:**”字段中添加一行“/system script run **ifttt**”（其中 **ifttt** 是所创建脚本的名称），然后单击“**Apply**”和“**OK**”。

## 结果验证 {#result-verification}

确保已在手机上登录 IFTTT 应用。

将标签放置在 KNOTs 的 Bluetooth 范围内，调度器运行脚本后，您应会收到通知，如下所示：

![Phone lock screen with an IFTTT notification that the tag is within range](/img/8d9d97307880d8f5.webp)

将标签移出 KNOTs 的范围（等待 1 分钟），您将收到另一条通知：

![Phone lock screen with IFTTT notifications that the tag is not within range and within range](/img/2e5a381d4487a412.webp)
