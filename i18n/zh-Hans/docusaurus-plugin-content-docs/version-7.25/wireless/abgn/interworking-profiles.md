---
title: "互通配置模板"
description: "本页介绍用于无线网络的 MikroTik RouterOS 互通配置文件，使设备能够通过 IEEE 802.11u 和 Hotspot 2.0 标准交换信息。文中详细说明网络类型、ANQP 元素和场所信息等配置属性，以提升客户端设备的选择效果和安全性。"
tags:
  - 'interworking'
  - 'hotspot-20'
  - 'anqp'
source: https://manual.mikrotik.com/docs/7.25/wireless/abgn/interworking-profiles
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "互通配置模板"
translated_at: "2026-12-17T10:51:50.529Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## Interworking

互通是指两个或多个事物协同工作。为了获得更好的无线网络体验，接入点与无线客户端设备之间必须交换网络信息。基本无线信标和探测请求中可获取的信息有限。为此，制定了 IEEE 802.11u™-2011（与外部网络互通）标准，规定设备之间应如何交换信息。通过互通服务，可以增强网络发现和接入点选择过程。无线客户端设备可以依据更多条件选择要关联的网络。

## Hotspot 2.0

Hotspot 2.0 是由 Wi-Fi Alliance 制定并拥有的规范。其设计旨在让连接 Wi-Fi 网络时获得更接近蜂窝网络的体验。为了提高无线网络安全性，Hotspot 2.0 接入点使用强制性的 WPA2 认证。Hotspot 2.0 依赖互通，并增加了自身的一些特性和流程。

互通配置文件依据 IEEE 802.11u 和 Hotspot 2.0 Release 1 规范实现。

:::info
本手册页介绍旧版 `wireless` 软件包（`/interface/wireless`）的互通配置。对于 `wifi` 软件包（`/interface/wifi`），请参阅 [WiFi6 的互通](/docs/wireless/wifi/interworking-for-wifi6)。
:::

## 配置属性 {#configuration-properties}

**Sub-menu:** `/interface/wireless/interworking-profiles`

### 信标和探测响应中的信息元素 {#information-elements-in-beacon-and-probe-response}

通过 Interworking 元素，可以将某些信息添加到信标和探测响应数据包中。可以配置 Interworking 元素的以下参数：

| Property | Description |
| :-- | :-- |
| **asra** (*yes \| no*; Default: **no**) | Additional Steps Required for Access. Set to `yes`, if a user should take additional steps to access the internet, like the walled garden. |
| **esr** (*yes \| no*; Default: **no**) | Emergency services reachable (ESR). Set to `yes` in order to indicate that emergency services are reachable through the access point. |
| **hessid** (*MAC address*; Default: ) | Homogenous extended service set identifier (HESSID). Devices that provide access to the same external networks are in one homogenous extended service set. This service set can be identified by the HESSID that is the same on all access points in this set. The 6-byte value of HESSID is represented as a MAC address. It should be globally unique, therefore it is advised to use one of the MAC addresses of the access points in the service set. |
| **internet** (*yes \| no*; Default: **yes**) | Whether the internet is available through this connection or not. This information is included in the Interworking element. |
| **network-type** (*emergency-only \| personal-device \| private \| private-with-guest \| public-chargeable \| public-free \| test \| wildcard*; Default: **wildcard**) | Information about network access type.<ul><li><code>emergency-only</code> - a network dedicated and limited to accessing emergency services;</li><li><code>personal-device</code> - a network of personal devices. An example of this type of network is a camera that is attached to a printer, thereby forming a network for the purpose of printing pictures;</li><li><code>private</code> - network for users with user accounts. Usually used in enterprises for employees, not guests;</li><li><code>private-with-guest</code> - same as private, but guest accounts are available;</li><li><code>public-chargeable</code> - a network that is available to anyone willing to pay. For example, a subscription to Hotspot 2.0 service or in-room internet access in a hotel;</li><li><code>public-free</code> - a network is available to anyone without any fee. For example, municipal network in city or airport Hotspot;</li><li><code>test</code> - a network used for testing and experimental uses. Not used in production;</li><li><code>wildcard</code> - It is used on Wireless clients. Sending a probe request with a wildcard as a network type value will make all Interworking Access Points respond despite their actual network-type setting.</li></ul>A client sends a probe request frame with network-type set to a value it is interested in. It will receive replies only from access points with the same value (except the case of wildcard). |
| **uesa** (*yes \| no*; Default: **no**) | Unauthenticated emergency service accessible (UESA).<ul><li><code>no</code> - indicates that no unauthenticated emergency services are reachable through this Access Point;</li><li><code>yes</code> - indicates that higher layer unauthenticated emergency services are reachable through this Access Point.</li></ul> |
| **venue** (*venue*; Default: **unspecified**) | Specify the venue in which the Access Point is located. Choose the value from available ones. Some examples:<br/><code>venue=business-bank</code><br/><code>venue=mercantile-shopping-mall</code><br/><code>venue=educational-university-or-college</code> |

### ANQP elements

Access network query protocol（接入网络查询协议，ANQP）。探测响应和信标帧并未包含所有必要信息。为了让客户端设备在选择要关联的接入点之前获取更多信息，使用了 ANQP。接入点可在多个 ANQP 元素中存储信息。客户端设备将使用 ANQP 仅查询其感兴趣的信息。这减少了关联前所需的时间。

| Property | Description |
| :-- | :-- |
| **3gpp-raw** (*octet string in hex*; Default: ) | Cellular network advertisement information - country and network codes. This helps Hotspot 2.0 clients in the selection of an Access Point to access 3GPP network. Please see 3GPP TS 24.302. (Annex H) for a format of this field. This value is sent in an ANQP response if queried. |
| **3gpp-info**(*number/number*; Default: ) | Cellular network advertisement information - country and network codes. This helps Hotspot 2.0 clients in the selection of an Access Point to access 3GPP network.  Written as "mcc/mnc". Usage is identical to "3gpp-raw", but without using hex. Multiple mcc/mnc pairs can be defined, by separating them with a comma. |
| **authentication-types** (*dns-redirection:`url` \| https-redirection:`url` \| online-enrollment:`url` \| terms-and-conditions:`url`*; Default: ) | This property is only effective when asra is set to <code>yes</code>. Value of <code>url</code> is optional and not needed if <code>dns-redirection</code> or <code>online-enrollment</code> is selected. To set the value of <code>url</code> to empty string use double quotes. For example:<br/><code>authentication-types=online-enrollment:""</code> |
| **connection-capabilities** (*number:number:closed\|open\|unknown*; Default: ) | This option allows providing information about the allowed IP protocols and ports. This information can be provided in ANQP response. The first number represents the IP protocol number, the second number represents a port number.<ul><li><code>closed</code> - set if protocol and port combination is not allowed;</li><li><code>open</code> - set if protocol and port combination is allowed;</li><li><code>unknown</code> - set if protocol and port combination is either open or closed.</li></ul> Example: <br/><code>connection-capabilities=6:80:open,17:5060:closed</code><br/><br/> Setting such a value on an Access Point informs the Wireless client, which is connecting to the Access Point, that HTTP (6 - TCP, 80 - HTTP) is allowed and VoIP (17 - UDP; 5060 - VoIP) is not allowed. <br/>This property does not restrict or allow usage of these protocols and ports, it only gives information to station device which is connecting to Access Point. |
| **domain-names** (*list of strings*; Default: ) | None or more fully qualified domain names (FQDN) that indicate the entity operating the Hotspot. A station that is connecting to the Access Point can request this ANQP property and check if there is a suffix match with any of the domain names it has credentials to. |
| **ipv4-availability** (*double-nated \| not-available \| port-restricted \| port-restricted-double-nated \| port-restricted-single-nated \| public \| single-nated \| unknown*; Default: **not-available**) | Information about what IPv4 address and access is available.<ul><li><code>not-available</code> - Address type not available;</li><li><code>public</code> - public IPv4 address available;</li><li><code>port-restricted</code> - port-restricted IPv4 address available;</li><li><code>single-nated</code> - single NATed private IPv4 address available;</li><li><code>double-nated</code> - double NATed private IPv4 address available;</li><li><code>port-restricted-single-nated</code> -port-restricted IPv4 address and single NATed IPv4 address available;</li><li><code>port-restricted-double-nated</code> - port-restricted IPv4 address and double NATed IPv4 address available;</li><li><code>unknown</code> - availability of the address type is not known.</li></ul> |
| **ipv6-availability** (*available \| not-available \| unknown*; Default: **not-available**) | Information about what IPv6 address and access is available.<ul><li><code>not-available</code> - Address type not available;</li><li><code>available</code> - address type available;</li><li><code>unknown</code> - availability of the address type is not known.</li></ul> |
| **realms** (*string:eap-sim\|eap-aka\|eap-tls\|not-specified*; Default: ) | Information about supported realms and the corresponding EAP method.<br/><code>realms=example.com:eap-tls,foo.ba:not-specified</code> |
| **realms-raw** (*octet string in hex*; Default: ) | Set NAI Realm ANQP-element manually. |
| **roaming-ois** (*octet string in hex*; Default: ) | Organization identifier (OI) is usually a 24-bit unique identifier like organizationally unique identifier (OUI) or company identifier (CID). In some cases, OI is longer for example OUI-36. A subscription service provider (SSP) can be specified by its OI. roaming-ois property can contain zero or more SSPs OIs whose networks are accessible via this AP. Length of OI should be specified before OI itself. For example, to set E4-8D-8C and 6C-3B-6B: <br/><code>roaming-ois=03E48D8C036C3B6B</code> |
| **venue-names** (*string:lang*; Default: ) | Venue name can be used to provide additional info on the venue. It can help the client to choose a proper Access Point. The Venue-names parameter consists of zero or more duples that contain Venue Name and Language Code: <br/><code>venue-names=CoffeeShop:eng,TiendaDeCafe:es</code><br/><br/>The Language Code field value is a two or three-character language code selected from ISO-639. |

#### Realms 原始数据 {#realms-raw}

**realms-raw** - 十六进制值字符串列表。每个字符串指定“NAI Realm Tuple”的内容，不包括“NAI Realm Data Field Length”字段。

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
| **hotspot20** (*yes \| no*；默认：**yes**) | 表示接入点的 Hotspot 2.0 能力。 |
| **hotspot20-dgaf** (*yes \| no*；默认：**yes**) | 下游组寻址转发（DGAF）。设置 DGAF 位的值，以指示发往客户端的组播和广播帧是启用还是禁用。<ul><li><code>yes</code> - 启用发往客户端的组播和广播帧；</li><li><code>no</code> - 禁用发往客户端的组播和广播帧。</li></ul>要禁用组播和广播帧，请设置 <code>multicast-helper=full</code>。 |
| **operational-classes** (*数字列表*；默认：) | 关于同一 ESS 的其他可用频段的信息。 |
| **operator-names** (*string:lang*；默认：) | 设置运营商名称。每个运营商名称条目都必须指定语言。operator-names 参数由零个或多个包含运营商名称和语言代码的二元组组成：<br/><code>operator-names=BestOperator:eng,MejorOperador:es</code><br/><br/>Language Code 字段的值是从 ISO-639 中选择的两位或三位语言代码。 |
| **wan-at-capacity** (*yes \| no*；默认：**no**) | 接入点或网络是否已达到最大容量。如果设置为 `yes`，则不允许其他移动设备关联到该 AP。 |
| **wan-downlink** (*数字*；默认：**0**) | WAN 连接的下行速度，单位为 kbps。如果下行速度未知，请设置为 0。 |
| **wan-downlink-load** (*数字*；默认：**0**) | 在 <code>wan-measurement-duration</code> 期间测得的 WAN 连接下行负载。取值范围为 0 到 255。<ul><li><code>0</code> - 未知；</li><li><code>255</code> - 100%。</li></ul> |
| **wan-measurement-duration** (*数字*；默认：**0**) | 测量 wan-downlink-load 和 <code>wan-uplink-load</code> 的持续时间。取值为 0 到 65535 的数字，表示十分之一秒。<ul><li><code>0</code> - 不测量；</li><li><code>10</code> - 1 秒；</li><li><code>65535</code> - 1 小时 49 分钟或更长。</li></ul> |
| **wan-status** (*down \| reserved \| test \| up*；默认：**reserved**) | 关于接入点 WAN 连接状态的信息。值 `reserved` 表示不通告状态。 |
| **wan-symmetric** (*yes \| no*；默认：**no**) | WAN 链路是否对称（上传和下载速度相同）。 |
| **wan-uplink** (*数字*；默认：**0**) | WAN 连接的上行速度，单位为 kbps。如果上行速度未知，请设置为 0。 |
| **wan-uplink-load** (*数字*；默认：**0**) | 在 wan-measurement-duration 期间测得的 WAN 连接上行负载。取值范围为 0 到 255。<ul><li><code>0</code> - 未知；</li><li><code>255</code> - 100%。</li></ul> |

### 其他属性 {#other-properties}

| 属性 | 说明 |
| :-- | :-- |
| **comment** (*string*；默认：) | 配置文件的简短说明 |
| **name** (*string*；默认：) | Interworking 配置文件的名称。 |

## 使用原生 RadSec 和 Orion Wifi 的配置指南 {#configuration-guide-using-native-radsec-and-orion-wifi}

本指南介绍如何设置 MikroTik 设备，以便将其与 RadSec 代理和 Orion Wifi 配合使用；不过主要配置步骤保持不变，也可适用于其他提供商：
请确保使用最新的 long-term 或 stable 版本 RouterOS。

必须在无线局域网控制器与 Orion Wifi 之间建立安全的 RADIUS 连接。  
Orion Wifi 使用 RADIUS over TLS（RadSec）来确保 AAA 流量的端到端加密。

1) 导入已从 Orion 下载的 RadSec 证书：

在 WinBox 中拖放证书，然后使用 import 功能导入该证书，该功能位于 WinBox 的 `/system/certificates` 下。等效命令行如下：

```
/certificate/import file-name=bw.radsec.cacert.pem passphrase=""
/certificate/import file-name=cert.pem passphrase=""
/certificate/import file-name=key.pem passphrase=""
```

![](/img/ec7b39addec96eaa.webp)

![](/img/e93c0b62bdad9bb8.webp)

![](/img/2b9f3644dbfb3754.webp)

导入证书后，它们应如下所示：

![](/img/008d1c527283a5f9.webp)

1) 配置 Radius 客户端：

![](/img/c4e4a528043cd9a8.webp)

等效命令行：

```
/radius/add address=216.239.32.91 certificate=cert.pem_0 protocol=radsec service=wireless timeout=1s500ms
```

1) 创建执行 802.1x 认证的无线安全配置文件：

![](/img/6a844b5ed2cbd001.webp)

![](/img/d13a1203c4fd8709.webp)

![](/img/ba985a4fbb9fdfd3.webp)

等效命令行如下：

```
/interface/wireless/security-profiles/add authentication-types=wpa2-eap management-protection=allowed mode=dynamic-keys name=dot1x_profile supplicant-identity="" radius-eap-accounting=yes eap-methods=passthrough
```

1) 下一步是配置无线接口并分配已创建的安全配置文件。单击“Advanced mode”以查看所有选项：

![](/img/6b80df698a47676c.webp)

等效命令行如下：

```
/interface/wireless/set [ find default-name=wlan1 ] mode=ap-bridge security-profile=dot1x_profile wps-mode=disabled
```

请确保已配置正确的国家配置文件。本示例使用“wlan1”，但同一命令也适用于其他接口，或可写作 `/interface/wireless/set wlan1`。

1) 配置 interworking 设置（hotspot 2.0）：

![](/img/d8b8c002900a5610.webp)

![](/img/a43e7faa87cacd15.webp)

![](/img/42cd3e6d600d6811.webp)

等效命令行：

```
/interface/wireless/interworking-profile/add domain-names=orion.area120.com ipv4-availability=public name=Orion_MikroTik network-type=public-chargeable operator-names=Orion:eng realms=orion.area120.com:eap-tls roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000 venue=business-unspecified venue-names=Orion:eng wan-downlink=50 wan-uplink=50 wan-status=up
```

:::warning
请特别注意 “wan-downlink” 和 “wan-uplink”；本场景中 “50” 仅用作占位值，请务必根据实际环境调整这些值。部分客户端设备会用它来判断是否应加入网络。请按需设置 “venue”（场地类型）、“venue-names” 及其他属性。“domain-names” 应为 hotspot 2.0 运营商的域名。
:::

1) 将 interworking 配置文件分配到接口：

![](/img/9fd765802020f3be.webp)

等效命令行如下：

```
/interface/wireless/set wlan1 interworking-profile=Orion_MikroTik
```

如果未显示 interworking-profile 字段，请按“Advanced mode”。

注意：Orion 用于区分网络的 NAS-id 等于 system identity，如需调整 nas-id，可执行 `/system/identity/set name=exampleName`。

## 使用 RadSec 代理和 Orion Wifi 的配置指南 {#configuration-guide-using-radsec-proxy-and-orion-wifi}

本指南介绍如何设置 MikroTik 设备，以便将其与 RadSec 代理和 Orion Wifi 配合使用；不过主要配置步骤保持不变，也同样适用于不同的提供商：
本指南假设您已使用 Orion Wifi 凭据完成 radsecproxy 配置。请确保使用最新的 long-term 或 stable RouterOS 版本。  
  
在无线局域网控制器和 Orion Wifi 之间建立安全的 RADIUS 连接非常重要。  
Orion Wifi 使用 RADIUS over TLS（RadSec）确保 AAA 流量的端到端加密。本指南适用于 RouterOS 接入点在流量通过互联网发送之前，将 AAA 流量重定向到 RadSec 代理（radsecproxy）的场景。

1) 配置指向 radsecproxy 的 RADIUS 客户端：

![](/img/3db4b81f657ab534.webp)

等效命令行如下：

```
/radius/add address=192.168.88.233 secret=yourSecret service=wireless timeout=1s500ms
```

密钥应与 radsecproxy 上配置的密钥一致。在本示例中，“192.168.88.233”是运行代理的虚拟机。

1) 创建用于执行 802.1x 认证的无线安全配置文件：

![](/img/6a844b5ed2cbd001.webp)

![](/img/d13a1203c4fd8709.webp)

![](/img/ba985a4fbb9fdfd3.webp)

等效命令行如下：

```
/interface/wireless/security-profiles/add authentication-types=wpa2-eap management-protection=allowed mode=dynamic-keys name=dot1x_profile supplicant-identity="" radius-eap-accounting=yes eap-methods=passthrough
```

1) 下一步是配置无线接口并分配已创建的安全配置文件。单击“Advanced mode”以查看所有选项：

![](/img/6b80df698a47676c.webp)

等效命令行如下：

```
/interface/wireless/set [ find default-name=wlan1 ] mode=ap-bridge security-profile=dot1x_profile wps-mode=disabled
```

请确保已配置正确的国家配置文件。本示例使用“wlan1”，但同一命令也适用于其他接口，或可写作 `/interface/wireless/set wlan1`。

1) 配置 interworking 设置（hotspot 2.0）：

![](/img/d8b8c002900a5610.webp)

![](/img/9bc913aff00b5c99.png)

![](/img/42cd3e6d600d6811.webp)

等效命令行：

```
/interface/wireless/interworking-profile/add domain-names=orion.area120.com ipv4-availability=public name=Orion_MikroTik network-type=public-chargeable operator-names=Orion:eng realms=orion.area120.com:eap-tls roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000 venue=business-unspecified venue-names=Orion:eng wan-downlink=50 wan-uplink=50 wan-status=up
```

:::warning
请确保在 "wan-downlink" 和 "wan-uplink" 中指定某个值；在本场景中，"50" 仅用作占位值，部分客户端设备会用它来判断是否应加入网络。根据需要设置“venue”（场所类型）、“venue-names”及其他属性。“domain-names”应为 hotspot 2.0 运营商的值。
:::

1) 将 interworking 配置文件分配到接口：

![](/img/9fd765802020f3be.webp)

此步骤也可通过以下命令完成：

```
/interface/wireless/set wlan1 interworking-profile=Orion_MikroTik
```

如果 radsecproxy 工作正常，那么安装了相应 Hotspot 配置文件的客户端应该能够连接。

注意：Orion 用于区分网络的 NAS-id 等于 system identity。要调整 nas-id，可以执行 `/system/identity/set name=exampleName`。

## 故障排除 {#troubleshooting}

要检查 RADIUS 消息的状态，可以使用 radius 菜单。  
![](/img/69cd6d8993c7246c.webp)  
或者，也可以通过命令行运行 `/radius/monitor X`，其中 X 为数字 ID。可以使用 `/radius/print` 查看这些 ID。  
更多信息：可以在 `/system/logging/add topics=radius,debug,packet` 下配置额外的日志记录。可在 [`/log`](/docs/diagnostics-monitoring-and-troubleshooting/log) 中查看结果。

要查看活动的无线连接，请查看无线注册表 `/interface/wireless/registration-table/print`：

![](/img/ac8d84eba6b9b178.webp)
