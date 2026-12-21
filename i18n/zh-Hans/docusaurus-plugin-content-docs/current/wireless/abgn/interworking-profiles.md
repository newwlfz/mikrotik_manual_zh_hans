---
sidebar_key: "wireless/abgn/interworking-profiles"
sidebar_position: 3
title: "互通配置文件"
description: "wireless 软件包的互通配置文件：接入点在信标和 ANQP 响应中向客户端提供的 IEEE 802.11u 和 Hotspot 2.0 信息、NAI realm 编码，以及用于 Orion Wifi 的 Hotspot 2.0 接入点（原生 RadSec 或 RadSec 代理）。"
tags:
  - 'interworking'
  - 'hotspot-20'
  - 'anqp'
source: https://manual.mikrotik.com/docs/wireless/abgn/interworking-profiles
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:52:09.035Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "互通配置文件"
---

**软件包：** `wireless`

**Sub-menu:** `/interface/wireless/interworking-profiles`

## Interworking

为获得更好的无线网络体验，接入点与无线客户端设备之间必须交换网络信息。基本无线信标和探测请求中包含的信息有限。因此，制定了 IEEE 802.11u™-2011（与外部网络互通）标准，规定设备之间应如何交换信息。互通服务可增强网络发现和接入点选择过程。无线客户端设备可以有更多条件来选择要关联的网络。

## 热点 2.0 {#hotspot-20}

Hotspot 2.0 是 Wi-Fi Alliance 的规范。它使连接 Wi-Fi 网络更像连接蜂窝网络。Hotspot 2.0 接入点要求 WPA2 认证。Hotspot 2.0 依赖互通，并添加其自身的属性和流程。

互通配置文件遵循 IEEE 802.11u 和 Hotspot 2.0 Release 1 规范。

:::info
本页介绍 `wireless` 软件包（`/interface/wireless`）的互通。有关 `wifi` 软件包（`/interface/wifi`），请参阅 [WiFi6 互通](/docs/wireless/wifi/interworking-for-wifi6)。
:::

## 配置文件设置 {#profile-settings}

通过 `interworking-profile` 设置将互通配置文件分配给无线接口。配置文件设置及其默认值位于 [`interworking-profiles` CLI 参考](/docs/wireless/abgn/interworking-profiles) 中。它们分为三组：

- 信标和探测响应中的互通元素：`network-type`、`internet`、`asra`、`esr`、`uesa`、`venue` 和 `hessid`。
- ANQP 元素。信标和探测响应不会携带客户端需要的全部信息。接入网络查询协议（ANQP）允许客户端在关联前仅向接入点查询其需要的信息，从而使信标和探测响应保持较小。这些元素包括 `3gpp-raw`、`3gpp-info`、`authentication-types`、`connection-capabilities`、`domain-names`、`ipv4-availability`、`ipv6-availability`、`realms`、`realms-raw`、`roaming-ois` 和 `venue-names`。
- Hotspot 2.0 ANQP 元素，这些元素使用厂商特定的 ANQP 元素 ID：`hotspot20`、`hotspot20-dgaf`、`operational-classes`、`operator-names` 和 `wan-*` 设置。

### Realms 原始值 {#realms-raw}

**realms-raw** - 十六进制值字符串列表。每个字符串指定“NAI Realm Tuple”的内容，不包括“NAI Realm Data Field Length”字段。

每个十六进制编码的字符串必须由以下字段组成：

```text
- NAI Realm Encoding (1 byte)
- NAI Realm Length (1 byte)
- NAI Realm (variable)
- EAP Method Count (1 byte)
- EAP Method Tuples (variable)
```

例如，值“00045465737401020d00”解码为：

```text
- NAI Realm Encoding: 0 (rfc4282)
- NAI Realm Length: 4
- NAI Realm: Test
- EAP Method Count: 1
- EAP Method Length: 2
- EAP Method Tuple: TLS, no EAP method parameters
```

设置 `realms-raw=00045465737401020d00` 产生的通告与 `realms=Test:eap-tls` 相同。

完整的 NAI Realm 编码见 802.11-2016 第 9.4.5.10 节。

## 用于 Orion Wifi 的 Hotspot 2.0 接入点 {#hotspot-20-access-point-for-orion-wifi}

本指南介绍如何为 Orion Wifi 设置 MikroTik 接入点。其他提供商的主要步骤相同。Orion Wifi 使用 RADIUS over TLS（RadSec）对 AAA 流量进行端到端加密，因此接入点与 Orion Wifi 之间的 RADIUS 连接必须使用 RadSec。接入点可以直接使用 RadSec（原生 RadSec），也可以将 RADIUS 发送到本地网络中的 RadSec 代理（radsecproxy），再由该代理通过互联网转发到 Orion Wifi。

### 原生 RadSec：RADIUS 客户端 {#native-radsec-radius-client}

导入从 Orion 下载的 RadSec 证书。在 WinBox 中，将文件拖放到 **Files**，然后在 **System** > **Certificates** 中导入。在控制台中：

```ros
/certificate

```

![WinBox File List with bw.radsec.cacert.pem, the System > Certificates menu and the certificate Import dialog](/img/2de45a0046b5a0cc.webp)

![Certificate Import dialog with cert.pem selected](/img/e93c0b62bdad9bb8.webp)

![Certificate Import dialog with key.pem selected](/img/2b9f3644dbfb3754.webp)

导入的证书：

![Certificates list with the trusted bw.radsec CA certificate and cert.pem_0 with its private key](/img/008d1c527283a5f9.webp)

使用 `radsec` 协议添加 RADIUS 客户端：

![New RADIUS Server for the wireless service with address 216.239.32.91, protocol radsec, timeout 1500 ms and certificate cert.pem_0](/img/0e2d397981d2b454.webp)

```ros
/radius
add address=216.239.32.91 certificate=cert.pem_0 protocol=radsec \
    service=wireless timeout=1s500ms
```

### RadSec 代理：RADIUS 客户端 {#radsec-proxy-radius-client}

如果 RadSec 代理已配置 Orion Wifi 凭据，接入点会向代理发送明文 RADIUS。使用代理上配置的密钥。此处代理运行在 `192.168.88.233`：

![New RADIUS Server for the wireless service with address 192.168.88.233, protocol udp and timeout 1500 ms](/img/3db4b81f657ab534.webp)

```ros
/radius
add address=192.168.88.233 secret=yourSecret service=wireless \
    timeout=1s500ms
```

### 安全配置文件和接口 {#security-profile-and-interface}

为 802.1X 认证创建安全配置文件：

![New Security Profile dot1x_profile with dynamic keys, WPA2 EAP, aes ccm ciphers and management protection allowed](/img/6a844b5ed2cbd001.webp)

![RADIUS tab of the dot1x_profile security profile with EAP Accounting selected](/img/d13a1203c4fd8709.webp)

![EAP tab of the dot1x_profile security profile with EAP method passthrough](/img/ba985a4fbb9fdfd3.webp)

```ros
/interface/wireless/security-profiles
add name=dot1x_profile mode=dynamic-keys \
    authentication-types=wpa2-eap management-protection=allowed \
    supplicant-identity="" radius-eap-accounting=yes \
    eap-methods=passthrough
```

将安全配置文件分配给无线接口。在 WinBox 中，点击 **Advanced Mode** 查看所有设置：

![wlan1 Wireless tab in AP bridge mode with SSID MikroTik and security profile dot1x_profile](/img/1b7d549bdb314b6f.webp)

```ros
/interface/wireless
set [ find default-name=wlan1 ] mode=ap-bridge \
    security-profile=dot1x_profile wps-mode=disabled
```

确保接口的 `country` 设置正确。示例使用 `wlan1`；其他接口同样适用。

### 互通配置文件 {#interworking-profile}

创建互通配置文件（Hotspot 2.0）：

![New Interworking Profile Orion_MikroTik with network type public chargeable, venue business unspecified and Internet selected](/img/d8b8c002900a5610.webp)

![ANQP tab with domain and realm orion.area120.com, IPv4 public, three roaming OIs and venue name Orion:eng](/img/a43e7faa87cacd15.webp)

![Hotspot 2.0 tab with Hotspot 2.0 and DGAF selected, operator name Orion:eng, WAN downlink and uplink 50 and WAN status up](/img/42cd3e6d600d6811.webp)

```ros
/interface/wireless/interworking-profiles
add name=Orion_MikroTik network-type=public-chargeable \
    venue=business-unspecified venue-names=Orion:eng \
    domain-names=orion.area120.com ipv4-availability=public \
    operator-names=Orion:eng realms=orion.area120.com:eap-tls \
    roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000 \
    wan-downlink=50 wan-uplink=50 wan-status=up
```

:::warning
`wan-downlink` 和 `wan-uplink` 的值 `50` 是占位符：请设置你的连接的值。部分客户端设备使用它们来决定是否加入网络。请设置 `venue`、`venue-names` 以及其他适用于你的位置的设置。`domain-names` 必须是 Hotspot 2.0 运营商的域名。
:::

为接口分配互通配置文件。在 WinBox 中，该字段在 **Advanced Mode** 下显示：

![wlan1 Wireless tab with the interworking profile Orion_MikroTik](/img/4bc714cb2fba3ab4.webp)

```ros
/interface/wireless/set wlan1 interworking-profile=Orion_MikroTik
```

检查 `wlan1` 是否使用两个配置文件。此处的接口仍处于禁用状态；在 RADIUS 连接就绪时启用 `wlan1`：

```ros
/interface/wireless/print \
    proplist=name,security-profile,interworking-profile
```

```text
Flags: X - DISABLED
0  X name="wlan1" security-profile=dot1x_profile
     interworking-profile=Orion_MikroTik

1  X name="wlan2" security-profile=default interworking-profile=disabled
```

Orion 使用 NAS 标识符区分网络。NAS 标识符即系统标识；使用 `/system/identity/set name=exampleName` 更改。

当 RADIUS 连接正常工作时，安装了正确 Hotspot 2.0 配置文件的客户端即可连接。

## 故障排除 {#troubleshooting}

RADIUS 菜单显示 RADIUS 消息计数器：

![RADIUS server 216.239.32.91 Status tab with request, accept, reject and timeout counters](/img/69cd6d8993c7246c.webp)

在控制台中运行 `/radius/monitor 0`，其中 `0` 是 `/radius/print` 中 RADIUS 客户端的编号。要获取更多详情，请使用 `/system/logging/add topics=radius,debug,packet` 添加日志规则，并查看[日志](/docs/diagnostics-monitoring-and-troubleshooting/log)。

注册表显示已连接的客户端，命令为 `/interface/wireless/registration-table/print`：

![Wireless Registration table with one client connected to wlan1](/img/ac8d84eba6b9b178.webp)
