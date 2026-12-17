---
title: "WiFi6 互通"
description: "本页介绍 MikroTik RouterOS 面向 WiFi6 的 Interworking 功能，该功能通过 IEEE 802.11u/Hotspot 2.0 标准实现安全的网络发现与接入点选择。文中说明配置方法、Interworking 配置项设置以及 ANQP 元素，以增强客户端设备与接入点之间的通信。"
tags:
  - 'wifi'
  - 'interworking'
  - 'hotspot-20'
source: https://manual.mikrotik.com/docs/7.25/wireless/wifi/interworking-for-wifi6
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "WiFi6 互通"
translated_at: "2026-12-17T10:51:50.529Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## Interworking

互通指两个或多个事物协同工作。为获得更佳的无线网络体验，接入点与无线客户端设备之间必须交换网络信息。基本无线信标与探测请求中可携带的信息十分有限。为此，制定了 IEEE 802.11u™-2011（与外部网络互通）标准，规定设备之间应如何交换信息。互通服务可增强网络发现与接入点选择过程。无线客户端设备可依据更多条件来选择要关联的网络。

## Hotspot 2.0

Hotspot 2.0 是由 Wi-Fi Alliance 制定并拥有的规范，旨在让连接 Wi-Fi 网络时获得更接近蜂窝网络的体验。为提高无线网络安全性，Hotspot 2.0 接入点使用强制性的 WPA2 认证。Hotspot 2.0 依赖互通，并加入了自身的一些属性和流程。

互通配置文件依据 IEEE 802.11u 和 Hotspot 2.0 Release 1 规范实现。

:::info
本手册页介绍 **wifi-qcom** 软件包设备的配置。
:::

## 配置属性 {#configuration-properties}

:::info
配置 **Interworking** 有两种方式。

可以在“`WiFi>Interworking"` 选项卡中将其配置为“profile”，然后在 `WiFi>WiFi` 选项卡中将其应用到接口上：先选择 WiFi 接口，再在“Interworking”选项卡的“Interworking”字段中选择该 profile。

也可以不使用“profile”，直接在接口设置中配置：在 `WiFi>WiFi` 选项卡中选择 WiFi 接口，然后进入“Interworking”选项卡。
:::

**Sub-menu:** `/interface/wifi/interworking`

### 信标和探测响应中的信息元素 {#information-elements-in-beacon-and-probe-response}

通过 Interworking 元素，可以向 beacon 和 probe response 数据包添加一些信息。Interworking 元素的以下参数可以配置：

| Property | Description |
| :-- | :-- |
| **esr** (*yes \| no*; Default: **no**) | Emergency services reachable (ESR). Set to `yes` in order to indicate that emergency services are reachable through the access point. |
| **hessid** (*MAC address*; Default: ) | Homogenous extended service set identifier (HESSID). Devices that provide access to the same external networks are in one homogenous extended service set. This service set can be identified by HESSID that is the same on all access points in this set. The 6-byte value of HESSID is represented as a MAC address. It should be globally unique, therefore it is advised to use one of the MAC addresses of an access point in the service set. |
| **internet** (*yes \| no*; Default: **yes**) | Whether the internet is available through this connection or not. This information is included in the Interworking element. |
| **network-type** (*emergency-only \| personal-device \| private \| private-with-guest \| public-chargeable \| public-free \| test \| wildcard*; Default: **wildcard**) | Information about network access type.<ul><li><code>emergency-only</code> - a network dedicated and limited to accessing emergency services;</li><li><code>personal-device</code> - a network of personal devices. An example of this type of network is a camera that is attached to a printer, thereby forming a network for the purpose of printing pictures;</li><li><code>private</code> - network for users with user accounts. Usually used in enterprises for employees, not guests;</li><li><code>private-with-guest</code> - same as private, but guest accounts are available;</li><li><code>public-chargeable</code> - a network that is available to anyone willing to pay. For example, a subscription to Hotspot 2.0 service or in-room internet access in a hotel;</li><li><code>public-free</code> - network is available to anyone without any fee. For example, municipal network in city or airport Hotspot;</li><li><code>test</code> - network used for testing and experimental uses. Not used in production;</li><li><code>wildcard</code> - is used on Wireless clients. Sending a probe request with a wildcard as the network type value will make all Interworking Access Points respond despite their actual network-type setting.</li></ul>A client sends a probe request frame with network-type set to the value it is interested in. It will receive replies only from access points with the same value (except the case of wildcard). |
| **uesa** (*yes \| no*; Default: **no**) | Unauthenticated emergency service accessible (UESA).<ul><li><code>no</code> - indicates that no unauthenticated emergency services are reachable through this Access Point;</li><li><code>yes</code> - indicates that higher layer unauthenticated emergency services are reachable through this Access Point.</li></ul> |
| **venue** (*venue*; Default: **unspecified**) | Specify the venue in which the Access Point is located. Choose the value from the available ones. Some examples:<br/><code>venue=business-bank</code><br/><code>venue=mercantile-shopping-mall</code><br/><code>venue=educational-university-or-college</code><br/><br/> |

### ANQP elements

Access network query protocol（接入网络查询协议，ANQP）。探测响应和信标帧并未包含所有必要信息。为了让客户端设备在选择要关联的接入点之前获取更多信息，使用了 ANQP。接入点可在多个 ANQP 元素中存储信息。客户端设备将使用 ANQP 仅查询其感兴趣的信息。这减少了关联前所需的时间。

| Property | Description |
| :-- | :-- |
| **3gpp-raw** (*octet string in hex*; Default: ) | Cellular network advertisement information - country and network codes. This helps Hotspot 2.0 clients in the selection of an Access Point to access 3GPP network. Please see 3GPP TS 24.302. (Annex H) for a format of this field. This value is sent in ANQP response if queried. |
| **3gpp-info**(*number/number*; Default: ) | Cellular network advertisement information - country and network codes. This helps Hotspot 2.0 clients in the selection of an Access Point to access 3GPP network.  Written as "mcc/mnc". Multiple mcc/mnc pairs can be defined, by separating them with a comma. |
| **authentication-types** (*dns-redirection:`url` \| https-redirection:`url` \| online-enrollment:`url` \| terms-and-conditions:`url`*; Default: ) | This property is only effective when asra is set to <code>yes</code>. Value of <code>url</code> is optional and not needed if <code>dns-redirection</code> or <code>online-enrollment</code> is selected. To set the value of <code>url</code> to empty string use double quotes. For example:<br/><code>authentication-types=online-enrollment:""</code><br/> |
| **connection-capabilities** (*number:number:closed\|open\|unknown*; Default: ) | This option allows providing information about the allowed IP protocols and ports. This information can be provided in ANQP response. The first number represents the IP protocol number, the second number represents a port number.<ul><li><code>closed</code> - set if protocol and port combination is not allowed;</li><li><code>open</code> - set if protocol and port combination is allowed;</li><li><code>unknown</code> - set if protocol and port combination is either open or closed.</li></ul> Example: <br/><code>connection-capabilities=6:80:open,17:5060:closed</code><br/><br/> Setting such a value on an Access Point informs the Wireless client, which is connecting to the Access Point, that HTTP (6 - TCP, 80 - HTTP) is allowed and VoIP (17 - UDP; 5060 - VoIP) is not allowed. <br/>This property does not restrict or allow usage of these protocols and ports, it only gives information to the station device which is connecting to the Access Point. |
| **domain-names** (*list of strings*; Default: ) | None or more fully qualified domain names (FQDN) that indicate the entity operating the Hotspot. A station that is connecting to the Access Point can request this ANQP property and check if there is a suffix match with any of the domain names it has credentials to. |
| **ipv4-availability** (*double-nated \| not-available \| port-restricted \| port-restricted-double-nated \| port-restricted-single-nated \| public \| single-nated \| unknown*; Default: **not-available**) | Information about what IPv4 address and access are available.<ul><li><code>not-available</code> - Address type not available;</li><li><code>public</code> - public IPv4 address available;</li><li><code>port-restricted</code> - port-restricted IPv4 address available;</li><li><code>single-nated</code> - single NATed private IPv4 address available;</li><li><code>double-nated</code> - double NATed private IPv4 address available;</li><li><code>port-restricted-single-nated</code> -port-restricted IPv4 address and single NATed IPv4 address available;</li><li><code>port-restricted-double-nated</code> - port-restricted IPv4 address and double NATed IPv4 address available;</li><li><code>unknown</code> - availability of the address type is not known.</li></ul> |
| **ipv6-availability** (*available \| not-available \| unknown*; Default: **not-available**) | Information about what IPv6 address and access are available.<ul><li><code>not-available</code> - Address type not available;</li><li><code>available</code> - address type available;</li><li><code>unknown</code> - availability of the address type is not known.</li></ul> |
| **realms** (*string:eap-sim\|eap-aka\|eap-tls\|not-specified*; Default: ) | Information about supported realms and the corresponding EAP method.<br/><code>realms=example.com:eap-tls,foo.ba:not-specified</code><br/> |
| **realms-raw** (*octet string in hex*; Default: ) | Set NAI Realm ANQP-element manually. |
| **roaming-ois** (*octet string in hex*; Default: ) | Organization identifier (OI) usually is a 24-bit unique identifier like organizationally unique identifier (OUI) or company identifier (CID). In some cases, OI is longer for example OUI-36. A subscription service provider (SSP) can be specified by its OI. roaming-ois property can contain zero or more SSP OIs whose networks are accessible via this AP. Multiple OI values can be specified as comma-separated hex strings. For example: <br/><code>roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000</code><br/> |
| **venue-names** (*string:lang*; Default: ) | Venue name can be used to provide additional info on the venue. It can help the client to choose a proper Access Point. The Venue-names parameter consists of zero or more pairs that contain Venue Name and Language Code: <br/><code>venue-names=CoffeeShop:eng,TiendaDeCafe:es</code><br/><br/>The Language Code field value is a two or three-character language code selected from ISO-639. |

#### Realms 原始数据 {#realms-raw}

**realms-raw** - 十六进制值字符串列表。每个字符串指定 “NAI Realm Tuple” 的内容，不包含 “NAI Realm Data Field Length” 字段。

每个十六进制编码的字符串必须由以下字段组成：

```
- NAI Realm Encoding (1 byte)
- NAI Realm Length (1 byte)
- NAI Realm (variable)
- EAP Method Count (1 byte)
- EAP Method Tuples (variable)
```

例如，值“00045465737401020d00”解码为：

```
- NAI Realm Encoding: 0 (rfc4282)
- NAI Realm Length: 4
- NAI Realm: Test
- EAP Method Count: 1
- EAP Method Length: 2
- EAP Method Tuple: TLS, no EAP method parameters
```

注意，设置“realms-raw=00045465737401020d00”与设置“realms=Test:eap-tls”生成的通告内容相同。

有关完整的 NAI Realm 编码，请参阅 802.11-2016 第 9.4.5.10 节。

### Hotspot 2.0 ANQP 元素 {#hotspot-20-anqp-elements}

Hotspot 2.0 规范引入了一些额外的 ANQP 元素。这些元素使用 ANQP 厂商特定元素 ID。以下是可用于更改这些元素的属性。

| 属性 | 说明 |
| :-- | :-- |
| **hotspot20**（*yes \| no*；默认：**yes**） | 指示接入点的 Hotspot 2.0 能力。 |
| **hotspot20-dgaf**（*yes \| no*；默认：**yes**） | 下行组寻址转发（DGAF）。设置 DGAF 位的值，以指示发往客户端的组播和广播帧是禁用还是启用。<ul><li><code>yes</code> - 启用发往客户端的组播和广播帧；</li><li><code>no</code> - 禁用发往客户端的组播和广播帧。</li></ul>要禁用组播和广播帧，请设置 <code>multicast-helper=full</code>。 |
| **operational-classes**（*list of numbers*；默认：） | 有关同一 ESS 的其他可用频段的信息。 |
| **operator-names**（*string:lang*；默认：） | 设置运营商名称。必须为每个运营商名称条目指定语言。operator-names 参数由零个或多个包含运营商名称和语言代码的二元组组成：<br/><code>operator-names=BestOperator:eng,MejorOperador:es</code><br/><br/>语言代码字段值是从 ISO-639 中选择的两位或三位字符的语言代码。 |
| **wan-at-capacity**（*yes \| no*；默认：**no**） | 接入点或网络是否已达到最大容量。如果设置为 `yes`，则不允许其他移动设备关联到 AP。 |
| **wan-downlink**（*number*；默认：**0**） | WAN 连接的下行速度，单位为 kbps。如果下行速度未知，请设置为 0。 |
| **wan-downlink-load**（*number*；默认：**0**） | 在 <code>wan-measurement-duration</code> 内测得的 WAN 连接下行负载。取值范围为 0 到 255。<ul><li><code>0</code> - 未知；</li><li><code>255</code> - 100%。</li></ul> |
| **wan-measurement-duration**（*number*；默认：**0**） | 测量 wan-downlink-load 和 <code>wan-uplink-load</code> 的持续时间。值为 0 到 65535 的数字，表示十分之一秒。<ul><li><code>0</code> - 未测量；</li><li><code>10</code> - 1 秒；</li><li><code>65535</code> - 1 小时 49 分钟或更长。</li></ul> |
| **wan-status**（*down \| reserved \| test \| up*；默认：**reserved**） | 有关接入点 WAN 连接状态的信息。不使用 `reserved` 值。 |
| **wan-symmetric**（*yes \| no*；默认：**no**） | WAN 链路是否对称（上行和下行速度相同）。 |
| **wan-uplink**（*number*；默认：**0**） | WAN 连接的上行速度，单位为 kbps。如果上行速度未知，请设置为 0。 |
| **wan-uplink-load**（*number*；默认：**0**） | 在 wan-measurement-duration 内测得的 WAN 连接上行负载。取值范围为 0 到 255。<ul><li><code>0</code> - 未知；</li><li><code>255</code> - 100%。</li></ul> |

### 其他属性 {#other-properties}

| 属性 | 说明 |
| :-- | :-- |
| **comment** (*string*；默认：) | 配置文件的简短说明 |
| **name** (*string*；默认：) | Interworking 配置文件的名称。 |

## 使用原生 RadSec 和 Orion Wifi 的配置指南 {#configuration-guide-using-native-radsec-and-orion-wifi}

本指南介绍如何设置 MikroTik 设备，以便将其与 RadSec 代理和 Orion Wifi 配合使用；主要配置步骤保持不变，同样适用于其他服务商。

必须在无线局域网控制器与 Orion Wifi 之间建立安全的 RADIUS 连接。  
Orion Wifi 使用 RADIUS over TLS（RadSec）来确保 AAA 流量的端到端加密。

### 导入 RadSec 证书 {#import-radsec-certificates}

在此步骤中，将导入您应已从 Orion 下载的 RadSec 证书（在 Orion 门户的“Manage”选项卡中，位于“RadSec Certificates” > “Download Orion Certificates” > “Generate Client Certificate Bundle”下）。

1) 将证书拖放到 WinBox 中，或改用 FTP/SFTP 将其上传到路由器。

确保文件系统中包含全部 3 个证书文件（可使用 `/file/print` 命令查看）：

```ros
[admin@MikroTik] > /file/print
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                      TYPE       SIZE      LAST-MODIFIED      
0 bw.radsec.cacert.pem      .pem file  716       2025-08-19 15:01:56
1 key.pem                   .pem file  227       2025-08-19 15:01:54
2 cert.pem                  .pem file  895       2025-08-19 15:01:54
```

1) 逐个导入证书文件。

首先导入 RadSec CA 证书：

```ros
/certificate/import file-name=bw.radsec.cacert.pem passphrase=""
```

 然后，导入客户端证书（AP 将使用该证书进行 RadSec 连接）：

```ros
/certificate/import file-name=cert.pem passphrase=""
```

最后，导入客户端证书的密钥：

```ros
/certificate/import file-name=key.pem passphrase=""
```

证书导入后，应如下所示（CA RadSec 证书应为受信任状态，而客户端/AP 证书应标记为“Trusted”和“Private-Key”）：

```ros
[admin@MikroTik] > /certificate/print
Flags: K - PRIVATE-KEY; T - TRUSTED
Columns: NAME, COMMON-NAME, SUBJECT-ALT-NAME, SKID
#    NAME                    COMMON-NAME                                      SUBJECT-ALT-NAME                                     SKID                                    
0  T bw.radsec.cacert.pem_0  Buttonwood Radsec CA                                                                                  XXYYXXYYXXYYXXYYXXYYXXYYXXYYXXYYXXYYXXY
1 KT cert.pem_0              xxxxx.yyyyyyyyyyyyyyyyyyy.orion.area120.com  DNS:xxxxx.yyyyyyyyyyyyyyyyyyy.orion.area120.com                                          
```

### 配置 Radius 客户端 {#configure-radius-client}

配置 RadSec 客户端：

```ros
/radius
add address=216.239.32.91 certificate=cert.pem_0 protocol=radsec radsec-timeout=1s500ms service=wireless
```

### 设置 WiFi 接口 {#setup-wifi-interfaces}

1) 创建用于执行 802.1x 认证的无线安全配置文件：

```ros
/interface/wifi/security
add authentication-types=wpa2-eap disabled=no eap-accounting=yes management-protection=allowed name=orion_password_profile wps=disable
```

1) 配置 interworking 配置文件（hotspot 2.0）：

```ros
/interface/wifi/interworking
add disabled=no domain-names=orion.area120.com hotspot20=yes hotspot20-dgaf=yes internet=yes ipv4-availability=public ipv6-availability=not-available name=interworking network-type=public-chargeable operator-names=Orion:eng \
    realms=orion.area120.com:eap-tls roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000 venue=business-unspecified venue-names=Orion:eng wan-downlink=50 wan-status=up wan-uplink=50
```

:::warning
特别注意 “wan-downlink” 和 “wan-uplink”：本场景中 “50” 仅作占位符，请务必根据实际环境调整这些值，部分客户端设备会用它判断是否应加入网络。按需设置 “venue”（场馆类型）、“venue-names” 以及其他适用属性。“domain-names” 应为 hotspot 2.0 运营商的域名。
:::

1) 配置 SSID，并为接口应用安全与 interworking 配置文件：

```ros
/interface/wifi
set [ find default-name=wifi1 ] configuration.country=Latvia .mode=ap .ssid=Orion disabled=no interworking=interworking security=orion_password_profile
```

确保已配置正确的国家配置文件。本示例使用 “wifi1”，但同样的命令也适用于其他接口。

:::info
Orion 用于区分网络的 NAS-id 与 system identity 相同。要调整 nas-id，可执行“/system/identity/set name=exampleName”。
:::

## 故障排除 {#troubleshooting}

要检查 RADIUS 消息的状态，可以使用 radius 菜单。  
![](/img/69cd6d8993c7246c.webp)  
或者，也可以在命令行中运行 "/radius/monitor X"，其中 X 为数字 ID，可通过 `/radius/print` 查看这些 ID。  
如需了解更多信息，可在 "/system/logging/add topics=radius,debug,packet" 下配置额外的日志记录。可在 ["/log"](/docs/diagnostics-monitoring-and-troubleshooting/log) 中查看结果。

要查看活动的无线连接，请检查 WiFi 注册表（*`/interface/wifi/registration-table/print`*）。
