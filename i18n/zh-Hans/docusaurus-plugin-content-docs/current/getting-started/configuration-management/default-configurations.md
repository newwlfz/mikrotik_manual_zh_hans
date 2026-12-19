---
sidebar_key: "getting-started/configuration-management/default-configurations"
sidebar_position: 3
title: "默认配置"
description: "MikroTik 设备的默认配置类型（CPE router、AP router、bridge、switch、IP only、CAP），每种类型所设置的配置，以及如何解读设备上的默认配置脚本。"
tags:
  - 'cpe-router'
  - 'ap-router'
  - 'ltcpe'
source: https://manual.mikrotik.com/docs/getting-started/configuration-management/default-configurations
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:45:46.251Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "默认配置"
---

所有 MikroTik 设备都带有默认配置。根据板卡类型的不同，每台设备使用以下配置类型之一：

- CPE 路由器
- LTE CPE AP 路由器
- AP 路由器（单频或双频）
- PTP 网桥、W60G 网桥（AP 或 CPE）
- WISP 网桥（处于 ap\_bridge 模式的 AP）
- 交换机
- 仅 IP
- CAP

## 读取设备的默认配置 {#read-the-default-configuration-of-your-device}

默认配置是存储在设备上的脚本。安装后以及[配置重置](/docs/getting-started/configuration-management/routeros-configuration-reset)后，RouterOS 会运行该脚本，除非重置使用 `no-defaults=yes`
或 `run-after-reset`。要查看该脚本，请运行：

```routeros
/system/default-configuration/print
```

输出显示以下字段：

- `script` 是设备的默认配置。其前几行标记为 `#|`，概述了其设置内容，例如：

  ```text
  #| Switch mode:
  #|  * all interfaces switched;
  #| LAN Configuration:
  #| Login
  #|     admin user protected by password
  ```

  `:if ($action = "apply")` 下的命令用于创建配置。`:if ($action = "revert")` 下的命令则在你选择移除默认配置时再次将其删除。
- `caps-mode-script` 是 CAP 配置，当设备以 CAP 模式启动时使用，替代 `script`（请参阅本页的 CAP 章节）。
- `custom-script` 是通过 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 或 [TR-069](/docs/management-tools/tr-069) 安装的自定义默认配置脚本。它会替换 RouterOS 自带的脚本，未安装时为空。`/system/default-configuration/custom-script/print` 可单独显示该脚本。

本页各章节介绍每种配置类型。其中链接的配置预览仅为示例，设备上的脚本可能在细节上与之不同。除非安装了自定义脚本，否则 `/system/default-configuration/print` 显示的 `script` 字段就是设备实际运行的内容。

## CPE router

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

**wlan1 Configuration**

| Setting | Value |
| :-- | :-- |
| *mode* | station |
| *band* | 2ghz-b/g/n |
| *tx-chains* | 0;1 |
| *rx-chains* | 0;1 |
| *installation* | outdoor |
| *wpa2* | no |
| *ht-extension* | 20/40mhz-XX |

**LAN Configuration:**

| Setting | Value |
| :-- | :-- |
| *IP address* | 192.168.88.1/24 is set on ether1 (LAN port) |
| *DHCP Server* | enabled |
| *DNS* | enabled |

**WAN（网关）配置**

| Setting | Value |
| :-- | :-- |
| *gateway* | wlan1 |
| *ip4 firewall* | enabled |
| *ip6 firewall* | enabled |
| *NAT* | enabled |
| *DHCP Client* | enabled |

**Login**

- admin 用户受密码保护

**配置预览**：  
[CPE_Router.txt](pathname:///assets/167706794_CPE_Router.txt)。

## LTE CPE AP router

此配置类型适用于同时具有 LTE 和无线接口的路由器。LTE 接口为 WAN 端口，并受防火墙保护，且禁用 MAC 发现和连接。WAN 端口的 IP 地址自动获取。无线接口配置为接入点，并与所有可用以太网端口桥接。

使用此类配置的路由器列表：

- wAP LTE Kit
- SXT LTE
- LtAP 4G kit
- LtAP LTE kit
- Chateau

**LTE CPE AP 路由器模式**

- LTE 接口已连接到提供商网络（WAN）
- WAN 端口受防火墙保护，并已启用 DHCP Client

**LAN Configuration**

| Setting | Value |
| :-- | :-- |
| *IP address* | 192.168.188.1/24 is set on the bridge (LAN port) |
| *DHCP Server* | enabled |
| *DNS* | enabled |

**WAN（网关）配置**

| Setting | Value |
| :-- | :-- |
| *gateway* | lte1 |
| *ip4 firewall* | enabled |
| *ip6 firewall* | enabled |
| *NAT* | enabled |

**Login**

- admin 用户受密码保护

**配置预览**：  
[LTE_CPE_AP_router.txt](pathname:///assets/167706791_LTE_CPE_AP_router.txt)。

## AP router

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

**LAN Configuration:**

| Setting | Value |
| :-- | :-- |
| *IP address* | 192.168.88.1/24 is set on the bridge (LAN port) |
| *DHCP Server* | enabled |
| *DNS* | enabled |

**wlan1 Configuration**

| Setting | Value |
| :-- | :-- |
| *mode* | ap-bridge |
| *band* | 2ghz-b/g/n |
| *tx-chains* | 0;1 |
| *rx-chains* | 0;1 |
| *installation* | indoor |
| *wpa2* | no |
| *ht-extension* | 20/40mhz-XX |

**WAN（网关）配置**

| 设置 | 值 |
| :-- | :-- |
| *ip4 firewall* | 已启用 |
| *ip6 firewall* | 已启用 |
| *NAT* | 已启用 |
| *DHCP Client* | 已启用 |

**Login**

- admin 用户受密码保护

**配置预览**：  
[RouterMode.txt](pathname:///assets/167706790_RouterMode.txt)

## PTP bridge

以太网与无线接口桥接。IP 地址 192.168.88.1/24 设置在网桥接口上。它有两种选项：CPE 和 AP。对于 CPE，无线接口使用 "station-bridge" 模式；对于 AP，则使用 "bridge" 模式。

使用此类配置的路由器列表：

- DynaDish - as CPE

**PTP 网桥模式**

- 无线和 LAN 接口已桥接；

**Login**

- admin 用户受密码保护

**配置预览**：  
[PTP_Bridge.txt](pathname:///assets/167706792_PTP_Bridge.txt)

## W60G bridge

该配置类型适用于具有 60 GHz 点对点链路的路由器。

使用此类配置的路由器列表：

- Cube、Cube Pro
- nRAY、Dish
- Wireless Wire kit
- wAP 60G - 附带 level3 许可证

**W60G 网桥模式**

- W60G 和 LAN 接口已桥接；

**wlan60-1 Configuration**

| Setting | Value |
| :-- | :-- |
| *SSID* | MikroTik |
| *mode* | station-bridge |
| *password* | no |
| *IP address* | 192.168.88.1/24 is set on the bridge |

**Login**

- admin 用户受密码保护

**配置预览**：  
[W60G_Bridge.txt](pathname:///assets/167706793_W60G_Bridge.txt)

## WISP bridge

该配置与 AP 模式下的 PTP Bridge 配置相同，不同之处在于 PTMP 部署时无线模式设置为 ap\_bridge。可使用 MAC 地址直接访问路由器。如果设备连接到已启用 DHCP Server 的网络，则在网桥接口上配置的 DHCP Client 将获取 IP 地址，可使用该 IP 地址访问路由器。

使用此类配置的路由器列表：

- RB 911,912,921,922 - 含 Level4 许可证。
- Groove A, RB 711 A
- BaseBox, NetBox
- mANTBox, NetMetal
- wAP 60G AP - 含 level4 许可证。
- LtAP
- CME

**WISP 网桥模式**

- 无线和 LAN 接口已桥接；

**wlan1 Configuration**

| Setting | Value |
| :-- | :-- |
| *mode* | ap-bridge |
| *band* | 2ghz-b/g/n |
| *tx-chains* | 0;1 |
| *rx-chains* | 0;1 |
| *installation* | outdoor |
| *wpa2* | no |
| *ht-extension* | 20/40mhz-XX |

**wlan2 Configuration**

| Setting | Value |
| :-- | :-- |
| *mode* | ap-bridge |
| *band* | 5ghz-a/n/ac |
| *tx-chains* | 0;1 |
| *rx-chains* | 0;1 |
| *installation* | outdoor |
| *wpa2* | no |
| *ht-extension* | 20/40/80mhz-XXXX |

**LAN Configuration:**

| Setting | Value |
| :-- | :-- |
| *DHCP Client* | enabled on bridge (LAN port) |

**Login**

- admin 用户受密码保护

**配置预览**：  
[WISP_Bridge.txt](pathname:///assets/167706789_WISP_Bridge.txt)

## 交换机 {#switch}

该配置用于设置基本交换机。在 CRS 交换机上，脚本会创建名为 `bridge` 的网桥并启用 RSTP，将所有接口（PPP 和 LTE 接口除外）添加到该网桥，并为网桥设置 IP 地址 192.168.88.1/24。同时禁用 FTP 和 Telnet 服务。该配置不会配置 DHCP server、DHCP client 或防火墙。

该交换机使用与采用 AP router 配置的路由器 LAN 相同的地址 192.168.88.1。在将使用默认配置的交换机连接到此类网络之前，请更改其中一台设备的地址。

使用此类配置的路由器列表：

- FiberBox
- 无无线接口的 CRS

**交换模式**

- 所有接口均处于网桥中。

**Login**

- `admin` 用户受设备上打印的密码保护。该脚本会将该密码标记为已过期，因此 RouterOS 会在首次登录时要求设置新密码。

**配置预览**：  
[switch.txt](pathname:///assets/234914118_switch.txt)

## IP only

当未找到特定配置时，将在 ether1、combo1 或 sfp1 上设置 IP 地址 192.168.88.1/24。

使用此类配置的路由器列表：

- RB 411,433,435,493,800,M11,M33,1100
- CCR、ROSE 数据服务器

**LAN**

| Setting | Value |
| :-- | :-- |
| *IP on etherx* | 192.168.88.1/24 |

**Login**

- admin 用户没有密码。

**配置预览**：  
[ccr.txt](pathname:///assets/234914117_ccr.txt)

## CAP

当设备需要作为由 CAPsMAN 控制的接入点运行时，使用此配置类型：对于搭载 WiFi 软件包（`wifi-qcom`、`wifi-qcom-ac`）的设备，使用 [WiFi CAPsMAN](/docs/wireless/wifi/capsman)；对于搭载 `wireless` 软件包的设备，使用 [CAPsMAN](/docs/wireless/abgn/capsman)。CAP 脚本同时支持这两种软件包。诸如 cAP 之类的设备默认以 AP router 配置启动，只有在重置为 CAPs 模式后才会获得 CAP 配置。

加载 CAP 默认配置后，所有以太网接口都会被添加到网桥 `bridgeLocal`，由 CAPsMAN 管理的无线接口会与这些接口一起加入网桥，并且网桥上会运行一个 DHCP client。无线接口被设置为由 CAPsMAN 管理，CAP 会在网桥上查找 CAPsMAN。如果设备上印有默认密码，则 `admin` 用户受该密码保护。

加载 CAP 配置的方法，请参阅 [RouterOS configuration reset](/docs/getting-started/configuration-management/routeros-configuration-reset)。
