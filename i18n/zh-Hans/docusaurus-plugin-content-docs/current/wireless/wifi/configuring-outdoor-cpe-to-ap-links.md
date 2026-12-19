---
sidebar_key: "wireless/wifi/configuring-outdoor-cpe-to-ap-links"
sidebar_position: 5
title: "Configuring outdoor CPE to AP links"
description: 'Set up a long-distance Wi-Fi link between an outdoor access point and a CPE with the wifi-qcom package: choose the frequency range with the most allowed power, configure the AP and the station, set the distance, decide whether the CPE routes or bridges its clients, and check the link in the registration table and the scan.'
tags:
  - 'wifi'
  - 'ap-configuration'
source: https://manual.mikrotik.com/docs/wireless/wifi/configuring-outdoor-cpe-to-ap-links
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**Package:** `wifi-qcom`

室内接入点配备低增益全向天线：它们以“甜甜圈”形状向接入点四周发送信号。在无干扰的开阔空间中，其覆盖距离可达约 100 米，在建筑物内则要小得多。

增益更高的天线以较窄的角度朝一个目标发送信号。配备此类天线的室外接入点和 CPE（用户驻地设备）可建立数公里长的 Wi-Fi 链路，前提是另一台设备位于该角度范围内。

一条链路需要一台设备处于 AP 模式，另一台处于 station 模式。一个 AP 可以为多个 station 提供服务。

:::info
本指南适用于使用 `wifi-qcom` 软件包的 Wi-Fi 6（802.11ax）设备。
:::

## 选择频率 {#choose-the-frequency}

当地法规限制发射功率，具体限制取决于国家和频率范围。`reg-info` 显示某个国家配置的限制：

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

使用拉脱维亚国家配置时，`5490-5730` 允许的最大功率最高，为 30 dBm。`5735-5875` 仅允许 14 dBm，因此长距离链路应避免使用该范围。

这些数值是 EIRP：发射功率加上天线增益。天线增益越高，RouterOS 设置的发射功率就越低，从而保证 EIRP 不超出限制。对于内置天线，这一过程自动完成。允许的 EIRP 越高，信号越强，链路距离越远。

功率最大的频段可能是 DFS 信道（`dfs`）：AP 在使用这些信道前会检测雷达，一旦检测到雷达，就会停止在该信道上广播。

国家配置文件 `Superchannel` 对发射功率没有软件限制。仅限在受控环境中使用，或在所在地区获得特别许可后使用。可将其与较低的 `configuration.tx-power` 组合，以自行设置功率。

较窄的信道干扰更少，传输距离更远。对于长距离链路，请使用 20 MHz 信道。

## 设置 AP {#set-up-the-ap}

```ros
/interface/wifi
set [ find default-name=wifi1 ] channel.frequency=5660 \
    channel.width=20mhz configuration.country=Latvia .mode=ap \
    .ssid=Farm-Link security.authentication-types=wpa2-psk,wpa3-psk \
    .passphrase="long passphrase for the link" disabled=no
```

- `channel.frequency` - 链路的信道。留空以让 AP 选择信道。
- `channel.width=20mhz` - 信道宽度。
- `configuration.country` - 所在国家/地区。它将选择允许的信道和发射功率。
- `.mode=ap` - 该接口为接入点。
- `.ssid` - 链路的网络名称。
- `security.authentication-types` 和 `.passphrase` - 链路的安全性。

参数开头的点表示重复前一个参数的前缀：`.mode` 即 `configuration.mode`，`.passphrase` 即 `security.passphrase`。

### 设置距离 {#set-the-distance}

:::warning
如果链路长度超过 2 km，请在 AP 和 station 上设置 `configuration.distance`。该设置不适用于 `wifi-qcom-ac` 软件包。
:::

```ros
/interface/wifi
set [ find default-name=wifi1 ] configuration.distance=3
```

`configuration.distance` 表示到链路中最远设备的距离，单位为千米，可接受 `2.5` 等小数值。未设置时，接口适用于最长 2 km 的链路。更改距离会重启 AP；在 DFS 信道上，AP 会在客户端连接前重新检测信道上的雷达。

### 将 AP 连接到网络 {#connect-the-ap-to-the-network}

当网络已有带 DHCP Server 的路由器时，将 AP 连接在其后：

![Internet connected to a gateway router with a DHCP server, the AP as a DHCP client behind it and a station linked to the AP](/img/fbef14d774a94c76.webp)

1. 将 AP 的 Ethernet 和 Wi-Fi 接口添加到 [网桥](/docs/bridging-and-switching) 中。
2. 在网桥上添加 [DHCP Client](/docs/network-management/dhcp/client)，或添加静态 [IP 地址](/docs/cli-reference/ip/address) 和默认 [路由](/docs/cli-reference/ip/route)。
3. 如有需要，更改 [接口列表成员](/docs/cli-reference/interface/list/member)。

当 AP 本身是路由器并充当站点的 DHCP Server 时：

![Internet connected directly to the AP, which is the gateway router and DHCP server for the station](/img/9114f213f2546935.webp)

1. 使用以太网端口作为上行链路：添加 [DHCP Client](/docs/network-management/dhcp/client)，或添加静态 IP 地址和默认路由，并将该端口添加到 `WAN` [接口列表](/docs/cli-reference/interface/list)中。
2. 在 Wi-Fi 接口或该 Wi-Fi 接口所属的网桥上添加 IP 地址和 [DHCP Server](/docs/network-management/dhcp/server)。

## 设置站点 {#set-up-the-station}

在 CPE 上：

```ros
/interface/wifi
set [ find default-name=wifi1 ] channel.frequency=5660 \
    configuration.country=Latvia .mode=station .ssid=Farm-Link \
    security.authentication-types=wpa2-psk,wpa3-psk \
    .passphrase="long passphrase for the link" disabled=no
```

station 使用 AP 的 SSID、安全设置和密码短语，`channel.frequency` 为 AP 的信道。可以省略 `channel.frequency`：此时 station 会自行查找 AP。如果链路长度超过 2 km，还需在 station 上设置距离。要将 CPE 的客户端桥接到 AP 的网络，请改用 `.mode=station-bridge`，参见“桥接 CPE 的客户端”。

### 为 CPE 的客户端配置路由 {#route-the-cpes-clients}

CPE 的 Wi-Fi 接口是互联网端口，CPE 后面的设备被 [NAT](/docs/firewall-and-quality-of-service/firewall/nat) 隐藏。这是大多数 CPE 的默认配置。

![AP with a DHCP server on 192.168.88.X/24, a station with a wifi DHCP client and an Ethernet DHCP server on 192.168.77.X/24, and a PC on 192.168.77.Y/24](/img/f962c200f2e841f3.webp)

CPE 需要：

1. 在 Wi-Fi 接口上设置 `mode=station`。
2. Wi-Fi 接口不加入网桥，加入 `WAN` 接口列表，并在该接口上配置 DHCP Client（或静态 IP 地址和默认路由）：

   ```ros
   /interface/list/member
   add interface=wifi1 list=WAN
   /ip/dhcp-client
   add interface=wifi1
   ```

3. 在以太网接口上配置 DHCP Server。使用与 AP 的 DHCP Server 不同的子网：CPE 两侧使用同一子网可能导致路由问题。

### 桥接 CPE 的客户端 {#bridge-the-cpes-clients}

CPE 会桥接其端口，因此 CPE 及其客户端从 AP 的网络获取地址。

![AP with a DHCP server on 192.168.88.X/24, a station with a wifi DHCP client, and a PC on 192.168.88.Z/24 in the same subnet](/img/3ede6b8ead1ad35b.webp)

CPE 需要：

1. 将所有 Ethernet 和 Wi-Fi 接口加入同一个网桥，并将该网桥加入 `LAN` 接口列表。
2. 不配置 DHCP server。
3. 在网桥上配置 DHCP client 或静态 IP 地址。
4. 在 Wi-Fi 接口上使用 `station-bridge` 模式：

   ```ros
   /interface/wifi
   set [ find default-name=wifi1 ] configuration.mode=station-bridge
   ```

`station-bridge` 适用于使用 `/interface/wifi` 菜单的 MikroTik 设备之间。对于旧版 `wireless` 软件包的站点模式，请参阅[无线站点模式](/docs/wireless/user-guides/wireless-station-modes)。

## 检查链路 {#check-the-link}

When the station is connected, the registration table of the AP shows the station:

```ros
/interface/wifi/registration-table/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL, 
         AUTH-TYPE, BAND
#   INTER  SSID       MAC-ADDRESS        UPT  LAS  SIG  AUTH-TYPE  BAND   
0 A wifi1  Farm-Link  02:00:00:00:02:00  24s  0ms  -25  wpa3-psk   5ghz-ax
```

The registration table of the station shows the AP:

```ros
/interface/wifi/registration-table/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL, 
         AUTH-TYPE, BAND
#   INTER  SSID       MAC-ADDRESS        UPT  LAS  SIG  AUTH-TYPE  BAND   
0 A wifi1  Farm-Link  02:00:00:00:01:00  24s  0ms  -24  wpa3-psk   5ghz-ax
```

On the CPE, `scan` shows the access points the station sees, with their channel and security. A scan stops the station's connection while it runs. `frequency` limits the scan to the channel of the link:

```ros
/interface/wifi/scan wifi1 duration=10s frequency=5660
```

```text
Flags: A - ACTIVE
Columns: ADDRESS, SSID, CHANNEL, SECURITY, SIGNAL, STA-COUNT
  ADDRESS            SSID       CHANNEL  SECURITY  SIGNAL  STA-COUNT
A 02:00:00:00:01:00  Farm-Link  5660/ax  wpa2-psk  -24             0
                                         wpa3-psk                   
```

See the [/interface/wifi CLI reference](/docs/wireless/wifi/docs/cli-reference/interface/wifi) for all parameters.
