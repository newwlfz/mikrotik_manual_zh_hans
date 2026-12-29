---
sidebar_key: "wireless/wifi/configuring-standalone-access-point"
sidebar_position: 8
title: "配置独立接入点"
description: "将采用默认配置的 MikroTik Wi-Fi 路由器转换为位于主路由器后方的独立接入点：两个频段使用相同的网络名称和密码短语，为智能家居设备添加额外 SSID，由主路由器分配地址，选择发射功率最高的 5 GHz 信道，并检查客户端是否从主路由器获取地址。"
tags:
  - 'wifi'
  - 'access-point'
  - 'ssid'
source: https://manual.mikrotik.com/docs/wireless/wifi/configuring-standalone-access-point
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "配置独立接入点"
---

**Packages:** `wifi-qcom`, `wifi-qcom-be`

Wi-Fi 路由器是大多数家庭拥有的设备，用于将家庭网络连接到互联网。它有一个用于互联网连接的 WAN 端口，为家庭设备提供 LAN 端口和 Wi-Fi，还有防火墙，以及为家庭设备分配 IP 地址的 [DHCP server](../../network-management/dhcp/server.md)。

接入点（AP）只为现有网络增加 Wi-Fi。它通过以太网线连接到主路由器的 LAN 端口，其以太网端口和 Wi-Fi 接口处于网桥中，并且不运行 DHCP Server：其 Wi-Fi 客户端从主路由器获取地址，就像它们插在路由器的交换机上一样。换言之，Wi-Fi 路由器就是具备更多功能的接入点。

一个接入点并非总能覆盖整个住宅。5 GHz 提供更高的吞吐量和更小的覆盖范围，2.4 GHz 提供更大的覆盖范围和更低的吞吐量。室内接入点配有全向天线，以“甜甜圈”形状向四周发送信号。在无干扰的开阔空间中，其覆盖距离最远约 100 米，而在建筑物内部则短得多：墙壁、管道、金属和水会吸收、反射和散射信号。如果某处信号较弱，请在该位置附近添加一个接入点。

本指南将采用[默认配置](../../getting-started/first-time-configuration.md)的 MikroTik Wi-Fi 路由器转换为这样的接入点。当主路由器来自其他厂商、是 MikroTik Wi-Fi 5 路由器，或是不带 Wi-Fi 的路由器时，请使用本指南。

:::note[独立接入点之间的漫游]
如果接入点使用与主路由器相同的网络名称、安全设置和密码短语，客户端会看到同一个网络，并可在两者之间移动。何时移动完全由客户端自行决定。有些客户端切换顺畅，有些则会停留在信号较差的远端接入点上。有助于客户端移动的标准（802.11r、k 和 v）需要由统一管理的接入点支持：对于多个使用 `wifi-qcom` 的 MikroTik 接入点，请改用 [CAPsMAN](./capsman.md)。
:::

## 开始之前 {#before-you-begin}

- 设备处于默认配置：`ether1` 是互联网端口（`WAN` 列表），其他端口和 Wi-Fi 接口位于网桥 `bridge` 中（`LAN` 列表），该网桥使用地址 `192.168.88.1/24`，并运行 DHCP Server。
- 将接入点的一个 LAN 端口（`ether2` 及以上）连接到主路由器的 LAN 端口。`ether1` 保持未使用。
- 将计算机连接到接入点的另一个 LAN 端口，然后使用 [WinBox](../../management-tools/winbox.md) 从 **Neighbors** 选项卡通过其 MAC 地址登录。最后一步会移除接入点上的地址 `192.168.88.1`，并且当地址更改时，MAC 连接仍可正常工作。
- 记下主路由器 Wi-Fi 的网络名称（SSID）和密码短语。

如果 Wi-Fi 接口在 `/interface/wifi/print` 中带有标志 `D`，则它们由 `/interface/wifi/network` 菜单创建。请在该菜单中设置网络名称、密码短语和任何额外网络，而不是在接口上设置。对于 hAP be³ Media，请参阅 [hAP be³ Media 入门指南](./first-steps-hap-be3-media.md)。

## 设置 Wi-Fi {#set-up-the-wi-fi}

在主路由器上，将两个射频的网络名称、安全设置和密码设置为主路由器上的相同内容。`/interface/wifi/radio/print` 显示哪个接口对应哪个射频；在大多数双频设备上，`wifi1` 为 5 GHz，`wifi2` 为 2.4 GHz。

```ros
/interface/wifi
set [ find default-name=wifi1 ] configuration.mode=ap \
    configuration.country=Latvia configuration.ssid=Home \
    security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="passphrase of the main router" disabled=no
set [ find default-name=wifi2 ] configuration.mode=ap \
    configuration.country=Latvia configuration.ssid=Home \
    security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="passphrase of the main router" disabled=no
```

- `configuration.mode=ap` - 该接口作为接入点运行。
- `configuration.country` - 所在国家或地区。它决定允许的信道和发射功率。
- `configuration.ssid` - 接入点广播的网络名称。漫游时使用主路由器的名称，或在测试时使用其他名称以便区分两者。
- `security.authentication-types` 和 `security.passphrase` - 网络的安全设置。漫游时，使用主路由器的认证类型和密码。

默认配置已将两个 Wi-Fi 接口加入网桥。

### 为智能家居设备添加网络 {#add-a-network-for-smart-home-devices}

要添加另一个网络名称，请在其中一个射频上添加虚拟接口。虚拟接口使用其主接口的信道，不能拥有自己的信道。为智能家居设备设置使用独立密码的单独网络后，日后更改主密码时无需重新设置每个此类设备。其中许多设备仅使用 2.4 GHz 和 WPA2：

```ros
/interface/wifi
add name=wifi-iot master-interface=wifi2 configuration.mode=ap \
    configuration.ssid=Home-IoT security.authentication-types=wpa2-psk \
    security.passphrase="passphrase for smart home devices" \
    datapath.bridge=bridge disabled=no
```

`datapath.bridge=bridge` 会将新接口添加到网桥。该网络属于家庭网络的一部分，而不是单独的访客网络。

## 从主路由器获取地址 {#take-the-address-from-the-main-router}

接入点从主路由器获取自己的地址，并不再自行分配地址：

```ros
/ip/dhcp-client
add interface=bridge
/ip/dhcp-server
disable [find interface=bridge]
/ip/address
remove [find address="192.168.88.1/24"]
```

默认配置中的地址 `192.168.88.1` 已被移除，因为主路由器通常使用相同的地址和网络。现在可通过 DHCP Client 显示的地址以及其 MAC 地址访问接入点。网桥仍保留在 `LAN` 列表中，因此默认防火墙仍接受来自家庭网络的管理访问。

## 检查是否正常工作 {#check-that-it-works}

DHCP Client 从主路由器获取地址：

```ros
/ip/dhcp-client/print where interface=bridge
```

```text
Columns: NAME, INTERFACE, USE-PEER-DNS, ADD-DEFAULT-ROUTE, STATUS, ADDRESS
# NAME     INTERFACE  USE-PEER-DNS  ADD  STATUS  ADDRESS          
1 client2  bridge     yes           yes  bound   192.168.88.199/24
```

当客户端连接时，它会出现在接入点的注册表中。在此输出中，一个客户端连接到了 2.4 GHz 接口：

```ros
/interface/wifi/registration-table/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL, 
         AUTH-TYPE, BAND
#   INTER  SSID  MAC-ADDRESS        UPTIME  LAS  SIGNAL  AUTH-TYPE  BAND   
0 A wifi1  Home  02:00:00:00:02:01  46s     0ms  -37     wpa3-psk   2ghz-ax
```

客户端从主路由器的 DHCP Server 获取地址：在主路由器的 DHCP 租约中查找其 MAC 地址。

## 增大 5 GHz 覆盖范围 {#increase-the-5-ghz-range}

允许的发射功率取决于国家和频率范围。`reg-info` 显示某个国家的限制：

```ros
/interface/wifi/radio/reg-info country=Latvia 0
```

```text
  ranges: 2402-2482/20dBm/40MHz            
          5170-5250/23dBm/160MHz/indoor    
          5250-5330/23dBm/160MHz/indoor/dfs
          5490-5730/30dBm/160MHz/dfs       
          5735-5875/14dBm/80MHz            
```

使用拉脱维亚国家配置文件时，`5490-5730` 允许最高功率，为 30 dBm。`5735-5875` 仅允许 14 dBm，覆盖范围更小。

这些数值是 EIRP：即发射功率加上天线增益。天线增益越高，RouterOS 设置的发射功率越低，使 EIRP 保持在限制范围内。对于内置天线，这一过程自动完成。允许的 EIRP 越高，信号越强，覆盖范围越大。

功率最高的范围可能是 DFS 信道（`dfs`）：接入点在启用这些信道前会检测雷达，并在检测到雷达时离开该信道。

要仅使用功率最高的频段：

```ros
/interface/wifi
set [ find default-name=wifi1 ] channel.frequency=5490-5730
```

国家配置文件 `Superchannel` 对发射功率没有软件限制。仅限在受控环境中使用，或在所在地区获得特别许可后使用。可将其与较低的 `configuration.tx-power` 组合，以自行设置功率。

所有参数请参阅 [/interface/wifi CLI 参考](/docs/wireless/wifi/docs/cli-reference/interface/wifi)。
