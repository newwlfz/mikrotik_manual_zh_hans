---
title: "Interworking for WiFi6"
description: 'This page documents MikroTik RouterOS''s Interworking for WiFi6, enabling secure network discovery and access point selection via IEEE 802.11u/Hotspot 2.0 standards. It explains configuration methods, interworking profile settings, and ANQP elements for enhanced client device communication with access points.'
tags:
  - 'wifi'
  - 'interworking'
  - 'hotspot-20'
source: https://manual.mikrotik.com/docs/7.24/wireless/wifi/interworking-for-wifi6
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T07:39:57.582Z"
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

#### Realms raw

**realms-raw** - list of strings with hex values. Each string specifies the contents of "NAI Realm Tuple", excluding the "NAI Realm Data Field Length" field.

Each hex encoded string must consist of the following fields:

```
- NAI Realm Encoding (1 byte)
- NAI Realm Length (1 byte)
- NAI Realm (variable)
- EAP Method Count (1 byte)
- EAP Method Tuples (variable)
```

For example, the value "00045465737401020d00" decodes as:

```
- NAI Realm Encoding: 0 (rfc4282)
- NAI Realm Length: 4
- NAI Realm: Test
- EAP Method Count: 1
- EAP Method Length: 2
- EAP Method Tuple: TLS, no EAP method parameters
```

Note that setting "realms-raw=00045465737401020d00" produces the same advertisement contents as setting "realms=Test:eap-tls".

Refer to 802.11-2016, section 9.4.5.10 for full NAI Realm encoding.

### Hotspot 2.0 ANQP elements

Hotspot 2.0 specification introduced some additional ANQP elements. These elements use an ANQP vendor specific element ID. Here are the available properties to change these elements.

| Property | Description |
| :-- | :-- |
| **hotspot20** (*yes \| no*; Default: **yes**) | Indicates Hotspot 2.0 capability of the Access Point. |
| **hotspot20-dgaf** (*yes \| no*; Default: **yes**) | Downstream Group-Addressed Forwarding (DGAF). Sets value of DGAF bit to indicate whether multicast and broadcast frames to clients are disabled or enabled.<ul><li><code>yes</code> - multicast and broadcast frames to clients are enabled;</li><li><code>no</code> - multicast and broadcast frames to clients are disabled.</li></ul>To disable multicast and broadcast frames set <code>multicast-helper=full</code>. |
| **operational-classes** (*list of numbers*; Default: ) | Information about other available bands of the same ESS. |
| **operator-names** (*string:lang*; Default: ) | Set operator name. Language must be specified for each operator name entry. Operator-names parameter consists of zero or more duple that contain Operator Name and Language Code: <br/><code>operator-names=BestOperator:eng,MejorOperador:es</code><br/><br/>The Language Code field value is a two or three-character language code selected from ISO-639. |
| **wan-at-capacity** (*yes \| no*; Default: **no**) | Whether the Access Point or the network is at its max capacity. If set to `yes` no additional mobile devices will be permitted to associate to the AP. |
| **wan-downlink** (*number*; Default: **0**) | The downlink speed of the WAN connection set in kbps. If the downlink speed is not known, set to 0. |
| **wan-downlink-load** (*number*; Default: **0**) | The downlink load of the WAN connection measured over <code>wan-measurement-duration</code>. Values from 0 to 255.<ul><li><code>0</code> - unknown;</li><li><code>255</code> - 100%.</li></ul> |
| **wan-measurement-duration** (*number*; Default: **0**) | Duration during which wan-downlink-load and <code>wan-uplink-load</code> are measured. Value is a numeric value from 0 to 65535 representing tenths of seconds.<ul><li><code>0</code> - not measured;</li><li><code>10</code> - 1 second;</li><li><code>65535</code> - 1 hour 49 minutes or more.</li></ul> |
| **wan-status** (*down \| reserved \| test \| up*; Default: **reserved**) | Information about the status of the Access Point's WAN connection. The value `reserved` is not used. |
| **wan-symmetric** (*yes \| no*; Default: **no**) | Whether the WAN link is symmetric (upload and download speeds are the same) or not. |
| **wan-uplink** (*number*; Default: **0**) | The uplink speed of the WAN connection set in kbps. If the uplink speed is not known, set to 0. |
| **wan-uplink-load** (*number*; Default: **0**) | The uplink load of the WAN connection measured over wan-measurement-duration. Values from 0 to 255.<ul><li><code>0</code> - unknown;</li><li><code>255</code> - 100%.</li></ul> |

### Other Properties

| Property | Description |
| :-- | :-- |
| **comment** (*string*; Default: ) | Short description of the profile |
| **name** (*string*; Default: ) | Name of the Interworking profile. |

## Configuration guide using native RadSec and Orion Wifi

This guide describes how to set up your MikroTik devices so you can use them with RadSec proxy and Orion Wifi, though the main configuration steps remain the same and will work with different providers as well.

It is important to set up a secure RADIUS connection between the wireless LAN controller and Orion Wifi.  
Orion Wifi uses RADIUS over TLS (RadSec) to ensure end-to-end encryption of AAA traffic.

### Import RadSec certificates

In this step, we will import RadSec certificates you should have downloaded from the Orion (from the Orion portal, in the "Manage" tab, under "RadSec Certificates" > "Download Orion Certificates" > "Generate Client Certificate Bundle").

1) Drag and drop certificates into WinBox or use FTP/SFTP to upload them into the router instead.

Ensure that you have all 3 certificate files in the file system (with the `/file/print` command):

```ros
[admin@MikroTik] > /file/print
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                      TYPE       SIZE      LAST-MODIFIED      
0 bw.radsec.cacert.pem      .pem file  716       2025-08-19 15:01:56
1 key.pem                   .pem file  227       2025-08-19 15:01:54
2 cert.pem                  .pem file  895       2025-08-19 15:01:54
```

1) Import certificate files 1 by 1.

Start with the RadSec CA certificate:

```ros
/certificate/import file-name=bw.radsec.cacert.pem passphrase=""
```

 Then, import client certificate (which the AP will use for RadSec connection):

```ros
/certificate/import file-name=cert.pem passphrase=""
```

Lastly, import client certificate's key:

```ros
/certificate/import file-name=key.pem passphrase=""
```

Once certificates are imported, they should look like this (CA RadSec certificate should be trusted, while client/AP certificate should be flagged "Trusted" and "Private-Key"):

```ros
[admin@MikroTik] > /certificate/print
Flags: K - PRIVATE-KEY; T - TRUSTED
Columns: NAME, COMMON-NAME, SUBJECT-ALT-NAME, SKID
#    NAME                    COMMON-NAME                                      SUBJECT-ALT-NAME                                     SKID                                    
0  T bw.radsec.cacert.pem_0  Buttonwood Radsec CA                                                                                  XXYYXXYYXXYYXXYYXXYYXXYYXXYYXXYYXXYYXXY
1 KT cert.pem_0              xxxxx.yyyyyyyyyyyyyyyyyyy.orion.area120.com  DNS:xxxxx.yyyyyyyyyyyyyyyyyyy.orion.area120.com                                          
```

### Configure Radius client

Configure RadSec client:

```ros
/radius
add address=216.239.32.91 certificate=cert.pem_0 protocol=radsec radsec-timeout=1s500ms service=wireless
```

### Setup WiFi interfaces

1) Create a wireless security profile that would perform 802.1x authentication:

```ros
/interface/wifi/security
add authentication-types=wpa2-eap disabled=no eap-accounting=yes management-protection=allowed name=orion_password_profile wps=disable
```

1) Configure interworking profile (hotspot 2.0):

```ros
/interface/wifi/interworking
add disabled=no domain-names=orion.area120.com hotspot20=yes hotspot20-dgaf=yes internet=yes ipv4-availability=public ipv6-availability=not-available name=interworking network-type=public-chargeable operator-names=Orion:eng \
    realms=orion.area120.com:eap-tls roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000 venue=business-unspecified venue-names=Orion:eng wan-downlink=50 wan-status=up wan-uplink=50
```

:::warning
Pay special attention to "wan-downlink" and "wan-uplink", in this scenario the value of "50" is used as a placeholder, make sure to adjust the values according to your setup, some client devices use it to evaluate if they should join the network. Set “venue” – venue type, ”venue-names” and other attributes as applicable. “domain-names” should be of the hotspot 2.0 Operator.
:::

1) Configure SSID + apply security and interworking profiles to the interface:

```ros
/interface/wifi
set [ find default-name=wifi1 ] configuration.country=Latvia .mode=ap .ssid=Orion disabled=no interworking=interworking security=orion_password_profile
```

Make sure the correct country profile is configured. In this example, we are using “wifi1”, but the same command would work with other interfaces.

:::info
NAS-id that's used by Orion to differentiate networks is equal to the system identity. To adjust the nas-id, you can do "/system/identity/set name=exampleName".
:::

## Troubleshooting

To check the status of RADIUS messages, you can use the radius menu.  
![](/img/69cd6d8993c7246c.webp)  
Or alternatively via the command line run "/radius/monitor X", X being the numerical ID, you can see the IDs with `/radius/print`.  
For more information, additional logging can be configured under "/system/logging/add topics=radius,debug,packet". You can view results under ["/log"](/docs/diagnostics-monitoring-and-troubleshooting/log).

To view active wireless connections check the WiFi registration table (*`/interface/wifi/registration-table/print`*).
