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
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T15:14:54.193Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "无线 VLAN Trunk"
---

通过无线点对点（PtP）链路仅转发特定的一组 VLAN 是一项非常常见的任务。这可以通过网桥 VLAN 过滤来实现，并且应使用该方法，而不是任何其他方法（包括通过网桥桥接 VLAN 接口）。假设我们需要通过无线链路转发 2 个不同的 VLAN，并且应丢弃所有其他 VLAN ID。VLAN 10 将用于互联网流量，而 VLAN 99 将用于管理流量。网络拓扑如下：

![Wireless VLAN Trunk](/img/663b80723f6ff040.webp)

## 配置 {#configuration}

首先在 **AP** 和 **ST** 上创建新网桥，并将 **ether1** 和 **wlan1** 端口添加到该网桥：

```ros
/interface/bridge
add name=bridge protocol-mode=none
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=wlan1
```

:::info
如有需要，可以启用 RSTP，但 PtP 链路通常不需要 RSTP，因为不应存在发生环路的可能。
:::

出于安全考虑，因为只预期会有带标签流量，应启用 ingress-filtering。然后可将网桥配置为过滤掉所有未带标签流量。在 **AP** 和 **ST** 上执行以下操作：

```ros
/interface/bridge/port
set [find where interface=ether1 or interface=wlan1] frame-types=admit-only-vlan-tagged ingress-filtering=yes
```

设置网桥 VLAN 表。由于 VLAN99 将用于管理流量，因此需要允许该 VLAN ID 访问网桥接口；否则，一旦尝试访问设备，流量就会被丢弃。VLAN10 无需访问网桥，因为它仅用于转发至另一端。为此，请在 **AP** 和 **ST** 的网桥 VLAN 表中添加以下条目：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,wlan1 vlan-ids=10
add bridge=bridge tagged=ether1,wlan1,bridge vlan-ids=99
```

:::info 接口访问控制
可以按接口限制对设备的管理访问。如果要阻止从特定接口（例如 `wlan1`）访问，只需从相应的网桥 VLAN 条目中移除该接口。
:::

:::warning 处理无线与硬件卸载 VLAN
对于支持硬件卸载 VLAN 过滤和无线功能的设备（例如 RB4011、LtAP），请谨慎操作。如果未明确允许该 VLAN 的 CPU 访问，则从硬件卸载端口流向无线接口的数据包可能会被丢弃。

要允许特定 VLAN 的 CPU 访问：

* **添加网桥接口**作为该 VLAN 的成员（参见 VLAN99 示例）。
* **或者，禁用硬件卸载**（在受影响的网桥端口上）。
:::

所有设备（**R1**、**R2**、**AP** 和 **ST**）都需要创建 VLAN 接口，才能通过特定 VLAN ID 访问设备。对于 **AP** 和 **ST**，在网桥接口之上创建 VLAN 接口，并为其分配 IP 地址：

```ros
/interface/vlan
add interface=bridge name=MGMT vlan-id=99
/ip/address
add address=192.168.99.X/24 interface=MGMT
```

对于 **R1** 和 **R2**，执行相同操作，但需要在其上创建 VLAN 接口的接口可能会因你的设置而变化：

```ros
/interface/vlan
add interface=ether1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.X/24 interface=MGMT
```

:::info
要允许更多 VLAN 被转发，只需在网桥 VLAN 表中指定更多 VLAN ID；可以指定多个 VLAN，以逗号分隔，甚至可以使用 VLAN 范围。
:::

### 在 **AP** 上设置无线链路 {#setup-the-wireless-link-on-ap}

```ros
/interface/wireless/security-profiles
add authentication-types=wpa2-psk mode=dynamic-keys name=wlan_sec wpa2-pre-shared-key=use_a_long_password_here
/interface/wireless
set wlan1 band=5ghz-a/n/ac channel-width=20/40/80mhz-Ceee disabled=no mode=bridge scan-list=5180 security-profile=wlan_sec ssid=ptp_test
```

### 在 **ST** 上设置无线链路 {#setup-the-wireless-link-on-st}

```ros
/interface/wireless/security-profiles
add authentication-types=wpa2-psk mode=dynamic-keys name=wlan_sec wpa2-pre-shared-key=use_a_long_password_here
/interface/wireless
set wlan1 band=5ghz-a/n/ac channel-width=20/40/80mhz-Ceee disabled=no mode=station-bridge scan-list=5180 security-profile=wlan_sec ssid=ptp_test
```

:::info
每种设置类型都有不同的要求。对于 PtP 链路，通常使用 NV2 无线协议。有关 NV2 的更多信息，请参阅 [NV2 手册](/docs/wireless/abgn/nv2) 页面。
:::

链路建立后，可以在 **AP** 和 **ST** 上启用网桥 VLAN 过滤：

```ros
/interface/bridge
set bridge vlan-filtering=yes
```

:::danger
启用 VLAN 过滤前，请仔细检查网桥 VLAN 表。网桥 VLAN 表配置错误可能导致设备无法访问，此时可能需要重置配置。
:::
