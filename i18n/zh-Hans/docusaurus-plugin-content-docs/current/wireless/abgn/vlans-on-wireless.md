---
sidebar_key: "wireless/abgn/vlans-on-wireless"
sidebar_position: 6
title: "无线网络中的 VLAN"
description: "将 wireless 软件包中的两个无线接入点划分到各自独立的 VLAN：带 VLAN 接口的路由器、带虚拟 AP、网桥 VLAN 过滤和 vlan-mode=use-tag 的接入点、两个站点，并检查每个站点是否只能访问其自身的网络。"
tags:
  - 'vlan'
  - 'bridge-vlan-filtering'
  - 'wireless'
source: https://manual.mikrotik.com/docs/wireless/abgn/vlans-on-wireless
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:11:40.428Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "无线网络中的 VLAN"
---

**软件包：** `wireless`

VLAN 在同一物理介质上将设备隔离到独立的二层网段。在接入点上，每个虚拟 AP 可以拥有自己的 VLAN，随后路由器上的防火墙可限制各 VLAN 可访问的服务和网络。常见场景是在一个接入点上同时部署访客网络和工作网络。

## 示例 {#example}

在此示例中，R2 是接入点，具有两个 SSID：`vlan111` 和 `vlan222`，各自位于独立的 VLAN 中。R1 路由这两个 VLAN。R3 连接到 `vlan111`，R4 连接到 `vlan222`。

![R1 ether1 carries VLAN 111 and VLAN 222 to R2 ether2, and R2 sends VLAN 111 untagged on wlan1 to R3 and VLAN 222 untagged on wlan2 to R4](/img/24db0ec92d966c8b.webp)

R2 使用[网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering)，该功能按 VLAN 转发帧，并在网桥中添加和移除 VLAN 标签。

### R1

在以太网接口上添加 VLAN 接口，使其成为 VLAN trunk 端口，并在这些接口上添加 IP 地址：

```ros
/interface/vlan
add interface=ether1 name=vlan111 vlan-id=111
add interface=ether1 name=vlan222 vlan-id=222
/ip/address
add address=192.168.1.1/24 interface=vlan111
add address=192.168.2.1/24 interface=vlan222
```

### R2

为每个 SSID 创建安全配置文件，将 `wlan1` 设置为 VLAN 111 的接入点，并为 VLAN 222 添加虚拟 AP `wlan2`。使用 `vlan-mode=use-tag` 时，每个 SSID 的流量会在网桥中打上其接口的 `vlan-id` 标签：

```ros
/interface/wireless/security-profiles
add name=vlan111 mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=secret111
add name=vlan222 mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=secret222
/interface/wireless
set [ find default-name=wlan1 ] disabled=no mode=ap-bridge \
    security-profile=vlan111 ssid=vlan111 vlan-id=111 vlan-mode=use-tag
add disabled=no master-interface=wlan1 name=wlan2 \
    security-profile=vlan222 ssid=vlan222 vlan-id=222 vlan-mode=use-tag
```

一个端口只能属于一个网桥，并且 VLAN 过滤会改变到达路由器的流量。请从保持在 `bridge1` 之外的端口执行此更改，或使用安全模式。创建启用 `vlan-filtering=yes` 的网桥，添加端口，并将每个无线接口连同 trunk 端口 `ether2` 一起作为其 VLAN 的带标签端口添加。无线接口自行给帧添加和移除标签（`vlan-mode=use-tag`），因此在网桥中它是带标签端口，而客户端发送和接收无标签帧：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=wlan1
add bridge=bridge1 interface=wlan2
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2,wlan1 vlan-ids=111
add bridge=bridge1 tagged=ether2,wlan2 vlan-ids=222
```

:::warning
某些设备的交换芯片会以线速在以太网端口之间交换数据包。在部分设备上，网桥 VLAN 过滤会禁用[硬件卸载](/docs/bridging-and-switching#bridge-hardware-offloading)，因此交换芯片不再交换这些数据包。无线接口不受影响，因为其流量从不会卸载到交换芯片。
:::

:::tip
此设置在没有 VLAN 过滤的情况下也可工作，但建议启用 VLAN 过滤以增强安全性：如果不启用，某些情况下带有未知 VLAN ID 的帧可能会被转发。不使用 VLAN 过滤的网桥速度更快。
:::

### R3

创建一个与 R2 上的 `vlan111` 匹配的安全配置文件，将 `wlan1` 连接到该配置文件，并添加 IP 地址：

```ros
/interface/wireless/security-profiles
add name=vlan111 mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=secret111
/interface/wireless
set [ find default-name=wlan1 ] disabled=no mode=station \
    security-profile=vlan111 ssid=vlan111
/ip/address
add address=192.168.1.3/24 interface=wlan1
```

### R4

在 R2 上创建与 `vlan222` 匹配的安全配置文件，将 `wlan1` 连接到该配置文件，并添加 IP 地址：

```ros
/interface/wireless/security-profiles
add name=vlan222 mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=secret222
/interface/wireless
set [ find default-name=wlan1 ] disabled=no mode=station \
    security-profile=vlan222 ssid=vlan222
/ip/address
add address=192.168.2.4/24 interface=wlan1
```

### 检查设置 {#check-the-setup}

在 R3 上，Ping VLAN 111 中 R1 的地址：

```ros
/ping 192.168.1.1 count=3
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.1                                56  64 11ms415us
    1 192.168.1.1                                56  64 3ms79us
    2 192.168.1.1                                56  64 2ms821us
    sent=3 received=3 packet-loss=0% min-rtt=2ms821us avg-rtt=5ms771us
   max-rtt=11ms415us
```

在 R4 上，以相同方式 Ping `192.168.2.1`。如果站点未连接，请在 R2 上检查 `/interface/wireless/registration-table/print` 以及该站点的安全配置文件。

`vlan-mode` 和 `vlan-id` 设置参见 [`/interface/wireless` CLI 参考](/docs/wireless/abgn/docs/cli-reference/interface/wireless)。访问列表规则可将单个客户端放入另一个 VLAN；请参阅 [VLAN 标签覆盖](/docs/wireless/abgn/wireless-interface#vlan-tag-override)。
