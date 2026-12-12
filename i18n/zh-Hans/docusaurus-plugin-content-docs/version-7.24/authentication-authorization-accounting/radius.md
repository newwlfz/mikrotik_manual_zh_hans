---
title: "RADIUS"
description: 'RADIUS enables centralized authentication and accounting for PPP, HotSpot, and other services in MikroTik RouterOS by connecting to a RADIUS server via UDP or RadSec protocol, with configurable ports, shared secrets, and service-specific settings.'
tags:
  - 'radius'
  - 'authentication'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.24/authentication-authorization-accounting/radius
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T11:49:33.698Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RADIUS（Remote Authentication Dial-In User Service 的缩写）是一种远程服务器，为各种网络设备提供认证和计费功能。RADIUS 认证和计费使 ISP 或网络管理员能够通过一台服务器在整个大型网络中管理 PPP 用户接入和计费。MikroTik RouterOS 具有 RADIUS 客户端，可对[路由器本地](/docs/authentication-authorization-accounting/user)[用户](/docs/authentication-authorization-accounting/user)、[HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal)、[PPP](/docs/mobile-networking/ppp) 和 ISDN 连接进行认证。从 RADIUS 服务器收到的属性会覆盖默认配置文件中设置的属性，但如果某些参数未收到，则取自相应的默认配置文件。

仅当在路由器本地数据库中找不到匹配的用户接入记录时，才查询 RADIUS 服务器数据库。

如果启用了 RADIUS 计费，计费信息还会发送到该服务的默认 RADIUS 服务器。

## RADIUS 客户端 {#radius-client}

**子菜单：** `/radius`

此子菜单用于添加和删除 RADIUS 客户端。

:::warning
列表中已添加项目的顺序非常重要。
:::

### 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **accounting-backup** (*yes \| no*; Default: **no**) | 该配置是否用于备用 RADIUS 服务器 |
| **accounting-port** (*integer [1..65535]*; Default: **1813**) | 用于计费的 RADIUS 服务器端口 |
| **address** (*IPv4/IPv6 address*; Default: **0.0.0.0**) | RADIUS 服务器的 IPv4 或 IPv6 地址。 <br/> 支持以下格式： <br/> - <em>ipv4</em> - <em>ipv4</em><code>@</code><em>vrf</em> - <em>ipv6</em> - <em>ipv6</em><code>@</code><em>vrf</em> |
| **authentication-port** (*integer [1..65535]*; Default: **1812**) | 用于身份验证的 RADIUS 服务器端口。 |
| **called-id** (*string*; Default: ) | 取值取决于点对点协议：PPPoE - 服务名称，PPTP - 服务器的 IP 地址，L2TP - 服务器的 IP 地址。 |
| **certificate** (*string*; Default: ) | 启用 RadSec 时用于与 RADIUS 服务器通信的证书文件。 |
| **comment** (*string*; Default: ) |  |
| **disabled** (*yes \| no*; Default: **no**) |  |
| **domain** (*string*; Default: ) | 客户端的 Microsoft Windows 域，传递给需要域验证的 RADIUS 服务器。 |
| **protocol** (*radsec \| udp*; Default: **udp**) | 指定与 RADIUS 服务器通信时使用的协议。 |
| **radsec-timeout**(*time,* Default: **3300ms**) | 超时时间，超过后应通过 RadSec 协议重新发送请求。 |
| **require-message-auth** (*no \| yes-for-request-resp* Default: **yes-for-request-resp**) | 指定是否需要 Message-Authenticator 属性。 |
| **realm** (*string*; Default: ) | 显式声明的 realm（用户域），这样用户无需在用户名中提供正确的 ISP 域名。 |
| **secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于访问 RADIUS 服务器的共享密钥。 |
| **service** (*ppp\|login\|hotspot\|wireless\|dhcp\|ipsec\|dot1x*; Default: ) | 将使用此 RADIUS 服务器的 Router 服务：<ul><li>hotspot - HotSpot 身份验证服务</li><li>login - 路由器的本地用户身份验证</li><li>ppp - 点对点客户端身份验证</li><li>wireless - 无线客户端身份验证</li><li>dhcp - DHCP 协议客户端身份验证（客户端的 MAC 地址作为 User-Name 发送）</li><li>ipsec - ipsec 客户端身份验证</li><li>dot1x - dot1x 身份验证</li></ul> |
| **src-address** (*ipv4/ipv6 address*; Default: **0.0.0.0**) | 发送到 RADIUS 服务器的数据包的源 IP/IPv6 地址 |
| **timeout** (*time*; Default: **1100ms**) | 超时时间，超过后应重新发送请求。 |

:::warning
当 RADIUS 服务器使用 CHAP、MS-CHAPv1、MS-CHAPv2 对用户进行身份验证时，并不使用共享密钥；共享密钥仅用于身份验证应答，由路由器（RADIUS 客户端）进行校验。因此，如果共享密钥有误，RADIUS 服务器会接受请求，但路由器不会接受应答。可通过“*`/radius/monitor`*”命令查看，每当有人尝试连接时，“bad-replies”数值应会增加。
:::

:::danger
如果启用了 RadSec，请确保 RADIUS 服务器使用“**radsec**”作为共享密钥，否则 RADIUS 服务器将无法正确解密数据（出现不可打印字符）。使用 RadSec 时，无论手动设置了什么，RouterOS 都会强制将共享密钥设为“radsec”。详情请参阅 RFC6614。
:::

:::info
如果使用 RadSec，RouterOS 将强制使用 TCP 端口 2083
:::

### 示例 {#example}

要为 HotSpot 和 PPP 服务设置 RADIUS 客户端，并使其通过 RADIUS 服务器（10.0.0.3）进行认证，请执行以下操作：

```ros
[admin@MikroTik] > /radius/add service=hotspot,ppp address=10.0.0.3 secret=ex
[admin@MikroTik] > /radius/print
Flags: X - disabled
# SERVICE CALLED-ID DOMAIN ADDRESS SECRET
0 ppp,hotspot 
```

要使用 RadSec 设置 RADIUS 客户端，请执行以下操作：

```ros
[admin@MikroTik] > /radius/add service=hotspot,ppp address=10.0.0.3 secret=radsec protocol=radsec certificate=client.crt
[admin@MikroTik] > /radius/print
Flags: X - disabled
# SERVICE CALLED-ID DOMAIN ADDRESS SECRET
0 ppp,hotspot 10.0.0.3 radsec
```

:::warning
请确保指定的证书受信任，并且两端的 common-name 验证能够正常工作。
:::

以下是一个简单示例，说明可用于 RADIUS RadSec 配置的证书：

```ros
On server:

#CN should be RADIUS server IP
/certificate/add name=radsec_server common-name=10.155.114.91
/certificate/sign radsec_server

#CN should be RADIUS client IP
/certificate/add name=radsec_client1 common-name=10.155.114.92
/certificate/sign radsec_client1
/user-manager/set radsec-certificate=radsec_server

#Export certificates on the server in order to apply them on client
/certificate/export-certificate type=pkcs12 export-passphrase=verystrongpassword radsec_client1
/certificate/export-certificate type=pkcs12 radsec_server

On client:

#Download both files and upload them to the client
/certificate/import file-name=cert_export_radsec_client1.p12 passphrase=verystrongpassword
/certificate/import file-name=cert_export_radsec_server.p12
/radius/set <radius_client_id_in_list> certificate=cert_export_radsec_client1.p12_0

#After that when RADIUS client tries to connect to the server you should see on status fileld: status="TLS connected".
```

要查看 RADIUS Client 统计信息，请执行以下操作：

```ros
[admin@MikroTik] > /radius/monitor 0
pending: 0
requests: 10
accepts: 4
rejects: 1
resends: 15
timeouts: 5
bad-replies: 0
last-request-rtt: 0s
```

确保为所需的服务启用 RADIUS 认证：

```ros
/ppp/aaa/set use-radius=yes
/ip/hotspot/profile/set default use-radius=yes
```

## 从 RADIUS 终止的连接 {#connection-terminating-from-radius}

**子菜单：** `/radius/incoming`

此功能支持由 RADIUS 服务器发送的未经请求的消息。未经请求的消息扩展了 RADIUS 协议命令，这些命令允许终止已通过 RADIUS 服务器连接的会话。为此，使用 DM（Disconnect-Messages）。断开消息会立即终止用户会话。

:::warning
RouterOS 不支持 POD（Packet of Disconnect），即另一种执行与 Disconnect Messages 类似功能的 RADIUS 访问请求数据包
:::

### 属性 {#properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **accept**（*yes \| no*；默认：**no**） | 是否接受未经请求的消息 |
| **port**（*integer*；默认：**1700**） | 用于监听请求的端口号 |
| **vrf**（*VRF 名称*；默认值：**main**） | 设置服务监听传入连接所用的 VRF |

## 支持的 RADIUS 属性 {#supported-radius-attributes}

可在此下载 [RADIUS reference dictionary.txt](pathname:///assets/319783010_RADIUS_reference_dictionary.txt)，其中包含 MikroTik 设备支持的所有 RADIUS 属性。该文件面向 FreeRADIUS 设计，但也可用于其他 RADIUS 服务器。注意，它可能与 RADIUS 服务器的默认配置文件冲突。请修正配置而非字典，因为 MikroTik RouterOS 不支持其他属性。此外还有 [MikroTik Vendor attributes.txt](pathname:///assets/319783011_MikroTik_Vendor_attributes.txt)，可将其包含在现有字典中，以支持 MikroTik 厂商特定属性。

以下介绍属性及其在 MikroTik 设备与 RADIUS 通信过程中的使用方式。

### Definitions

- **PPPs** - PPP、PPTP、PPPoE
- **默认配置** - 默认 profile 中的设置（用于 PPP），或 HotSpot 服务器设置（用于 HotSpot）

### Access-Request 数据包 {#access-request-packet}

- **Service-Type** - 始终为 “Framed”（仅用于 PPP）。
- **Framed-Protocol** - 始终为 “PPP”（仅用于 PPP）。
- **NAS-Identifier** - 路由器的 identity 名称。
- **NAS-IP-Address** - 路由器自身的 IP 地址。
- **NAS-Port** - 该属性表示正在对用户进行认证的 NAS 的物理端口号。
- **Acct-Session-Id** - 唯一的会话 ID。会话 ID 的前两个符号表示服务类型（PPP、Hotspot 等）。下一个符号在每次重启时递增。最后一组符号在每次新建会话时递增。这意味着，对于同一 RADIUS 类型的服务，在同一次启动中即使重连一百万次，也无法得到相同的 ID。如果 session stop 消息丢失，而 RADIUS 服务器仍保持该会话打开，但随后又收到另一条 session start 消息，那么它必须意识到 stop 消息已丢失，关闭旧会话并开始新会话。
- **NAS-Port-Type** - Async PPP - “Async”；PPTP 和 L2TP - “Virtual”；PPPoE - “Ethernet”；ISDN - “ISDN Sync”；HotSpot - “Ethernet | Cable | Wireless-802.11”（取决于 `/ip/hotspot/profile` 中 nas-port-type 参数的值）。
- **Calling-Station-Id** - PPPoE 和 HotSpot - 大写字母形式的客户端 MAC 地址；PPTP 和 L2TP - 客户端公网 IP 地址。
- **Called-Station-Id** - PPPoE - 服务名；PPTP 和 L2TP - 服务器 IP 地址；HotSpot - HotSpot 服务器名称。
- **NAS-Port-Id** - Async PPP - 串口名称；PPPoE - 服务器运行所在的以太网接口名称；HotSpot - 物理 HotSpot 接口名称（如果已桥接，此处显示网桥端口名称）；ISDN、PPTP 和 L2TP 无此属性。
- **Framed-IP-Address** - Universal Client 转换后 HotSpot 客户端的 IP 地址。
- **Mikrotik-Host-IP** - Universal Client 转换前 HotSpot 客户端的 IP 地址（客户端的原始 IP 地址）。
- **User-Name** - 客户端登录名。
- **MS-CHAP-Domain** - 用户域（如果存在）。
- **Mikrotik-Realm** - 如果在 /radius 菜单中设置了该项，则会作为 Mikrotik-Realm 属性包含在每一个 RADIUS 请求中。如果未设置，则发送与 MS-CHAP-Domain 属性相同的值（如果缺少 MS-CHAP-Domain，则也不包含 Realm）。
- **WISPr-Location-ID** - 在 HotSpot 服务器的 radius-location-id 属性中指定的文本字符串。
- **WISPr-Location-Name** - 在 HotSpot 服务器的 radius-location-name 属性中指定的文本字符串。
- **WISPr-Logoff-URL** - 注销页面的完整链接（例如，**[](http://10.48.0.1/lv/logout)**）。

具体取决于认证方式（注意：HotSpot 默认使用 CHAP，如果启用了未加密密码，也可能使用 PAP，但不能使用 MSCHAP）：

- **User-Password** - 加密密码（用于 PAP 认证）。
- **CHAP-Password**、**CHAP-Challenge** - 加密密码和挑战值（用于 CHAP 认证）。
- **MS-CHAP-Response**、MS-CHAP-Challenge - 加密密码和挑战值（用于 MS-CHAPv1 认证）。
- **MS-CHAP2-Response**、**MS-CHAP-Challenge** - 加密密码和挑战值（用于 MS-CHAPv2 认证）。

### Access-Accepts 数据包 {#access-accepts-packet}

- **Framed-IP-Address** - 分配给客户端的 IP 地址。如果该地址属于 127.0.0.0/8 或 224.0.0.0/3 网段，则使用默认配置文件中的 IP 地址池为客户端分配 IP 地址。如果指定了 Framed-IP-Address，则忽略 Framed-Pool。
- **Framed-IP-Netmask** - 客户端子网掩码。PPPs - 如果指定，则通过 Framed-IP-Address 网关创建到 Framed-IP-Address 所属网络的路由；HotSpot - HotSpot 会忽略此项。
- **Framed-Pool** - IP 地址池名称（在路由器上），用于从中获取客户端的 IP 地址。如果指定了 Framed-IP-Address，则忽略此属性。
- **Framed-IPv6-Prefix** - 分配给客户端的 IPv6 前缀。
- **Mikrotik-Delegated-IPv6-Pool** - 用于前缀委派的 IPv6 地址池。
- **Delegated-IPv6-Prefix** - IPv6 前缀。
- **Delegated-IPv6-Prefix-Pool** - 用于前缀委派的 IPv6 前缀池。

注意：如果指定了 Framed-IP-Address 或 Framed-Pool，则它会覆盖默认配置中的 remote-address。

- **Idle-Timeout** - Overrides idle-timeout in the default configuration.
- **Session-Timeout** - Overrides session-timeout in the default configuration.
- **Port-Limit** - Maximal number of simultaneous connections using the same username (overrides the shared-users property of the HotSpot user profile).
- **Class** - Cookie. Will be included in Accounting-Request unchanged.
- **Framed-Route** - Routes to add on the server. Format is specified in RFC 2865 (Ch. 5.22). Can be specified as many times as needed.
- **Filter-Id** - Firewall filter chain name. It is used to make a dynamic firewall rule. Firewall chain name can have suffix .in or .out, that will install rule only for incoming or outgoing traffic. Multiple Filter-id can be provided, but only last ones for incoming and outgoing are used. For PPPs - filter rules in ppp chain that will jump to the specified chain, if a packet has come to/from the client (that means that you should first create a ppp chain and make jump rules that would put actual traffic to this chain). The same applies for HotSpot, but the rules will be created in hotspot chain.
- **Mikrotik-Mark-Id** - Firewall mangle chain name (HotSpot only). The MikroTik RADIUS client upon receiving this attribute creates a dynamic firewall mangle rule with action=jump chain=hotspot and jump-target equal to the attribute value. Mangle chain name can have suffixes .in or .out, that will install rule only for incoming or outgoing traffic. Multiple Mark-id attributes can be provided, but only last ones for incoming and outgoing is used.
- **Acct-Interim-Interval** - Interim-update for RADIUS client. PPP - if 0 uses the one specified in RADIUS client. HotSpot - only respected if radius-interim-update=received in HotSpot server profile.
- **MS-MPPE-Encryption-Policy** - Require-encryption property (PPPs only).
- **MS-MPPE-Encryption-Types** - Use-encryption property. Non-zero value means to use encryption (PPPs only).
- **Ascend-Data-Rate** - Tx/rx data rate limitation if multiple attributes are provided, first limits tx data rate, second - rx data rate. If used together with Ascend-Xmit-Rate, specifies rx rate. 0 if unlimited. Ignored if Rate-Limit attribute is present.
- **Ascend-Xmit-Rate** - Tx data rate limitation. It may be used to specify tx limit only instead of sending two sequential Ascend-Data-Rate attributes (in that case Ascend-Data-Rate will specify the receive rate). 0 if unlimited. Ignored if Rate-Limit attribute is present.
- **MS-CHAP2-Success** - Auth. response if MS-CHAPv2 was used (for PPPs only).
- **MS-MPPE-Send-Key, MS-MPPE-Recv-Key** - Encryption keys for encrypted PPPs provided by RADIUS server only if MS-CHAPv2 was used as authentication (for PPPs only).
- **Ascend-Client-Gateway** - Client gateway for DHCP-pool HotSpot login method (HotSpot only).
- **Mikrotik-Recv-Limit** - Total receive limit in bytes for the client.
- **Mikrotik-Recv-Limit-Gigawords** - 4G (2^32) bytes of total receive limit (bits 32..63, when bits 0..31 are delivered in Mikrotik-Recv-Limit).
- **Mikrotik-Xmit-Limit** - Total transmit limit in bytes for the client.
- **Mikrotik-Xmit-Limit-Gigawords** - 4G (2^32) bytes of total transmit limit (bits 32..63, when bits 0..31 are delivered in Mikrotik-Xmit-Limit).
- **Mikrotik-Wireless-Forward** - Does not forward the client's frames back to the wireless infrastructure if this attribute is set to "0" (Wireless only).
- **Mikrotik-Wireless-Skip-Dot1x** - Disables 802.1x authentication for the particular wireless client if set to non-zero value (Wireless only).
- **Mikrotik-Wireless-Enc-Algo** - WEP encryption algorithm: 0 - no encryption, 1 - 40-bit WEP, 2 - 104-bit WEP (Wireless only).
- **Mikrotik-Wireless-Enc-Key** - WEP encryption key for the client (Wireless only).
- **Mikrotik-Wireless-VLANID** - VLAN ID for the client (Wireless only).
- **Mikrotik-Wireless-VLANID-type** - VLAN ID type for the client. 0 - 802.1q tag and 1 - 802.1ad tag (Wireless only).
- **Mikrotik-Switching-Filter** - Allows creating dynamic switch rules, when authenticating clients with dot1x server.
- **Mikrotik-Rate-Limit** - Datarate limitation for clients. Format is: rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority] [rx-rate-min[/tx-rate-min]]]] from the point of view of the router (so "rx" is client upload, and "tx" is client download). All rates should be numbers with optional 'k' (1,000s) or 'M' (1,000,000s). If tx-rate is not specified, rx-rate is as tx-rate too. Same goes for tx-burst-rate and tx-burst-threshold and tx-burst-time. If both rx-burst-threshold and tx-burst-threshold are not specified (but burst-rate is specified), rx-rate and tx-rate are used as burst thresholds. If both rx-burst-time and tx-burst-time are not specified, 1s is used as default. Priority takes values 1..8, where 1 implies the highest priority, but 8 - the lowest. If rx-rate-min and tx-rate-min are not specified rx-rate and tx-rate values are used. The rx-rate-min and tx-rate-min values can not exceed rx-rate and tx-rate values.
- **Mikrotik-Group** - Router local user group name (defined in `/user/group`) for local users; HotSpot default profile for HotSpot users; PPP default profile name for PPP users.
- **Mikrotik-Advertise-URL** - URL of the page with advertisements that should be displayed to clients. If this attribute is specified, advertisements are enabled automatically, including transparent proxy, even if they were explicitly disabled in the corresponding user profile. Multiple attribute instances may be sent by RADIUS server to specify additional URLs which are chosen in round robin fashion.
- **Mikrotik-Advertise-Interval** - Time interval between two adjacent advertisements. Multiple attribute instances may be sent by RADIUS server to specify additional intervals. All interval values are treated as a list and are taken one-by-one for each successful advertisement. If end of list is reached, the last value is continued to be used.
- **WISPr-Redirection-URL** - URL, which the clients will be redirected to after successful login.
- **WISPr-Bandwidth-Min-Up** - Minimal datarate (CIR) provided for the client upload.
- **WISPr-Bandwidth-Min-Down** - Minimal datarate (CIR) provided for the client download.
- **WISPr-Bandwidth-Max-Up** - Maximal datarate (MIR) provided for the client upload.
- **WISPr-Bandwidth-Max-Down** - Maximal datarate (MIR) provided for the client download.
- **WISPr-Session-Terminate-Time** - Time, when the user should be disconnected; in "YYYY-MM-DDThh:mm:ssTZD" form, where Y - year; M - month; D - day; T - separator symbol (must be written between date and time); h - hour (in 24 hour format); m - minute; s - second; TZD - time zone in one of these forms: "+hh:mm", "+hhmm", "-hh:mm", "-hhmm".

The received attributes override the default ones (set in the default profile), but if an attribute is not received from the RADIUS server, the default one is to be used.  Rate-Limit takes precedence over all other ways to specify data rate for the client. Ascend data rate attributes are considered second; and WISPr attributes take the last precedence.

Here are some Rate-Limit examples:

- **128k** - rx-rate=128000, tx-rate=128000 (no bursts).
- **64k/128M** - rx-rate=64000, tx-rate=128000000.
- **64k 256k** - rx/tx-rate=64000, rx/tx-burst-rate=256000, rx/tx-burst-threshold=64000, rx/tx-burst-time=1s.
- **64k/64k 256k/256k 128k/128k 10/10** - rx/tx-rate=64000, rx/tx-burst-rate=256000, rx/tx-burst-threshold=128000, rx/tx-burst-time=10s.

### Accounting-Request packet

The accounting request carries the same attributes as Access Request, plus these ones:

- **Acct-Status-Type** - Start, Stop, or Interim-Update.
- **Acct-Authentic** - Either authenticated by RADIUS or Local authority (PPPs only).
- **Class** - RADIUS server cookie, as received in Access-Accept.
- **Acct-Delay-Time** - How long the router tries to send this Accounting-Request packet.

### Stop and Interim-Update Accounting-Request packet

In addition to the accounting start request, the following messages will contain the following attributes:

- **Acct-Session-Time** - Connection uptime in seconds.
- **Acct-Input-Octets** - Bytes received from the client.
- **Acct-Input-Gigawords** - 4G (2^32) bytes received from the client (bits 32..63, when bits 0..31 are delivered in Acct-Input-Octets).
- **Acct-Input-Packets** - Number of packets received from the client.
- **Acct-Output-Octets** - Bytes sent to the client.
- **Acct-Output-Gigawords** - 4G (2^32) bytes sent to the client (bits 32..63, when bits 0..31 are delivered in Acct-Output-Octets).
- **Acct-Output-Packets** - Number of packets sent to the client.

:::warning
RADIUS accounting messages in RouterOS represent output as traffic from the client point of view, for example, for VPN user "test" output is user upload.

:::

### **Stop Accounting-Request packet**

These packets will, in addition to the Interim Update packets, have:

- **Acct-Terminate-Cause** - session termination cause (see RFC 2866 ch. 5.10)
  
  ### **Change of Authorization**

RADIUS disconnect and Change of Authorization (according to RFC3576) are supported as well. These attributes may be changed by a CoA request from the RADIUS server:

- **Mikrotik-Group**
- **Mikrotik-Recv-Limit**
- **Mikrotik-Xmit-Limit**
- **Mikrotik-Rate-Limit**
- **Ascend-Data-Rate** (only if Mikrotik-Rate-Limit is not present)
- **Ascend-XMit-Rate** (only if Mikrotik-Rate-Limit is not present)
- **Mikrotik-Mark-Id**
- **Filter-Id**
- **Mikrotik-Advertise-Url**
- **Mikrotik-Advertise-Interval**
- **Session-Timeout**
- **Idle-Timeout**
- **Port-Limit**

Note that it is not possible to change the IP address, the pool or routes that way - for such changes a user must be disconnected first.

## MikroTik Specific RADIUS Attribute Numeric Values

| Name | VendorID | Value | RFC |
| :-- | :-- | :-- | :-- |
| <strong>MIKROTIK_RECV_LIMIT</strong> | 14988 | 1 |  |
| <strong>MIKROTIK_XMIT_LIMIT</strong> | 14988 | 2 |  |
| <strong>MIKROTIK_GROUP</strong> | 14988 | 3 |  |
| <strong>MIKROTIK_WIRELESS_FORWARD</strong> | 14988 | 4 |  |
| <strong>MIKROTIK_WIRELESS_SKIPDOT1X</strong> | 14988 | 5 |  |
| <strong>MIKROTIK_WIRELESS_ENCALGO</strong> | 14988 | 6 |  |
| <strong>MIKROTIK_WIRELESS_ENCKEY</strong> | 14988 | 7 |  |
| <strong>MIKROTIK_RATE_LIMIT</strong> | 14988 | 8 |  |
| <strong>MIKROTIK_REALM</strong> | 14988 | 9 |  |
| <strong>MIKROTIK_HOST_IP</strong> | 14988 | 10 |  |
| <strong>MIKROTIK_MARK_ID</strong> | 14988 | 11 |  |
| <strong>MIKROTIK_ADVERTISE_URL</strong> | 14988 | 12 |  |
| <strong>MIKROTIK_ADVERTISE_INTERVAL</strong> | 14988 | 13 |  |
| <strong>MIKROTIK_RECV_LIMIT_GIGAWORDS</strong> | 14988 | 14 |  |
| <strong>MIKROTIK_XMIT_LIMIT_GIGAWORDS</strong> | 14988 | 15 |  |
| <strong>MIKROTIK_WIRELESS_PSK</strong> | 14988 | 16 |  |
| <strong>MIKROTIK_TOTAL_LIMIT</strong> | 14988 | 17 |  |
| <strong>MIKROTIK_TOTAL_LIMIT_GIGAWORDS</strong> | 14988 | 18 |  |
| <strong>MIKROTIK_ADDRESS_LIST</strong> | 14988 | 19 |  |
| <strong>MIKROTIK_WIRELESS_MPKEY</strong> | 14988 | 20 |  |
| <strong>MIKROTIK_WIRELESS_COMMENT</strong> | 14988 | 21 |  |
| <strong>MIKROTIK_DELEGATED_IPV6_POOL</strong> | 14988 | 22 |  |
| <strong>MIKROTIK_DHCP_OPTION_SET</strong> | 14988 | 23 |  |
| <strong>MIKROTIK_DHCP_OPTION_PARAM_STR1</strong> | 14988 | 24 |  |
| <strong>MIKROTIK_DHCP_OPTION_PARAM_STR2</strong> | 14988 | 25 |  |
| <strong>MIKROTIK_WIRELESS_VLANID</strong> | 14988 | 26 |  |
| <strong>MIKROTIK_WIRELESS_VLANIDTYPE</strong> | 14988 | 27 |  |
| <strong>MIKROTIK_WIRELESS_MINSIGNAL</strong> | 14988 | 28 |  |
| <strong>MIKROTIK_WIRELESS_MAXSIGNAL</strong> | 14988 | 29 |  |
| <strong>Mikrotik-Switching-Filter</strong> | 14988 | 30 |  |

## All Supported Attribute Numeric Values

| Name                                   | VendorID | Value | RFC                           |
|:-- |:-- | --:|:-- |
| **Acct-Authentic**                     |          | 45    | RFC 2866                      |
| **Acct-Delay-Time**                    |          | 41    | RFC 2866                      |
| **Acct-Input-Gigawords**               |          | 52    | RFC 2869                      |
| **Acct-Input-Octets**                  |          | 42    | RFC 2866                      |
| **Acct-Input-Packets**                 |          | 47    | RFC 2866                      |
| **Acct-Interim-Interval**              |          | 85    | RFC 2869                      |
| **Acct-Output-Gigawords**              |          | 53    | RFC 2869                      |
| **Acct-Output-Octets**                 |          | 43    | RFC 2866                      |
| **Acct-Output-Packets**                |          | 48    | RFC 2866                      |
| **Acct-Session-Id**                    |          | 44    | RFC 2866                      |
| **Acct-Session-Time**                  |          | 46    | RFC 2866                      |
| **Acct-Status-Type**                   |          | 40    | RFC 2866                      |
| **Acct-Terminate-Cause**               |          | 49    | RFC 2866                      |
| **Ascend-Client-Gateway**              | 529      | 132   |                               |
| **Ascend-Data-Rate**                   | 529      | 197   |                               |
| **Ascend-Xmit-Rate**                   | 529      | 255   |                               |
| **Called-Station-Id**                  |          | 30    | RFC 2865                      |
| **Calling-Station-Id**                 |          | 31    | RFC 2865                      |
| **CHAP-Challenge**                     |          | 60    | RFC 2866                      |
| **CHAP-Password**                      |          | 3     | RFC 2865                      |
| **Class**                              |          | 25    | RFC 2865                      |
| **Filter-Id**                          |          | 11    | RFC 2865                      |
| **Framed-Compression**                 |          | 13    | RFC 2865                      |
| **Framed-IP-Address**                  |          | 8     | RFC 2865                      |
| **Framed-IP-Netmask**                  |          | 9     | RFC 2865                      |
| **Framed-IPv6-Prefix**                 |          | 97    | RFC 3162                      |
| **Framed-Mtu**                         |          | 12    | RFC 2865                      |
| **Framed-Pool**                        |          | 88    | RFC 2869                      |
| **Framed-Protocol**                    |          | 7     | RFC 2865                      |
| **Framed-Route**                       |          | 22    | RFC 2865                      |
| **Framed-Routing**                     |          | 10    | RFC 2865                      |
| **Idle-Timeout**                       |          | 28    | RFC 2865                      |
| **MS-CHAP-Challenge**                  | 311      | 11    | RFC 2548                      |
| **MS-CHAP-Domain**                     | 311      | 10    | RFC 2548                      |
| **MS-CHAP-Response**                   | 311      | 1     | RFC 2548                      |
| **MS-CHAP2-Response**                  | 311      | 25    | RFC 2548                      |
| **MS-CHAP2-Success**                   | 311      | 26    | RFC 2548                      |
| **MS-MPPE-Encryption-Policy**          | 311      | 7     | RFC 2548                      |
| **MS-MPPE-Encryption-Types**           | 311      | 8     | RFC 2548                      |
| **MS-MPPE-Recv-Key**                   | 311      | 17    | RFC 2548                      |
| **MS-MPPE-Send-Key**                   | 311      | 16    | RFC 2548                      |
| **NAS-Identifier**                     |          | 32    | RFC 2865                      |
| **NAS-Port**                           |          | 5     | RFC 2865                      |
| **NAS-IP-Address**                     |          | 4     | RFC 2865                      |
| **NAS-Port-Id**                        |          | 87    | RFC 2869                      |
| **NAS-Port-Type**                      |          | 61    | RFC 2865                      |
| **Port-Limit**                         |          | 62    | RFC 2865                      |
| **Redback-Agent-Remote-Id**            | 2352     | 96    |                               |
| **Redback-Agent-Circuit-Id**           | 2352     | 97    |                               |
| **Service-Type**                       |          | 6     | RFC 2865                      |
| **Session-Timeout**                    |          | 27    | RFC 2865                      |
| **User-Name**                          |          | 1     | RFC 2865                      |
| **User-Password**                      |          | 2     | RFC 2865                      |
| **WISPr-Bandwidth-Max-Down**           | 14122    | 8     | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Bandwidth-Max-Up**             | 14122    | 7     | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Bandwidth-Min-Down**           | 14122    | 6     | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Bandwidth-Min-Up**             | 14122    | 5     | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Location-Id**                  | 14122    | 1     | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Location-Name**                | 14122    | 2     | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Logoff-URL**                   | 14122    | 3     | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Redirection-URL**              | 14122    | 4     | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Session-Terminate-Time**       | 14122    | 9     | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Session-Terminate-End-Of-Day** | 14122    | 10    | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Billing-Class-Of-Service**     | 14122    | 11    | [wi-fi.org](https://www.wi-fi.org/) |
|                      |          |       |                               |
