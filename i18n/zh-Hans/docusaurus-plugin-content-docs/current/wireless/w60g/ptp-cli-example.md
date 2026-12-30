---
sidebar_key: "wireless/w60g/ptp-cli-example"
sidebar_position: 4
title: "PtP CLI 示例"
description: "本页提供一个分步 CLI 示例，用于在两台 MikroTik W60G 设备之间配置透明无线网桥，包括通过 MAC-Telnet 连接、使用接口成员设置网桥，以及在网桥模式下建立无线连接。"
tags:
  - 'bridging'
  - 'wireless'
  - 'ptp'
source: https://manual.mikrotik.com/docs/wireless/w60g/ptp-cli-example
captured_at: '2026-12-30T10:17:38.650Z'
translated_at: "2026-12-30T10:42:25.696Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
sidebar_label: "PtP CLI 示例"
---

本示例通过透明的 60 GHz 网桥连接两个 Ethernet 网络。将 SSID 和密码替换为你自己的值，并将 `region` 设置为使用这些设备的地区。

## 连接到设备 {#connect-to-the-device}

该示例从空配置开始。要删除当前配置，请使用以下命令：

```ros
/system/reset-configuration no-defaults=yes
```

:::warning
该命令会清除设备配置。如需保留，请先进行[备份](../../getting-started/configuration-management/backup.md)。
:::

执行此重置后，设备没有 IP 地址。请使用 WinBox 通过其 MAC 地址连接，或在同一网络中的另一台 RouterOS 设备上使用 MAC Telnet 连接：

1. 查找设备的 MAC 地址：

   ```ros
   /ip/neighbor/print
   ```

2. 连接到此地址并登录：

   ```ros
   /tool/mac-telnet C4:AD:34:84:EE:5D
   ```

默认用户名为 `admin`。如果设备标签上有密码，请使用该密码。否则，密码为空。要确认已连接到正确的设备，请比较 `/system/routerboard/print` 输出中的型号和序列号。

## 配置网桥设备 {#configure-the-bridge-device}

处于 `bridge` 模式的设备是链路的接入点。`put-stations-in-bridge` 会将已连接站点的接口添加到网桥：

```ros
/interface/bridge/add name=bridge
/ip/address/add address=192.168.99.1/24 interface=bridge
/interface/w60g/set wlan60-1 mode=bridge region=eu \
    ssid=MySSID password=choosepassword \
    put-stations-in-bridge=bridge disabled=no
/interface/bridge/port/add bridge=bridge interface=ether1
```

## 配置站点设备 {#configure-the-station-device}

使用相同的 SSID 和密码。在站点上，将 `wlan60-1` 接口添加到网桥：

```ros
/interface/bridge/add name=bridge
/interface/bridge/port/add bridge=bridge interface=wlan60-1
/ip/address/add address=192.168.99.2/24 interface=bridge
/interface/w60g/set wlan60-1 mode=station-bridge region=eu \
    ssid=MySSID password=choosepassword disabled=no
/interface/bridge/port/add bridge=bridge interface=ether1
```

每个块的最后一条命令都会将 `ether1` 桥接。此时会话可能会断开。如果发生这种情况，请重新连接设备。

:::warning
无线链路处于启用状态时，不要将设备的以太网端口置于同一网络中。以太网与无线链路会形成环路，Ping 可能经网线通过，而不是走无线链路。
:::

## 检查链路 {#check-the-link}

在网桥设备上，当 station 已连接时，station 接口带有 `R` 标志：

```ros
[admin@MikroTik] > /interface/w60g/station/print detail
Flags: R - RUNNING
0  R name="wlan60-station-1" parent=wlan60-1 remote-address=04:CE:14:F7:89:04
     mtu=1500 mac-address=04:CE:14:F7:88:F7 arp=enabled arp-timeout=auto
     put-in-bridge=parent
```

在 station 上 ping 网桥设备，以检查流量是否通过该链路：

```ros
/ping 192.168.99.1 count=3
```

在所有设备上设置管理员密码。

如果链路无法正常工作，请参阅 W60G 页面的[故障排除部分](/docs/wireless/w60g/docs/wireless/w60g#troubleshoot)。
