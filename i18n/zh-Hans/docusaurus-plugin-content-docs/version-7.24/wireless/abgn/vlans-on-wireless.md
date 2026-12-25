---
title: "无线网络上的 VLAN"
description: "本页说明如何在 MikroTik RouterOS 无线接口上配置 VLAN，从而在不同的 Virtual AP 与网络之间实现二层隔离。其中包含使用 VLAN 接口隔离 Guest AP 和 Work AP 的配置示例、带 VLAN filtering 的网桥配置，以及 security profile 的设置。"
tags:
  - 'vlan'
  - 'bridge-vlan-filtering'
  - 'wireless'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/vlans-on-wireless
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "无线网络上的 VLAN"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

## 摘要 {#summary}

VLAN 可将设备隔离到不同的 Layer2 网段中，同时仍使用相同的 Layer1 介质。在需要分隔不同类型的设备或用户的部署中，这非常有用。该功能对无线部署同样非常有用，因为可以通过防火墙隔离不同的 Virtual AP，并限制对特定服务或网络的访问。以下示例展示了同一设备上的两个接入点被隔离到不同 VLAN 的部署。当您同时拥有 **Guest AP** 和 **Work AP** 时，这种场景非常常见。

## 示例 {#example}

![](/img/24db0ec92d966c8b.webp)

[网桥 VLAN 过滤](../../bridging-and-switching.md#bridge-vlan-filtering) 在网桥内提供 VLAN 感知的二层转发和 VLAN 标签修改。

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

- 创建启用 *vlan-filtering=yes* 的网桥；
- 添加必要的网桥端口；
- 在 *interface bridge vlan* 下添加 *tagged* 接口，并配置正确的 *vlan-ids*：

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
部分设备内置交换芯片，可在以太网端口之间以线速转发数据包。网桥 VLAN 过滤会禁用某些设备的[硬件卸载](../../bridging-and-switching.md#bridge-hardware-offloading)，从而导致数据包无法被交换。这不影响无线接口，因为无论是否启用过滤，经过无线接口的流量都无法卸载到交换芯片。
:::

:::tip
此设置中不需要 VLAN 过滤，但出于安全考虑，强烈建议启用。如果不启用 VLAN 过滤，在某些场景下转发未知 VLAN ID 是可能的。禁用 VLAN 过滤确实有性能优势。
:::

### R3

- 在 wlan1 接口上添加 IP 地址；
- 创建与 R2 wlan1 兼容的无线安全配置文件：

```ros
/ip/address
add address=192.168.1.3/24 interface=wlan1

/interface/wireless
set [ find default-name=wlan1 ] disabled=no mode=station security-profile=vlan111 ssid=vlan111
```

### R4

- 在 wlan1 接口上添加 IP 地址；
- 创建与 R2 wlan2 兼容的 wireless security-profile：

```ros
/ip/address
add address=192.168.2.4/24 interface=wlan1

/interface/wireless
set [ find default-name=wlan1 ] disabled=no mode=station security-profile=vlan222 ssid=vlan222
```
