---
sidebar_key: "mobile-networking/mikrotik-connectivity"
sidebar_position: 3
title: "MikroTik 连接"
description: "MikroTik Connectivity 推出 eSIM 解决方案，实现设备无缝连接，无需更换物理 SIM 卡，并提供通过 MikroTik 账户门户以及 RouterOS CLI/WinBox 接口进行激活的步骤。"
tags:
  - 'esim'
  - 'connectivity'
source: https://manual.mikrotik.com/docs/mobile-networking/mikrotik-connectivity
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "MikroTik 连接"
---

## 摘要 {#summary}

MikroTik Connectivity 是全新的内置 eSIM 解决方案，可确保您的设备随时随地保持连接，无需更换实体 SIM 卡，也无需执行外部激活步骤。如需了解更多信息，请访问 [https://mikrotik.com/connectivity](https://mikrotik.com/connectivity)

## 激活示例 {#activation-example}

1) 登录您的 MikroTik 账户，选择“My devices”。

![MikroTik account Add eSIM device page with no devices added](/img/e298464df4344576.png)

1) 输入设备的 Serial Number，系统将自动检测。选择区域，然后点击“Add to list”。

![MikroTik account Add eSIM device page with the board serial number and the Add to list button](/img/7a833a6166f9b0dd.png)

1) 选择适合您的数据套餐和支付方式，然后将其加入购物车。

![MikroTik account eSIM data plan choices with the Add to cart button](/img/c7f14ae2aa5edac1.png)

1) 在购物车中继续付款。

![MikroTik account Checkout eSIM page with the Proceed to payment button](/img/52d12f26caaa6a5c.png)

1) 付款完成后，返回“My devices”，您将看到订阅现已处于 Active 状态。

![MikroTik account My eSIM devices list with the subscription Active](/img/a266f451f8e08e2e.png)

:::info
MikroTik eSIM 配置文件已预加载，因此激活期间无需连接互联网。激活本身通常只需几分钟，但在某些情况下甚至可能需要数小时。
:::

1) 在 RouterOS 中，检查设备是否已设置为使用“esim”，并确认正确的配置文件处于活动状态。  
  
CLI:

```ros
[admin@EG25-G&KNe] > /interface/lte/settings/print 
                 mode: auto    
         esim-channel: auto    
        firmware-path: firmware
  link-recovery-timer: 120     
             sim-slot: sim      
[admin@EG25-G&KNe] > /interface/lte/settings/set sim-slot=esim      
[admin@EG25-G&KNe] > /interface/lte/esim/print
Flags: A - ACTIVE
Columns: INTERFACE, NAME, SPN, ICCID
#   INTERFACE  NAME       SPN                      ICCID
0 A lte1       Profile 1  MikroTik  89358152000001049461
1   lte1       Profile 4  MikroTik  89358152000001349465
```

在 WinBox 中：

 转到 Interfaces > LTE > Modem，选择 esim SIM 卡槽：

![WinBox LTE Modem dialog with the eSIM SIM slot selected](/img/530500251b870002.png)

转到 Interfaces > LTE > eSIM，查看哪个 esim 配置文件处于活动状态：

![WinBox LTE eSIM tab listing the eSIM profiles with the active one highlighted](/img/b8d00f0482c880d6.png)

如需更改 Active profile，请右键单击该 profile 并选择“Activate”：

![WinBox LTE eSIM tab with the profile context menu and Activate selected](/img/7ec165b963f9f2b8.png)

### [视频教程：官方 YT 频道 MikroTips 系列](https://www.youtube.com/watch?v=2YxHL9A4Ys0) {#video-tutorial-our-official-yt-channel-mikrotips-series}

## FAQ

<details>
<summary>Is the IP address assigned to my device a public IP address?</summary>

不，该 IP 地址是私有地址。你可以配置 BTH 以远程访问设备：[Back To Home（远程回家）](/docs/network-management/cloud/back-to-home)

</details>

<details>
<summary>Is IPv6 also supported?</summary>

仅支持 IPv4。

</details>

<details>
<summary>What Access Point Name (APN) should I configure?</summary>

您可以使用“use-network-apn=yes”选项，或手动将 APN 设置为“[mikrotik.net](http://mikrotik.net "http://mikrotik.net/")”

</details>

<details>
<summary>Why is the latency higher when using MikroTik Connectivity compared to using my local operator’s SIM?</summary>

MikroTik Connectivity 作为漫游服务运行。它通过一组可能位于其他国家的固定 PDN 网关来路由数据。额外的距离和额外的网络跳数会增加往返时间，因此与使用本地运营商服务时相比，延迟显得更高。

</details>

<details>
<summary>Why is the download/upload speed lower when using MikroTik Connectivity compared to using my local operator’s SIM?</summary>

MikroTik Connectivity 作为漫游服务运行。它通过一组可能位于其他国家的固定 PDN 网关来路由数据。额外的距离和额外的网络跳数会增加往返时间，因此延迟会增加。由于延迟更高，TCP 性能会受到直接影响。TCP 依靠确认报文来增大拥塞窗口并提升吞吐量。当往返时间变长时，确认报文返回需要更多时间，拥塞窗口增长得更慢，可达到的吞吐量下降。

</details>

<details>
<summary>How do I pause, upgrade, or cancel my MikroTik Connectivity subscription?</summary>

要管理 eSIM 订阅套餐，请登录 **mikrotik.com** 账户，然后转到 **“My devices”** 部分。搜索设备的序列号并单击它。

在此处，你可以通过两种方式管理套餐：

* **通过“Plan”选项卡：** 在此处可选择 **“Unsubscribe”**，或选择其他数据套餐进行升级。
* **通过“Details”选项卡：** 转到 **“Status”** 字段，可在 **Active**、**Pause data transfer** 或 **Cancel subscription** 之间切换。

</details>

<details>
<summary>Does MikroTik Connectivity subscription support SMS?</summary>

不支持 SMS 服务。MikroTik Connectivity eSIM 订阅仅提供数据服务。

</details>
