---
sidebar_key: "wireless/wifi/configuring-repeater"
sidebar_position: 7
title: "Configuring a wireless repeater"
description: 'Turn a MikroTik Wi-Fi router with its default configuration into a wireless repeater: one radio connects to the main router as a station-bridge, the other radio and a virtual interface broadcast the network again, the repeater and its clients get addresses from the main router, and how to choose the station mode and the band for the uplink.'
tags:
  - 'wifi'
  - 'repeater'
  - 'station-mode'
source: https://manual.mikrotik.com/docs/wireless/wifi/configuring-repeater
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**Package:** `wifi-qcom`

一个接入点并不总能覆盖整个家庭，添加另一个接入点的最佳方式是从主路由器拉一根以太网线缆。无法布线时，中继器（也称为扩展器）会有所帮助：它作为客户端（站点）连接到主路由器的 Wi-Fi，将该连接用作其上行链路，同时广播自己的 Wi-Fi 网络。

5 GHz 提供更高的吞吐量和更小的覆盖范围，2.4 GHz 提供更大的覆盖范围和更低的吞吐量。带全向天线的室内接入点在无干扰的开阔空间中覆盖距离可达约 100 米，在建筑物内则要小得多。

:::info[吞吐量]
中继器会将每个数据包发送两次：从主路由器到中继器，再从路由器到客户端。当两跳使用同一个射频时，它们共享其空口时间，因此客户端最多只能获得上行链路吞吐量的一半。与主路由器的距离会进一步降低吞吐量。
:::

如果中继器广播与主路由器相同的网络名称、安全设置和密码，客户端会看到一个网络，并可在两者之间移动。移动时机完全由客户端决定：有些客户端移动良好，另一些则会停留在信号较差的远端接入点上。帮助客户端移动的标准（802.11r、k 和 v）需要统一管理的接入点，而此方案不具备这一点。

本指南将一台装有 `wifi-qcom` 并采用[默认配置](/docs/getting-started/first-time-configuration)的 MikroTik 路由器配置为中继器，用于连接一台 MikroTik `wifi-qcom` 主路由器。

![Main router with SSIDs router.ssid.2 and router.ssid.5, and a repeater that connects to router.ssid.2 on wifi2 and re-broadcasts router.ssid.5 on wifi1 and router.ssid.2 on a virtual interface](/img/bc62e140b589d78a.webp)

## 开始之前 {#before-you-begin}

- 主路由器在 2.4 GHz 上广播 `router.ssid.2`，在 5 GHz 上广播 `router.ssid.5`，并通过其 DHCP Server 分配地址。
- 中继器采用默认配置：除 `ether1` 和 Wi-Fi 接口外的端口均位于网桥 `bridge` 中，该网桥具有地址 `192.168.88.1/24` 和 DHCP Server。
- 将计算机连接到中继器的 LAN 端口，并在 [WinBox](/docs/management-tools/winbox) 的 **Neighbors** 选项卡中通过其 MAC 地址登录。最后一步会从中继器中移除地址 `192.168.88.1`，而 MAC 连接在地址更改后仍可正常工作。

### 上行链路选择哪个频段 {#which-band-for-the-uplink}

双频设备有两个射频：在大多数型号上，`wifi1` 用于 5 GHz，`wifi2` 用于 2.4 GHz（使用 `/interface/wifi/radio/print` 可查看你的设备）。一个射频用作连接主路由器的 station，另一个射频广播中继器自身的网络。

2.4 GHz 上行链路可让中继器离主路由器更远，但吞吐量较低。5 GHz 上行链路在较短距离内提供更高吞吐量。本指南使用 2.4 GHz（`wifi2`）作为上行链路，使用 5 GHz（`wifi1`）提供中继器自身的网络。

### 选择哪种 station 模式 {#which-station-mode}

- 在使用 `wifi-qcom` 的 MikroTik 设备之间，使用 `station-bridge`。此时，主路由器和中继器会以中继器后方所有设备各自的 MAC 地址转发这些设备的帧。
- 对于其他厂商的主路由器，或使用旧版 `wireless` 软件包的 MikroTik 设备，使用 `station-pseudobridge`。它会将中继器后方设备的 MAC 地址转换为 station 自身的 MAC 地址，类似于 IP 地址的 NAT，因此主路由器会将它们全部视为一个 MAC 地址。这可能导致网络出现问题；仅在无法使用 `station-bridge` 时使用。使用 `station-pseudobridge` 连接旧版 MikroTik 设备时，请在旧版设备的网桥上关闭 RSTP（`/interface/bridge/set [find] protocol-mode=none`）。否则，RSTP 可能阻断 DHCP Client 以及经过网桥端口的流量。

有关旧版 `wireless` 软件包的 station 模式，请参阅 [无线 station 模式](/docs/wireless/user-guides/wireless-station-modes)。

## 设置 Wi-Fi {#set-up-the-wi-fi}

```ros
/interface/wifi
set [ find default-name=wifi2 ] configuration.mode=station-bridge \
    configuration.country=Latvia configuration.ssid=router.ssid.2 \
    security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="passphrase of the main router" disabled=no
set [ find default-name=wifi1 ] configuration.mode=ap \
    configuration.country=Latvia configuration.ssid=router.ssid.5 \
    security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="passphrase of the main router" disabled=no
```

- `wifi2` 以 `station-bridge` 连接到主路由器的 2.4 GHz 网络。其 SSID、认证类型和密码与主路由器相同。如果主路由器在两个频段上使用同一名称，请使用该名称：`wifi2` 是 2.4 GHz 射频，因此会连接到 2.4 GHz 一侧。主路由器无需为 `station-bridge` 客户端进行任何设置。
- `wifi1` 广播 5 GHz 网络。使用主路由器的名称、安全设置和密码，客户端可以在两者之间移动；使用不同的名称有助于在测试时区分两者。
- `configuration.country` 是所在国家/地区。它用于选择允许的信道和发射功率。

默认配置已将两个 Wi-Fi 接口加入网桥。

### 也在上行射频上广播 {#broadcast-on-the-uplink-radio-too}

`wifi2` 现在是 station，因此中继器只在 5 GHz 上广播。要同时为 2.4 GHz 客户端提供服务，请在 station 接口上添加虚拟接口：

```ros
/interface/wifi
add name=wifi3 master-interface=wifi2 configuration.mode=ap \
    configuration.ssid=router.ssid.2 \
    security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="passphrase of the main router" \
    datapath.bridge=bridge disabled=no
```

The virtual interface uses the channel of the station interface, which follows the main router, and cannot have its own channel. `datapath.bridge=bridge` adds it to the bridge.

## Take the address from the main router

The repeater gets its own address from the main router, and stops giving out addresses itself:

```ros
/ip/dhcp-client
add interface=bridge
/ip/dhcp-server
disable [find interface=bridge]
/ip/address
remove [find address="192.168.88.1/24"]
```

The default configuration's address `192.168.88.1` is removed, because the main router often uses the same address and network. The repeater is now reachable at the address the DHCP client shows, and through its MAC address.

## Check that it works

The station is connected to the main router:

```ros
/interface/wifi/registration-table/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL, 
         AUTH-TYPE
#   INTER  SSID           MAC-ADDRESS        UPTIME  LAS  SIGNAL  AUTH-TYPE
0 A wifi2  router.ssid.2  02:00:00:00:01:01  15s     0ms  -24     wpa3-psk 
```

The repeater has an address from the main router, which it got through the Wi-Fi uplink:

```ros
/ip/dhcp-client/print where interface=bridge
```

```text
Columns: NAME, INTERFACE, USE-PEER-DNS, ADD-DEFAULT-ROUTE, STATUS, ADDRESS
# NAME     INTERFACE  USE-PEER-DNS  ADD  STATUS  ADDRESS         
3 client4  bridge     yes           yes  bound   192.168.88.96/24
```

Clients of the repeater appear in its registration table on `wifi1` and `wifi3`, and get their addresses from the main router's DHCP server.

See the [/interface/wifi CLI reference](/docs/wireless/wifi/docs/cli-reference/interface/wifi) for all parameters.
