---
sidebar_key: "wireless/w60g/fail-over-ptp-cli-example"
sidebar_position: 3
title: "故障转移 PtP CLI 示例"
description: "本页提供一个分步 CLI 示例，演示如何使用 bonding 在 60Ghz 与 5Ghz 无线链路之间配置自动故障转移，包括网桥设置，以及针对 bridge 和 station 两种模式的 W60G 接口配置。"
tags:
  - 'bonding'
  - 'bridging'
  - 'wireless'
source: https://manual.mikrotik.com/docs/wireless/w60g/fail-over-ptp-cli-example
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "故障转移 PtP CLI 示例"
---

在此示例中，两个分别具有 60 GHz 和 5 GHz 接口的设备组成一条点对点链路。流量通过 60 GHz 链路传输。当该链路中断时，active-backup bonding 会将流量切换到 5 GHz 链路；当 60 GHz 链路恢复时，再将其切回。

将 SSID 和密码替换为你自己的值，并将 `region` 设置为设备使用所在区域。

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

## 为现有链路添加故障转移 {#add-failover-to-an-existing-link}

如果设备已经通过 [PtP CLI 示例](./ptp-cli-example.md) 建立了 60 GHz 链路，请不要重置设备。从网桥中移除 60 GHz 接口，然后继续配置 5 GHz 链路。在配置 bonding 之前，该链路不会传输流量，因此不要通过此链路管理设备。

在网桥设备上：

```ros
/interface/w60g/set wlan60-1 put-stations-in-bridge=none
```

在 station 设备上：

```ros
/interface/bridge/port/remove [find interface=wlan60-1]
```

`ether1` 已在网桥中，因此请跳过每个 bonding 配置块中的最后一条命令。

## 配置 60 GHz 链路 {#configure-the-60-ghz-link}

在网桥设备上：

```ros
/interface/bridge/add name=bridge
/interface/w60g/set wlan60-1 mode=bridge region=eu \
    ssid=MySSID password=choosepassword disabled=no
```

在 station 设备上：

```ros
/interface/bridge/add name=bridge
/interface/w60g/set wlan60-1 mode=station-bridge region=eu \
    ssid=MySSID password=choosepassword disabled=no
```

在此配置中，不要设置 `put-stations-in-bridge`。station 接口会成为 bonding 接口的成员，随后 bonding 接口会被添加到网桥中。

## 配置 5 GHz 链路 {#configure-the-5-ghz-link}

在网桥设备上：

```ros
/interface/wireless/security-profiles/set [find default=yes] \
    mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=choosepassword
/interface/wireless/set wlan1 mode=bridge ssid=MikroTik1 \
    band=5ghz-a/n/ac channel-width=20/40/80mhz-Ceee \
    frequency=auto installation=outdoor country=latvia \
    disabled=no
```

在 station 设备上：

```ros
/interface/wireless/security-profiles/set [find default=yes] \
    mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=choosepassword
/interface/wireless/set wlan1 mode=station-bridge ssid=MikroTik1 \
    band=5ghz-a/n/ac channel-width=20/40/80mhz-Ceee \
    frequency=auto installation=outdoor country=latvia \
    disabled=no
```

将 `country` 设置为使用设备所在的国家。

:::note
室外 5 GHz 信道可能需要雷达检测。检测期间，`/interface/wireless/monitor wlan1` 会在接入点上显示状态 `radar-detecting`，且备份链路不可用。请等待状态变为 `running-ap`。
:::

## 配置 bonding {#configure-bonding}

网桥设备的 bonding 接口使用已连接站点的接口。站点连接后，请检查其名称：

```ros
/interface/w60g/station/print
```

新配置中的第一个站点会获得名称 `wlan60-station-1`。如果之前连接过其他站点，编号可能更大。

在网桥设备上，将 station 接口和 `wlan1` 添加到 bonding 接口：

```ros
/interface/bonding/add name=bond1 mode=active-backup \
    primary=wlan60-station-1 slaves=wlan60-station-1,wlan1
/interface/bridge/port/add bridge=bridge interface=bond1
/interface/bridge/port/add bridge=bridge interface=ether1
```

在 station 设备上，改用 `wlan60-1`：

```ros
/interface/bonding/add name=bond1 mode=active-backup \
    primary=wlan60-1 slaves=wlan60-1,wlan1
/interface/bridge/port/add bridge=bridge interface=bond1
/interface/bridge/port/add bridge=bridge interface=ether1
```

备份接口也可以是 Ethernet 接口。

每个块的最后一条命令都会将 `ether1` 桥接。此时会话可能会断开。如果发生这种情况，请重新连接设备。

:::warning
无线链路处于启用状态时，不要将设备的以太网端口置于同一网络中。以太网与无线链路会形成环路，Ping 可能经网线通过，而不是走无线链路。
:::

## 检查故障切换 {#check-the-failover}

`active-ports` 显示承载流量的接口。在 station 设备上：

```ros
[admin@MikroTik] > /interface/bonding/monitor bond1 once
            mode: active-backup
    active-ports: wlan60-1     
  inactive-ports: wlan1        
```

要测试故障切换，请在 station 设备上禁用 60 GHz 接口。随后 station 设备将使用 `wlan1`：

```ros
/interface/w60g/disable wlan60-1
```

```ros
[admin@MikroTik] > /interface/bonding/monitor bond1 once
            mode: active-backup
    active-ports: wlan1        
  inactive-ports: wlan60-1     
```

测试后再次启用接口：

```ros
/interface/w60g/enable wlan60-1
```

在所有设备上设置管理员密码。

如果链路无法正常工作，请参阅 W60G 页面的[故障排除部分](/docs/wireless/w60g/docs/wireless/w60g#troubleshoot)。
