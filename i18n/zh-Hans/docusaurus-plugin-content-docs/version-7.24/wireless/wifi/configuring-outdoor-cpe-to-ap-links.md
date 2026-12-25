---
title: "配置室外 CPE 到 AP 链路"
description: "本指南介绍如何使用 MikroTik RouterOS 的 `wifi-qcom` 软件包配置室外 CPE 到 AP 的 Wi-Fi 链路，涵盖频率选择、国家/地区法规、AP 模式设置、安全性以及远距离连接的距离考量。"
tags:
  - 'wifi'
  - 'ap-configuration'
source: https://manual.mikrotik.com/docs/7.24/wireless/wifi/configuring-outdoor-cpe-to-ap-links
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "配置室外 CPE 到 AP 的链路"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

**软件包：** `wifi-qcom`

众所周知，室内接入点的 Wi-Fi 覆盖范围是有限的。它主要受当地法规影响，这些法规会限制设备的发射功率（具体取决于使用哪个频率信道）。典型的室内 Wi-Fi 连接建立在 AP（接入点）与客户端（站点）设备（智能手机、笔记本电脑等）之间。

室内 AP 通常配备全向天线（这种天线可使信号以“甜甜圈”形状围绕 AP 广播），其天线增益相对较低。对于室内和短距离室外安装，使用这种天线非常合适。使用配备全向天线的简单家用 AP，在“理想”的无干扰视距环境中，可实现最远 ±100 米的距离；而在建筑物内部，该距离会进一步大幅缩短。

但是！如果提高 AP 的天线增益，并以更小的角度将信号“定向”到特定目标（而不是以 360° 广播信号），就可以建立距离远得多的连接（前提是站点设备位于定向角度内）。室外远距离 AP 和 CPE 正是在这种场景下发挥作用。它们能够建立跨越数公里距离的 Wi-Fi 连接。

长距离连接需要一台运行在“AP”模式的设备，以及一台运行在“station”模式的客户端设备。单个 AP 可以连接多个 station。

:::info
本指南适用于运行 `wifi-qcom` 软件包/驱动程序的 802.11 AX 设备。
:::

## AP 设置 {#ap-setup}

### 频率选择 {#frequency-selection}

如简介所述，Wi-Fi 设备的发射功率由当地主管部门监管。不同国家的不同频段可能具有不同的允许功率。使用以下命令可以查看适用于您的国家配置文件的限制：

```ros
/interface/wifi/radio/reg-info country=Latvia 0           
  ranges: 2402-2482/20dBm/40MHz            
          5170-5250/23dBm/160MHz/indoor    
          5250-5330/23dBm/160MHz/indoor/dfs
          5490-5730/30dBm/160MHz/dfs       
          5735-5875/14dBm/80MHz 
```

从表中可以看出，在信道 `5490-5730` 上（使用“Latvia”国家配置文件）可获得的最高功率为 `30 dBm`。

表中显示的“dBm”表示“允许的 EIRP”（EIRP=发射功率 + 天线增益）。为避免违反任何法规和“法律”，设备的天线增益越高，设置的发射功率就越低（如果设备带有内置天线，则此过程会**自动**进行），以匹配允许的“EIRP”值。

另请注意，最高“EIRP”的信道可能是“DFS”信道（这意味着如果在该信道上检测到雷达，广播将停止）。这一点需要留意！

根据这些信息和上表可知，最好避免使用 `5735-5875` 频段，因为该频段仅允许 `14 dBm`。

信道允许的“EIRP”越高 = 可用输出功率越大 = 信号越强 = 可达到的距离越远。

:::note
请注意，有一个名为“Superchannel”的国家配置文件。在此配置文件中，输出功率不受软件限制。此模式仅应在受控环境中使用，或者您所在地区已获得特别许可时使用。您可以将其与在设置中直接“降低”Tx power 值相结合，以获得“自定义”输出功率。
:::

此外，从频率方面来说，请记住信道宽度越小，干扰越少，可达到的距离越远。也就是说，若需要更远的距离，请使用 20 MHz。

### WiFi 接口配置 {#wifi-interface-configuration}

要配置 AP 模式，请执行以下命令：

```ros
/interface/wifi
set [ find default-name=wifi1 ] channel.frequency=5500 configuration.country=Latvia .mode=ap .ssid=input_your_SSID_here security.authentication-types=wpa2-psk .passphrase=input_your_password_here channel.width=20mhz
```

- `channel.frequency` → 选择 AP 运行的频率信道。如果要使用“automatic”信道选择，可以跳过此项。
- `configuration.country` → 应用国家配置文件，使设备符合发射功率法规。
- `.mode=ap` → 将 WiFi 接口设置为以“接入点”模式运行。
- `.ssid=input_your_SSID_here` → 配置 AP 将要广播的 SSID 名称。
- `security.authentication-types=wpa2-psk` → 指定要支持的认证类型。
- `.passphrase=input_your_password_here` → 设置该 SSID 的密码。

:::warning
如果链路长度超过 2km，还需要额外配置“distance”参数。该设置对 `wifi-qcom-ac` 驱动程序无效。
:::

- `configuration.distance=distance_in_km` → 以公里为单位设置最大链路距离。该值应反映设备到最远 AP 或 station 的距离。未配置该值时，可使用 2 km 链路。
- `channel.width=20mhz` → 设置信道宽度。信道宽度越小，传输距离越远（干扰越少）。

### 其他需要考虑的设置 {#other-settings-to-consider}

#### 场景 #1 {#scenario-1}

如果拓扑中已有负责为网络分配 IP 地址的 DHCP 服务器，并且希望将 AP 部署在其后方：

![](/img/fbef14d774a94c76.webp)

1. 确保 AP 已添加[网桥接口](../../bridging-and-switching.md#example)，并且所有 Ethernet 和 WiFi 端口[都属于该接口](../../bridging-and-switching.md#example-1)。
2. 在该网桥上配置 [DHCP 客户端](../../network-management/dhcp.md#dhcp-client)，或者改为静态添加 [IP 地址](../../getting-started/networking-fundamentals.md#address-configuration) 和 [默认路由](../../user-guides/routing-and-networking-protocols/routing-decision.md#default-route)。
3. 如有需要，更改[接口列表成员](../../system-information-and-utilities/interface-lists.md)的角色。

#### 场景 #2 {#scenario-2}

如果希望由 AP 自身为站点充当 DHCP 服务器：

![](/img/9114f213f2546935.webp)

1. 将以太网端口配置为上行链路/WAN 端口，即为以太网接口设置 [DHCP-client](../../network-management/dhcp.md#dhcp-client) 或 [静态 IP](../../getting-started/networking-fundamentals.md#address-configuration)，设置默认[路由](../../user-guides/routing-and-networking-protocols/routing-decision.md)，并在 [interface list](../../system-information-and-utilities/interface-lists.md) 设置中将该端口归类为“WAN”端口。
2. 在 WiFi 接口（或 WiFi 端口所属的网桥）上设置 [DHCP-server](../../network-management/dhcp.md#dhcp-server)，并为该接口添加相应的 [IP 地址](../../getting-started/networking-fundamentals.md#address-configuration)。

## 站点设置 {#station-setup}

### WiFi 接口配置 {#wifi-interface-configuration-1}

配置 station 模式时，请运行以下命令：

```ros
/interface/wifi
set [ find default-name=wifi1 ] channel.frequency=5500 configuration.country=Latvia .mode=station .ssid=input_your_SSID_here security.authentication-types=wpa2-psk .passphrase=input_your_password_here
```

- `channel.frequency` → 选择 AP 使用的频率信道。如果希望使用“automatic”信道选择，可以跳过此项。
- `configuration.country` → 应用国家配置，使设备遵循发射功率法规。
- `.mode=station` → 将 WiFi 接口设置为在“station”模式下运行。
- `.ssid=input_your_SSID_here` → 输入 AP 正在广播的 SSID 名称。
- `security.authentication-types=wpa2-psk` → 指定要支持的认证类型。
- `.passphrase=input_your_password_here` → 设置 AP 要求的密码。

:::warning
如果链路长度超过 2km，则还必须额外配置“distance”参数。该参数对 `wifi-qcom-ac` 驱动程序无效。
:::

- `configuration.distance=distance_in_km` → 设置最大链路距离，单位为千米。该值应反映设备到最远 AP 或 station 的距离。未配置该值时，可使用 2 km 的链路。

### 其他需要考虑的设置 {#other-settings-to-consider-1}

#### 场景 #1 {#scenario-1-1}

场景：将 Station 的 WiFi 接口归类为“WAN”接口，从而使 Station 的客户端隐藏在 [NAT](../../firewall-and-quality-of-service/firewall/nat.md) 之后。这是应用于大多数 CPE 设备的出厂配置。

此类拓扑的示例如下：

![](/img/f962c200f2e841f3.webp)

此类设置要求 CPE 满足以下条件：

1. 在 [interface list members](../../system-information-and-utilities/interface-lists.md) 菜单中，将 WiFi 接口归类为“WAN”端口。
2. 在“other/ethernet”接口上运行 [DHCP-server](../../network-management/dhcp.md#dhcp-server)（建议确保 AP 的 DHCP server 与 Station 的 DHCP server 网络不使用同一子网，否则可能导致三层/路由问题）。
3. 为 WiFi 接口配置 [DHCP-client](../../network-management/dhcp.md#dhcp-client) 或 [静态 IP](../../getting-started/networking-fundamentals.md#address-configuration)，并配置[默认路由](../../user-guides/routing-and-networking-protocols/routing-decision.md)。
4. 在 WiFi 设置中配置 [`mode=station`](../user-guides/wireless-station-modes.md#mode-station)。

#### 场景 #2 {#scenario-2-1}

在该场景中，可以桥接 station 的端口，从而使 CPE 本身以及 CPE 的所有客户端都从 AP 获取 DHCP 地址。

此类拓扑的示例如下：

![](/img/3ede6b8ead1ad35b.webp)

此类设置要求 CPE 满足以下条件：

1. 将所有端口（WiFi 和 Ethernet）加入同一个[网桥接口](../../bridging-and-switching.md#example)。
2. 在[接口列表成员](../../system-information-and-utilities/interface-lists.md)菜单中，将网桥归类为“LAN”接口。
3. 禁用 [DHCP-server](../../network-management/dhcp.md#dhcp-server)。
4. 在网桥接口上应用 [DHCP-client](../../network-management/dhcp.md#dhcp-client) 或 [静态 IP](../../getting-started/networking-fundamentals.md#address-configuration)。
5. 在 WiFi 设置中配置 [`mode=station-bridge`](../user-guides/wireless-station-modes.md#mode-station-bridge)：

```ros
/interface/wifi
set [ find default-name=wifi1 ] configuration.mode=station-bridge
```

## 验证 {#verification}

连接成功后，AP 和 Station 均应在“Registration”表中显示一条新条目：

```ros
/interface/wifi/registration-table/print
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL, AUTH-TYPE, BAND
#   INTERFACE  SSID        MAC-ADDRESS        UPTIME    LAST-ACTIVITY  SIGNAL  AUTH-TYPE  BAND   
0 A wifi1      input_SSID  XX:YY:ZZ:AA:30:6E  6h24m21s  0ms            -72     wpa2-psk   5ghz-ax
```

还可通过 CPE 使用“scan”命令检查其是否能正确发现/识别 AP：

```ros
/interface/wifi/scan [find where name=wifi1]
Flags: A - ACTIVE
Columns: ADDRESS, SSID, CHANNEL, SECURITY, SIGNAL, STA-COUNT
  ADDRESS            SSID               CHANNEL           SECURITY                              SIGNAL  STA-COUNT
A XX:YY:ZZ:AA:F4:28  SSID_Y             5620/ax           WPA2-PSK/WPA3-PSK                     -60             0
A XX:YY:ZZ:BB:0B:DA  SSID_X             5745/ax/Ce        WPA3-PSK                              -68             0
A XX:YY:ZZ:CC:0B:DA  input_SSID         5745/ax/Ce        WPA2-PSK                              -68             0
A XX:YY:ZZ:DD:0B:DA                     5745/ax/Ce        WPA2-PSK                              -68             0
```
