---
sidebar_key: "wireless/w60g/fail-over-ptmp-cli-example"
sidebar_position: 2
title: "PtMP CLI 故障切换示例"
description: "本页提供分步 CLI 指南，介绍如何使用 MikroTik RouterOS 在 60GHz 和 5GHz 无线链路之间配置自动故障转移，包括网桥设置、接口绑定以及 W60G 设备连接说明。"
tags:
  - 'bridging'
  - 'bonding'
source: https://manual.mikrotik.com/docs/wireless/w60g/fail-over-ptmp-cli-example
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "PtMP CLI 故障切换示例"
---

在本示例中，一个接入点通过 60 GHz 连接两个站点，每个站点都有一条 5 GHz 链路作为备份。最多可以将 8 个站点连接到一个接入点。

请将 SSID 和密码替换为你自己的值，并将 `region` 设置为你使用这些设备所在的区域。接入点需要 4 级[许可证](../../getting-started/routeros-licensing/x86.md#routeros-license-key-levels)。

## 连接到设备 {#connect-to-the-device}

本示例从空配置开始。要删除当前配置，请使用以下命令：

```ros
/system/reset-configuration no-defaults=yes
```

:::warning
此命令会清除设备配置。如有需要，请先[备份](../../getting-started/configuration-management/backup.md)。
:::

执行此重置后，设备没有 IP 地址。请使用 WinBox 通过其 MAC 地址连接到设备，或在同一网络中的另一台 RouterOS 设备上使用 MAC Telnet：

1. 查找设备的 MAC 地址：

   ```ros
   /ip/neighbor/print
   ```

2. 连接到该地址并登录：

   ```ros
   /tool/mac-telnet C4:AD:34:84:EE:5D
   ```

默认用户名为 `admin`。如果设备标签上标有密码，请使用该密码。否则，密码为空。要确认已连接到正确的设备，请比较 `/system/routerboard/print` 输出中的型号和序列号。

## 配置 60 GHz 网络 {#configure-the-60-ghz-network}

在接入点上：

```ros
/interface/bridge/add name=bridge priority=0x1000
/interface/w60g/set wlan60-1 mode=ap-bridge region=eu \
    ssid=MySSID password=choosepassword \
    isolate-stations=no disabled=no
```

较低的 `priority` 值会使接入点成为 Rapid Spanning Tree Protocol (RSTP) 的根桥。如果某个站点成为根桥，则当 60 GHz 链路发生故障时，其他站点可能会中断流量数秒。

`isolate-stations=no` 允许站点之间传输流量。

在每个站点上：

```ros
/interface/bridge/add name=bridge
/interface/w60g/set wlan60-1 mode=station-bridge region=eu \
    ssid=MySSID password=choosepassword disabled=no
```

## 配置 5 GHz 网络 {#configure-the-5-ghz-network}

在接入点上：

```ros
/interface/wireless/security-profiles/set [find default=yes] \
    mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=choosepassword
/interface/wireless/set wlan1 mode=ap-bridge ssid=MikroTik1 \
    band=5ghz-a/n/ac channel-width=20/40/80mhz-Ceee \
    frequency=auto installation=outdoor country=latvia \
    disabled=no
```

在每个站点上：

```ros
/interface/wireless/security-profiles/set [find default=yes] \
    mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=choosepassword
/interface/wireless/set wlan1 mode=station-bridge ssid=MikroTik1 \
    band=5ghz-a/n/ac channel-width=20/40/80mhz-Ceee \
    frequency=auto installation=outdoor country=latvia \
    disabled=no
```

将 `country` 设置为设备使用所在的国家。

:::note
室外 5 GHz 信道可能需要雷达检测。检测期间，接入点上的 `/interface/wireless/monitor wlan1` 会显示状态 `radar-detecting`，此时备份链路不可用。请等待状态变为 `running-ap`。
:::

## 在接入点上配置网桥 {#configure-the-bridge-on-the-access-point}

接入点的网桥端口使用各 station 的接口名称。请在 station 连接后检查名称：

```ros
/interface/w60g/station/print
```

新配置中的第一个站点会获得名称 `wlan60-station-1`。如果之前已连接其他站点，编号可能会更大。

将以太网接口、5 GHz 接口和所有站点接口添加到网桥：

```ros
/interface/bridge/port/add bridge=bridge interface=wlan1
/interface/bridge/port/add bridge=bridge interface=wlan60-station-1
/interface/bridge/port/add bridge=bridge interface=wlan60-station-2
/interface/bridge/port/add bridge=bridge interface=ether1
```

## 在站点上配置 bonding {#configure-bonding-on-the-stations}

在每个站点上，将 `wlan60-1` 和 `wlan1` 添加到一个 bonding 接口，并将其与以太网接口桥接：

```ros
/interface/bonding/add name=bond1 mode=active-backup \
    primary=wlan60-1 slaves=wlan60-1,wlan1
/interface/bridge/port/add bridge=bridge interface=bond1
/interface/bridge/port/add bridge=bridge interface=ether1
```

备用接口也可以是以太网接口。

每个块的最后一条命令会将 `ether1` 加入网桥。此时会话可能会断开。若发生这种情况，请重新连接设备。

:::warning
无线链路处于连接状态时，请勿让各设备的以太网端口保持在同一个网络中。以太网网络与无线链路会形成环路，ping 可能经由网线而不是无线链路通过。
:::

## 检查故障切换 {#check-the-failover}

在 station 上，`active-ports` 显示承载流量的接口。当 60 GHz 链路丢失时，输出如下：

```ros
[admin@MikroTik] > /interface/bonding/monitor bond1 once
            mode: active-backup
    active-ports: wlan1        
  inactive-ports: wlan60-1     
```

当 60 GHz 链路恢复后，station 会再次使用它。接入点的网桥开始在 60 GHz 端口上转发时，流量可能中断约 10 秒。

在所有设备上设置管理员密码。

如果链路无法正常工作，请参阅 W60G 页面的[故障排查部分](/docs/wireless/w60g/docs/wireless/w60g#troubleshoot)。
