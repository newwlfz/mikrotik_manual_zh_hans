---
title: "VLANs on Wireless"
description: 'This page explains how to configure VLANs on MikroTik RouterOS wireless interfaces, enabling Layer2 segmentation between different Virtual APs and networks. It includes setup examples for isolating Guest and Work APs using VLAN interfaces, bridge configurations with VLAN filtering, and security profile setups.'
tags:
  - 'vlan'
  - 'bridge-vlan-filtering'
  - 'wireless'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/vlans-on-wireless
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T05:12:13.248Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

VLAN 可将设备隔离到不同的 Layer2 网段中，同时仍使用相同的 Layer1 介质。在需要分隔不同类型的设备或用户的部署中，这非常有用。该功能对无线部署同样非常有用，因为可以通过防火墙隔离不同的 Virtual AP，并限制对特定服务或网络的访问。以下示例展示了同一设备上的两个接入点被隔离到不同 VLAN 的部署。当您同时拥有 **Guest AP** 和 **Work AP** 时，这种场景非常常见。

## 示例 {#example}

![](/img/24db0ec92d966c8b.webp)

[网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering) 在网桥内提供 VLAN 感知的二层转发和 VLAN 标签修改。

### R1

- 在 ethernet 接口上添加必要的 VLAN 接口，使其成为 VLAN trunk 端口。在 VLAN 接口上添加 IP 地址：

```ros
/interface/vlan
add interface=ether1 name=vlan111 vlan-id=111
add interface=ether1 name=vlan222 vlan-id=222

/ip/address
add address=192.168.1.1/24 interface=vlan111
add address=192.168.2.1/24 interface=vlan222
```

### R2

- 在 wlan1 接口下添加 VirtualAP，并为 wlan1 和 wlan2 创建无线 security-profiles：

```ros
/interface/wireless/security-profiles
add name=vlan111 authentication-types=wpa-psk,wpa2-psk mode=dynamic-keys wpa-pre-shared-key=secret111 wpa2-pre-shared-key=secret111
add name=vlan222 authentication-types=wpa-psk,wpa2-psk mode=dynamic-keys wpa-pre-shared-key=secret222 wpa2-pre-shared-key=secret222
/interface/wireless
set [ find default-name=wlan1 ] disabled=no mode=ap-bridge security-profile=vlan111 ssid=vlan111 vlan-id=111 vlan-mode=use-tag
add disabled=no master-interface=wlan1 name=wlan2 security-profile=vlan222 ssid=vlan222 vlan-id=222 vlan-mode=use-tag
```

:::info
务必将 wlan1,wlan2 的 vlan-mode 设置为“use-tag”。
:::

- Create a bridge with *vlan-filtering=yes*;
- Add necessary bridge ports;
- Add *tagged* interfaces under the *interface bridge vlan* section with correct *vlan-ids*:

```ros
/interface/bridge
add fast-forward=no name=bridge1 vlan-filtering=yes

/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=wlan1
add bridge=bridge1 interface=wlan2
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2,wlan1 vlan-ids=111
add bridge=bridge1 tagged=ether2,wlan2 vlan-ids=222
```

:::warning
Some devices have a built-in switch chip that can switch packets between Ethernet ports with wire-speed performance. Bridge VLAN filtering disables [hardware offloading](/docs/bridging-and-switching#bridge-hardware-offloading) for certain devices, which will prevent packets from being switched. This does not affect Wireless interfaces as traffic through them cannot be offloaded to the switch chip either way.
:::

:::tip
VLAN filtering is not required in this setup, but is highly recommended due to security reasons. Without VLAN filtering it is possible to forward unknown VLAN IDs in certain scenarios. Disabling VLAN filtering does have performance benefits.
:::

### R3

- Add an IP address on the wlan1 interface;
- Create a wireless security-profile compatible with R2 wlan1:

```ros
/ip/address
add address=192.168.1.3/24 interface=wlan1

/interface/wireless
set [ find default-name=wlan1 ] disabled=no mode=station security-profile=vlan111 ssid=vlan111
```

### R4

- Add an IP address on wlan1 interface;
- Create a wireless security-profile compatible with R2 wlan2:

```ros
/ip/address
add address=192.168.2.4/24 interface=wlan1

/interface/wireless
set [ find default-name=wlan1 ] disabled=no mode=station security-profile=vlan222 ssid=vlan222
```
