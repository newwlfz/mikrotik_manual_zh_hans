---
sidebar_key: "wireless/wifi/interworking-for-wifi6"
sidebar_position: 11
title: "WiFi6 互通"
description: "通过 interworking 配置文件从 RouterOS 接入点通告 IEEE 802.11u Interworking 和 Hotspot 2.0 信息：信标携带哪些值、客户端通过 ANQP 查询哪些值、如何手动编码 NAI realm，以及为 Orion Wifi 等服务商配置完整的 Hotspot 2.0 设置并使用 RadSec 认证。"
tags:
  - 'wifi'
  - 'interworking'
  - 'hotspot-20'
source: https://manual.mikrotik.com/docs/wireless/wifi/interworking-for-wifi6
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "WiFi6 互通"
---

**Package:** `wifi-qcom`

信标和探测响应仅携带少量网络信息：网络名称、安全性和能力。IEEE 802.11u（外部网络互通）增加了更多信息，使客户端在关联之前能够根据接入点背后的网络和服务来选择接入点。

Hotspot 2.0 是 Wi-Fi 联盟基于互通性制定的规范。它为 Wi-Fi 带来更接近蜂窝网络的体验：持有服务提供商凭据的客户端能够发现并加入接受这些凭据的接入点。Hotspot 2.0 接入点使用 WPA2-Enterprise（802.1X）认证。RouterOS 按照 IEEE 802.11u 和 Hotspot 2.0 Release 1 实现互通性。

## 工作原理 {#how-it-works}

交互工作配置文件 `/interface/wifi/interworking` 保存接入点通告的信息。使用 `interworking=<profile>` 将其分配给接口，或在接口自身上将其参数设置为 `interworking.<parameter>`。在 WinBox 中，使用 **WiFi > Interworking** 选项卡管理配置文件，并使用接口的 **Interworking** 选项卡设置配置文件或内联值。

信息通过两种方式到达客户端。

### 在信标和探测响应中 {#in-beacons-and-probe-responses}

接入点将这些元素添加到其信标和探测响应中：

- Interworking 元素，包含接入网络类型（`network-type`）、互联网接入（`internet`）、可到达的紧急服务（`esr`）、可访问的未认证紧急服务（`uesa`）、场馆组和类型（`venue`），以及设置 `hessid` 时的 HESSID。
- Advertisement Protocol 元素，用于将 ANQP 指定为查询协议。
- Roaming Consortium 元素，包含来自 `roaming-ois` 的组织标识符（下文示例中的三个 OI）。
- 当 `hotspot20=yes` 时的 Hotspot 2.0 Indication 元素。当 `hotspot20-dgaf=no` 时，该元素表示下游组寻址转发已禁用。

`hessid` 用于标识同构 ESS：提供相同外部网络接入的接入点使用相同的 HESSID，以 MAC 地址表示。请使用该集合中某个接入点的 MAC 地址之一，以确保该值唯一。

### 通过 ANQP {#through-anqp}

其他参数是 ANQP（Access Network Query Protocol）元素。它们不在信标中；客户端会在关联前向接入点请求所需的元素。这些元素包括场馆名称、域名、NAI 域、3GPP 蜂窝网络信息、运营商名称、IPv4 和 IPv6 地址可用性、WAN 指标以及连接能力。

[/interface/wifi/interworking CLI 参考](/docs/cli-reference/interface/wifi/interworking) 介绍了每个参数及其值。

### 手动配置 NAI realm {#nai-realms-by-hand}

`realms` 接受 realm 名称和 EAP 方法，例如 `realms=Test:eap-tls`。要手动设置 NAI Realm 元素，请使用 `realms-raw`：由十六进制字符串组成的列表，每个字符串都是一个 NAI Realm Tuple 的内容，不包含 NAI Realm Data Field Length 字段。每个字符串由以下字段组成：

```text
- NAI Realm Encoding (1 byte)
- NAI Realm Length (1 byte)
- NAI Realm (variable)
- EAP Method Count (1 byte)
- EAP Method Tuples (variable)
```

例如，`00045465737401020d00` 解码为：

```text
- NAI Realm Encoding: 0 (rfc4282)
- NAI Realm Length: 4
- NAI Realm: Test
- EAP Method Count: 1
- EAP Method Length: 2
- EAP Method Tuple: TLS, no EAP method parameters
```

`realms-raw=00045465737401020d00` 产生的通告与 `realms=Test:eap-tls` 相同。完整编码请参阅 IEEE 802.11-2016 第 9.4.5.10 节。

## 使用 RadSec 和 Orion Wifi 的 Hotspot 2.0 {#hotspot-20-with-radsec-and-orion-wifi}

本示例将接入点连接到 Orion Wifi（Hotspot 2.0 服务提供商）。其他提供商的操作步骤相同：它们会提供证书、RADIUS 服务器地址以及 interworking 配置文件的各项取值。

接入点与提供商的 RADIUS 服务器通过 RadSec（RADIUS over TLS）通信，该协议会加密双方之间的所有 AAA 流量。

### 导入 RadSec 证书 {#import-the-radsec-certificates}

从 Orion 门户下载证书：在 **Manage** 选项卡中，依次选择 **RadSec Certificates > Download Orion Certificates > Generate Client Certificate Bundle**。

将这三个文件上传到路由器：将它们拖放到 WinBox 中，或使用 FTP 或 SFTP。确认文件已存在：

```ros
/file/print where name~".pem"
```

```text
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                  TYPE       SIZE  LAST-MODIFIED      
7 key.pem               .pem file   241  2026-12-03 11:49:31
8 cert.pem              .pem file   542  2026-12-03 11:49:31
9 bw.radsec.cacert.pem  .pem file   554  2026-12-03 11:49:31
```

逐一导入这些文件。先导入 RadSec CA 证书：

```ros
/certificate/import file-name=bw.radsec.cacert.pem passphrase=""
```

然后导入客户端证书，接入点使用该证书进行 RadSec 连接：

```ros
/certificate/import file-name=cert.pem passphrase=""
```

然后设置客户端证书的私钥：

```ros
/certificate/import file-name=key.pem passphrase=""
```

CA 证书受信任（`T`），客户端证书受信任且具有其私钥（`K`）：

```ros
/certificate/print where name~".pem"
```

```text
Flags: K - PRIVATE-KEY; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#    NAME                    TRUST-STORE  COMMON-NAME           
2  T bw.radsec.cacert.pem_0  all          Example RadSec CA     
3 KT cert.pem_0              all          ap1.radsec.example.net
```

### 添加 RADIUS 服务器 {#add-the-radius-server}

```ros
/radius
add address=216.239.32.91 certificate=cert.pem_0 protocol=radsec \
    radsec-timeout=1s500ms service=wireless
```

### 设置 Wi-Fi 接口 {#set-up-the-wi-fi-interface}

为 802.1X 认证添加安全配置文件：

```ros
/interface/wifi/security
add authentication-types=wpa2-eap disabled=no eap-accounting=yes \
    management-protection=allowed name=orion_password_profile \
    wps=disable
```

添加互通配置文件：

```ros
/interface/wifi/interworking
add disabled=no domain-names=orion.area120.com hotspot20=yes \
    hotspot20-dgaf=yes internet=yes ipv4-availability=public \
    ipv6-availability=not-available name=interworking \
    network-type=public-chargeable operator-names=Orion:eng \
    realms=orion.area120.com:eap-tls \
    roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000 \
    venue=business-unspecified venue-names=Orion:eng wan-downlink=50 \
    wan-status=up wan-uplink=50
```

:::warning
`wan-downlink=50` 和 `wan-uplink=50` 是占位符：请设置连接速度。某些客户端使用这些值来决定是否加入网络。请为站点设置 `venue`、`venue-names` 及其他值。`domain-names` 是 Hotspot 2.0 运营商的域名。
:::

设置网络名称，并将这两个配置文件分配给接口：

```ros
/interface/wifi
set [ find default-name=wifi1 ] configuration.country=Latvia .mode=ap \
    .ssid=Orion disabled=no interworking=interworking \
    security=orion_password_profile
```

设置您所在的国家/地区。示例使用 `wifi1`；同一命令适用于其他 Wi-Fi 接口。

该接口显示它从配置文件中获取的值：

```ros
/interface/wifi/print detail where name=wifi1
```

```text
Flags: M - MASTER; B - BOUND
0  MB ;;; DFS channel availability check (1 min)
      default-name="wifi1" name="wifi1" l2mtu=1560
      mac-address=02:00:00:00:01:00 arp-timeout=auto
      radio-mac=02:00:00:00:01:00 configuration.ssid="Orion" .mode=ap
      .country=Latvia security=orion_password_profile
      security.management-protection=allowed .wps=disable .eap-accounting=yes
      .authentication-types=wpa2-eap interworking=interworking
      interworking.network-type=public-chargeable .internet=yes
      .venue=business-unspecified .hotspot20=yes .hotspot20-dgaf=yes
      .roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000 .venue-names=Orion:eng
      .ipv4-availability=public .ipv6-availability=not-available
      .realms=orion.area120.com:eap-tls .domain-names=orion.area120.com
      .operator-names=Orion:eng .wan-status=up .wan-downlink=50 .wan-uplink=50
```

:::info
Orion 使用 NAS 标识符来区分不同网络，该标识符即路由器的系统标识。如需更改，请设置标识，例如 `/system/identity/set name=exampleName`。
:::

## 故障排除 {#troubleshooting}

RADIUS 菜单显示服务器收到、接受和拒绝的请求数量，以及超时的请求数量：

![The WinBox RADIUS menu with the radsec server entry and its Status tab](/img/69cd6d8993c7246c.webp)

在命令行中，使用 `/radius/print` 找到服务器的编号，然后对其进行监控：

```ros
/radius/monitor 0 once
```

```text
               pending: 0  
              requests: 2  
               accepts: 0  
               rejects: 0  
            challenges: 0  
  accounting-responses: 0  
         other-replies: 0  
               resends: 0  
              timeouts: 2  
           bad-replies: 0  
      last-request-rtt: 0ms
```

`timeouts` 统计未收到应答的请求数量；在此输出中，服务器未应答。要查看更详细的信息，请记录 RADIUS 数据包日志：

```ros
/system/logging
add topics=radius,debug,packet
```

这些消息会显示在[日志](/docs/diagnostics-monitoring-and-troubleshooting/log)中。已连接的客户端会显示在 `/interface/wifi/registration-table/print` 中。
