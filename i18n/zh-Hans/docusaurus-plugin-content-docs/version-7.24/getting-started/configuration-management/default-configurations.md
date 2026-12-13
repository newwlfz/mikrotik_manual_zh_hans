---
title: "默认配置"
description: "本页介绍各种 MikroTik RouterOS 设备的默认配置，包括 CPE 路由器、LTE CPE AP 路由器和其他接口类型。文中概述了每种配置类型的具体设置，例如 WAN/LAN 接口、防火墙规则和 DHCP 配置。"
tags:
  - 'cpe-router'
  - 'ap-router'
  - 'ltcpe'
source: https://manual.mikrotik.com/docs/7.24/getting-started/configuration-management/default-configurations
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T09:10:41.076Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "默认配置"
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
- ip4 防火墙：已启用；
- ip6 防火墙：已启用；
- NAT：已启用；
- DHCP Client：已启用；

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

\* 无线接口连接至提供商网络（WAN）

此处指的是 LTE 接口，而非无线接口。

\* WAN 端口受防火墙保护并已启用 DHCP Client）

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

\* WAN 端口受防火墙保护并已启用 DHCP Client

\* 无线接口和以太网接口（WAN 端口除外）属于 LAN 网桥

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

带无线接口的桥接以太网。默认 IP 地址 192.168.88.1/24 设置在网桥接口上。有两种可选方案：CPE 和 AP。对于 CPE，无线接口设置为“station-bridge”模式；对于 AP，则使用“bridge”模式。W60G Bridge：此配置类型适用于具有 60 GHz 点对点链路的路由器。

:::info
PTP Bridge:

\* Wireless and LAN interfaces are bridged;

### LAN 配置#### 登录 {#lan-configuration-2}
- admin 用户受密码保护
配置**预览**：  
[PTP_Bridge.txt](pathname:///assets/167706792_PTP_Bridge.txt)
:::

使用此类配置的路由器列表：

- DynaDish - 用作 CPE

:::info
W60G Bridge:

 \* W60G and LAN interfaces are bridged;

### wlan60-1 配置- SSID: MikroTik; {#wlan60-1-configuration}
- mode:station-bridge;
- password: no;
- IP 地址 192.168.88.1/24 已设置在网桥上
#### 登录 {#login-4}
- admin 用户受密码保护
配置**预览**：  
[W60G_Bridge.txt](pathname:///assets/167706793_W60G_Bridge.txt)
:::

## 使用此类配置的路由器列表 {#list-of-routers-using-this-type-of-configuration}

- Cube、Cube Pro
- nRAY、Dish
- Wireless Wire kit
- wAP 60G - 附带 level3 许可证

## WISP 网桥 {#wisp-bridge}

配置与 AP 模式下的 PTP 网桥相同，不同之处在于进行 PTMP 配置时无线模式设置为 ap\_bridge。可通过 MAC 地址直接访问路由器。如果设备连接到已启用 DHCP Server 的网络，则在网桥接口上配置的 DHCP Client 将获取 IP 地址，该地址可用于访问路由器。

使用此类配置的路由器列表：

- RB 911,912,921,922 - 含 Level4 许可证。
- Groove A, RB 711 A
- BaseBox, NetBox
- mANTBox, NetMetal
- wAP 60G AP - 含 level4 许可证。
- LtAP
- CME

:::info
WISP Bridge:

 \* wireless and LAN interfaces are bridged;

### wlan1 配置 {#wlan1-configuration-1}

- mode: ap-bridge;
- band: 2ghz-b/g/n;
- tx-chains: 0;1;
- rx-chains: 0;1;
- installation:   outdoor;
- wpa2: no;
- ht-extension:   20/40mhz-XX;

### wlan2 配置 {#wlan2-configuration}

- mode: ap-bridge;
- band: 5ghz-a/n/ac;
- tx-chains: 0;1;
- rx-chains: 0;1;
- installation:   outdoor;
- wpa2: no;
- ht-extension:   20/40/80mhz-XXXX;

### LAN 配置- DHCP Client：在网桥（LAN 端口）上启用； {#lan-configuration-3}
### 登录 {#login-5}
- admin 用户受密码保护
配置**预览**：  
[WISP_Bridge.txt](pathname:///assets/167706789_WISP_Bridge.txt)
:::

## 交换机 {#switch}

该配置利用交换芯片功能配置一个基础交换机。所有以太网端口均加入交换机组，并在网桥接口上设置默认 IP 地址 192.168.88.1/24。

使用此类配置的路由器列表：

- FiberBox
- 无无线接口的 CRS

:::info
交换机模式：

- 所有接口均处于交换状态；

### 登录 {#login-6}

- admin 用户受密码保护

配置**预览**：  
[switch.txt](pathname:///assets/234914118_switch.txt)
:::

## 仅 IP {#ip-only}

当未找到特定配置时，将在 ether1、combo1 或 sfp1 上设置 IP 地址 192.168.88.1/24。

使用此类配置的路由器列表：

- RB 411,433,435,493,800,M11,M33,1100
- CCR, ROSE Data server

:::info

### LAN

- IP on etherx: 192.168.88.1/24;

### Login {#login-7}

- admin has no password.

### 配置预览 {#configuration-preview-1}

[ccr.txt](pathname:///assets/234914117_ccr.txt)

:::

## CAP

此类配置用于需要将设备作为由 [CAPsMAN](/docs/wireless/abgn/capsman) 控制的无线客户端设备使用的情况。

加载 CAP 默认配置时，ether1 被视为管理端口，并已配置 DHCP Client。其他所有以太网接口均桥接，wlan1 则设置为由 CAPsMAN 管理。

要加载 CAP 配置，请参阅[复位按钮手册](/docs/getting-started/configuration-management/routeros-configuration-reset)。
