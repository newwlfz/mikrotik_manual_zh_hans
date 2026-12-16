---
title: "Default configurations"
description: 'This page describes default configurations for various MikroTik RouterOS devices, including CPE routers, LTE CPE AP routers, and other interface types. It outlines specific settings for each configuration type, such as WAN/LAN interfaces, firewall rules, and DHCP configurations.'
tags:
  - 'cpe-router'
  - 'ap-router'
  - 'ltcpe'
source: https://manual.mikrotik.com/docs/7.25/getting-started/configuration-management/default-configurations
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T06:28:32.172Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

所有 MikroTik 设备都带有某种默认配置。根据板卡类型，配置有数种：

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
---

在此类配置中，路由器设置为无线客户端设备。WAN 接口为 **无线** 接口。WAN 端口已配置 DHCP Client，受 IP 防火墙保护，且 MAC 发现和连接已禁用。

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

**CPE 路由器模式**

- 无线接口已连接到运营商网络（WAN 端口）；
- WAN 端口受防火墙保护，并已启用 DHCP Client

**wlan1 配置**

|  |  |
| :-- | :-- |
| *mode* | station |
| *band* | 2ghz-b/g/n |
| *tx-chains* | 0;1 |
| *rx-chains* | 0;1 |
| *installation* | outdoor |
| *wpa2* | no |
| *ht-extension* | 20/40mhz-XX |

**LAN 配置：**

|  |  |
| :-- | :-- |
| *IP 地址* | 192.168.88.1/24 设置在 ether1（LAN 端口）上 |
| *DHCP Server* | 已启用 |
| *DNS* | 已启用 |

**WAN（网关）配置**

|  |  |
| :-- | :-- |
| *网关* | wlan1 |
| *ip4 防火墙* | 已启用 |
| *ip6 防火墙* | 已启用 |
| *NAT* | 已启用 |
| *DHCP Client* | 已启用 |

**Login**

- admin 用户受密码保护

**配置预览**：  
[CPE_Router.txt](pathname:///assets/167706794_CPE_Router.txt)。

## LTE CPE AP 路由器 {#lte-cpe-ap-router}
---

此配置类型适用于同时具有 LTE 和无线接口的路由器。LTE 接口为 WAN 端口，并受防火墙保护，且禁用 MAC 发现和连接。WAN 端口的 IP 地址自动获取。无线接口配置为接入点，并与所有可用以太网端口桥接。

使用此类配置的路由器列表：

- wAP LTE Kit
- SXT LTE
- LtAP 4G kit
- LtAP LTE kit
- Chateau

**LTE CPE AP 路由器模式**

- 无线接口连接至运营商网络（WAN）

此处指的是 LTE 接口，而非无线接口。

- WAN 端口受防火墙保护，并已启用 DHCP Client

**LAN 配置**

|  |  |
| :-- | :-- |
| *IP 地址* | 192.168.188.1/24 设置在网桥（LAN 端口）上 |
| *DHCP Server* | 已启用 |
| *DNS* | 已启用 |

**WAN（网关）配置**

|  |  |
| :-- | :-- |
| *网关* | lte1 |
| *ip4 防火墙* | 已启用 |
| *ip6 防火墙* | 已启用 |
| *NAT* | 已启用 |

**Login**

- admin 用户受密码保护

**配置预览**：  
[LTE_CPE_AP_router.txt](pathname:///assets/167706791_LTE_CPE_AP_router.txt)。

## AP 路由器 {#ap-router}
---

该配置类型适用于家用无线接入点路由器，无需额外配置即可使用（除路由器密码和无线密钥外）。

第一个以太网接口配置为 WAN 端口（受防火墙保护，启用 DHCP Client，禁用 MAC 连接和发现）。其他以太网端口和无线接口加入 LAN 网桥，并设置 IP 地址 192.168.88.1/24，配置 DHCP Server。对于双频路由器，一个无线接口配置为 5 GHz 接入点，另一个配置为 2.4 GHz 接入点。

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

**AP 路由器模式**

- WAN 端口受防火墙保护，并已启用 DHCP Client
- 无线和以太网接口（WAN 端口除外）均属于 LAN 网桥

**LAN 配置：**

|  |  |
| :-- | :-- |
| *IP 地址* | 在网桥（LAN 端口）上设置为 192.168.88.1/24 |
| *DHCP Server* | 已启用 |
| *DNS* | 已启用 |

**wlan1 配置**

|  |  |
| :-- | :-- |
| *mode* | ap-bridge |
| *band* | 2ghz-b/g/n |
| *tx-chains* | 0;1 |
| *rx-chains* | 0;1 |
| *installation* | indoor |
| *wpa2* | no |
| *ht-extension* | 20/40mhz-XX |

**WAN（网关）配置**

|  |  |
| :-- | :-- |
| *ip4 防火墙* | 已启用 |
| *ip6 防火墙* | 已启用 |
| *NAT* | 已启用 |
| *DHCP Client* | 已启用 |

**Login**

- admin 用户受密码保护

**配置预览**：  
[RouterMode.txt](pathname:///assets/167706790_RouterMode.txt)

## PTP 网桥 {#ptp-bridge}
---

Ethernet 与无线接口桥接。在网桥接口上设置 IP 地址 192.168.88.1/24。有两种选项：CPE 和 AP。对于 CPE，无线接口使用“station-bridge”模式；对于 AP，则使用“bridge”模式。

使用此类配置的路由器列表：

- DynaDish - 用作 CPE

**PTP 网桥模式**

- 无线和 LAN 接口已桥接；

**LAN 配置：**

**Login**

- admin 用户受密码保护

**配置预览**：  
[PTP_Bridge.txt](pathname:///assets/167706792_PTP_Bridge.txt)

## W60G 网桥 {#w60g-bridge}
---

该配置类型适用于具有 60 GHz 点对点链路的路由器。

使用此类配置的路由器列表：

- Cube、Cube Pro
- nRAY、Dish
- Wireless Wire kit
- wAP 60G - 附带 level3 许可证

**W60G 网桥模式**

- W60G 和 LAN 接口已桥接；

**wlan60-1 配置**

|  |  |
| :-- | :-- |
| *SSID* | MikroTik |
| *mode* | station-bridge |
| *password* | no |
| *IP 地址* | 192.168.88.1/24 设置在网桥上 |

**Login**

- admin 用户受密码保护

**配置预览**：  
[W60G_Bridge.txt](pathname:///assets/167706793_W60G_Bridge.txt)

## WISP 网桥 {#wisp-bridge}
---

该配置与 AP 模式下的 PTP Bridge 配置相同，不同之处在于 PTMP 部署时无线模式设置为 ap\_bridge。可使用 MAC 地址直接访问路由器。如果设备连接到已启用 DHCP Server 的网络，则在网桥接口上配置的 DHCP Client 将获取 IP 地址，可使用该 IP 地址访问路由器。

使用此类配置的路由器列表：

- RB 911,912,921,922 - 含 Level4 许可证。
- Groove A, RB 711 A
- BaseBox, NetBox
- mANTBox, NetMetal
- wAP 60G AP - 含 level4 许可证。
- LtAP
- CME

**WISP Bridge Mode**

- wireless and LAN interfaces are bridged;

**wlan1 Configuration**

|  |  |
| :-- | :-- |
| *mode* | ap-bridge |
| *band* | 2ghz-b/g/n |
| *tx-chains* | 0;1 |
| *rx-chains* | 0;1 |
| *installation* | outdoor |
| *wpa2* | no |
| *ht-extension* | 20/40mhz-XX |

**wlan2 Configuration**

|  |  |
| :-- | :-- |
| *mode* | ap-bridge |
| *band* | 5ghz-a/n/ac |
| *tx-chains* | 0;1 |
| *rx-chains* | 0;1 |
| *installation* | outdoor |
| *wpa2* | no |
| *ht-extension* | 20/40/80mhz-XXXX |

**LAN Configuration:**

|  |  |
| :-- | :-- |
| *DHCP Client* | enabled on bridge (LAN port) |

**Login**

- admin user is protected by a password

**Configuration preview**:  
[WISP_Bridge.txt](pathname:///assets/167706789_WISP_Bridge.txt)

## Switch
---

This configuration uses switch chip features to configure a basic switch. All Ethernet ports are added to the switch group and IP address 192.168.88.1/24 is set on the bridge interface.

List of routers using this type of configuration:

- FiberBox
- CRS without wireless interface

**Switch Mode**

- All interfaces are switched;

**Login**

- admin user is protected by a password

**Configuration preview**:  
[switch.txt](pathname:///assets/234914118_switch.txt)

## IP Only
---

When no specific configuration is found, IP address 192.168.88.1/24 is set on ether1, or combo1, or sfp1.

List of routers using this type of configuration:

- RB 411,433,435,493,800,M11,M33,1100
- CCR, ROSE Data server

**LAN**

|  |  |
| :-- | :-- |
| *IP on etherx* | 192.168.88.1/24 |

**Login**

- admin user has no password.

**Configuration preview**:  
[ccr.txt](pathname:///assets/234914117_ccr.txt)

## CAP
---

This configuration type is used when a device needs to operate as a wireless client device controlled by [CAPsMAN](/docs/wireless/abgn/capsman).

When the CAP default configuration is loaded, ether1 is the management port with a DHCP client configured. All other Ethernet interfaces are bridged, and wlan1 is managed by CAPsMAN.

To load the CAP configuration, refer to [Reset Button manual](/docs/getting-started/configuration-management/routeros-configuration-reset).
