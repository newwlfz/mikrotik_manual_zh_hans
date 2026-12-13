---
title: "IFTTT app notifications on BLE tag appearance in KNOT's range"
source: https://manual.mikrotik.com/docs/7.24/internet-of-things/bluetooth/user-guides/ifttt-app-notifications-ble-tag
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T16:30:16.705Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

### 简介 {#introduction}

我们的 Bluetooth 标签和 KNOT 可用于 IoT 资产追踪的不同场景。

本指南将展示的场景是：一旦标签进入 KNOT 的 Bluetooth 范围，以及一旦标签离开 Bluetooth 工作范围，就在手机上收到通知。

该场景可借助 [IFTTT](https://ifttt.com/explore) 服务实现。IFTTT 将为你生成一个 URL。然后，你可以从 RouterOS 使用 [/tool fetch](/docs/system-information-and-utilities/fetch) 向 IFTTT 生成的 URL 发送 HTTP/Web 请求，这将触发手机上的应用通知。

一旦 IFTTT 服务设置完成且 KNOT 已相应配置，你可以将 Bluetooth 标签（[TG-BT5-IN](https://mikrotik.com/product/tg_bt5_in) 或 [OUT](https://mikrotik.com/product/tg_bt5_out) 型号）附加到任何你希望追踪的设备上。

假设你把标签贴在一台昂贵的机器上，或者只是……挂在钥匙上。然后安装并放置 KNOT，使标签处于 KNOT 的蓝牙范围内。接下来会发生什么，又是如何工作的？

KNOT 会按计划运行脚本（间隔由你选择）。脚本根据在其中配置的标签 MAC 地址 → 检查最近收到的蓝牙数据包的接收时间（即最近一个数据包被接收的时间）。具体情形如下：

- 数据包的接收时间与 **/system clock** 时间相差在 1 分钟以内（例如，**/system clock** 时间为 **16:02:00**，而标签的载荷在 **16:01:50** 收到）→ 将触发“TAG IS WITHIN RANGE”通知，并发送到你的手机。
- 数据包的接收时间比 **/system clock** 时间早 1 分钟以上（例如，**/system clock** 时间为 **16:02:00**，而标签的载荷在 **16:00:50** 收到）→ 将触发“TAG IS NOT IN RANGE”通知，并发送到你的手机。

由于没有其他方式可以判断标签究竟在工作范围内还是范围外，脚本使用“time”参数来确认。因此，当载荷的接收时间不断刷新 → 说明标签就在附近，KNOT 能够成功收到数据包。当 KNOT 收到最后一个数据包后已过去 1 分钟 → 说明 KNOT 整整一分钟都没有收到标签的任何更新，这即可确认标签不在范围内。

### IFTTT 设置 {#ifttt-setup}

第一步是注册 IFTTT 账户，或通过[链接](https://ifttt.com/join)登录现有账户。

下载手机端 IFTTT 应用后，你可以通过 APP 或浏览器配置后续步骤。

登录后，点击右上角的“Create”按钮：

![](/img/8718c2b859fc9059.webp)

这将打开 Applet 创建界面：

![](/img/e7da398226841fc0.webp)

在“**If This**”字段中选择“**Add**”按钮。选择名为“**Webhooks**”的服务。然后，选择名为“**Receive a web request**”的选项。

输入“**Event Name**”，例如 `**{The_tag_IS_within_range}**`，然后选择“**Create trigger**”。随后将返回：

![](/img/8a2ccef59e60aa1f.webp)

在“**Then That**”字段中选择“**Add**”按钮，并找到名为“**Notifications**”的操作。选择名为“**Send a notification from the IFTTT app**”的选项，然后单击“**Create Action**”确认该选择。

单击“**Continue**”并查看该小程序。单击“**Finish**”。

现在，重复相同的步骤创建第二个小程序，但对于第二个小程序，请输入另一个“**Event Name**”，例如 `**{The_tag_is_NOT_in_range}**`。

创建两个小程序后 → 检查为你生成的 Web 请求 URL。前往[链接](https://ifttt.com/maker_webhooks)，然后单击“**Documentation**”按钮：

![](/img/e2277dbb2090d7d3.webp)

页面将显示你需要使用的 URL：

![](/img/b3c3c04ebaffc7cb.webp)

复制此 URL——稍后在脚本中将会用到它。

### Bluetooth 标签配置 {#bluetooth-tag-configuration}

请通过[链接](/docs/internet-of-things/bluetooth/mikrotik-beacon-manager)查看我们的标签配置指南（iOS 和 Android）。

在此特定用例中，KNOT 将检查所接收 Bluetooth 载荷的时间，因此标签配置为哪种数据包类型并不重要。

The only important setting is "Advertisement interval". Make sure that this parameter is configured.

Or you can **just leave the tag in its default settings** without changing anything.

### RouterOS configuration

:::info
Note that **iot** package is required. You can get it from our [download page](https://mikrotik.com/download).
:::
Make sure you have configured internet access so that the KNOT is able to reach IFTTT webhooks.

#### Bluetooth Scanner

Navigate to **IoT>Bluetooth>Scanners**. Make sure to enable the scanner in case it is disabled and then, edit the scanner settings:

![](/img/6ee0035443c5a8b8.webp)

Select **Filter duplicates**=**keep-newest**.

The **keep-newest** setting will make sure that only the latest reports are kept under the "Advertising reports" section. A new packet captured by the scanner (for each individual MAC address) will overwrite an older packet.

#### Script

Navigate to **System>Scripts** menu and add a new script there.

You can copy the script below. Copy the script below into a "notepad" and copy it again into the script "**Source:**" field.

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

:if ($ts&lt;=$clockmin) do={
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

There are 3 lines that need to be taken into account (in the **### User parameters** part of the script).

1) MAC address line:

```
:local addressRegex "DC:2C:6E:91:D6:F3"
```

the line above, where you need to input the MAC address of the tag (you can find the MAC address of the tag printed on the tag's label).

1) Not in range notification URL line:

```
:local urlNotInRange "https://maker.ifttt.com/trigger/{The_tag_is_NOT_in_range}/json/with/key/-xxxx"
```

the line, where you need to input the URL that was generated for you by the IFTTT service. The URL should look like this → `https://maker.ifttt.com/trigger/{event}/json/with/key/-xxxxx`. Change the `{event}` part of the URL to the `Event Name` that was chosen in the IFTTT portal when creating an applet and change the -**xxxxx** part of the URL to the key that was generated for you by the IFTTT portal.

1) In range notification URL line:

```
:local urlInRange "https://maker.ifttt.com/trigger/{The_tag_IS_within_range}/json/with/key/-xxxx"
```

the line, where you need to input the URL that was generated for you by the IFTTT service. The URL should look like this → `https://maker.ifttt.com/trigger/{event}/json/with/key/-xxxxx`. Change the `{event}` part of the URL to the second `Event Name` that was chosen in the IFTTT portal when creating your second applet and change the -**xxxxx** part of the URL to the key that was generated for you by the IFTTT portal.

Name the script, for example, **ifttt** and save it ("Apply" and "OK").

**How is the script going to work?**

We apply a scheduler to the script and the script will run with a set interval. Scheduler settings will be shown later in the guide.

The **###Time** part of the script takes **/system clock** time and calculates "**epoch**" time. When we have an "**epoch**" value for our current **/system clock** time, we can then subtract 1 minute from it. Having the "subtracted minute" epoch time value will help the script compare the packet's reception time against it to see whether the packet is 1+ minute(s) late or whether it is within a 1-minute interval of the current time.

In case the tag's moved out of range (the packet is older than 1 minute) → the KNOT will send an HTTP post to the IFTTT webhook (with the "**Event Name**" that it is outside of range) and **System>Log** that event.

In case the tag's payload is received and it is not older than 1 minute → the KNOT will send an HTTP post to the IFTTT webhook (with the "**Event Name**" that it is in the range) and **System>Log** that.

The "counter" parameter will make sure that you are not spammed notifications every time the script is run by the scheduler and that will make sure that you only receive x1 notification when the tag moves into the range and x1 notification when the tag moves out of range.

#### Scheduler

Navigate to the **System>Scheduler** and add a new scheduler there.

Name it, for example, **scheduler1**, and apply an interval with which you want the KNOT to check for the packet.

![](/img/d6caa5f3fcc3d481.webp)

Add a line "/system script run **ifttt**" (where **ifttt** is the name of the script created) in the "**On Event:**" field, click on "**Apply**" and "**OK**".

### Result verification

Make sure you are logged into the IFTTT app on your phone.

Position the tag within the KNOTs Bluetooth range and you should get a notification once the scheduler runs the script, like so:

![](/img/8d9d97307880d8f5.webp)

Move the tag outside of KNOTs range (wait for 1 minute) and you will get another notification:

![](/img/2e5a381d4487a412.webp)
