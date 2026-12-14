---
title: "Configuring standalone access point"
description: 'This guide provides instructions for configuring standalone access points (APs) using MikroTik RouterOS''s wifi-qcom package, detailing setup steps for 2.4/5 GHz networks, antenna selection, and bridge configurations while warning against limitations in roaming without CAPSMAN management.'
tags:
  - 'wifi'
  - 'access-point'
  - 'ssid'
source: https://manual.mikrotik.com/docs/7.24/wireless/wifi/configuring-standalone-access-point
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T07:39:57.582Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**软件包：** `wifi-qcom`

:::info
本指南适用于运行 `wifi-qcom` 软件包/驱动程序的 802.11 AX 设备。
:::

Wi-Fi 设备可以扮演不同的角色。几乎每个家庭都有的最常见设备称为 Wi-Fi 路由器。典型的 Wi-Fi 路由器通常具有 WAN 端口（用于连接 ISP）、LAN 端口（用于本地 PC、有线打印机等）以及 WLAN 网络（Wi-Fi 网络）。路由器也称为“网关”和“防火墙”，因为它们充当本地网络客户端通往互联网的“入口”（这些设备会将连接到 LAN 的客户端“隐藏”在其后方并保护它们）。

:::info
路由器是防火墙/网关设备，其上连接有 ISP 线缆，受[防火墙保护](/docs/firewall-and-quality-of-service/firewall)，并启用了 [DHCP-server](/docs/network-management/dhcp#dhcp-server) 功能（该功能为通过无线和有线方式连接的 LAN 客户端提供 IP 地址）。
:::

Wi-Fi 设备的另一种角色称为“接入点”，简称“AP”。这类设备通常通过以太网连接（连接到路由器的 LAN 端口）连接到主“路由器/网关/防火墙”；它们不受防火墙保护，也不启用 DHCP-server 功能（它们不提供 IP 地址）。AP 的所有 Wi-Fi 和 LAN 接口/端口均已桥接，因此 AP 从路由器连接中“获取” IP 地址，并将其“传递”给连接到 AP 的客户端（充当“layer2”网桥/交换机）。

:::info
接入点是“网桥”设备，通过以太网线缆连接到路由器；它们不受[防火墙保护](/docs/firewall-and-quality-of-service/firewall)，并且已禁用 [DHCP-server](/docs/network-management/dhcp#dhcp-server) 功能（它们将来自路由器的 DHCP 请求“桥接”到 AP 的客户端）。
:::

换言之，**Wi-Fi 路由器** **就是** **一种具备附加功能的 AP**。

AP（用于发射 Wi-Fi 网络的设备）工作在 2.4 和/或 5 GHz 频率上。5 GHz 网络可显著提高吞吐量，但覆盖范围较小。2.4 GHz 网络可确保更好的覆盖，但吞吐量较低。

室内 AP 通常配备全向天线（可在 AP 周围以“甜甜圈”形状 360° 广播信号）。对于室内和短距离室外安装，使用这种天线非常理想。使用配备全向天线的普通家用 AP，在“理想”的无干扰视距环境中，最远可达约 ±100 米；在建筑物内部，这一距离会大幅缩短。混凝土、管道、金属、水……以及各种其他不同材料都会影响室内的 WiFi。有些物体会吸收信号，有些会使其偏转，有些会使其发生衍射，还有些会使其散射。

因此，单个 AP/路由器并不总能覆盖所需范围，此时需要安装额外的 AP。也就是说，如果家中某个位置的 Wi-Fi 信号较差或完全没有信号，请考虑在更靠近该位置的地方安装新的 AP。

:::warning
**本指南适用于**“基础”或所谓的**“独立”AP 配置**。如果您使用的是第三方厂商的 Wi-Fi 路由器（非 MikroTik）、旧款 Wi-Fi 5（AC）MikroTik 路由器，或者之前的配置中完全没有 Wi-Fi AP，则可以使用本指南。

**对于使用 `wifi-qcom` 软件包/驱动程序的 AP 配置，请使用 [CAPsMAN 管理](/docs/wireless/wifi/capsman)**，因为它启用 802.11 r/k/v 漫游标准，可使客户端切换更平滑。
:::

:::note
**非 802.11 r/k/v 漫游！**

在“独立”AP 部署中，如果只是从路由器设置中复制 SSID 名称，并将 AP 配置为广播相同的 SSID 名称 → 漫游将完全取决于客户端。

漫游是指客户端设备在使用相同 WiFi 名称的不同 AP 之间切换。有一些标准可以帮助“加速”并“平滑”这一切换（例如 802.11 r/k/v），但遗憾的是，在此类部署中无法使用它们（因为没有“管理”设备），因此，“漫游”还是“不漫游”完全由客户端决定。不同厂商实现了不同的算法，用来决定客户端设备应如何以及何时切换。

请记住这一点！一些具有良好算法（决策能力）的设备会正常漫游，而另一些设备则可能一直连接到信号较差（距离最远）的 AP。
:::

MikroTik 的大多数 Wi-Fi 设备（即使不是全部）出厂时已预配置为[“路由器”角色](/docs/getting-started/first-time-configuration)。本指南将介绍如何将其转换为独立 AP 角色设备（二层桥接 AP）。

## 接入点设置 {#access-point-setup}

:::warning
由于需要更改 Wi-Fi 和端口相关配置，建议使用 MAC 地址，通过以太网端口/网线连接到设备进行设置。您可以使用 [Winbox](/docs/management-tools/winbox) 的“Neighbors”选项卡，然后双击列表中设备的 MAC 地址。这样，之后更改接口相关设置时，就不会失去访问权限。
:::

整体配置：

```ros
/interface/wifi
set [ find default-name=wifi2 ] configuration.mode=ap configuration.country=Latvia .ssid=router.ssid.2 disabled=no security.authentication-types=wpa2-psk .passphrase=router.password
set [ find default-name=wifi1 ] configuration.mode=ap configuration.country=Latvia .ssid=router.ssid.5 disabled=no security.authentication-types=wpa2-psk .passphrase=router.password
add configuration.mode=ap .ssid=guest.ssid.2 disabled=no master-interface=wifi2 name=wifi3 security.authentication-types=wpa2-psk .passphrase=guest.password
/interface/list
add comment=defconf name=WAN
add comment=defconf name=LAN
/interface/bridge
add auto-mac=no comment=defconf name=bridge
/interface/bridge/port
add interface=all bridge=bridge 
/interface/list/member
add comment=defconf interface=bridge list=LAN
/ip/dhcp-client
add interface=bridge
```

### 2.4 GHz 接口配置 {#24-ghz-interface-configuration}

```ros
/interface/wifi
set [ find default-name=wifi2 ] configuration.mode=ap configuration.country=Latvia .ssid=router.ssid.2 disabled=no security.authentication-types=wpa2-psk .passphrase=router.password
```

- `configuration.mode=ap` → 将接口配置为以“接入点”模式工作。
- `configuration.country=Latvia` → 选择你实际所在的国家/地区，以免违反任何法规（你所在国家的“法律”）。不同的国家/地区配置文件在不同频率范围内允许的发射功率不同。
- `ssid=router.ssid.2` → 配置无线网络名称（SSID），AP 需要广播该名称。它可以与主路由器使用的网络名称相同，也可以使用不同的名称。测试时最好使用“唯一”的名称，以便区分各个网络。若要实现“客户端漫游”，请使用路由器设置中完全相同的 WiFi 名称。
- `security.authentication-types=wpa2-psk` → 选择要使用的认证类型。若要实现“客户端漫游”，请使用路由器设置中完全相同的认证类型。
- `passphrase=router.password` → 设置 AP 的 WiFi 网络密码。若要实现“客户端漫游”，请使用路由器设置中完全相同的密码。

### 5 GHz 接口配置 {#5-ghz-interface-configuration}

```ros
/interface/wifi
set [ find default-name=wifi1 ] configuration.mode=ap configuration.country=Latvia .ssid=router.ssid.5 disabled=no security.authentication-types=wpa2-psk .passphrase=router.password
```

- `configuration.mode=ap` → 将接口配置为“接入点”模式。
- `configuration.country=Latvia` → 选择你实际所在的国家，以免违反任何法规（你所在国家的“法律”）。不同国家的配置文件在不同频率范围内允许的发射功率不同。
- `ssid=router.ssid.5` → 配置 AP 需要广播的无线网络名称（SSID）。该名称可以与主路由器使用的网络名称相同，也可以不同。测试时最好使用“唯一”的名称，以便区分网络。要实现“客户端漫游”，请使用路由器设置中完全相同的 Wi-Fi 名称。
- `security.authentication-types=wpa2-psk` → 选择要使用的认证类型。要实现“客户端漫游”，请使用路由器设置中完全相同的认证类型。
- `passphrase=router.password` → 设置 AP 的 Wi-Fi 网络密码。要实现“客户端漫游”，请使用路由器设置中完全相同的密码。

#### **增大 5 GHz 覆盖范围** {#increasing-5-ghz-range}

Wi-Fi 设备的发射功率受当地主管部门监管。不同国家的不同频率范围可能具有不同的允许发射功率。你可以使用以下命令检查哪些限制适用于你的国家配置文件：

```ros
/interface/wifi/radio/reg-info country=Latvia 0      
  ranges: 2402-2482/20dBm/40MHz   
          5170-5250/23dBm/160MHz/indoor    
          5250-5330/23dBm/160MHz/indoor/dfs
          5490-5730/30dBm/160MHz/dfs     
          5735-5875/14dBm/80MHz 
```

从表中可以看出，在信道 `5490-5730` 上（使用“Latvia”国家配置文件）可获得的最高功率为 `30 dBm`。

本表中的“dBm”表示“允许的 EIRP”（EIRP=Tx power + 天线增益）。为了不违反任何法规和“法律”，设备的天线增益越大，所设置的 Tx power 就越低（如果设备带有内置天线，此过程将**自动**进行），以匹配允许的“EIRP”值。

另请注意，最高“EIRP”的信道可能是“DFS”信道（这意味着如果在该信道上检测到雷达，广播将停止）。这一点需要留意！

根据这些信息和上表可知，最好避免使用 `5735-5875` 频段，因为该频段仅允许 `14 dBm`。

信道允许的 EIRP 越大，可用的输出功率就越大，信号就越强，可覆盖的距离也越远。

:::info
请注意，有一个名为 `Superchannel` 的国家配置文件。在此配置文件中，不会对输出功率施加软件限制。此模式仅应在受控环境中使用，或在已获得所在地区特别许可的情况下使用。可将此模式与设置中降低后的 Tx power 值结合，以获得“自定义”输出功率。
:::

要设置信道或范围，请执行以下命令：

```ros
/interface/wifi
set [ find default-name=wifi1 ] channel.frequency=5490-5730
```

### 可选步骤 - 添加虚拟接口 {#optional-step---adding-virtual-interface}

如果要创建额外网络（额外的 SSID 名称），可以在另一个接口之上创建 `virtual` 接口：

```ros
/interface/wifi
add configuration.mode=ap .ssid=guest.ssid.2 disabled=no master-interface=wifi2 name=wifi3 security.authentication-types=wpa2-psk .passphrase=guest.password
```

- `configuration.mode=ap` → 确保其作为“接入点”接口运行。
- `ssid=guest.ssid.2` → 配置 AP 需要广播的无线网络名称（SSID）。要使“客户端漫游”生效，请使用与路由器设置中完全相同的 WiFi 名称。
- `master-interface=wifi2` → 指定以哪个接口作为“virtual”接口的基础（即指定在哪个接口之上创建它）。
- `name=wifi3` → 为虚拟接口命名。
- `security.authentication-types=wpa2-psk` → 选择要使用的认证类型。要使“客户端漫游”生效，请使用与路由器设置中完全相同的认证类型。
- `passphrase=guest.password` → 设置 AP 的 WiFi 网络密码。要使“客户端漫游”生效，请使用与路由器设置中完全相同的密码。

:::info
虚拟接口将使用与 `master` 接口完全相同的频率信道。此接口的 Wi-Fi 频率信道无法更改。
:::

### 桥接与列表 {#bridging-and-listing}

[Bridge all ports](/docs/bridging-and-switching#example-1):

```ros
/interface/bridge
add auto-mac=no comment=defconf name=bridge
/interface/bridge/port
add interface=all bridge=bridge 
```

And ensure that the bridge is listed as a "LAN" interface (`/interface list member add comment=defconf interface=bridge list=LAN`), so that the firewall rules do not block access to the AP's management:

```ros
/interface/list/member
add comment=defconf interface=bridge list=LAN
```

That is, of course, if you have proper firewall and access restrictions added on the main router. Otherwise, restrict it.

### DHCP

```ros
/ip/dhcp-client
add interface=bridge
```

Apply [DHCP-client](/docs/network-management/dhcp#configuration-examples) on top of the bridge interface, so that the AP itself and all its connected clients get IP addresses from the main router.

Disable [DHCP-server](/docs/network-management/dhcp#dhcp-server) functionality.

### Address

Remove/disable the default configuration bridge-assigned [IP Address](/docs/getting-started/networking-fundamentals#address-configuration), in case your router's network uses the same subnet, so that it does not "conflict" with the gateway IP.
