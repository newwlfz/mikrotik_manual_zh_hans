---
title: "Interworking for WiFi6"
description: 'This page documents MikroTik RouterOS''s Interworking for WiFi6, enabling secure network discovery and access point selection via IEEE 802.11u/Hotspot 2.0 standards. It explains configuration methods, interworking profile settings, and ANQP elements for enhanced client device communication with access points.'
tags:
  - 'wifi'
  - 'interworking'
  - 'hotspot-20'
source: https://manual.mikrotik.com/docs/7.24/wireless/wifi/interworking-for-wifi6
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T08:08:18.642Z"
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

**子菜单：** `/interface/wifi/interworking`

### 信标和探测响应中的信息元素 {#information-elements-in-beacon-and-probe-response}

通过 Interworking 元素，可以向 beacon 和 probe response 数据包添加一些信息。Interworking 元素的以下参数可以配置：

| 属性 | 说明 |
| :-- | :-- |
| **esr**（*yes \| no*；默认值：**no**） | 紧急服务可达（ESR）。设置为 `yes` 表示可通过该接入点访问紧急服务。 |
| **hessid**（*MAC 地址*；默认值：） | 同质扩展服务集标识符（HESSID）。为相同外部网络提供接入的设备属于同一个同质扩展服务集。该服务集可由 HESSID 标识，该 HESSID 在此集合中的所有接入点上相同。HESSID 的 6 字节值表示为 MAC 地址。它应全局唯一，因此建议使用该服务集中某个接入点的其中一个 MAC 地址。 |
| **internet**（*yes \| no*；默认值：**yes**） | 是否可以通过此连接访问互联网。该信息包含在 Interworking 元素中。 |
| **network-type**（*emergency-only \| personal-device \| private \| private-with-guest \| public-chargeable \| public-free \| test \| wildcard*；默认值：**wildcard**） | 关于网络接入类型的信息。<ul><li><code>emergency-only</code> - 专用于访问紧急服务且仅限此用途的网络；</li><li><code>personal-device</code> - 个人设备网络。此类网络的一个示例是连接到打印机的相机，从而构成用于打印图片的网络；</li><li><code>private</code> - 面向拥有用户账户的用户的网络。通常用于企业中的员工，而非访客；</li><li><code>private-with-guest</code> - 与 private 相同，但提供访客账户；</li><li><code>public-chargeable</code> - 任何人付费即可使用的网络。例如，Hotspot 2.0 服务订阅或酒店客房内的互联网接入；</li><li><code>public-free</code> - 任何人无需付费即可使用的网络。例如，城市中的市政网络或机场 Hotspot；</li><li><code>test</code> - 用于测试和实验用途的网络。不用于生产环境；</li><li><code>wildcard</code> - 用于 Wireless 客户端。以 wildcard 作为 network-type 值发送 probe request 时，无论 Interworking 接入点的实际 network-type 设置如何，它们都会响应。</li></ul>客户端发送 probe request 帧，并将 network-type 设置为其感兴趣的值。它只会收到具有相同值的接入点的回复（wildcard 情况除外）。 |
| **uesa**（*yes \| no*；默认值：**no**） | 未经认证的紧急服务可访问（UESA）。<ul><li><code>no</code> - 表示无法通过此接入点访问未经认证的紧急服务；</li><li><code>yes</code> - 表示可通过此接入点访问更高层的未经认证的紧急服务。</li></ul> |
| **venue**（*venue*；默认值：**unspecified**） | 指定接入点所在的场所。从可用值中选择。示例如下：<br/><code>venue=business-bank</code><br/><code>venue=mercantile-shopping-mall</code><br/><code>venue=educational-university-or-college</code><br/><br/> |

### ANQP 元素 {#anqp-elements}

Access network query protocol（接入网络查询协议，ANQP）。探测响应和信标帧并未包含所有必要信息。为了让客户端设备在选择要关联的接入点之前获取更多信息，使用了 ANQP。接入点可在多个 ANQP 元素中存储信息。客户端设备将使用 ANQP 仅查询其感兴趣的信息。这减少了关联前所需的时间。

| Property | Description |
| :-- | :-- |
| **3gpp-raw** (*octet string in hex*; Default: ) | 蜂窝网络通告信息：国家和网络代码。这有助于 Hotspot 2.0 客户端选择接入点以接入 3GPP 网络。有关该字段的格式，请参阅 3GPP TS 24.302（附录 H）。查询时，该值会在 ANQP 响应中发送。 |
| **3gpp-info**(*number/number*; Default: ) | 蜂窝网络通告信息：国家和网络代码。这有助于 Hotspot 2.0 客户端选择接入点以接入 3GPP 网络。格式为“mcc/mnc”。可用逗号分隔来定义多个 mcc/mnc 对。 |
| **authentication-types** (*dns-redirection:`url` \| https-redirection:`url` \| online-enrollment:`url` \| terms-and-conditions:`url`*; Default: ) | 仅当 asra 设置为 <code>yes</code> 时该属性才生效。<code>url</code> 的值是可选的，如果选择了 <code>dns-redirection</code> 或 <code>online-enrollment</code>，则无需设置。要将 <code>url</code> 的值设置为空字符串，请使用双引号。例如：<br/><code>authentication-types=online-enrollment:""</code><br/> |
| **connection-capabilities** (*number:number:closed\|open\|unknown*; Default: ) | 该选项用于提供有关允许的 IP 协议和端口的信息。该信息可在 ANQP 响应中提供。第一个数字表示 IP 协议号，第二个数字表示端口号。<ul><li><code>closed</code> - 协议和端口组合不被允许时设置；</li><li><code>open</code> - 协议和端口组合被允许时设置；</li><li><code>unknown</code> - 协议和端口组合为允许或不允许时设置。</li></ul> 例如：<br/><code>connection-capabilities=6:80:open,17:5060:closed</code><br/><br/> 在接入点上设置这样的值，可告知正在连接该接入点的无线客户端：HTTP（6 - TCP，80 - HTTP）被允许，而 VoIP（17 - UDP；5060 - VoIP）不被允许。<br/>该属性不会限制或允许这些协议和端口的使用，它只是向正在连接接入点的站点设备提供信息。 |
| **domain-names** (*list of strings*; Default: ) | 零个或多个完全限定域名（FQDN），用于指示运营该 Hotspot 的实体。正在连接接入点的站点可以请求该 ANQP 属性，并检查其拥有凭据的域名中是否存在后缀匹配。 |
| **ipv4-availability** (*double-nated \| not-available \| port-restricted \| port-restricted-double-nated \| port-restricted-single-nated \| public \| single-nated \| unknown*; Default: **not-available**) | 有关可用的 IPv4 地址及接入方式的信息。<ul><li><code>not-available</code> - 地址类型不可用；</li><li><code>public</code> - 公网 IPv4 地址可用；</li><li><code>port-restricted</code> - 端口受限的 IPv4 地址可用；</li><li><code>single-nated</code> - 单重 NAT 的私有 IPv4 地址可用；</li><li><code>double-nated</code> - 双重 NAT 的私有 IPv4 地址可用；</li><li><code>port-restricted-single-nated</code> - 端口受限的 IPv4 地址和单重 NAT 的 IPv4 地址可用；</li><li><code>port-restricted-double-nated</code> - 端口受限的 IPv4 地址和双重 NAT 的 IPv4 地址可用；</li><li><code>unknown</code> - 地址类型的可用性未知。</li></ul> |
| **ipv6-availability** (*available \| not-available \| unknown*; Default: **not-available**) | 有关可用的 IPv6 地址及接入方式的信息。<ul><li><code>not-available</code> - 地址类型不可用；</li><li><code>available</code> - 地址类型可用；</li><li><code>unknown</code> - 地址类型的可用性未知。</li></ul> |
| **realms** (*string:eap-sim\|eap-aka\|eap-tls\|not-specified*; Default: ) | 有关支持的 realm 及对应 EAP 方法的信息。<br/><code>realms=example.com:eap-tls,foo.ba:not-specified</code><br/> |
| **realms-raw** (*octet string in hex*; Default: ) | 手动设置 NAI Realm ANQP 元素。 |
| **roaming-ois** (*octet string in hex*; Default: ) | 组织标识符（OI）通常是 24 位的唯一标识符，例如组织唯一标识符（OUI）或公司标识符（CID）。在某些情况下，OI 会更长，例如 OUI-36。订阅服务提供商（SSP）可通过其 OI 指定。roaming-ois 属性可包含零个或多个 SSP OI，其网络可通过该 AP 访问。多个 OI 值可用逗号分隔的十六进制字符串指定。例如： <br/><code>roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000</code><br/> |
| **venue-names** (*string:lang*; Default: ) | 场所名称可用于提供有关场所的附加信息。它有助于客户端选择合适的接入点。Venue-names 参数由零个或多个包含场所名称和语言代码的对组成： <br/><code>venue-names=CoffeeShop:eng,TiendaDeCafe:es</code><br/><br/>Language Code 字段的值是从 ISO-639 中选择的两到三个字符的语言代码。 |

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
NAS-id that's used by Orion to differentiate networks is equal to the system identity. To adjust the nas-id, you can do "/system/identity/set name=exampleName".
:::

## Troubleshooting

To check the status of RADIUS messages, you can use the radius menu.  
![](/img/69cd6d8993c7246c.webp)  
Or alternatively via the command line run "/radius/monitor X", X being the numerical ID, you can see the IDs with `/radius/print`.  
For more information, additional logging can be configured under "/system/logging/add topics=radius,debug,packet". You can view results under ["/log"](/docs/diagnostics-monitoring-and-troubleshooting/log).

To view active wireless connections check the WiFi registration table (*`/interface/wifi/registration-table/print`*).
