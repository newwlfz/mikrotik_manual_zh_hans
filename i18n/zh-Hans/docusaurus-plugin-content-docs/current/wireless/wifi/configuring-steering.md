---
sidebar_key: "wireless/wifi/configuring-steering"
sidebar_position: 9
title: "在接入点之间引导客户端"
description: "将 Wi-Fi 客户端从信号较弱的接入点引导至更优的接入点：包含适用于多个接入点的引导配置文件的 CAPsMAN 配置、接入点如何构建邻居列表、何时发送 802.11v BSS 转换请求、如何在注册表和日志中查看客户端迁移，以及如何断开未迁移的客户端。"
tags:
  - 'wifi'
  - 'capsman'
  - 'steering'
  - 'roaming'
source: https://manual.mikrotik.com/docs/wireless/wifi/configuring-steering
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T14:08:08.082Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "在接入点之间引导客户端"
---

**Packages:** `wifi-qcom`, `wifi-qcom-ac`

手机或笔记本电脑连接到一个接入点后，其用户走到办公室另一端时，设备往往仍与该接入点保持连接，即使另一个接入点近得多。引导功能让接入点帮助此类客户端切换。每个接入点都了解同一网络中的其他接入点，即其邻居组，并可向信号持续较弱的客户端建议切换。该建议是一条 802.11v BSS 转换管理请求。

由客户端做出决定。它可以遵循建议、稍后自行漫游，或忽略建议。对于忽略建议的客户端，接入点可以在达到时限后将其断开连接。

本指南介绍在 [CAPsMAN](/docs/wireless/wifi/capsman) 网络上配置引导功能：路由器运行 CAPsMAN，接入点是其管理的 CAPs。

## 开始之前 {#before-you-begin}

- 运行 CAPsMAN 的路由器在其 LAN 网桥 `bridge` 上使用地址 `192.168.99.1`。
- 每个接入点在同一网络中有一个地址（通过 DHCP 分配或手动设置），其 LAN 端口位于某个网桥中。示例使用网桥名称 `bridge`；请改用接入点上的网桥名称。
- 所有接入点使用相同的 SSID 和相同的安全设置。具有相同 SSID 和安全设置的接口组成一个邻居组。本指南使用预共享密钥。对于使用 802.1X/EAP 认证的网络，请参阅 [steering CLI 参考](/docs/cli-reference/interface/wifi/steering) 中 `neighbor-group` 的说明。

示例使用安装 `wifi-qcom` 软件包的 cAP ax 接入点。安装 `wifi-qcom-ac` 软件包的接入点（例如 hAP ac<sup>3</sup>）可使用相同的 CAP 配置加入同一网络。

## 使用 steering 配置文件配置 CAPsMAN {#configure-capsman-with-a-steering-profile}

在 CAPsMAN 路由器上，为每个频段创建信道、安全配置文件、steering 配置文件和配置。然后为每种无线电添加一条预配置规则，并在 LAN 网桥上启用 CAPsMAN。

```ros
/interface/wifi/channel
add name=ch-5g frequency=5180,5220 width=20/40mhz
add name=ch-2g frequency=2412,2437,2462 width=20mhz
/interface/wifi/security
add name=sec-office authentication-types=wpa2-psk,wpa3-psk \
    passphrase="change-this-passphrase" ft=yes
/interface/wifi/steering
add name=steer-office transition-threshold=-65
/interface/wifi/configuration
add name=cfg-5g ssid=Office country=Latvia security=sec-office \
    channel=ch-5g steering=steer-office
add name=cfg-2g ssid=Office country=Latvia security=sec-office \
    channel=ch-2g steering=steer-office
/interface/wifi/provisioning
add action=create-dynamic-enabled supported-bands=5ghz-ax \
    master-configuration=cfg-5g name-format=%I-5g
add action=create-dynamic-enabled supported-bands=5ghz-ac \
    master-configuration=cfg-5g name-format=%I-5g
add action=create-dynamic-enabled supported-bands=2ghz-ax \
    master-configuration=cfg-2g name-format=%I-2g
add action=create-dynamic-enabled supported-bands=2ghz-n \
    master-configuration=cfg-2g name-format=%I-2g
/interface/wifi/capsman
set enabled=yes interfaces=bridge
```

这些设置的作用：

- `country` 设置无线电的法规规则。将其设置为接入点所在的国家。
- 信道配置文件列出接入点可以使用的信道：5180 和 5220 MHz（信道 36 和 44）以及 2.4 GHz 信道 1、6 和 11。每个接入点从列表中使用一个信道。
- `transition-threshold=-65` 设置信号电平（单位 dBm），低于该值时接入点开始建议切换。接入点测量其从客户端接收到的信号，即注册表中 `SIGNAL` 列的值。接入点的发射功率不会改变该值。要选择阈值，请查看客户端在应当切换到下一个接入点的位置处的信号。
- 请求时间保持默认值：当客户端的信号低于阈值持续 10 秒时，接入点发送第一个请求，之后间隔 30 秒再发送两个请求。
- `ft=yes` 开启 802.11r 快速漫游，使客户端在网络中的接入点之间切换时无需完整登录。引导不需要此功能。
- `name-format=%I-5g` 以接入点的标识（identity）命名每个接口，因此注册表和日志会显示客户端所在的是哪个接入点。
- 在 `supported-bands` 中包含多个值的配置规则只匹配支持所有这些频段的无线电。示例为每个频段和 Wi-Fi 代际各有一条规则，因此 Wi-Fi 6 和 Wi-Fi 5 无线电会得到相同的配置。对于 Wi-Fi 7 无线电，请参阅 [CAPsMAN](/docs/wireless/wifi/capsman)。

引导属性在 [CLI 参考](/docs/cli-reference/interface/wifi/steering) 中说明。

## 配置接入点 {#configure-the-access-points}

在每个接入点上设置一个能表明其位置的名称，创建一个将 Wi-Fi 接口添加到网桥的数据路径，开启 CAP 服务并将射频交给 CAPsMAN。

```ros
/system/identity
set name=ap-reception
/interface/wifi/datapath
add name=capdp bridge=bridge
/interface/wifi/cap
set enabled=yes caps-man-addresses=192.168.99.1 \
    discovery-interfaces=none
/interface/wifi
set [find] configuration.manager=capsman datapath=capdp
```

在每个接入点上使用不同的名称，例如为会议室中的接入点使用 `ap-meeting`。

使用 `discovery-interfaces=none` 时，接入点仅连接到 `caps-man-addresses` 中指定地址上的 CAPsMAN，而不会连接到它在 LAN 中发现的另一个 CAPsMAN。

## 检查是否正常工作 {#check-that-it-works}

每个接入点的每个射频都有一个动态接口，其配置来自配置规则：

```ros
/interface/wifi/print
```

```text
Flags: M - MASTER; D - DYNAMIC; B - BOUND
Columns: NAME, CONFIGURATION.SSID, CHANNEL.FREQUENCY, CHANNEL.WIDTH
#     NAME             CONFIGURATION.SSID  CHANNEL.FREQUENCY  CHANNEL.WIDTH
;;; operated by CAP 192.168.99.7, traffic processing on CAP
0 MDB ap-meeting-2g    Office                           2412  20mhz        
                                                        2437               
                                                        2462               
;;; operated by CAP 192.168.99.7, traffic processing on CAP
1 MDB ap-meeting-5g    Office                           5180  20/40mhz     
                                                        5220               
;;; operated by CAP 192.168.99.8, traffic processing on CAP
2 MDB ap-reception-2g  Office                           2412  20mhz        
                                                        2437               
                                                        2462               
;;; operated by CAP 192.168.99.8, traffic processing on CAP
3 MDB ap-reception-5g  Office                           5180  20/40mhz     
                                                        5220
```

注册表显示每个客户端位于哪个接入点，以及接入点从客户端接收到的信号：

```ros
/interface/wifi/registration-table/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL, 
         AUTH-TYPE
#   INTERFACE        SSID    MAC-ADDRESS        UPT  LAS  SIG  AUTH-TYPE  
0 A ap-meeting-5g    Office  48:A9:8A:E0:2C:A8  40s  0ms  -34  ft-wpa3-psk
1 A ap-reception-5g  Office  0C:85:E1:1D:D6:AF  32s  0ms  -63  ft-wpa3-psk
```

同一 SSID 的接入点组成一个动态邻居组。该组列出在两个频段上广播该 SSID 的每个接口的 BSSID：

```ros
/interface/wifi/steering/neighbor-group/print detail
```

```text
0  name="dynamic-Office-e0f80598"
   bssids=48:8F:5A:A4:65:F5,48:A9:8A:E0:2C:00,48:8F:5A:A4:65:F4,
      48:A9:8A:E0:2C:01
```

CAPsMAN 路由器会记录漫游。如需同时查看引导请求，请为 Wi-Fi 开启调试日志，并打印漫游和请求：

```ros
/system/logging/add topics=wireless,debug
/log/print where message~"transition requests|roamed to"
```

```text
 2026-11-26 12:47:18 wireless,info 0C:85:E1:1D:D6:AF@ap-reception-5g(Office) roamed to 0C:85:E1:1D:D6:AF@ap-meeting-5g(Office), signal strength -53, channel 5220/ax/Ce/I
 2026-11-26 12:47:46 wireless,info 0C:85:E1:1D:D6:AF@ap-reception-5g(Office) roamed to 0C:85:E1:1D:D6:AF@ap-meeting-5g(Office), signal strength -57, channel 5220/ax/Ce/I
```

在此输出中，一个客户端已从接待处的接入点漫游到会议室的接入点两次。当客户端在所有请求之后仍保持连接时，日志中会为其显示 `all 3 transition requests sent` 一行。某些移动表现为从一个接口断开并连接到另一个接口，而不是 `roamed to`。

调试消息会填满日志。完成后删除日志规则：

```ros
/system/logging/remove [find topics=wireless,debug]
```

## 断开不移动的客户端 {#disconnect-clients-that-do-not-move}

某些客户端会忽略这些请求。`transition-time` 设置客户端在接入点将其断开之前可保持为过渡候选状态的时间：

```ros
/interface/wifi/steering
set steer-office transition-time=40s
```

接入点会在客户端成为候选对象 40 秒后，若其信号仍低于阈值，则断开该客户端并记录原因：

```ros
/log/print where message~"better AP"
```

```text
 2026-11-26 12:53:50 wireless,info 0C:85:E1:1D:D6:AF@ap-reception-5g(Office) disconnected, didn't switch to better AP in time (steering), signal strength -76, channel 5220/ac/Ce/I
 2026-11-26 12:54:05 wireless,info 48:A9:8A:E0:2C:A8@ap-reception-5g(Office) disconnected, didn't switch to better AP in time (steering), signal strength -78, channel 5220/ac/Ce/I
 2026-11-26 12:54:40 wireless,info 0C:85:E1:1D:D6:AF@ap-reception-5g(Office) disconnected, didn't switch to better AP in time (steering), signal strength -72, channel 5220/ac/Ce/I
```

随后，客户端会再次连接并自行选择接入点。如果客户端能接收到信号的最佳接入点仍是此前断开它的接入点，客户端会重新连接到该接入点。

## 漫游引导的工作方式 {#how-steering-behaves}

- 接入点将从客户端接收到的信号与 `transition-threshold` 进行比较。当信号持续低于阈值的时间达到 `transition-threshold-time` 时，该客户端会成为转换候选对象。接入点立即发送第一个请求，之后每隔 `transition-request-period` 发送一个请求，共发送 `transition-request-count` 个请求。
- 客户端会决定是否移动。如果客户端接收不到明显更佳的接入点信号，可保持原位。
- CAPsMAN 路由器会将使用 802.11r 漫游的客户端记录为 `roamed to`，并附上新接口。
