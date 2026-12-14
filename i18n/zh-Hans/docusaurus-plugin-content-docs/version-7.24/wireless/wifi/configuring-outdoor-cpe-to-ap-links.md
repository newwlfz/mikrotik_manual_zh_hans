---
title: "Configuring outdoor CPE to AP links"
description: 'Guide for configuring outdoor CPE-to-AP Wi-Fi links using MikroTik RouterOS''s `wifi-qcom` package, covering frequency selection, country regulations, AP mode setup, security, and distance considerations for long-range connections.'
tags:
  - 'wifi'
  - 'ap-configuration'
source: https://manual.mikrotik.com/docs/7.24/wireless/wifi/configuring-outdoor-cpe-to-ap-links
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T07:11:48.711Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**软件包：** `wifi-qcom`

众所周知，室内接入点的 Wi-Fi 覆盖范围是有限的。它主要受当地法规影响，这些法规会限制设备的发射功率（具体取决于使用哪个频率信道）。典型的室内 Wi-Fi 连接建立在 AP（接入点）与客户端（站点）设备（智能手机、笔记本电脑等）之间。

室内 AP 通常配备全向天线（这种天线可使信号以“甜甜圈”形状围绕 AP 广播），其天线增益相对较低。对于室内和短距离室外安装，使用这种天线非常合适。使用配备全向天线的简单家用 AP，在“理想”的无干扰视距环境中，可实现最远 ±100 米的距离；而在建筑物内部，该距离会进一步大幅缩短。

但是！如果提高 AP 的天线增益，并以更小的角度将信号“定向”到特定目标（而不是以 360° 广播信号），就可以建立距离远得多的连接（前提是站点设备位于定向角度内）。室外远距离 AP 和 CPE 正是在这种场景下发挥作用。它们能够建立跨越数公里距离的 Wi-Fi 连接。

长距离连接需要一台运行在“AP”模式的设备，以及一台运行在“station”模式的客户端设备。单个 AP 可以连接多个 station。

:::info
本指南适用于运行 `wifi-qcom` 软件包/驱动的 802.11 AX 设备。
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

#### Scenario #1

如果拓扑中已有负责为网络分配 IP 地址的 DHCP 服务器，并且希望将 AP 部署在其后方：

![](/img/fbef14d774a94c76.webp)

1. 确保 AP 已添加[网桥接口](/docs/bridging-and-switching#example)，并且所有 Ethernet 和 WiFi 端口[都属于该接口](/docs/bridging-and-switching#example-1)。
2. 在该网桥上配置 [DHCP 客户端](/docs/network-management/dhcp#dhcp-client)，或者改为静态添加 [IP 地址](/docs/getting-started/networking-fundamentals#address-configuration) 和 [默认路由](/docs/user-guides/routing-and-networking-protocols/routing-decision#default-route)。
3. 如有需要，更改[接口列表成员](/docs/system-information-and-utilities/interface-lists)的角色。

#### Scenario #2

In case you want to have the AP itself act as a DHCP-server for stations:

![](/img/9114f213f2546935.webp)

1. Configure an ethernet port as an uplink/WAN port, i.e. set up a [DHCP-client](/docs/network-management/dhcp#dhcp-client) or [static IP](/docs/getting-started/networking-fundamentals#address-configuration) for the ethernet interface, set up a default [route](/docs/user-guides/routing-and-networking-protocols/routing-decision) and categorize the port as a "WAN" port in the [interface list](/docs/system-information-and-utilities/interface-lists) settings.
2. Set up a [DHCP-server](/docs/network-management/dhcp#dhcp-server) on top of the WiFi interface (or on top of the bridge, which WiFi port is a part of) and add a respective  [IP address](/docs/getting-started/networking-fundamentals#address-configuration) to that interface.

## Station setup

### WiFi interface configuration {#wifi-interface-configuration-1}

To configure station mode, run the command:

```ros
/interface/wifi
set [ find default-name=wifi1 ] channel.frequency=5500 configuration.country=Latvia .mode=station .ssid=input_your_SSID_here security.authentication-types=wpa2-psk .passphrase=input_your_password_here
```

- `channel.frequency` → selects a frequency channel, which the AP uses. You can skip this if you want to use "automatic" channel selection.
- `configuration.country` → applies the country profile, so that the device follows output power regulations.
- `.mode=station` → sets the WiFi interface to operate in "station" mode.
- `.ssid=input_your_SSID_here` → input the SSID name that the AP is broadcasting.
- `security.authentication-types=wpa2-psk` → specifies which authentication types to support.
- `.passphrase=input_your_password_here` → set the password which the AP expects.

:::warning
There is a "distance" parameter that you have to configure additionally if your link is longer than 2km. This parameter does not work for `wifi-qcom-ac` drivers.
:::

- `configuration.distance=distance_in_km` → Sets maximum link distance in kilometers. The value should reflect the distance to the AP or station that is furthest from the device. An unconfigured value allows usage of 2 km links.

### Other settings to consider {#other-settings-to-consider-1}

#### Scenario #1

Scenario where station's WiFi interface is categorized as a "WAN" interface, which allows station's clients to stay hidden behind [NAT](/docs/firewall-and-quality-of-service/firewall/nat). This is a factory configuration applied to most CPE devices.

An example of such a topology:

![](/img/f962c200f2e841f3.webp)

This type of setup requires the CPE to have:

1. The WiFi interface categorized as "WAN" port in the [interface list members](/docs/system-information-and-utilities/interface-lists) menu.
2. a [DHCP-server](/docs/network-management/dhcp#dhcp-server) running on the "other/ethernet" interfaces (it is suggested to ensure that AP's DHCP server and Station's DHCP server networks do not use the same subnet, as it can lead to layer3/routing issues).
3. a [DHCP-client](/docs/network-management/dhcp#dhcp-client) or a [static IP](/docs/getting-started/networking-fundamentals#address-configuration) applied to the WiFi interface and a [default route](/docs/user-guides/routing-and-networking-protocols/routing-decision) configured.
4. [`mode=station`](/docs/wireless/user-guides/wireless-station-modes#mode-station) configured in the WiFi settings.

#### Scenario #2

Scenario where you can bridge station's ports, so that the CPE itself and all CPE's clients obtain DHCP addresses from the AP.

An example of such a topology:

![](/img/3ede6b8ead1ad35b.webp)

This type of setup requires the CPE to have:

1. All ports (WiFi and Ethernet) are added into the same [bridge interface](/docs/bridging-and-switching#example).
2. The bridge is categorized as a "LAN" interface in the [interface list members](/docs/system-information-and-utilities/interface-lists) menu.
3. A [DHCP-server](/docs/network-management/dhcp#dhcp-server) is disabled.
4. A [DHCP-client](/docs/network-management/dhcp#dhcp-client) or a [static IP](/docs/getting-started/networking-fundamentals#address-configuration) is applied to the bridge interface.
5. [`mode=station-bridge`](/docs/wireless/user-guides/wireless-station-modes#mode-station-bridge) is configured in the WiFi settings:

```ros
/interface/wifi
set [ find default-name=wifi1 ] configuration.mode=station-bridge
```

## Verification

On a successful connection, both the AP and the Station should display a new entry in the "Registration" table:

```ros
/interface/wifi/registration-table/print
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL, AUTH-TYPE, BAND
#   INTERFACE  SSID        MAC-ADDRESS        UPTIME    LAST-ACTIVITY  SIGNAL  AUTH-TYPE  BAND   
0 A wifi1      input_SSID  XX:YY:ZZ:AA:30:6E  6h24m21s  0ms            -72     wpa2-psk   5ghz-ax
```

You can also check, via the CPE, whether it properly sees/recognizes the AP using the "scan" command:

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
