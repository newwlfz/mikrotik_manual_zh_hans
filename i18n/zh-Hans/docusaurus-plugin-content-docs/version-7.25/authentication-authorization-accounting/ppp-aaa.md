---
title: "PPP AAA"
description: 'MikroTik RouterOS PPP AAA functionality provides authentication, authorization, and accounting with local and RADIUS support. PPP profiles define default settings for user access records, including bridge configurations, rate limiting, and security options like encryption and compression.'
tags:
  - 'ppp'
  - 'aaa'
  - 'radius'
source: https://manual.mikrotik.com/docs/7.25/authentication-authorization-accounting/ppp-aaa
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T11:29:00.716Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

**子菜单：** `/ppp`

MikroTik RouterOS 提供可扩展的认证、授权和计费（AAA）功能。

本地认证通过用户数据库和配置文件数据库完成。特定用户的实际配置由以下内容组合而成：用户数据库中的对应用户记录、配置文件数据库中的关联项，以及配置文件数据库中为该用户正在进行认证的特定服务设为默认的项。配置文件数据库中的默认配置文件设置优先级最低，而用户数据库中的用户访问记录设置优先级最高；唯一的例外是，在 local-address 和 remote-address 设置中，特定 IP 地址优先于 IP 地址池，这将在后文说明。

支持 RADIUS 认证使 ISP 或网络管理员能够通过一台服务器在大型网络中管理 PPP 用户的访问和计费。MikroTik RouterOS 具有 [RADIUS 客户端](/docs/authentication-authorization-accounting/radius)，可为 PPP、[PPPoE](/docs/virtual-private-networks/pppoe)、[PPTP](/docs/virtual-private-networks/pptp)、[L2TP](/docs/virtual-private-networks/l2tp)、[OpenVPN](/docs/virtual-private-networks/openvpn) 和 ISDN 连接进行认证。从 RADIUS 服务器收到的属性会覆盖默认配置文件中设置的属性；但如果未收到某些参数，则从相应的默认配置文件中获取。

## 用户配置文件 {#user-profiles}

**子菜单：** `/ppp/profile`

PPP 配置文件用于为存储在 `/ppp/secret` 子菜单下的用户接入记录定义默认值。`/ppp/secret` User Database 中的设置会覆盖 `/ppp/profile` 中对应的设置，但当 local-address 或 remote-address 参数指定为单个 IP 地址时，单个 IP 地址始终优先于 IP 地址池。

### 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **address-list** (*string*; Default: ) | [Address list](/docs/firewall-and-quality-of-service/firewall/address-lists) 名称，ppp 分配的地址（在服务器上）或接收的地址（在客户端上）将添加到该地址列表。 |
| **remote-ipv6-prefix-reuse** (*no \| yes*; Default: **no**) | 如果指定了“remote-ipv6-prefix-pool”并且其中包含单个“/64”前缀，则该前缀只能用于单个 PPP 客户端进行 RADVD 配置。当此选项设置为“yes”时，同一前缀可在此 PPP 配置文件的所有客户端之间复用。 |
| **bridge** (*string*; Default: ) | [网桥](/docs/bridging-and-switching) 接口的名称，ppp 接口将作为从端口添加到该网桥。隧道两端（服务器和客户端）都必须位于该网桥中才能正常工作，详情请参阅网桥手册。 |
| **bridge-horizon** (*integer 0..429496729*; Default: ) | 用于动态创建的网桥端口的 split-horizon 值。可用于防止网桥环路并隔离流量。为一组端口设置相同的值，以防止它们向具有相同 horizon 值的端口发送数据。 |
| **bridge-learning** (*default \| no \| yes*; Default: **default**) | 更改动态创建的网桥端口上的 MAC 学习行为：<ul><li>yes - 启用 MAC 学习</li><li>no - 禁用 MAC 学习</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 yes 相同</li></ul> |
| **bridge-path-cost** (*integer 1..200000000*; Default: ) | 用于动态创建的网桥端口的路径开销，STP/RSTP 用它确定最佳路径，MSTR 用它确定区域之间的最佳路径。当网桥的 protocol-mode 设置为 none 时，此属性无效。 |
| **bridge-port-priority** (*integer 0..240*; Default: ) | 用于动态创建的网桥端口的优先级，STP/RSTP 用它确定根端口，MSTP 用它确定区域之间的根端口。当网桥的 protocol-mode 设置为 none 时，此属性无效。 |
| **bridge-port-vid** (*integer 1..4094*; Default: **1**) | 用于为动态创建的接口分配 PVID 参数。仅当网桥的 vlan-filtering 设置为 yes 时，此属性才生效。 |
| **bridge-port-trusted**(*no \| yes*;Default: **no**) | 用于将动态创建的接口设置为 DHCP 受信任接口。 |
| **change-tcp-mss** (*yes \| no \| default*; Default: **no**) | 修改连接的 MSS 设置（仅适用于 IPv4）：<ul><li>yes - 调整连接的 MSS 值</li><li>no - 不调整连接的 MSS 值</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li></ul> |
| **comment** (*string*; Default: ) | 配置文件注释 |
| **dhcpv6-lease-time** (*string*; Default: ) | 租约时间可从 7.20ab202 起设置，默认时间为 1d。 |
| **dhcpv6-pd-pool** (*string*; Default: ) | [IPv6 pool](/docs/cli-reference/ipv6/pool) 的名称，客户端连接时动态创建的 [DHCPv6 server](/docs/network-management/dhcp/dhcpv6-server) 将使用该地址池。 [`Read more >>`](/docs/virtual-private-networks/pppoe/ipv6-pd-over-ppp) |
| **dhcpv6-use-radius** (*no \| yes*; Default: **no**) | 指定为动态生成的 DHCPv6 PD 服务器所选的“use-radius”选项的值。 |
| **dns-server** (*IP*; Default: ) | 提供给 PPP 客户端的 DNS 服务器的 IP 地址 |
| **idle-timeout** (*time*; Default: ) | 指定在无活动的情况下，经过多长时间后终止链路。默认不设置超时 |
| **incoming-filter** (*string*; Default: ) | 用于入站数据包的防火墙链名称。指定的链将控制来自客户端的每个数据包。应手动添加 ppp 链，并将 action=jump jump-target=ppp 的规则添加到其他相关链，此功能才能生效。详情请参阅“示例”部分。 |
| **insert-queue-before** (*bottom \| first \| queue name* ; Default: ) | 将新队列插入为最后一个、第一个，或插入到指定队列之前 |
| **interface-list** (*interface list name*; Default: ) | 指定要将配置文件接口添加到的接口列表 |
| **local-address** (*IP address \| pool*; Default: ) | 隧道地址，或 [pool](/docs/cli-reference/ip/pool) 的名称，将从中为本地 ppp 接口分配地址 |
| **name** (*string*; Default: ) | PPP 配置文件名称 |
| **on-up** (*script*; Default: ) | 在用户登录事件时执行脚本。以下变量可供事件脚本访问：<ul><li>user</li><li>local-address</li><li>remote-address</li><li>caller-id</li><li>called-id</li><li>interface</li></ul> <em>interface</em> 变量将返回接口 ID 值，而不是接口名称。 |
| **on-down** (*script*; Default: ) | 在用户注销时执行脚本。详情请参阅 ***on-up*** |
| **only-one** (*yes \| no \| default*; Default: **default**) | 定义是否允许用户同时拥有多个 ppp 会话<ul><li>yes - 不允许用户同时拥有多个 ppp 会话</li><li>no - 允许用户同时拥有多个 ppp 会话</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li></ul> |
| **outgoing-filter** (*string*; Default: ) | 用于出站数据包的防火墙链名称。指定的链将控制发往客户端的每个数据包。应手动添加 PPP 链，并将 action=jump jump-target=ppp 的规则添加到其他相关链，此功能才能生效。详情请参阅“示例”部分。 |
| **parent-queue** (*none* \| *queue name*; Default: ) | 指定父队列 |
| **queue-type** (*default \| ethernet-default \| wireless-default \| synchronous-default \|* *hotspot-default \| pcq-upload-default \| pcq-download-default \| only-hardware-queue \| multi-queue-ethernet-default \| default-small \| custom queue type name* ; Default: ) | 指定队列类型。从 7.19 起，可以为客户端的“upload”和“download”分别指定 rx/tx 队列类型。使用 / 配置单独的队列类型，第一个是 rx 队列类型，然后是 tx 队列类型。 |
| **rate-limit** (*string*; Default: ) | 以 **rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority] [rx-rate-min[/tx-rate-min]]]]** 形式表示的速率限制，从路由器的角度而言（因此“rx”是客户端上传，“tx”是客户端下载）。所有速率均以比特每秒为单位，除非带有可选的 'k' 后缀（千比特每秒）或 'M' 后缀（兆比特每秒）。如果未指定 tx-rate，则 rx-rate 也用作 tx-rate。这同样适用于 tx-burst-rate、tx-burst-threshold 和 tx-burst-time。如果 rx-burst-threshold 和 tx-burst-threshold 均未指定（但指定了 burst-rate），则使用 rx-rate 和 tx-rate 作为突发阈值。如果 rx-burst-time 和 tx-burst-time 均未指定，则默认使用 1s。Priority 取值为 1..8，其中 1 表示最高优先级，8 表示最低优先级。如果未指定 rx-rate-min 和 tx-rate-min，则使用 rx-rate 和 tx-rate 的值。rx-rate-min 和 tx-rate-min 的值不能超过 rx-rate 和 tx-rate 的值。 |
| **remote-address** (*IP*; Default: ) | 隧道地址，或 [pool](/docs/cli-reference/ip/pool) 的名称，将从中为远程 ppp 接口分配地址。 |
| **remote-ipv6-prefix-pool** (*string \| none*; Default: **none**) | 从 IPv6 地址池向客户端分配前缀，并安装相应的 IPv6 路由。 |
| **session-timeout** (*time*; Default: ) | 连接可以保持的最长时间。默认不设置时间限制。 |
| **use-compression** (*yes \| no \| default*; Default: **default**) | 指定是否使用数据压缩。<ul><li>yes - 启用数据压缩</li><li>no - 禁用数据压缩</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li></ul>此设置不影响 OVPN 隧道。 |
| **use-encryption** (*yes \| no \| default \| require*; Default: **default**) | 指定是否使用数据加密。<ul><li>yes - 启用数据加密</li><li>no - 禁用数据加密</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li><li>require - 显式要求加密</li></ul>此设置对 OVPN 和 SSTP 隧道无效。 |
| **use-ipv6** (*yes \| no \| default \| require*; Default: **default**) | 指定是否允许 IPv6。默认情况下，如果安装了 IPv6 软件包，则启用。<ul><li>yes - 启用 IPv6 支持</li><li>no - 禁用 IPv6 支持</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li><li>require - 显式要求 IPv6 支持</li></ul> |
| **use-mpls** (*yes \| no \| default \| require*; Default: **default**) | 指定是否允许在 PPP 上使用 MPLS。<ul><li>yes - 启用 MPLS 支持</li><li>no - 禁用 MPLS 支持</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li><li>require - 显式要求 MPLS 支持</li></ul> |
| **use-upnp** (*yes \| no \| default*; Default: **default**) | 指定是否允许 UPnP：<ul><li>yes - 启用 UPnP。</li><li>no - 禁用 UPnP。</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同。</li></ul> |
| **wins-server** (*IP address*; Default: ) | 提供给 Windows 客户端的 WINS 服务器的 IP 地址 |

### 备注 {#notes}

两个默认配置无法删除：

```ros
[admin@rb13] /ppp/profile> print
Flags: * - default
 0 * name="default" use-compression=no use-encryption=no only-one=no
     change-tcp-mss=yes
 1 * name="default-encryption" use-compression=default use-encryption=yes
     only-one=default change-tcp-mss=default
[admin@rb13] /ppp/profile>
```

*incoming-filter* 和 *outgoing-filter* 参数会向链 *ppp* 添加动态跳转规则，其中 jump-target 参数将等于配置文件中的 *incoming-filter* 或 *outgoing-filter* 参数。因此，在更改这些参数之前，应手动添加链 *ppp*。

如果使用 RADIUS 认证，则忽略 only-one 参数。

PPP 隧道使用 LCP 协议进行 MTU 协商，该过程在连接建立时立即发生。不支持 Framed MTU 属性，因为它仅在通过 Radius 认证后才发送。

## 用户数据库 {#user-database}

**子菜单：** `/ppp/secret`

PPP 用户数据库存储 PPP 用户的访问记录，并为每个用户分配 PPP 用户配置文件。

## 属性 {#properties-1}

| Property | Description |
| :-- | :-- |
| **caller-id** (*string*; Default: ) | For  [PPTP](/docs/virtual-private-networks/pptp)  and  [L2TP](/docs/virtual-private-networks/l2tp)  it is the IP address a client must connect from. For [PPPoE](/docs/virtual-private-networks/pppoe) it is the MAC address (written in CAPITAL letters) a client must connect from. For ISDN it is the caller's number (that may or may not be provided by the operator) the client may dial in from |
| **comment** (*string*; Default: ) | Short description of the user. |
| **disabled** (*yes \| no*; Default: **no**) | Whether secret will be used. |
| **limit-bytes-in** (*integer*; Default: **0**) | The maximum amount of bytes for a session that the client can upload. |
| **limit-bytes-out** (*integer*; Default: **0**) | The maximum amount of bytes for a session that the client can download. |
| **local-address** (*IP address*; Default: ) | IP address that will be set locally on the ppp interface. |
| **name** (*string*; Default: ) | Name used for authentication |
| **password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Password used for authentication |
| **profile** (*string*; Default: **default**) | Which [user profile](#user-profiles) to use |
| **remote-address** (*IP*; Default: ) | IP address that will be assigned to the remote ppp interface. |
| **remote-ipv6-prefix** (*IPv6 prefix*; Default: ) | IPv6 prefix assigned to the ppp client. Prefix is added to  [ND prefix list](/docs/system-information-and-utilities/neighbor-discovery) enabling [stateless](/docs/getting-started/networking-fundamentals/ipv6-neighbor-discovery#stateless-address-autoconfiguration) address auto-configuration on the ppp interface. |
| **routes** (*string*; Default: ) | Routes that appear on the server when the client is connected. The route format is: dst-address gateway metric (for example, 10.1.0.0/ 24 10.0.0.1 1). Other syntax is not acceptable since it can be represented incorrectly. Several routes may be specified and separated with commas. This parameter will be ignored for [OpenVPN](/docs/virtual-private-networks/openvpn). |
| **service** (*any \| async \| isdn \| l2tp \| pppoe \| pptp \| ovpn \| sstp*; Default: **any**) | Specifies the services that a particular user will be able to use. |

## Active Users

**Sub-menu:** `/ppp/active`

This submenu allows monitoring active (connected) users.

The `/ppp/active/print` command will show all currently connected users.

The `/ppp/active/print stats` command will show received/sent bytes and packets

## Properties {#properties-2}

| Property | Description |
| :-- | :-- |
| **address** (*IP address*) | The IP address the client got from the server |
| **bytes** (*integer*) | Number of bytes transferred through this connection. The first figure represents the amount of transmitted traffic from the router's point of view, while the second one shows the amount of received traffic. |
| **caller-id** (*string*) | For  [PPTP](/docs/virtual-private-networks/pptp) and  [L2TP](/docs/virtual-private-networks/l2tp) it is the IP address the client connected from. For  [PPPoE](/docs/virtual-private-networks/pppoe), it is the MAC address the client connected from. |
| **encoding** (*string*) | Shows encryption and encoding (separated with '/' if asymmetric) being used in this connection |
| **limit-bytes-in** (*integer*) | The maximum number of bytes the user is allowed to send to the router. |
| **limit-bytes-out** (*integer*) | The maximum number of bytes the user is allowed to send to the client. |
| **name** (*string*) | User name supplied at the authentication stage |
| **packets** (*integer/integer*) | Number of packets transferred through this connection. The first figure represents the amount of transmitted traffic from the router's point of view, while the second one shows the amount of received traffic |
| **service** (*async \| isdn \| l2tp \| pppoe \| pptp \| ovpn \| sstp*) | Type of service the user is using. |
| **session-id** (*string*) | Shows the unique client identifier. |
| **uptime** (*time*) | User's uptime |

## Remote AAA

**Sub-menu:** `/ppp/aaa`

Settings in this submenu allow setting RADIUS accounting and authentication. Note that the RADIUS user database is consulted only if the required username is not found in the local user database.

## Properties {#properties-3}

| Property | Description |
| :-- | :-- |
| **accounting** (*yes \| no*; Default: **yes**) | Enable RADIUS accounting |
| **interim-update** (*time*; Default: **0s**) | Interim-Update time interval |
| **use-radius** (*yes \| no*; Default: **no**) | Enable user authentication via RADIUS. If an entry in the local secret database is not found, then the client will be authenticated via RADIUS. |
| **enable-ipv6-accounting** (*yes \| no*; Default: **no**) | Enable IPv6 separate accounting. PPP service counts Layer2, IPv4 and IPv6 data all together when reporting network usage statistics to the RADIUS server by default. If it is required to differentiate between IPv4 and IPv6 traffic, then this option can be enabled. Prerequisites for it to work are that the prefix must be assigned to the client through PPP service and also rate-limit must be provided. Dynamically created queue statistics will be used as counters for IPv6 data, which then will be included in accounting packets as separate IPv6 statistics attributes. This will not work for prefixes assigned by a dynamically created DHCPv6 server due to the provided prefix pool or PPP/Profile configuration. Then prefix assignment is handled by DHCP service, not PPP, thus accounting can not be managed by PPP service. |

## Examples

#### Add new profile

To add the profile ex that assigns the router itself the 10.0.0.1 address, and the addresses from the ex pool to the clients, filtering traffic coming from clients through mypppclients chain:

```ros
[admin@rb13] /ppp/profile> add name=ex local-address=10.0.0.1 remote-address=ex incoming-filter=mypppclients
[admin@rb13] /ppp/profile> print
Flags: * - default
 0 * name="default" use-compression=no use-vj-compression=no use-encryption=no only-one=no
     change-tcp-mss=yes
 1   name="ex" local-address=10.0.0.1 remote-address=ex use-compression=default
     use-vj-compression=default use-encryption=default only-one=default change-tcp-mss=default
     incoming-filter=mypppclients
 2 * name="default-encryption" use-compression=default use-vj-compression=default use-encryption=yes
     only-one=default change-tcp-mss=default
[admin@rb13] /ppp/profile>
```

#### Add new user

To add the user "ex" with password "lkjrht" and profile "ex" available for PPTP service only, enter the following command:

```ros
[admin@rb13] /ppp/secret> add name=ex password=lkjrht service=pptp profile=ex
[admin@rb13] /ppp/secret> print
Flags: X - disabled
 #   NAME                SERVICE CALLER-ID         PASSWORD          PROFILE            REMOTE-ADDRESS
 0   ex                  pptp                      lkjrht            ex                 0.0.0.0
[admin@rb13] /ppp/secret>
```
