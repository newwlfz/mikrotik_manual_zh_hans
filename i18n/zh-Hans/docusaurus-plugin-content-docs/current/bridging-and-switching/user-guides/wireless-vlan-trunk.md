---
sidebar_key: "bridging-and-switching/user-guides/wireless-vlan-trunk"
sidebar_position: 9
title: "无线 VLAN Trunk"
description: "本页介绍如何在 MikroTik RouterOS 上使用网桥 VLAN 过滤配置无线 VLAN 中继，从而在无线 PtP 链路上选择性转发特定 VLAN，同时阻断其他 VLAN。内容涵盖网桥设置、VLAN 表配置、接口访问控制以及硬件卸载的 VLAN 处理。"
tags:
  - 'bridge-vlan-filtering'
  - 'vlan'
  - 'wireless'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/wireless-vlan-trunk
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "无线 VLAN Trunk"
---

一项常见任务是仅通过无线点对点（PtP）链路转发特定的一组 VLAN。请使用网桥 VLAN 过滤来实现，而不要使用桥接 VLAN 接口等其他方法。

在本示例中，该链路转发两个 VLAN，并丢弃所有其他 VLAN ID。VLAN 10 承载 Internet 流量，VLAN 99 承载管理流量。R1 和 R2 是路由器，AP 是接入点，ST 是站点：

![Wireless VLAN trunk topology: R1 connects to AP, AP has a wireless link to ST, ST connects to R2; VLAN 10 and VLAN 99 behind each router](/img/663b80723f6ff040.webp)

## 配置 {#configuration}

示例使用 `wifi1` 作为无线接口，与安装 WiFi 软件包的设备一致。请使用该链路所在频段的接口名称（部分设备上 5 GHz 接口为 `wifi2`），或在安装旧版 wireless 软件包的设备上使用 `wlan1`。

### 创建网桥 {#create-the-bridge}

在 **AP** 和 **ST** 上创建网桥，并将 `ether1` 和无线接口添加到网桥中：

```ros
/interface/bridge
add name=bridge protocol-mode=none
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=wifi1
```

:::info
如需 RSTP 可以启用，但 PtP 链路通常不需要，因为仅该链路本身无法形成环路。
:::

该链路仅承载带标签的流量，因此将端口设置为仅接受带标签的帧并启用入口过滤。随后网桥会在这些端口上丢弃不带标签的流量。请在 **AP** 和 **ST** 上执行以下操作：

```ros
/interface/bridge/port
set [find where interface=ether1 or interface=wifi1] \
    frame-types=admit-only-vlan-tagged ingress-filtering=yes
```

### 设置网桥 VLAN 表 {#set-up-the-bridge-vlan-table}

VLAN 99 承载管理流量，因此网桥接口必须是该 VLAN 的成员。否则，网桥会丢弃管理流量，导致无法访问设备。VLAN 10 仅转发到另一端，不需要网桥接口。向 **AP** 和 **ST** 上的网桥 VLAN 表添加以下条目：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,wifi1 vlan-ids=10
add bridge=bridge tagged=ether1,wifi1,bridge vlan-ids=99
```

不在表中的 VLAN 无法通过链路。

:::info 接口访问控制
可以按接口限制对设备的管理访问。要阻止来自某个接口（例如 `wifi1`）的访问，请从 VLAN 99 条目中移除该接口。
:::

:::warning 处理无线和硬件卸载 VLAN
对于启用硬件卸载 VLAN 过滤并带有无线接口的设备（例如 RB4011 和 LtAP），请谨慎操作。如果未明确允许该 VLAN 的 CPU 访问，从硬件卸载端口流向无线接口的数据包可能会被丢弃。

要允许特定 VLAN 的 CPU 访问：

* **将网桥接口添加**为该 VLAN 的成员（参见 VLAN 99 条目）。
* **或者，在受影响的网桥端口上禁用硬件卸载**。
:::

### 添加管理 VLAN 接口 {#add-the-management-vlan-interfaces}

所有设备（**R1**、**R2**、**AP** 和 **ST**）都需要一个 VLAN 接口，才能在 VLAN 99 中被访问到。在 **AP** 和 **ST** 上，在网桥接口上创建 VLAN 接口，并为其分配 IP 地址：

```ros
/interface/vlan
add interface=bridge name=MGMT vlan-id=99
/ip/address
add address=192.168.99.X/24 interface=MGMT
```

在 **R1** 和 **R2** 上，根据实际部署，在连接到 AP 或 ST 的接口上按相同方式创建：

```ros
/interface/vlan
add interface=ether1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.X/24 interface=MGMT
```

:::info
要转发更多 VLAN，请将其 ID 添加到网桥 VLAN 表中。`vlan-ids` 接受多个以逗号分隔的 VLAN ID，以及 VLAN 范围。
:::

### 设置无线链路（WiFi 软件包） {#set-up-the-wireless-link-wifi-package}

在 **AP** 上（`channel.band=5ghz-ac` 用于 802.11ac 射频；802.11ax 射频使用 `5ghz-ax`）：

```ros
/interface/wifi
set wifi1 configuration.mode=ap configuration.ssid=ptp_test \
    channel.band=5ghz-ac channel.frequency=5180 \
    channel.width=20/40/80mhz \
    security.authentication-types=wpa2-psk \
    security.passphrase=use_a_long_password_here disabled=no
```

在 **ST** 上，使用 `station-bridge` 模式，以便无线接口能够作为网桥端口：

```ros
/interface/wifi
set wifi1 configuration.mode=station-bridge \
    configuration.ssid=ptp_test channel.frequency=5180 \
    security.authentication-types=wpa2-psk \
    security.passphrase=use_a_long_password_here disabled=no
```

处于 `station-bridge` 模式的 WiFi 接口无法与运行旧版 wireless 软件包的 AP 配合工作。有关 WiFi 设置，请参阅 [WiFi](../../wireless/wifi.md)。

### 设置无线链路（wireless 软件包） {#set-up-the-wireless-link-wireless-package}

在 **AP** 上：

```ros
/interface/wireless/security-profiles
add authentication-types=wpa2-psk mode=dynamic-keys name=wlan_sec \
    wpa2-pre-shared-key=use_a_long_password_here
/interface/wireless
set wlan1 band=5ghz-a/n/ac channel-width=20/40/80mhz-Ceee disabled=no \
    mode=bridge scan-list=5180 security-profile=wlan_sec ssid=ptp_test
```

在 **ST** 上：

```ros
/interface/wireless/security-profiles
add authentication-types=wpa2-psk mode=dynamic-keys name=wlan_sec \
    wpa2-pre-shared-key=use_a_long_password_here
/interface/wireless
set wlan1 band=5ghz-a/n/ac channel-width=20/40/80mhz-Ceee disabled=no \
    mode=station-bridge scan-list=5180 security-profile=wlan_sec \
    ssid=ptp_test
```

:::info
每种设置类型有不同的要求。PtP 链路通常使用 NV2 无线协议。有关 NV2 的更多信息，请参阅 [NV2](../../wireless/abgn/nv2.md) 页面。
:::

### Enable VLAN filtering

链路处于 up 状态后，在 **AP** 和 **ST** 上启用网桥 VLAN 过滤：

```ros
/interface/bridge
set bridge vlan-filtering=yes
```

:::danger
启用 VLAN 过滤前，请仔细检查网桥 VLAN 表。网桥 VLAN 表配置错误可能导致设备无法访问，此时可能需要重置配置。
:::

## 检查链路 {#check-the-link}

在 **AP** 上检查站点是否已连接。使用 WiFi 软件包时，该站点会带有 `A`（authorized）标志显示在列表中：

```ros
/interface/wifi/registration-table/print
```

然后从 **AP** 向 **ST** 的管理地址执行 Ping。应答会通过无线链路经 VLAN 99 返回：

```ros
/ping 192.168.99.X count=3
```

如果 Ping 失败，请检查两端 VLAN 99 条目中的无线接口是否已标记为 tagged。在 VLAN 表输出中，`current-tagged` 只列出正在运行的成员端口：

```ros
/interface/bridge/vlan/print
```

有关所有属性，请参阅 CLI 参考：[网桥 VLAN 表](../vlan.md)、[网桥端口](../../cli-reference/interface/bridge/port.md)和 [WiFi 接口](../../cli-reference/interface/wifi.md)。
