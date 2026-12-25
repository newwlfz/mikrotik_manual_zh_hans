---
title: "配置无线中继器"
description: "本指南介绍如何使用 MikroTik RouterOS 的 wifi-qcom 软件包配置无线中继，详细说明双频接口（2.4 GHz 和 5 GHz）的设置步骤、SSID 管理、安全设置，以及漫游行为和距离限制等故障排查注意事项。"
tags:
  - 'wifi'
  - 'repeater'
  - 'station-mode'
source: https://manual.mikrotik.com/docs/7.25/wireless/wifi/configuring-repeater
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "配置无线中继器"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

**软件包：** `wifi-qcom`

:::info
本指南适用于运行 `wifi-qcom` 软件包/驱动程序的 802.11 AX 设备。
:::

WiFi 覆盖范围有限。AP（广播 Wi-Fi 网络的设备）工作在 2.4 和/或 5 GHz 频率。5 GHz 网络可提供更高的吞吐量，但覆盖范围较小。2.4 GHz 网络可确保更好的覆盖，但吞吐量较低。

室内 AP 通常配备全向天线（可在 AP 周围以“甜甜圈”形状 360° 广播信号）。对于室内和短距离室外安装，使用这种天线非常理想。使用配备全向天线的普通家用 AP，在“理想”的无干扰视距环境中，最远可达约 ±100 米；在建筑物内部，这一距离会大幅缩短。混凝土、管道、金属、水……以及各种其他不同材料都会影响室内的 WiFi。有些物体会吸收信号，有些会使其偏转，有些会使其发生衍射，还有些会使其散射。

考虑到这一点，单个 AP/路由器并不总能覆盖所需的范围，因此需要安装额外的 AP。

为了获得尽可能高的吞吐量，每个 AP 都应通过以太网线缆连接到主网络。但是！出于种种原因……并不总能将线缆从 AP 布设到主路由器，最可能的原因是为了美观。

这正是“**中继器**”或“**扩展器**”能够发挥作用的地方。

扩展器/中继器的作用是：以“客户端”（client）或“站点”（station）的身份与主路由器建立 Wi-Fi 连接，将该连接用作上行链路，同时广播扩展器自身的 WiFi 网络。

:::info
**Throughput!**

当设备用作扩展器时，其吞吐量至少会减半。

一半资源用于与路由器保持持续连接，另一半则留给重传使用。这会使整体空口时间翻倍。

另外！由于扩展器安装在与主路由器有一定距离的位置……随着距离增加，WiFi 吞吐量会进一步降低。
:::

:::info
**Roaming!**

如果你从路由器设置中复制 SSID 名称，并将扩展器配置为广播相同的 SSID 名称 → 漫游将完全取决于客户端。

漫游是指客户端设备在多个使用相同 WiFi 名称的 AP 之间切换。有一些标准可以帮助“加速”和“平滑”这一切换过程（例如 802.11 r/k/v），但遗憾的是，在此类部署中无法使用它们，因此“漫游”还是“不漫游”完全由客户端决定。不同厂商实现了不同的算法，来决定客户端设备应该如何以及何时切换。

请牢记这一点！一些设备具备良好的算法（决策能力），能够正常漫游，而另一些设备则可能一直连接到信号较差的、距离最远的 AP 上。
:::

## 中继器设置 {#repeater-setup}

:::info
**使用哪个频率？**

双频路由器和接入点从一开始就应该有两个 Wi-Fi 接口 → wifi1 和 wifi2，分别代表 5 GHz 和 2.4 GHz 频率。对于中继器设置，需要将一个接口转换为 **station** 接口（它将作为另一个网络的客户端），而另一个接口应设置为 **ap** 模式（这将允许设备广播自己的网络）。

如果将 2.4 GHz 用作 **station** 接口，可以增加中继器的安装距离，但也会降低可获得的吞吐量。如果将 5 GHz 用作 **station** 接口，则会缩小覆盖范围，但提高吞吐量。
:::

:::warning
由于我们将更改 Wi-Fi 和端口相关配置，建议通过以太网端口/网线并使用 MAC 地址连接设备的设置。您可以使用 [Winbox](../../management-tools/winbox.md) 的“Neighbors”选项卡，然后双击列表中设备的 MAC 地址。这样，稍后更改接口相关设置时就不会失去访问权限。
:::

在本示例中，我们希望将 wifi2 (2.4 GHz) 用作“station”接口，同时让 wifi1 (5 GHz) 广播中继器自身的 SSID（并且也可能通过 2.4 GHz 重新广播路由器的 SSID）：

![](/img/bc62e140b589d78a.webp)

整体配置：

```ros
/interface/wifi
set [ find default-name=wifi2 ] configuration.mode=station-bridge configuration.country=Latvia .ssid=router.ssid.2 disabled=no security.authentication-types=wpa2-psk .passphrase=router.password
set [ find default-name=wifi1 ] configuration.mode=ap configuration.country=Latvia .ssid=router.ssid.5 disabled=no security.authentication-types=wpa2-psk .passphrase=router.password
add configuration.mode=ap .ssid=router.ssid.2 disabled=no master-interface=wifi2 name=wifi3 security.authentication-types=wpa2-psk .passphrase=router.password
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
set [ find default-name=wifi2 ] configuration.mode=station-bridge .ssid=router.ssid.2 disabled=no security.authentication-types=wpa2-psk .passphrase=router.password
```

- `configuration.mode=station-bridge` → 选择 [station 模式](../user-guides/wireless-station-modes.md)。

:::info
**应使用哪种 station 模式？**

对于 **MikroTik Wi-Fi 6 AX**（使用 `wifi-qcom` 软件包/驱动的路由器）到 **MikroTik Wi-Fi 6 AX**（使用 `wifi-qcom` 软件包/驱动的中继器/station）的连接，请使用 **`station-bridge`** 模式。

对于 **3rd-party-vendor** 或 **MikroTik 旧版 WiFi 5 AC 及以下**（路由器）到 **Wi-Fi 6 AX**（中继器）的连接，请使用 **`station-pseudobridge`** 模式。

`station-pseudobridge` 的作用类似于“网络地址转换”，但转换的是 MAC 地址。使用此模式时，如果有多台设备连接到中继器，并且它们都访问互联网，路由器会看到所有这些访问尝试都来自同一个 MAC 地址。基本上，所有客户端设备都会隐藏在一个 MAC 地址之后，这可能会引发网络问题。不建议使用此模式，但在这种情况下，没有其他选择。

此外，在旧版 MikroTik 设备上使用 `station-pseudobridge` 时，请确保该旧版设备已使用命令 `/interface/bridge/set protocol-mode=none` 在其网桥端口上禁用 [RSTP](../../bridging-and-switching/user-guides/spanning-tree-protocol.md)。否则，RSTP 可能引发 DHCP-client 功能问题，以及通过网桥端口传递 IP 地址的问题。
:::

- `configuration.country=Latvia` → 选择实际所在的国家/地区，以免违反任何法规（您所在国家/地区的“法律”）。不同的国家/地区配置文件针对不同频率范围允许的输出功率不同。
- `ssid=router.ssid.2` → 这是路由器广播的 2.4 GHz SSID 网络名称（中继器应连接到此网络）。
- `security.authentication-types=wpa2-psk` → 选择主路由器使用的认证类型。
- `passphrase=router.password` → 配置主路由器网络的密码。该密码是在路由器设置中配置的密码。

### 5 GHz 接口配置 {#5-ghz-interface-configuration}

```ros
/interface/wifi
set [ find default-name=wifi1 ] configuration.mode=ap configuration.country=Latvia .ssid=router.ssid.5 disabled=no security.authentication-types=wpa2-psk .passphrase=router.password
```

- `configuration.mode=ap` → 将接口配置为在“接入点”模式下工作。
- `configuration.country=Latvia` → 选择实际所在的国家/地区，以免违反相关法规（本国的“法律”）。不同国家/地区的配置文件在不同频率范围内允许的输出功率不同。
- `ssid=router.ssid.5` → 配置无线网络名称（SSID），中继器需要重新广播该名称。它可以与主路由器使用的网络名称相同，也可以使用不同的名称。测试时最好使用“唯一”的名称，以便区分各个网络。若要实现“客户端漫游”，请使用路由器设置中完全相同的 WiFi 名称。
- `security.authentication-types=wpa2-psk` → 选择要使用的认证类型。若要实现“客户端漫游”，请使用路由器设置中完全相同的认证类型。
- `passphrase=router.password` → 设置中继器 WiFi 网络的密码。若要实现“客户端漫游”，请使用路由器设置中完全相同的密码。

### 可选步骤 - 添加虚拟接口 {#optional-step---adding-virtual-interface}

如果希望扩展器使用两个频率重新广播无线网络（例如 `wifi2` 保留给 `mode=station-bridge`，只剩下 `wifi1` 用于 `mode=ap`），请在 `station` 接口之上创建虚拟接口：

```ros
/interface/wifi
add configuration.mode=ap .ssid=router.ssid.2 disabled=no master-interface=wifi2 name=wifi3 security.authentication-types=wpa2-psk .passphrase=router.password
```

- `configuration.mode=ap` → 确保其作为“接入点”接口工作。
- `ssid=router.ssid.2` → 配置无线网络名称（SSID），中继器需要重新广播该名称。若要实现“客户端漫游”，请使用路由器设置中完全相同的 WiFi 名称。
- `master-interface=wifi2` → 指定“虚拟”接口所“依附”的接口（即指定在哪个接口之上创建）。选择用作 `station` 接口的那个接口。
- `name=wifi3` → 为虚拟接口命名。
- `security.authentication-types=wpa2-psk` → 选择要使用的认证类型。若要实现“客户端漫游”，请使用路由器设置中完全相同的认证类型。
- `passphrase=router.password` → 设置中继器 WiFi 网络的密码。若要实现“客户端漫游”，请使用路由器设置中完全相同的密码。

:::info
虚拟接口将使用与 `station` 接口连接路由器时完全相同的频率信道。该接口的 Wi-Fi 频率信道无法更改。
:::

### 桥接与列表 {#bridging-and-listing}

[将所有端口加入网桥](../../bridging-and-switching.md#example-1)（Ethernet、Wi-Fi 和虚拟 Wi-Fi 接口）：

```ros
/interface/bridge
add auto-mac=no comment=defconf name=bridge
/interface/bridge/port
add interface=all bridge=bridge 
```

并确保网桥被列为“LAN”接口（`/interface list member add comment=defconf interface=bridge list=LAN`），以免防火墙规则阻止对扩展器管理的访问：

```ros
/interface/list/member
add comment=defconf interface=bridge list=LAN
```

当然，前提是您已在主路由器上添加了适当的防火墙和访问限制。否则，请对其进行限制。

### DHCP

```ros
/ip/dhcp-client
add interface=bridge
```

在网桥接口上应用 [DHCP-client](../../network-management/dhcp/client.md#configuration-examples)，使中继器本身及其连接的所有客户端都从主路由器获取 IP 地址。

禁用 [DHCP-server](../../network-management/dhcp/server.md) 功能。

### Address

如果您的路由器网络使用相同的子网，请删除或禁用默认配置网桥所分配的 [IP Address](../../getting-started/networking-fundamentals.md#address-configuration)，以免它与网关 IP 发生“冲突”。
