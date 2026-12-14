---
title: "PPP AAA"
description: 'MikroTik RouterOS PPP AAA functionality provides authentication, authorization, and accounting with local and RADIUS support. PPP profiles define default settings for user access records, including bridge configurations, rate limiting, and security options like encryption and compression.'
tags:
  - 'ppp'
  - 'aaa'
  - 'radius'
source: https://manual.mikrotik.com/docs/7.25/authentication-authorization-accounting/ppp-aaa
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T10:12:59.177Z"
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

| Property | Description |
| :-- | :-- |
| **address-list** (*string*; Default: ) | [Address list](/docs/firewall-and-quality-of-service/firewall/address-lists)  name to which ppp assigned (on server) or received (on client) address will be added. |
| **remote-ipv6-prefix-reuse** (*no \| yes*; Default: **no**) | If "remote-ipv6-prefix-pool" is specified and includes a single "/64" prefix, then prefix can be used only for a single PPP client for RADVD configuration. When this option is set to value "yes", the same prefix can be reused among all the clients using this PPP profile. |
| **bridge** (*string*; Default: ) | Name of the  [bridge](/docs/bridging-and-switching)  interface to which the ppp interface will be added as a slave port. Both tunnel endpoints (server and client) must be in the bridge to make this work, see more details in the bridging manual. |
| **bridge-horizon** (*integer 0..429496729*; Default: ) | Used split-horizon value for the dynamically created bridge port. Can be used to prevent bridging loops and isolate traffic. Set the same value for a group of ports, to prevent them from sending data to ports with the same horizon value. |
| **bridge-learning** (*default \| no \| yes*; Default: **default**) | Changes MAC learning behavior on the dynamically created bridge port:<ul><li>yes - enables MAC learning</li><li>no - disables MAC learning</li><li>default - derive this value from the interface default profile; same as yes if this is the interface default profile</li></ul> |
| **bridge-path-cost** (*integer 1..200000000*; Default: ) | Used path cost for the dynamically created bridge port, used by STP/RSTP to determine the best path, used by MSTR to determine the best path between regions. This property has no effect when a bridge protocol-mode is set to none. |
| **bridge-port-priority** (*integer 0..240*; Default: ) | Used priority for the dynamically created bridge port, used by STP/RSTP to determine the root port, used by MSTP to determine the root port between regions. This property has no effect when a bridge protocol-mode is set to none. |
| **bridge-port-vid** (*integer 1..4094*; Default: **1**) | Used to assign PVID parameter for dynamically created interface. This property only has an effect when bridge vlan-filtering is set to yes. |
| **bridge-port-trusted**(*no \| yes*;Default: **no**) | Used to set the dynamically created interface as DHCP trusted. |
| **change-tcp-mss** (*yes \| no \| default*; Default: **no**) | Modifies connection MSS settings (applies only for IPv4):<ul><li>yes - adjust connection MSS value</li><li>no - do not adjust connection MSS value</li><li>default - derive this value from the interface default profile; same as no if this is the interface default profile</li></ul> |
| **comment** (*string*; Default: ) | Profile comment |
| **dhcpv6-lease-time** (*string*; Default: ) | Lease time can be set starting from 7.20ab202, by default the time is set to 1d. |
| **dhcpv6-pd-pool** (*string*; Default: ) | Name of the  [IPv6 pool](/docs/cli-reference/ipv6/pool)  which will be used by dynamically created  [DHCPv6 server](/docs/network-management/dhcp/dhcpv6-server)  when client connects.  [`Read more >>`](/docs/virtual-private-networks/pppoe/ipv6-pd-over-ppp) |
| **dhcpv6-use-radius** (*no \| yes*; Default: **no**) | Specifies value for "use-radius" option selected for dynamically generated DHCPv6 PD servers. |
| **dns-server** (*IP*; Default: ) | IP address of the DNS server that is supplied to PPP clients |
| **idle-timeout** (*time*; Default: ) | Specifies the amount of time after which the link will be terminated if there is no activity present. Timeout is not set by default |
| **incoming-filter** (*string*; Default: ) | Firewall chain name for incoming packets. The specified chain gets control of each packet coming from the client. The ppp chain should be manually added and rules with action=jump jump-target=ppp should be added to other relevant chains for this feature to work. For more information look at the Examples section. |
| **insert-queue-before** (*bottom \| first \| queue name* ; Default: ) | Inserts new queue as the last, first, or before a specified queue |
| **interface-list** (*interface list name*; Default: ) | Specifies interface list to which profile interfaces will be added |
| **local-address** (*IP address \| pool*; Default: ) | Tunnel address or name of the  [pool](/docs/cli-reference/ip/pool) from which the address is assigned to ppp interface locally |
| **name** (*string*; Default: ) | PPP profile name |
| **on-up** (*script*; Default: ) | Execute script on the user login-event. These are available variables that are accessible for the event script:<ul><li>user</li><li>local-address</li><li>remote-address</li><li>caller-id</li><li>called-id</li><li>interface</li></ul> The <em>interface</em> variable will return interface id value, not interface name. |
| **on-down** (*script*; Default: ) | Execute script on the user logging off. See ***on-up*** for more details |
| **only-one** (*yes \| no \| default*; Default: **default**) | Defines whether a user is allowed to have more than one ppp session at a time<ul><li>yes - a user is not allowed to have more than one ppp session at a time</li><li>no - the user is allowed to have more than one ppp session at a time</li><li>default - derive this value from the interface default profile; same as no if this is the interface default profile</li></ul> |
| **outgoing-filter** (*string*; Default: ) | Firewall chain name for outgoing packets. The specified chain gets control for each packet going to the client. The PPP chain should be manually added and rules with action=jump jump-target=ppp should be added to other relevant chains for this feature to work. For more information look at the Examples section. |
| **parent-queue** (*none* \| *queue name*; Default: ) | Specifies parent queue |
| **queue-type** (*default \| ethernet-default \| wireless-default \| synchronous-default \|* *hotspot-default \| pcq-upload-default \| pcq-download-default \| only-hardware-queue \| multi-queue-ethernet-default \| default-small \| custom queue type name* ; Default: ) | Specifies queue type. Starting from 7.19 it is possible to specify queue type for rx/tx separately for clients "upload" and "download". Use / to configure separate queue type, first is rx queue type, and then tx queue type. |
| **rate-limit** (*string*; Default: ) | Rate limitation in the form of **rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority] [rx-rate-min[/tx-rate-min]]]]** from the point of view of the router (so "rx" is client upload, and "tx" is client download). All rates are measured in bits per second, unless followed by an optional 'k' suffix (kilobits per second) or 'M' suffix (megabits per second). If tx-rate is not specified, rx-rate serves as tx-rate too. The same applies to tx-burst-rate, tx-burst-threshold and tx-burst-time. If both rx-burst-threshold and tx-burst-threshold are not specified (but burst-rate is specified), rx-rate and tx-rate are used as burst thresholds. If both rx-burst-time and tx-burst-time are not specified, 1s is used as default. Priority takes values 1..8, where 1 implies the highest priority, but 8 - the lowest. If rx-rate-min and tx-rate-min are not specified rx-rate and tx-rate values are used. The rx-rate-min and tx-rate-min values can not exceed rx-rate and tx-rate values. |
| **remote-address** (*IP*; Default: ) | Tunnel address or name of the  [pool](/docs/cli-reference/ip/pool)  from which address is assigned to the remote ppp interface. |
| **remote-ipv6-prefix-pool** (*string \| none*; Default: **none**) | Assign a prefix from the IPv6 pool to the client and install the corresponding IPv6 route. |
| **session-timeout** (*time*; Default: ) | Maximum time the connection can stay up. By default, no time limit is set. |
| **use-compression** (*yes \| no \| default*; Default: **default**) | Specifies whether to use data compression or not.<ul><li>yes - enable data compression</li><li>no - disable data compression</li><li>default - derive this value from the interface default profile; same as no if this is the interface default profile</li></ul>This setting does not affect OVPN tunnels. |
| **use-encryption** (*yes \| no \| default \| require*; Default: **default**) | Specifies whether to use data encryption or not.<ul><li>yes - enable data encryption</li><li>no - disable data encryption</li><li>default - derive this value from the interface default profile; same as no if this is the interface default profile</li><li>require - explicitly requires encryption</li></ul>This setting does not work on OVPN and SSTP tunnels. |
| **use-ipv6** (*yes \| no \| default \| require*; Default: **default**) | Specifies whether to allow IPv6. By default, it is enabled if IPv6 package is installed.<ul><li>yes - enable IPv6 support</li><li>no - disable IPv6 support</li><li>default - derive this value from the interface default profile; same as no if this is the interface default profile</li><li>require - explicitly requires IPv6 support</li></ul> |
| **use-mpls** (*yes \| no \| default \| require*; Default: **default**) | Specifies whether to allow MPLS over PPP.<ul><li>yes - enable MPLS support</li><li>no - disable MPLS support</li><li>default - derive this value from the interface default profile; same as no if this is the interface default profile</li><li>require - explicitly requires MPLS support</li></ul> |
| **use-upnp** (*yes \| no \| default*; Default: **default**) | Specifies whether to allow UPnP:<ul><li>yes - enable UPnP.</li><li>no - disable UPnP.</li><li>default - derive this value from the interface default profile; same as no if this is the interface default profile.</li></ul> |
| **wins-server** (*IP address*; Default: ) | IP address of the WINS server to supply to Windows clients |

### Notes

The two default profiles cannot be removed:

```ros
[admin@rb13] /ppp/profile> print
Flags: * - default
 0 * name="default" use-compression=no use-encryption=no only-one=no
     change-tcp-mss=yes
 1 * name="default-encryption" use-compression=default use-encryption=yes
     only-one=default change-tcp-mss=default
[admin@rb13] /ppp/profile>
```

*incoming-filter* and *outgoing-filter* arguments add dynamic jump rules to chain *ppp*, where the jump-target argument will be equal to the *incoming-filter* or *outgoing-filter* argument in the profile. Therefore, chain *ppp* should be manually added before changing these arguments.

Only-one parameter is ignored if RADIUS authentication is used.

PPP tunnels use LCP protocol for MTU negotiation, it happens right when connection is established. Framed MTU attribute is not supported, as it is sent only after authentication with Radius.

## User Database

**Sub-menu:** `/ppp/secret`

PPP User Database stores PPP user access records with PPP user profile assigned to each user.

## Properties {#properties-1}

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
