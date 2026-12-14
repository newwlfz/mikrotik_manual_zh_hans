---
title: "Interworking Profiles"
description: 'This page describes MikroTik RouterOS interworking profiles for wireless networks, enabling devices to exchange information via IEEE 802.11u and Hotspot 2.0 standards. It details configuration properties like network types, ANQP elements, and venue information to enhance client device selection and security.'
tags:
  - 'interworking'
  - 'hotspot-20'
  - 'anqp'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/interworking-profiles
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T05:44:35.541Z"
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

**子菜单：** `/interface/wireless/interworking-profiles`

### 信标和探测响应中的信息元素 {#information-elements-in-beacon-and-probe-response}

通过 Interworking 元素，可以将某些信息添加到信标和探测响应数据包中。可以配置 Interworking 元素的以下参数：

| 属性 | 描述 |
| :-- | :-- |
| **asra** (*yes \| no*；默认值：**no**) | Additional Steps Required for Access（访问所需的额外步骤）。如果用户需要采取额外步骤才能访问互联网（例如强制门户），请设置为 `yes`。 |
| **esr** (*yes \| no*；默认值：**no**) | Emergency services reachable（紧急服务可达，ESR）。设置为 `yes` 表示可通过该接入点访问紧急服务。 |
| **hessid** (*MAC 地址*；默认值：) | Homogenous extended service set identifier（同构扩展服务集标识符，HESSID）。提供对同一外部网络访问的设备属于同一个同构扩展服务集。该服务集可通过 HESSID 识别，同一服务集中所有接入点的 HESSID 相同。HESSID 的 6 字节值以 MAC 地址形式表示。它应全局唯一，因此建议使用该服务集中某个接入点的 MAC 地址。 |
| **internet** (*yes \| no*；默认值：**yes**) | 是否可通过该连接访问互联网。此信息包含在 Interworking 元素中。 |
| **network-type** (*emergency-only \| personal-device \| private \| private-with-guest \| public-chargeable \| public-free \| test \| wildcard*；默认值：**wildcard**) | 关于网络访问类型的信息。<ul><li><code>emergency-only</code> - 专用于且仅限于访问紧急服务的网络；</li><li><code>personal-device</code> - 个人设备网络。此类网络的一个例子是连接到打印机的相机，从而构成一个用于打印照片的网络；</li><li><code>private</code> - 面向拥有用户账户的用户的网络。通常用于企业中面向员工而非访客；</li><li><code>private-with-guest</code> - 与 private 相同，但提供访客账户；</li><li><code>public-chargeable</code> - 面向任何愿意付费者的网络。例如订阅 Hotspot 2.0 服务或酒店的客房互联网接入；</li><li><code>public-free</code> - 免费向任何人开放的网络。例如城市中的市政网络或机场 Hotspot；</li><li><code>test</code> - 用于测试和实验目的的网络。不用于生产环境；</li><li><code>wildcard</code> - 用于无线客户端。以 wildcard 作为 network type 值发送探测请求，会使所有 Interworking 接入点响应，而不顾其实际的 network-type 设置。</li></ul>客户端发送探测请求帧时，会将 network-type 设置为其感兴趣的值。它只会收到具有相同值的接入点的回复（wildcard 的情况除外）。 |
| **uesa** (*yes \| no*；默认值：**no**) | Unauthenticated emergency service accessible（未经认证的紧急服务可达，UESA）。<ul><li><code>no</code> - 表示无法通过该接入点访问未经认证的紧急服务；</li><li><code>yes</code> - 表示可通过该接入点访问更高层的未经认证的紧急服务。</li></ul> |
| **venue** (*venue*；默认值：**unspecified**) | 指定接入点所在的场所。从可用值中选择。示例：<br/><code>venue=business-bank</code><br/><code>venue=mercantile-shopping-mall</code><br/><code>venue=educational-university-or-college</code> |

### ANQP 元素 {#anqp-elements}

Access network query protocol（接入网络查询协议，ANQP）。探测响应和信标帧并未包含所有必要信息。为了让客户端设备在选择要关联的接入点之前获取更多信息，使用了 ANQP。接入点可在多个 ANQP 元素中存储信息。客户端设备将使用 ANQP 仅查询其感兴趣的信息。这减少了关联前所需的时间。

| 属性 | 描述 |
| :-- | :-- |
| **3gpp-raw** (*十六进制八位字节串*；默认值：) | 蜂窝网络通告信息 - 国家代码和网络代码。这有助于 Hotspot 2.0 客户端选择接入点以访问 3GPP 网络。该字段的格式请参阅 3GPP TS 24.302（附录 H）。在被查询时，该值会在 ANQP 响应中发送。 |
| **3gpp-info**(*number/number*；默认值：) | 蜂窝网络通告信息 - 国家代码和网络代码。这有助于 Hotspot 2.0 客户端选择接入点以访问 3GPP 网络。写作 “mcc/mnc”。用法与 “3gpp-raw” 相同，但不使用十六进制。可通过逗号分隔来定义多个 mcc/mnc 对。 |
| **authentication-types** (*dns-redirection:`url` \| https-redirection:`url` \| online-enrollment:`url` \| terms-and-conditions:`url`*；默认值：) | 仅当 asra 设置为 <code>yes</code> 时，此属性才生效。<code>url</code> 的值是可选的，如果选择了 <code>dns-redirection</code> 或 <code>online-enrollment</code>，则不需要该值。要将 <code>url</code> 的值设置为空字符串，请使用双引号。例如：<br/><code>authentication-types=online-enrollment:""</code> |
| **connection-capabilities** (*number:number:closed\|open\|unknown*；默认值：) | 该选项允许提供关于允许的 IP 协议和端口的信息。此信息可在 ANQP 响应中提供。第一个数字表示 IP 协议号，第二个数字表示端口号。<ul><li><code>closed</code> - 协议与端口的组合不允许时设置；</li><li><code>open</code> - 协议与端口的组合允许时设置；</li><li><code>unknown</code> - 协议与端口的组合为打开或关闭状态时设置。</li></ul> 示例：<br/><code>connection-capabilities=6:80:open,17:5060:closed</code><br/><br/> 在接入点上设置这样的值会告知正在连接该接入点的无线客户端：HTTP（6 - TCP，80 - HTTP）被允许，而 VoIP（17 - UDP；5060 - VoIP）不允许。<br/>此属性不会限制或允许这些协议和端口的使用，它只是向正在连接接入点的站点设备提供信息。 |
| **domain-names** (*字符串列表*；默认值：) | 零个或多个完全限定域名（FQDN），用于指示运营 Hotspot 的实体。正在连接接入点的站点可以请求此 ANQP 属性，并检查其拥有凭据的域名中是否存在后缀匹配。 |
| **ipv4-availability** (*double-nated \| not-available \| port-restricted \| port-restricted-double-nated \| port-restricted-single-nated \| public \| single-nated \| unknown*；默认值：**not-available**) | 关于可用的 IPv4 地址和访问方式的信息。<ul><li><code>not-available</code> - 地址类型不可用；</li><li><code>public</code> - 可用公共 IPv4 地址；</li><li><code>port-restricted</code> - 可用端口受限 IPv4 地址；</li><li><code>single-nated</code> - 可用单重 NAT 的私有 IPv4 地址；</li><li><code>double-nated</code> - 可用双重 NAT 的私有 IPv4 地址；</li><li><code>port-restricted-single-nated</code> - 可用端口受限 IPv4 地址和单重 NAT 的 IPv4 地址；</li><li><code>port-restricted-double-nated</code> - 可用端口受限 IPv4 地址和双重 NAT 的 IPv4 地址；</li><li><code>unknown</code> - 地址类型的可用性未知。</li></ul> |
| **ipv6-availability** (*available \| not-available \| unknown*；默认值：**not-available**) | 关于可用的 IPv6 地址和访问方式的信息。<ul><li><code>not-available</code> - 地址类型不可用；</li><li><code>available</code> - 地址类型可用；</li><li><code>unknown</code> - 地址类型的可用性未知。</li></ul> |
| **realms** (*string:eap-sim\|eap-aka\|eap-tls\|not-specified*；默认值：) | 关于支持的 realms 及相应 EAP 方法的信息。<br/><code>realms=example.com:eap-tls,foo.ba:not-specified</code> |
| **realms-raw** (*十六进制八位字节串*；默认值：) | 手动设置 NAI Realm ANQP 元素。 |
| **roaming-ois** (*十六进制八位字节串*；默认值：) | 组织标识符（OI）通常是 24 位唯一标识符，例如组织唯一标识符（OUI）或公司标识符（CID）。在某些情况下，OI 会更长，例如 OUI-36。订阅服务提供商（SSP）可通过其 OI 来指定。roaming-ois 属性可包含零个或多个 SSP 的 OI，这些 SSP 的网络可通过该 AP 访问。OI 的长度应指定在 OI 本身之前。例如，要设置 E4-8D-8C 和 6C-3B-6B：<br/><code>roaming-ois=03E48D8C036C3B6B</code> |
| **venue-names** (*string:lang*；默认值：) | 场所名称可用于提供关于场所的附加信息。它可以帮助客户端选择合适的接入点。Venue-names 参数由零个或多个包含场所名称和语言代码的二元组组成：<br/><code>venue-names=CoffeeShop:eng,TiendaDeCafe:es</code><br/><br/>Language Code 字段的值是从 ISO-639 中选择的两字符或三字符语言代码。 |

#### Realms raw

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

Once certificates are imported, they should look like this:

![](/img/008d1c527283a5f9.webp)

1) Configure the Radius client:

![](/img/c4e4a528043cd9a8.webp)

Command line equivalent:

```
/radius/add address=216.239.32.91 certificate=cert.pem_0 protocol=radsec service=wireless timeout=1s500ms
```

1) Create a wireless security profile that performs 802.1x authentication:

![](/img/6a844b5ed2cbd001.webp)

![](/img/d13a1203c4fd8709.webp)

![](/img/ba985a4fbb9fdfd3.webp)

The Command line equivalent is:

```
/interface/wireless/security-profiles/add authentication-types=wpa2-eap management-protection=allowed mode=dynamic-keys name=dot1x_profile supplicant-identity="" radius-eap-accounting=yes eap-methods=passthrough
```

1) The next step is configuring the wireless interface and assigning the created security profile. Press “Advanced mode” to see all the options:

![](/img/6b80df698a47676c.webp)

The command line equivalent is:

```
/interface/wireless/set [ find default-name=wlan1 ] mode=ap-bridge security-profile=dot1x_profile wps-mode=disabled
```

Make sure the correct country profile is configured. In this example, we are using “wlan1”, but the same command would work with other interfaces, or as `/interface/wireless/set wlan1`.

1) Configure interworking settings (hotspot 2.0):

![](/img/d8b8c002900a5610.webp)

![](/img/a43e7faa87cacd15.webp)

![](/img/42cd3e6d600d6811.webp)

Command line equivalent:

```
/interface/wireless/interworking-profile/add domain-names=orion.area120.com ipv4-availability=public name=Orion_MikroTik network-type=public-chargeable operator-names=Orion:eng realms=orion.area120.com:eap-tls roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000 venue=business-unspecified venue-names=Orion:eng wan-downlink=50 wan-uplink=50 wan-status=up
```

:::warning
Pay special attention to "wan-downlink" and "wan-uplink", in this scenario the value of "50" is used as a placeholder, make sure to adjust the values according to your setup. Some client devices use it to evaluate if they should join the network. Set “venue” – venue type, ”venue-names” and other attributes as applicable. “domain-names” should be of the hotspot 2.0 Operator.
:::

1) Assign the interworking profile to the interface:

![](/img/9fd765802020f3be.webp)

The command-line equivalent is:

```
/interface/wireless/set wlan1 interworking-profile=Orion_MikroTik
```

If you don't see the interworking-profile field, press "Advanced mode".

Note: NAS-id that's used by Orion to differentiate networks is equal to system identity, to adjust the nas-id, you can do `/system/identity/set name=exampleName`.

## Configuration guide using RadSec proxy and Orion Wifi

This guide describes how to set up your MikroTik devices so you can use them with a RadSec proxy and Orion Wifi, though the main configuration steps remain the same and will work with different providers as well:
This guide assumes that you have configured a radsecproxy with Orion Wifi credentials. Make sure to use the latest long-term or stable RouterOS releases.  
  
It is important to set up a secure RADIUS connection between the wireless LAN controller and Orion Wifi.  
Orion Wifi uses RADIUS over TLS (RadSec) to ensure end-to-end encryption of AAA traffic. This guide is made for scenarios where the RouterOS access point redirects AAA traffic to a RadSec proxy (radsecproxy) before the traffic is sent over the internet.

1) Configure the Radius client that points to radsecproxy:

![](/img/3db4b81f657ab534.webp)

The command line equivalent is:

```
/radius/add address=192.168.88.233 secret=yourSecret service=wireless timeout=1s500ms
```

The secret should match the one configured on the radsecproxy. In this example, “192.168.88.233” is a virtual machine running the proxy.

1) Create a wireless security profile that would perform 802.1x authentication:

![](/img/6a844b5ed2cbd001.webp)

![](/img/d13a1203c4fd8709.webp)

![](/img/ba985a4fbb9fdfd3.webp)

The Command line equivalent is:

```
/interface/wireless/security-profiles/add authentication-types=wpa2-eap management-protection=allowed mode=dynamic-keys name=dot1x_profile supplicant-identity="" radius-eap-accounting=yes eap-methods=passthrough
```

1) The next step is configuring the wireless interface and assigning the created security profile. Press “Advanced mode” to see all the options:

![](/img/6b80df698a47676c.webp)

The command line equivalent is:

```
/interface/wireless/set [ find default-name=wlan1 ] mode=ap-bridge security-profile=dot1x_profile wps-mode=disabled
```

Make sure the correct country profile is configured. In this example, we are using “wlan1”, but the same command would work with other interfaces, or as `/interface/wireless/set wlan1`.

1) Configure interworking settings (hotspot 2.0):

![](/img/d8b8c002900a5610.webp)

![](/img/9bc913aff00b5c99.png)

![](/img/42cd3e6d600d6811.webp)

Command line equivalent:

```
/interface/wireless/interworking-profile/add domain-names=orion.area120.com ipv4-availability=public name=Orion_MikroTik network-type=public-chargeable operator-names=Orion:eng realms=orion.area120.com:eap-tls roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000 venue=business-unspecified venue-names=Orion:eng wan-downlink=50 wan-uplink=50 wan-status=up
```

:::warning
Be sure to specify some value in "wan-downlink" and "wan-uplink", in this scenario the value of "50" is used as a placeholder, some client devices use it to evaluate, if they should join the network. Set “venue” – venue type, ”venue-names” and other attributes as applicable. “domain-names” should be of the hotspot 2.0 Operator.
:::

1) Assign the interworking profile to the interface:

![](/img/9fd765802020f3be.webp)

This step can also be done with the following command:

```
/interface/wireless/set wlan1 interworking-profile=Orion_MikroTik
```

If the radsecproxy is working, then clients with the appropriate Hotspot profile installed should be able to connect.

Note: NAS-id that's used by Orion to differentiate networks is equal to system identity. To adjust the nas-id, you can do `/system/identity/set name=exampleName`.

## Troubleshooting

To check the status of RADIUS messages, you can use the radius menu.  
![](/img/69cd6d8993c7246c.webp)  
Or alternatively, via the command line, run `/radius/monitor X`, X being the numerical ID. You can see the IDs with `/radius/print`.  
For more information, additional logging can be configured under `/system/logging/add topics=radius,debug,packet`. You can view results under [`/log`](/docs/diagnostics-monitoring-and-troubleshooting/log).

To view active wireless connections check the wireless registration table `/interface/wireless/registration-table/print`:

![](/img/ac8d84eba6b9b178.webp)
