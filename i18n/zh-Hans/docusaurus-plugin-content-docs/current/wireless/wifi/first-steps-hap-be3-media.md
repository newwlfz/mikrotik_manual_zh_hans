---
sidebar_key: "wireless/wifi/first-steps-hap-be3-media"
sidebar_position: 10
title: "hAP be³ Media 入门指南"
description: "hAP be³ Media 快速入门：连接设备，登录，了解默认配置的作用（ether1 上的互联网连接、带 DHCP 的 LAN、防火墙、一个在三个频段上通过多链路操作汇聚的 Wi-Fi 7 SSID 以及一个 IoT SSID），检查互联网连接，使用 /interface/wifi/network 设置你自己的 Wi-Fi 网络和 IoT SSID，并检查已连接的设备。"
tags:
  - 'wifi'
  - 'wifi7'
  - 'hap'
source: https://manual.mikrotik.com/docs/wireless/wifi/first-steps-hap-be3-media
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T14:08:08.082Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "hAP be³ Media 入门指南"
---

**Package:** `wifi-qcom-be`

hAP be³ Media 是一款支持三频 Wi-Fi 7 的家用路由器，频段为 2.4 GHz、5 GHz 和 6 GHz。开箱即用：默认配置通过 `ether1` 将路由器连接到互联网，将其余端口和 Wi-Fi 作为家庭网络提供服务，并通过防火墙提供保护。本指南介绍默认配置的作用，并在 `/interface/wifi/network` 菜单中将默认 Wi-Fi 替换为您自己的网络名称和密码。

有关端口、按钮和电源选项，请参阅 [hAP be³ Media 硬件页面](/hardware/hap-be-media)。

## 连接并登录 {#connect-and-log-in}

1. 将互联网服务提供商的线缆连接到 `ether1`，然后打开路由器电源。
2. 将计算机连接到其他以太网端口之一，或连接到名为 `MikroTik-` 后跟六个字符的 Wi-Fi 网络。Wi-Fi 密码位于路由器贴纸上。
3. 打开 WinBox、WebFig（在网页浏览器中）或 MikroTik 移动应用，然后连接到 `192.168.88.1`。使用贴纸上的密码以 `admin` 身份登录；如果贴纸上未显示路由器密码，请留空。如果 RouterOS 要求设置新密码，请设置一个；后续每次登录都需要该密码。如果 `192.168.88.1` 无响应，请在 WinBox 的 **Neighbors** 中查找路由器，并连接到其 MAC 地址。

本指南中的命令用于终端：在 WinBox 中打开 **New Terminal**。

## 默认配置的作用 {#what-the-default-configuration-does}

- `ether1` 是互联网端口（`WAN` 接口列表）。其上的 DHCP Client 从互联网服务提供商处获取地址。
- `ether2` 到 `ether5` 以及 Wi-Fi 接口位于网桥 `bridge` 中，即家庭网络（`LAN` 接口列表）。路由器在该网桥上具有地址 `192.168.88.1/24`，其 DHCP Server 将 `192.168.88.10` 到 `192.168.88.254` 的地址分配给设备。路由器响应 DNS 查询，也可通过 `router.lan` 访问。
- 防火墙允许家庭网络访问互联网，并丢弃从互联网发往路由器和家庭网络的连接。一条 masquerade 规则（源 NAT）使所有设备在互联网上都使用 `ether1` 的这一个地址。
- Wi-Fi 包含两个网络。`MikroTik-…` 在所有三个射频上运行，这些射频加入一个 MLD 接口 `mld1`（一个合并三个频段的 Wi-Fi 接口）：Wi-Fi 7 设备可以在每个频段上保持链路（Multi-Link Operation）。`MikroTik-…-IoT` 仅在 2.4 GHz 上运行，供智能家居设备使用。

```ros
/interface/wifi/print
```

```text
Flags: M - MASTER; B - BOUND
Columns: NAME, MASTER-INTERFACE, CONFIGURATION.MODE, CONFIGURATION.SSID, 
         CHANNEL.WIDTH
#    NAME      MASTER-INTERFACE  CO  CONFIGURATION.SSID   CHANNEL.WIDTH      
;;; defconf
0  B iot-wifi  wifi1             ap  MikroTik-AE18A6-IoT                     
1  B mld1                            MikroTik-AE18A6                         
2 MB wifi1                       ap  MikroTik-AE18A6      20/40mhz           
;;; DFS channel availability check (1 min)
3 MB wifi2                       ap  MikroTik-AE18A6      20/40/80mhz        
4 MB wifi3                       ap  MikroTik-AE18A6      20/40/80/160/320mhz
```

`wifi1` 是 2.4 GHz 射频，`wifi2` 是 5 GHz 射频，`wifi3` 是 6 GHz 射频。5 GHz 射频可以在需要先进行雷达检查的信道上启动（DFS）；检查结束后才会接受客户端连接。

## 检查互联网连接 {#check-the-internet-connection}

`ether1` 上的 DHCP Client 已获取地址，且路由器能够解析域名：

```ros
/ip/dhcp-client/print proplist=interface,status
:put [:resolve mikrotik.com]
```

```text
Columns: INTERFACE, STATUS
# INTERFACE  STATUS
;;; defconf
0 ether1     bound 

159.148.172.205
```

如果状态一直为 `searching...`，请检查网线，并确认您的运营商是否通过 DHCP 分配地址；其他连接类型请参阅 [PPPoE](/docs/virtual-private-networks/pppoe)。

## 设置 Wi-Fi 网络 {#set-up-your-wi-fi-network}

`/interface/wifi/network` 菜单可一次性为所有射频设置 Wi-Fi：一个条目保存网络名称、安全设置和网桥，RouterOS 会为每个射频创建接口。其 `radio` 子菜单保存射频的设置，例如国家/地区。

默认情况下，Wi-Fi 是在每个接口上配置的，且这些设置的优先级高于网络设置。先创建网络和射频设置，再对射频执行预配（让 RouterOS 重新设置它们）。预配会删除 `wifi1`、`wifi2`、`wifi3`、`mld1` 和 `iot-wifi` 的默认 Wi-Fi 设置，并将你的网络提供给射频，因为默认配置没有预配规则；请参阅[转换为网络管理型 Wi-Fi 或从网络管理型 Wi-Fi 转换](/docs/wireless/wifi/docs/wireless/wifi#converting-tofrom-network-managed-wi-fi)。

请从连接到以太网端口的计算机执行此更改：预配会移除默认的 `MikroTik-…` 网络，连接到这些网络的计算机将失去连接。之后，Wi-Fi 设备会连接到你的新网络。使用默认 IoT 网络的智能家居设备会离线：请在下方为它们添加网络，然后重新将每台设备连接到该网络，通常在该设备自己的应用中进行。运行该命令块前，请将射频条目中的 `country` 设置为所在国家/地区：

```ros
/interface/wifi/network
add ssid=Home security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="change-this-wifi-passphrase" \
    datapath.bridge=bridge
/interface/wifi/network/radio
add configuration.country=Latvia channel.skip-dfs-channels=10min-cac
/interface/wifi/radio
provision [find]
```

- 使用你自己的网络名称和至少 8 个字符的密码短语。`wpa2-psk,wpa3-psk` 可让较旧和较新的设备都能连接。6 GHz 频段仅供 WPA3 设备使用，而使用 Multi-Link Operation 的 Wi-Fi 7 设备会以 WPA3 连接。
- 将 `country` 设置为路由器所在的国家/地区，名称中带空格时加引号，例如 `"United States"`。它决定射频可使用的信道和发射功率。
- `skip-dfs-channels=10min-cac` 让 5 GHz 射频避开需要 10 分钟雷达检测才能使用的信道。
- `datapath.bridge=bridge` 将 Wi-Fi 客户端加入家庭网络。

该网络运行于全部三个射频上，这些射频再次聚合在一个 MLD 接口中。射频现在从网络获取设置；默认的 `MikroTik-…-IoT` SSID 已被移除：

```ros
/interface/wifi/print
```

```text
Flags: M - MASTER; D - DYNAMIC, N - NETWORK; B - BOUND
Columns: NAME, CONFIGURATION.SSID
#     NAME   CONFIGURATION.SSID
0  DB mld1   Home              
1 MDB wifi1  Home              
2 MDB wifi2  Home              
3 MDB wifi3  Home              
```

从现在开始，射频仅从网络获取其 Wi-Fi 设置：请在 `/interface/wifi/network` 中更改 Wi-Fi，而不是在接口上更改。之后如需更改名称或密码短语，请更改网络条目；射频会立即同步，设备将使用新的密码短语重新加入：

```ros
/interface/wifi/network/set [find ssid=Home] \
    security.passphrase="new-passphrase"
```

国家/地区也在射频条目中设置，所有射频会同时更改：

```ros
/interface/wifi/network/radio/set [find] \
    configuration.country="United States"
```

## 为智能家居设备添加网络 {#add-a-network-for-smart-home-devices}

为智能家居设备单独设置一个网络，可以让这些设备的设置保持简单，并让它们的密码与您自己的密码分开。请在 2.4 GHz 无线电上为它们添加网络，不使用 Multi-Link Operation，并采用 WPA2。该网络与您的其他设备位于同一个家庭网络（`bridge`）中：

```ros
/interface/wifi/network
add ssid=Home-IoT labels=2ghz mlo=no \
    security.authentication-types=wpa2-psk \
    security.passphrase="change-this-iot-passphrase" \
    datapath.bridge=bridge
```

`labels=2ghz` 将该网络限制为仅在 2.4 GHz 无线电上使用；RouterOS 会为每个无线电分配一个频段标签。该无线电会立即将新网络作为第二个 SSID 运行，无需配置：

```ros
/interface/wifi/print
/interface/wifi/network/print
```

```text
Flags: M - MASTER; D - DYNAMIC, N - NETWORK; B - BOUND
Columns: NAME, MASTER-INTERFACE, CONFIGURATION.SSID
#     NAME            MASTER-INTERFACE  CONFIGURATION.SSID
0  DB mld1                              Home              
1 MDB wifi1                             Home              
2  DB wifi1-virtual1  wifi1             Home-IoT          
3 MDB wifi2                             Home              
4 MDB wifi3                             Home              

Columns: SSID, LABELS
# SSID      LABELS
0 Home            
1 Home-IoT  2ghz  
```

## 检查已连接的设备 {#check-the-connected-devices}

注册表会显示已连接的设备，DHCP Server 会显示它们的地址：

```ros
/interface/wifi/registration-table/print
/ip/dhcp-server/lease/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, DHCP-ADDRESS, DHCP-HOSTNAME, UPTIME, 
         LAST-ACTIVITY, SIGNAL
#   INTE  SSID  MAC-ADDRESS        DHCP-ADDRESS    DHCP-H  UPTIME  LAS  SIGNAL
0 A mld1  Home  12:B9:D2:57:71:58  192.168.88.254  iPhone  9s      0ms  -64   

Flags: D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS, HOST-NAME, SERVER, STATUS, LAST-SEEN
#   ADDRESS         MAC-ADDRESS        HOST-NAME  SERVER   STATUS  LAST-SEEN
0 D 192.168.88.254  12:B9:D2:57:71:58  iPhone     defconf  bound   7s       
```

Wi-Fi 7 设备连接到 MLD 接口 `mld1`。运行 `/interface/wifi/registration-table/print detail`，可查看其使用的频段和射频。手机在此处显示的 MAC 地址可能与其自身设置中的不同：iPhone 和其他手机为每个网络使用私有地址。详情请参阅[多链路操作](/docs/wireless/wifi/multi-link-operation)。

## 后续步骤 {#next-steps}

- 保持 RouterOS 为最新版本：参阅[软件包](/docs/getting-started/installation-and-upgrade/packages)和[升级 RouterOS](/docs/cli-reference/interface/wifi/capsman/remote-cap/upgrade)。
- 保护路由器：参阅[保护路由器](/docs/getting-started/securing-your-router)。
- 其他 Wi-Fi 设置：参阅[WiFi](/docs/wireless/wifi/docs/wireless/wifi)。
- CLI 参考：[`/interface/wifi/network`](/docs/cli-reference/interface/wifi/network)、[`/interface/wifi/network/radio`](/docs/cli-reference/interface/wifi/network/radio)。
