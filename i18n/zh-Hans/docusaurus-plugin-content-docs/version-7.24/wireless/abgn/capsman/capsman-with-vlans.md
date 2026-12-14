---
title: "CAPsMAN with VLANs"
description: 'This page explains configuring CAPsMAN with VLANs in MikroTik RouterOS, enabling centralized wireless management and VLAN tagging for different client groups. It covers Local Forwarding Mode setup, provisioning rules, DHCP configuration, and VLAN filtering on switches.'
tags:
  - 'capsman'
  - 'vlan'
  - 'bridging'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/capsman/capsman-with-vlans
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T04:00:57.402Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

In this example, we are going to be using [Bridge VLAN Filtering](/docs/bridging-and-switching#vlan-example-trunk-and-access-ports) to filter unknown VLANs and to assign other devices to the same networks. Some devices are capable of offloading this to the built-in switch chip, check the [Basic VLAN switching](/docs/bridging-and-switching/user-guides/basic-vlan-switching) guide to see how to configure it on different types of devices.

- Setup Bridge VLAN Filtering:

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
In this example, untagged traffic is going to be used to communicate between CAPs and CAPsMAN Router. By default, if PVID is not changed, untagged traffic is going to be forwarded between ports that have the same PVID value set (including the default PVID).
:::

### CAPs

- Create a bridge and assign a port to it, which is connected to the CAPsMAN Router:

```
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1
```

- Enable CAP mode on the AP, and make sure you specify to use the newly created bridge:

```
/interface/wireless/cap
set bridge=bridge1 discovery-interfaces=bridge1 enabled=yes interfaces=wlan1
```

- After CAPs are successfully connected to the CAPsMAN Router, the wlan1 (SSID **WiFi\_WORK**) and a newly created virtual wlan5 (SSID **WiFi\_GUEST**) interfaces get dynamically added as bridge ports. The VLAN is assigned for a wireless interface and as a result, all data coming from wireless gets tagged and only data with this tag will be sent out over wireless. Bridge vlan-filtering can be disabled if additional VLAN managing and controlling is not needed. The associated VLAN can be seen with the port VLAN ID (PVID) property:

```
[admin@CAP_1] /interface/bridge/port/pr
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE                     BRIDGE                    HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0   H ether1                        bridge1                   yes    1     0x80         10                 10       none
 1  D  wlan1                         bridge1                         10     0x80         10                 10       none
 2  D  wlan5                         bridge1                         20     0x80         10                 10       none
```

That is it! Connect Wireless clients to your APs and check connectivity.

## Using CAPsMAN Forwarding Mode

![](/img/f246b0cbdbda83ed.webp)

In CAPsMAN Forwarding Mode all traffic that is coming from a CAP is encapsulated with a special CAPsMAN header, which can only be removed by a CAPsMAN router. This means that a switch will not be able to distinguish the VLAN ID set by the CAP since the VLAN tag is also going to be encapsulated. This mode limits the possibility to divert traffic in Layer2 networks, but gives you the possibility to forward traffic from each CAP over Layer3 networks for a distant CAPsMAN router to process the traffic. This mode is useful when you want to control multiple CAPs in remote locations, but want to use a central gateway.

### CAPsMAN router {#capsman-router-1}

- Set up Bridge VLAN filtering to limit interfaces to appropriate VLANs:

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
 CAPsMAN will attach CAP interfaces to the bridge and will automatically add appropriate entries to the bridge VLAN table.
:::

- Create appropriate CAP configurations for each VLAN:

```
/caps-man/configuration
add country=latvia datapath.bridge=bridge1 datapath.vlan-id=10 datapath.vlan-mode=use-tag name=Config_WORK security.authentication-types=wpa-psk,wpa2-psk \
    security.passphrase=secret_work_password ssid=WiFi_WORK
add country=latvia datapath.bridge=bridge1 datapath.vlan-id=20 datapath.vlan-mode=use-tag name=Config_GUEST security.authentication-types=wpa-psk,wpa2-psk \
    security.passphrase=secret_guest_password ssid=WiFi_GUEST
```

- We are going to create a single CAPsMAN provisioning rule to create the **WiFi\_WORK** and the **WiFi\_GUEST** SSIDs on a single device, each connected CAP is going to create these SSIDs automatically

```
/caps-man/provisioning
add action=create-dynamic-enabled master-configuration=Config_WORK slave-configurations=Config_GUEST
```

:::info
You can create even more Virtual APs by adding multiple slave-configurations. That requires multiple CAPsMAN configurations that were created earlier.
:::

- For security reasons, limit the CAPsMAN to interfaces to which CAPs are going to be connected:

```
/caps-man/manager/interface
set [ find default=yes ] forbid=yes
add disabled=no interface=ether3
add disabled=no interface=ether4
```

- Enable the CAPsMAN manager:

```
/caps-man/manager
set enabled=yes
```

- Setup DHCP Server for each VLAN:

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

- Enable CAP mode on each AP, specify which interface is connected to the CAPsMAN router:

```
/interface/wireless/cap
set discovery-interfaces=ether1 enabled=yes interfaces=wlan1
```

- After CAPs are successfully connected to the CAPsMAN Router, two CAP interfaces will be dynamically created on the CAPsMAN Router. Both of these interfaces will get dynamically added as bridge ports on the same CAPsMAN Router due to explicitly selecting the bridge interface with datapath.bridge=bridge1 and using the default CAPsMAN Forwarding Mode datapath.local-forwarding=no. Because of using a bridge with vlan-filtering enabled, both CAP interfaces will also show up in a bridge VLAN table:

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

That is it! Connect Wireless clients to your APs and check connectivity.

## Case studies

### Without Virtual APs

Not everyone wants to create Virtual APs since that does decrease the total throughput. If you want to use multiple devices to create multiple SSIDs, then it is possible to assign a certain configuration to a CAP based on its identity. To achieve this you should use CAPsMAN provisioning rules along with RegEx expressions. In this example we are going to assign the **Config\_WORK** configuration to CAPs that have an identity set to "'**AP\_WORK\_\***" and we are going to assign the **Config\_GUEST** configuration to CAPs that have an identity set to "**AP\_GUEST\_\***". To do this, you simply need to change the CAPsMAN provisioning rules.

- Remove any existing provisioning rules:

```
/caps-man/provisioning/remove [f]
```

- Create new provisioning rules that will assign appropriate configuration to a CAP based on its identity:

```
/caps-man/provisioning
add action=create-dynamic-enabled identity-regexp=^AP_GUEST_ master-configuration=Config_GUEST
add action=create-dynamic-enabled identity-regexp=^AP_WORK_ master-configuration=Config_WORK
```

:::note
Don't forget to set a proper identity on the CAPs since CAPsMAN is going to assign appropriate configuration on the APs based on its identity.
:::
