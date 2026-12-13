---
title: "Default configurations"
description: 'This page describes default configurations for various MikroTik RouterOS devices, including CPE routers, LTE CPE AP routers, and other interface types. It outlines specific settings for each configuration type, such as WAN/LAN interfaces, firewall rules, and DHCP configurations.'
tags:
  - 'cpe-router'
  - 'ap-router'
  - 'ltcpe'
source: https://manual.mikrotik.com/docs/7.24/getting-started/configuration-management/default-configurations
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:43:16.703Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

所有 MikroTik 设备都带有某种默认配置。根据板卡类型的不同，存在几种不同的配置：

- CPE 路由器
- LTE CPE AP 路由器
- AP 路由器（单频或双频）
- PTP 网桥、W60G 网桥（AP 或 CPE）
- WISP 网桥（处于 ap\_bridge 模式的 AP）
- 交换机
- 仅 IP
- CAP

可以运行命令 `/system/default-configuration/print` 查看实际应用的默认配置命令。

## CPE 路由器 {#cpe-router}

在此类配置中，路由器被配置为无线客户端设备。WAN 接口为 **Wireless** 接口。WAN 端口已配置 DHCP Client，受 IP 防火墙保护，且 MAC 发现/连接已禁用。

使用此类配置的路由器列表：

- RB 711,911,912,921,922 - 使用 level3 许可证
- SXT
- QRT
- SEXTANT
- LHG
- LDF
- DISC
- Groove
- Metal

:::info
CPE 路由器模式：

- \* 无线接口连接至提供商网络（WAN 端口）；
- \* WAN 端口受防火墙保护且 DHCP Client 已启用

wlan1 配置：

- mode: station;
- band: 2ghz-b/g/n;
- tx-chains: 0;1;
- rx-chains: 0;1;
- installation: outdoor;
- wpa2: no;
- ht-extension: 20/40mhz-XX;

LAN 配置：

- IP 地址 192.168.88.1/24 已设置在 ether1（LAN 端口）上
- DHCP Server: enabled;
- DNS: enabled;

WAN（网关）配置：

- gateway:wlan1 ;
- ip4 firewall: enabled;
- ip6 firewall: enabled;
- NAT: enabled;
- DHCP Client: enabled;

## Login

- admin 用户受密码保护

配置**预览**：  
[CPE_Router.txt](pathname:///assets/167706794_CPE_Router.txt)。
:::

## LTE CPE AP 路由器 {#lte-cpe-ap-router}

此配置类型适用于同时具有 LTE 和无线接口的路由器。LTE 接口被视为受防火墙保护的 WAN 端口，并已禁用 MAC 发现/连接。WAN 端口上的 IP 地址自动获取。无线接口配置为接入点，并与所有可用的以太网端口进行桥接。

使用此配置类型的路由器列表：

- wAP LTE Kit
- SXT LTE
- LtAP 4G kit
- LtAP LTE kit
- Chateau

:::info

### CPE RouterMode

\* wireless interface connected to provider's network (WAN)

This refers to the LTE interface, not a wireless interface.

\* WAN port is protected by the firewall and enabled DHCP client)

### LAN 配置- IP 地址 192.168.188.1/24 设置在网桥（LAN 端口）上 {#lan-configuration}
- DHCP Server：已启用；
- DNS：已启用；### WAN（网关）配置- gateway:lte1 ;
- ip4 firewall: enabled;
- ip6 firewall: enabled;
- NAT: enabled;
### 登录 {#wan-gateway-configuration}
- 受密码保护的 admin 用户
配置**预览**：  
[LTE_CPE_AP_router.txt](pathname:///assets/167706791_LTE_CPE_AP_router.txt)。
:::

## AP Router

此类配置应用于家用接入点路由器，使其开箱即用，无需额外配置（路由器密码和无线密钥除外）。

第一个以太网接口始终配置为 WAN 端口（受防火墙保护，启用 DHCP Client，并禁用 MAC 连接/发现）。其他以太网端口和无线接口会加入本地 LAN 网桥，同时设置 192.168.88.1/24 地址并配置 DHCP Server。对于双频路由器，一个无线接口配置为 5 GHz 接入点，另一个配置为 2.4 GHz 接入点。

使用此类配置的路由器列表：

- RB 450、751、850、951、953、2011、3011、4011
- hEX、PowerBox
- mAP
- wAP、wAP R（不含 LTE 卡）
- hAP
- cAP
- OmniTIK
- 带无线接口的 CRS 系列
- L009 系列
- Audience
- Knot
- PWR

:::info

### RouterMode

\* WAN port is protected by firewall and enabled DHCP client

\* Wireless and Ethernet interfaces (except WAN port/s) are part of the LAN bridge

### LAN 配置- 网桥（LAN 端口）上已设置 IP 地址 192.168.88.1/24 {#lan-configuration-1}
- DHCP Server: enabled;
- DNS: enabled;### wlan1 配置

- mode: ap-bridge;
- band: 2ghz-b/g/n;
- tx-chains: 0;1;
- rx-chains: 0;1;
- installation: indoor;
- wpa2: no;
- ht-extension: 20/40mhz-XX;

### WAN（网关）配置- ip4 防火墙：已启用； {#wlan1-configuration}
- ip6 防火墙：已启用；
- NAT：已启用；
- DHCP Client：已启用；
### 登录 {#wan-gateway-configuration-1}
- admin 用户受密码保护### 配置 **预览**

[RouterMode.txt](pathname:///assets/167706790_RouterMode.txt)

:::

## PTP 网桥、W60G 网桥 {#ptp-bridge-w60g-bridge}

Bridged Ethernet with a wireless interface. The default IP address 192.168.88.1/24 is set on the bridge interface. There are two possible options - CPE and AP. For CPE, the wireless interface is set in "station-bridge" mode, and for AP, "bridge" mode is used. W60G Bridge - This configuration type is applied to routers that have a 60 GHz point-to-point link.

:::info
PTP Bridge:

\* Wireless and LAN interfaces are bridged;

### LAN Configuration {#lan-configuration-2}

#### Login {#login-3}

- admin user protected by a password

Configuration **preview**:  
[PTP_Bridge.txt](pathname:///assets/167706792_PTP_Bridge.txt)

:::

List of routers using this type of configuration:

- DynaDish - as CPE

:::info
W60G Bridge:

 \* W60G and LAN interfaces are bridged;

### wlan60-1 Configuration

- SSID: MikroTik;
- mode:station-bridge;
- password: no;
- The IP address 192.168.88.1/24 is set on the bridge

#### Login {#login-4}

- admin user protected by a password

Configuration **preview**:  
[W60G_Bridge.txt](pathname:///assets/167706793_W60G_Bridge.txt)

:::

## List of routers using this type of configuration

- Cube, Cube Pro
- nRAY, Dish
- Wireless Wire kit
- wAP 60G - with level3 license

## WISP Bridge

The configuration is the same as PTP Bridge in AP mode, except that wireless mode is set to ap\_bridge for PTMP setups. The router can be accessed directly using a MAC address. If the device is connected to the network with an enabled DHCP server, a DHCP client configured on the bridge interface will get the IP address, that can be used to access the router.

List of routers using this type of configuration:

- RB 911,912,921,922 - with Level4 license.
- Groove A, RB 711 A
- BaseBox, NetBox
- mANTBox, NetMetal
- wAP 60G AP - with level4 license.
- LtAP
- CME

:::info
WISP Bridge:

 \* wireless and LAN interfaces are bridged;

### wlan1 Configuration {#wlan1-configuration-1}

- mode: ap-bridge;
- band: 2ghz-b/g/n;
- tx-chains: 0;1;
- rx-chains: 0;1;
- installation:   outdoor;
- wpa2: no;
- ht-extension:   20/40mhz-XX;

### wlan2 Configuration

- mode: ap-bridge;
- band: 5ghz-a/n/ac;
- tx-chains: 0;1;
- rx-chains: 0;1;
- installation:   outdoor;
- wpa2: no;
- ht-extension:   20/40/80mhz-XXXX;

### LAN Configuration {#lan-configuration-3}

- DHCP Client: enabled on bridge (LAN port);

### Login {#login-5}

- admin user protected by a password

Configuration **preview**:  
[WISP_Bridge.txt](pathname:///assets/167706789_WISP_Bridge.txt)

:::

## Switch

This configuration utilizes switch chip features to configure a basic switch. All Ethernet ports are added to the switch group and the default IP address 192.168.88.1/24 is set on the bridge interface.

List of routers using this type of configuration:

- FiberBox
- CRS without wireless interface

:::info
Switch mode:

- All interfaces switched;

### Login {#login-6}

- admin user protected by a password

Configuration **preview**:  
[switch.txt](pathname:///assets/234914118_switch.txt)

:::

## IP Only

When no specific configuration is found, IP address 192.168.88.1/24 is set on ether1, or combo1, or sfp1.

List of routers using this type of configuration:

- RB 411,433,435,493,800,M11,M33,1100
- CCR, ROSE Data server

:::info

### LAN

- IP on etherx: 192.168.88.1/24;

### Login {#login-7}

- admin has no password.

### Configuration preview {#configuration-preview-1}

[ccr.txt](pathname:///assets/234914117_ccr.txt)

:::

## CAP

This type of configuration is used when a device needs to be used as a wireless client device controlled by [CAPsMAN](/docs/wireless/abgn/capsman).

When CAP default configuration is loaded, ether1 is considered a management port with a DHCP client configured. All other Ethernet interfaces are bridged, and wlan1 is set to be managed by CAPsMAN.

To load the CAP configuration refer to  [Reset Button manual](/docs/getting-started/configuration-management/routeros-configuration-reset).
