---
title: "CAPsMAN 与 VLAN"
description: "本页介绍如何在 MikroTik RouterOS 中使用 CAPsMAN 配置 VLAN，实现对无线设备的集中管理，并为不同客户端组打上 VLAN 标记。内容涵盖本地转发模式（Local Forwarding Mode）的设置、provisioning 规则、DHCP 配置以及交换机上的 VLAN 过滤。"
tags:
  - 'capsman'
  - 'vlan'
  - 'bridging'
source: https://manual.mikrotik.com/docs/7.25/wireless/abgn/capsman/capsman-with-vlans
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "CAPsMAN 与 VLAN"
translated_at: "2026-12-17T10:51:50.529Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

## 摘要 {#summary}

可以为家庭或办公环境创建集中式接入点管理方案，并可扩展到多个接入点。此类方案配置起来相当简单，已在[简单的 CAPsMAN 设置](/docs/wireless/abgn/capsman/ap-controller-capsman#simple-setup-of-a-capsman-system)指南中说明；但对于更复杂的方案，可能需要使用 VLAN。CAPsMAN 能够在特定条件下分配特定的 VLAN ID。本指南将举例说明如何根据无线客户端所连接的 AP，为无线数据包分配 VLAN ID。使用 VLAN 的 CAPsMAN 可通过[本地转发模式](/docs/wireless/abgn/capsman/ap-controller-capsman#local-forwarding-mode)或 [CAPsMAN 转发模式](/docs/wireless/abgn/capsman/ap-controller-capsman#manager-forwarding-mode)实现：本地转发模式允许在 AP 与 CAPsMAN 路由器之间使用交换机来交换数据包（以获得更高吞吐量），而当所有流量始终需要转发到 CAPsMAN 路由器时（大多数情况下是为了过滤数据包），则应使用 CAPsMAN 转发模式。

在本示例中，如果无线客户端连接到 **WiFi\_WORK**，就将其分配到 **VLAN10**；如果连接到 **WiFi\_GUEST**，则分配到 **VLAN20**。我们将结合使用虚拟 AP 与 CAPsMAN，在单个物理设备上为无线客户端创建多个可供连接的 SSID。还将通过 CAPsMAN 配置规则展示如何为单个物理设备使用单个 SSID 的示例。

## 使用本地转发模式 {#using-local-forwarding-mode}

![](/img/aa0be2c197777367.webp)

在本地转发模式下，CAPsMAN 路由器会将配置分发到由该 CAPsMAN 路由器配置的所有 CAP。在本地转发模式下，流量无需发送到 CAPsMAN 路由器；转发流量时，也可以将其发送到另一台路由器，而不经过 CAPsMAN 路由器。该模式允许在流量从无线客户端发送到网络之前，为其标记特定的 VLAN ID，从而可以使用交换机将特定 VLAN ID 限制到特定端口。在本地转发模式下，流量不会使用特殊的 CAPsMAN 报头进行封装，该报头只能由 CAPsMAN 路由器移除。

### CAPsMAN 路由器 {#capsman-router}

- 为每个 VLAN 创建相应的 CAP 配置：

```
/caps-man/configuration
add country=latvia datapath.local-forwarding=yes datapath.vlan-id=10 datapath.vlan-mode=use-tag name=Config_WORK security.authentication-types=wpa-psk,wpa2-psk \
    security.passphrase=secret_work_password ssid=WiFi_WORK
add country=latvia datapath.local-forwarding=yes datapath.vlan-id=20 datapath.vlan-mode=use-tag name=Config_GUEST security.authentication-types=\
    wpa-psk,wpa2-psk security.passphrase=secret_guest_password ssid=WiFi_GUEST
```

- 接下来创建一条 CAPsMAN 预配规则，在单个设备上创建 **WiFi\_WORK** 和 **WiFi\_GUEST** SSID，每个已连接的 CAP 将自动创建这些 SSID。

```
/caps-man/provisioning
add action=create-dynamic-enabled master-configuration=Config_WORK slave-configurations=Config_GUEST
```

:::info
通过添加多个 slave-configurations，可以创建更多虚拟 AP。这需要多个先前创建的 CAPsMAN 配置。
:::

- 出于安全原因，将 CAPsMAN 限制为单个接口：

```
/caps-man/manager/interface
set [ find default=yes ] forbid=yes
add disabled=no interface=ether1
```

- 启用 CAPsMAN 管理器：

```
/caps-man/manager
set enabled=yes
```

- 为每个 VLAN 配置 DHCP Server：

```
/interface/vlan
add interface=ether1 name=VLAN10 vlan-id=10
add interface=ether1 name=VLAN20 vlan-id=20
/ip/address
add address=192.168.10.1/24 interface=VLAN10
add address=192.168.20.1/24 interface=VLAN20
/ip/pool
add name=dhcp_pool10 ranges=192.168.10.2-192.168.10.254
add name=dhcp_pool20 ranges=192.168.20.2-192.168.20.254
/ip/dhcp-server
add address-pool=dhcp_pool10 disabled=no interface=VLAN10 name=dhcp10
add address-pool=dhcp_pool20 disabled=no interface=VLAN20 name=dhcp20
/ip/dhcp-server/network
add address=192.168.10.0/24 dns-server=8.8.8.8 gateway=192.168.10.1
add address=192.168.20.0/24 dns-server=8.8.8.8 gateway=192.168.20.1
```

### 交换机 {#switch}

在本示例中，将使用 [网桥 VLAN 过滤](/docs/bridging-and-switching#vlan-example-trunk-and-access-ports) 来过滤未知 VLAN，并将其他设备分配到相同网络。部分设备可将此操作卸载到内置交换芯片；如需了解在不同类型设备上的配置方法，请参阅 [基础 VLAN 交换](/docs/bridging-and-switching/user-guides/basic-vlan-switching) 指南。

- 配置网桥 VLAN 过滤：

```
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4 pvid=10
add bridge=bridge1 interface=ether5 pvid=20
/interface/bridge/vlan
add bridge=bridge1 tagged=ether1,ether2,ether3 untagged=ether4 vlan-ids=10
add bridge=bridge1 tagged=ether1,ether2,ether3 untagged=ether5 vlan-ids=20
```

:::info
在本示例中，CAPs 与 CAPsMAN 路由器之间将使用未标记流量进行通信。默认情况下，如果未更改 PVID，未标记流量将在设置了相同 PVID 值的端口之间转发（包括默认 PVID）。
:::

### CAPs

- 创建网桥并为其分配一个端口，该端口连接到 CAPsMAN 路由器：

```
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1
```

- 在 AP 上启用 CAP 模式，并确保指定使用新建的网桥：

```
/interface/wireless/cap
set bridge=bridge1 discovery-interfaces=bridge1 enabled=yes interfaces=wlan1
```

- CAP 成功连接到 CAPsMAN 路由器后，wlan1（SSID **WiFi\_WORK**）和新建的虚拟 wlan5（SSID **WiFi\_GUEST**）接口会动态添加为网桥端口。VLAN 会分配给无线接口，因此来自无线的所有数据都会被打上标签，并且只有带有该标签的数据才会通过无线发送出去。如果不需要额外的 VLAN 管理和控制，可以禁用网桥的 vlan-filtering。关联的 VLAN 可通过端口 VLAN ID（PVID）属性查看：

```
[admin@CAP_1] /interface/bridge/port/pr
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE                     BRIDGE                    HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0   H ether1                        bridge1                   yes    1     0x80         10                 10       none
 1  D  wlan1                         bridge1                         10     0x80         10                 10       none
 2  D  wlan5                         bridge1                         20     0x80         10                 10       none
```

就这样！将无线客户端连接到 AP，并检查连通性。

## 使用 CAPsMAN 转发模式 {#using-capsman-forwarding-mode}

![](/img/f246b0cbdbda83ed.webp)

在 CAPsMAN 转发模式下，来自 CAP 的所有流量都会用特殊的 CAPsMAN 头部进行封装，而该头部只能由 CAPsMAN 路由器移除。这意味着交换机无法区分由 CAP 设置的 VLAN ID，因为 VLAN 标签同样会被封装。该模式限制了在二层网络中分流流量的可能，但允许你通过三层网络转发来自各个 CAP 的流量，交由远端的 CAPsMAN 路由器处理。当你需要控制多个位于远程位置的 CAP，又想使用集中式网关时，该模式很有用。

### CAPsMAN 路由器 {#capsman-router-1}

- 配置 Bridge VLAN filtering，将接口限制到相应的 VLAN：

```
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether1 pvid=10
add bridge=bridge1 interface=ether2 pvid=20
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1 untagged=ether1 vlan-ids=10
add bridge=bridge1 tagged=bridge1 untagged=ether2 vlan-ids=20
```

:::info
 CAPsMAN 会将 CAP 接口挂接到网桥，并自动向网桥 VLAN 表添加相应的表项。
:::

- 为每个 VLAN 创建相应的 CAP 配置：

```
/caps-man/configuration
add country=latvia datapath.bridge=bridge1 datapath.vlan-id=10 datapath.vlan-mode=use-tag name=Config_WORK security.authentication-types=wpa-psk,wpa2-psk \
    security.passphrase=secret_work_password ssid=WiFi_WORK
add country=latvia datapath.bridge=bridge1 datapath.vlan-id=20 datapath.vlan-mode=use-tag name=Config_GUEST security.authentication-types=wpa-psk,wpa2-psk \
    security.passphrase=secret_guest_password ssid=WiFi_GUEST
```

创建一条 CAPsMAN provisioning 规则，在单个设备上创建 **WiFi\_WORK** 和 **WiFi\_GUEST** 两个 SSID，每个已连接的 CAP 都会自动创建这些 SSID。

```
/caps-man/provisioning
add action=create-dynamic-enabled master-configuration=Config_WORK slave-configurations=Config_GUEST
```

:::info
通过添加多个 slave-configurations，可以创建更多虚拟 AP。这需要多个先前创建的 CAPsMAN 配置。
:::

出于安全考虑，请将 CAPsMAN 限制为 CAPs 将要连接的接口：

```
/caps-man/manager/interface
set [ find default=yes ] forbid=yes
add disabled=no interface=ether3
add disabled=no interface=ether4
```

- 启用 CAPsMAN 管理器：

```
/caps-man/manager
set enabled=yes
```

- 为每个 VLAN 配置 DHCP Server：

```
/interface/vlan
add interface=bridge1 name=VLAN10 vlan-id=10
add interface=bridge1 name=VLAN20 vlan-id=20
/ip/address
add address=192.168.10.1/24 interface=VLAN10
add address=192.168.20.1/24 interface=VLAN20
/ip/pool
add name=dhcp_pool10 ranges=192.168.10.2-192.168.10.254
add name=dhcp_pool20 ranges=192.168.20.2-192.168.20.254
/ip/dhcp-server
add address-pool=dhcp_pool10 disabled=no interface=VLAN10 name=dhcp10
add address-pool=dhcp_pool20 disabled=no interface=VLAN20 name=dhcp20
/ip/dhcp-server/network
add address=192.168.10.0/24 dns-server=8.8.8.8 gateway=192.168.10.1
add address=192.168.20.0/24 dns-server=8.8.8.8 gateway=192.168.20.1
```

### CAPs

- 在每个 AP 上启用 CAP 模式，并指定哪个接口连接到 CAPsMAN 路由器：

```
/interface/wireless/cap
set discovery-interfaces=ether1 enabled=yes interfaces=wlan1
```

- CAP 成功连接到 CAPsMAN 路由器后，CAPsMAN 路由器上将动态创建两个 CAP 接口。由于通过 datapath.bridge=bridge1 显式选择了网桥接口，并使用默认的 CAPsMAN 转发模式 datapath.local-forwarding=no，这两个接口都会在同一台 CAPsMAN 路由器上被动态添加为网桥端口。由于使用了启用了 vlan-filtering 的网桥，两个 CAP 接口也会显示在网桥 VLAN 表中：

```
[admin@CAPsMAN_Router] /interface/bridge/port/print
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE                       BRIDGE                      HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0     ether1                          bridge1                     yes   10     0x80         10                 10       none
 1     ether2                          bridge1                     yes   20     0x80         10                 10       none
 2  D  cap16                           bridge1                           10     0x80         10                 10       none
 3  D  cap17                           bridge1                           20     0x80         10                 10       none
[admin@CAPsMAN_Router] /interface/bridge/vlan/print
Flags: X - disabled, D - dynamic 
 #   BRIDGE                         VLAN-IDS  CURRENT-TAGGED                         CURRENT-UNTAGGED                        
 0 D bridge1                        1                                                bridge1                                 
 1   bridge1                        10        cap16                                  ether1                                  
 2   bridge1                        20        cap17                                  ether2  
```

就这样！将无线客户端连接到 AP，并检查连通性。

## 案例研究 {#case-studies}

### 不使用 Virtual AP {#without-virtual-aps}

并非所有人都希望创建 Virtual AP，因为这会降低总吞吐量。如果要用多台设备创建多个 SSID，可以根据 CAP 的 identity 为其分配特定配置。为此，应使用 CAPsMAN provisioning 规则并结合 RegEx 表达式。在本示例中，将把 **Config\_WORK** 配置分配给 identity 设置为 "'**AP\_WORK\_\***" 的 CAP，并把 **Config\_GUEST** 配置分配给 identity 设置为 "**AP\_GUEST\_\***" 的 CAP。为此，只需更改 CAPsMAN provisioning 规则。

- 删除所有现有的 provisioning 规则：

```
/caps-man/provisioning/remove [f]
```

创建新的 provisioning 规则，以便根据 CAP 的 identity 为其分配合适的配置：

```
/caps-man/provisioning
add action=create-dynamic-enabled identity-regexp=^AP_GUEST_ master-configuration=Config_GUEST
add action=create-dynamic-enabled identity-regexp=^AP_WORK_ master-configuration=Config_WORK
```

:::note
请勿忘记在 CAP 上设置合适的 identity，因为 CAPsMAN 会根据该 identity 为 AP 分配合适的配置。
:::
