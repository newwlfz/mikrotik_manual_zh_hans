---
sidebar_key: "wireless/wifi/configuring-standalone-access-point"
sidebar_position: 8
title: "Configuring standalone access point"
description: 'Turn a MikroTik Wi-Fi router with its default configuration into a standalone access point behind your main router: the same network name and passphrase on both bands, an extra SSID for smart home devices, addresses from the main router, the 5 GHz channels with the most transmit power, and how to check that clients get their addresses from the main router.'
tags:
  - 'wifi'
  - 'access-point'
  - 'ssid'
source: https://manual.mikrotik.com/docs/wireless/wifi/configuring-standalone-access-point
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**Packages:** `wifi-qcom`, `wifi-qcom-be`

Wi-Fi 路由器是大多数家庭拥有的设备，用于将家庭网络连接到互联网。它有一个用于互联网连接的 WAN 端口，为家庭设备提供 LAN 端口和 Wi-Fi，还有防火墙，以及为家庭设备分配 IP 地址的 [DHCP server](/docs/network-management/dhcp/server)。

接入点（AP）只为现有网络增加 Wi-Fi。它通过以太网线连接到主路由器的 LAN 端口，其以太网端口和 Wi-Fi 接口处于网桥中，并且不运行 DHCP Server：其 Wi-Fi 客户端从主路由器获取地址，就像它们插在路由器的交换机上一样。换言之，Wi-Fi 路由器就是具备更多功能的接入点。

一个接入点并非总能覆盖整个住宅。5 GHz 提供更高的吞吐量和更小的覆盖范围，2.4 GHz 提供更大的覆盖范围和更低的吞吐量。室内接入点配有全向天线，以“甜甜圈”形状向四周发送信号。在无干扰的开阔空间中，其覆盖距离最远约 100 米，而在建筑物内部则短得多：墙壁、管道、金属和水会吸收、反射和散射信号。如果某处信号较弱，请在该位置附近添加一个接入点。

本指南将采用[默认配置](/docs/getting-started/first-time-configuration)的 MikroTik Wi-Fi 路由器转换为这样的接入点。当主路由器来自其他厂商、是 MikroTik Wi-Fi 5 路由器，或是不带 Wi-Fi 的路由器时，请使用本指南。

:::note[独立接入点之间的漫游]
如果接入点使用与主路由器相同的网络名称、安全设置和密码短语，客户端会看到同一个网络，并可在两者之间移动。何时移动完全由客户端自行决定。有些客户端切换顺畅，有些则会停留在信号较差的远端接入点上。有助于客户端移动的标准（802.11r、k 和 v）需要由统一管理的接入点支持：对于多个使用 `wifi-qcom` 的 MikroTik 接入点，请改用 [CAPsMAN](/docs/wireless/wifi/capsman)。
:::

## 开始之前 {#before-you-begin}

- The device has its default configuration: `ether1` is the internet port (`WAN` list), the other ports and the Wi-Fi interfaces are in the bridge `bridge` (`LAN` list), with the address `192.168.88.1/24` and a DHCP server on it.
- Connect one of the LAN ports (`ether2` and up) of the access point to a LAN port of the main router. `ether1` stays unused.
- Connect your computer to another LAN port of the access point, and log in with [WinBox](/docs/management-tools/winbox) to its MAC address from the **Neighbors** tab. The last step removes the address `192.168.88.1` from the access point, and a MAC connection keeps working when the address changes.
- Know the network name (SSID) and the passphrase of the main router's Wi-Fi.

On devices whose default configuration uses the `/interface/wifi/network` menu, such as the hAP be³ Media, set the network name, the passphrase and any extra network in that menu instead of on the interfaces, see [First steps with the hAP be³ Media](/docs/wireless/wifi/first-steps-hap-be3-media).

## Set up the Wi-Fi

Set the same network name, security and passphrase as on the main router on both radios. `/interface/wifi/radio/print` shows which interface is which radio; on most dual-band devices, `wifi1` is 5 GHz and `wifi2` is 2.4 GHz.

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

- `configuration.mode=ap` - the interface is an access point.
- `configuration.country` - the country you are in. It selects the allowed channels and transmit power.
- `configuration.ssid` - the network name the access point broadcasts. Use the main router's name for roaming, or another name to tell the two apart while you test.
- `security.authentication-types` and `security.passphrase` - the security of the network. For roaming, use the main router's authentication types and passphrase.

The default configuration already has both Wi-Fi interfaces in the bridge.

### Add a network for smart home devices

To add another network name, add a virtual interface on one of the radios. A virtual interface uses the channel of its master interface and cannot have its own. A separate network with its own passphrase for smart home devices lets you change the main passphrase later without setting up every such device again. Many of them use only 2.4 GHz and WPA2:

```ros
/interface/wifi
add name=wifi-iot master-interface=wifi2 configuration.mode=ap \
    configuration.ssid=Home-IoT security.authentication-types=wpa2-psk \
    security.passphrase="passphrase for smart home devices" \
    datapath.bridge=bridge disabled=no
```

`datapath.bridge=bridge` adds the new interface to the bridge. This network is part of the home network, not a separate guest network.

## Take the address from the main router

The access point gets its own address from the main router, and stops giving out addresses itself:

```ros
/ip/dhcp-client
add interface=bridge
/ip/dhcp-server
disable [find interface=bridge]
/ip/address
remove [find address="192.168.88.1/24"]
```

The default configuration's address `192.168.88.1` is removed, because the main router often uses the same address and network. The access point is now reachable at the address the DHCP client shows, and through its MAC address. The bridge stays in the `LAN` list, so the default firewall still accepts management from the home network.

## Check that it works

The DHCP client has an address from the main router:

```ros
/ip/dhcp-client/print where interface=bridge
```

```text
Columns: NAME, INTERFACE, USE-PEER-DNS, ADD-DEFAULT-ROUTE, STATUS, ADDRESS
# NAME     INTERFACE  USE-PEER-DNS  ADD  STATUS  ADDRESS          
1 client2  bridge     yes           yes  bound   192.168.88.199/24
```

When a client connects, it appears in the registration table of the access point. In this output, a client is connected to the 2.4 GHz interface:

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

The client gets its address from the main router's DHCP server: look for its MAC address in the DHCP leases of the main router.

## Increase the 5 GHz range

The allowed transmit power depends on the country and the frequency range. `reg-info` shows the limits of a country:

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

With the Latvia country profile, `5490-5730` allows the most power, 30 dBm. `5735-5875` allows only 14 dBm and gives less range.

The values are EIRP: the transmit power plus the antenna gain. The higher the antenna gain, the lower RouterOS sets the transmit power, so the EIRP stays within the limit. For built-in antennas, this happens automatically. More allowed EIRP means a stronger signal and a longer range.

The ranges with the most power can be DFS channels (`dfs`): the access point checks for radar before it uses them, and leaves the channel when it detects radar.

To use only the range with the most power:

```ros
/interface/wifi
set [ find default-name=wifi1 ] channel.frequency=5490-5730
```

The country profile `Superchannel` has no software limit on the transmit power. Use it only in controlled environments, or with special permission for your region. You can combine it with a lower `configuration.tx-power` to set a power of your own.

See the [/interface/wifi CLI reference](/docs/wireless/wifi/docs/cli-reference/interface/wifi) for all parameters.
