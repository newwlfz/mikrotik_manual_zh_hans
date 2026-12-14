---
title: "L2TP"
description: 'This page documents MikroTik RouterOS L2TP configuration, covering client and server setup with properties like authentication methods, MTU/MRRU settings, IPsec integration, and dynamic interface management for Layer Two Tunneling Protocol scenarios.'
tags:
  - 'l2tp'
  - 'ppp'
  - 'ipsec'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/l2tp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T02:59:31.160Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 L2TP 示例。可用其配置 LAC 与 LNS 场景以及相关的 L2TP 互操作案例。

<DocCardList />

第二层隧道协议“L2TP”扩展了 PPP 模型，允许 L2 和 PPP 端点位于由分组交换网络互连的不同设备上。L2TP 为每个 L2TP 连接提供 PPP 认证与计费。每个连接的完整认证与计费可通过 RADIUS 客户端或本地完成。L2TP 流量的控制包和数据包均使用 UDP 协议。UDP 端口 1701 仅用于链路建立，后续流量使用任意可用的 UDP 端口（可能为 1701，也可能不是）。这意味着，只要允许 UDP 流量通过防火墙或路由器路由，L2TP 便可与大多数防火墙和路由器（即使存在 NAT）配合使用。L2TP 标准定义于 [RFC 2661](https://tools.ietf.org/html/rfc2661)。L2TPv3 支持在 7.1 版本中加入，支持 IPv4 和 IPv6。

## 简介 {#introduction}

可以将 L2TP 当作与其他隧道协议一样的协议使用，无论是否启用加密。L2TP 标准指出，加密数据最安全的方式是使用 L2TP over IPsec（注意，这是 Microsoft L2TP 客户端的默认模式），因为对于特定隧道，所有 L2TP 控制数据包和数据包在 IPsec 系统看来都是同质的 UDP/IP 数据包。

支持 Multilink PPP (MP)，以提供 MRRU（能够传输 1500 及更大的完整大小数据包）以及通过 PPP 链路进行网桥（使用 Bridge Control Protocol (BCP)，可通过 PPP 链路发送原始以太网帧）。这样，无需 EoIP 即可建立网桥。网桥中应具有管理员设置的 MAC 地址或类似以太网的接口，因为 PPP 链路没有 MAC 地址。

:::warning
L2TP 不为隧道流量提供加密机制。可使用 IPsec 提供额外的安全层。
:::

## L2TP 客户端 {#l2tp-client}

### 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **add-default-route**（*yes \| no*；默认值：**no**） | 是否将 L2TP 远端地址添加为默认路由。 |
| **allow**（*mschap2 \| mschap1 \| chap \| pap*；默认值：**mschap2, mschap1, chap, pap**） | 允许使用的认证方式。 |
| **connect-to**（*IP\|IPv6*；默认值：） | L2TP 服务器的远端地址（如果该地址位于 VRF 表中，则需指定 VRF）<br/><code>/interface/l2tp-client</code><br/><code>add connect-to=192.168.88.1@vrf1 name=l2tp-out1 user=l2tp-client)</code><br/> |
| **comment**（*string*；默认值：） | 隧道的简短描述。 |
| **default-route-distance**（*byte*；默认值：） | 自 v6.2 起，若同时选择了 add-default-route，则设置应用于自动创建的默认路由的 distance 值。 |
| **dial-on-demand**（*yes \| no*；默认值：**no**） | 仅在产生出站流量时才连接。若选中，则在连接尚未建立期间，会添加一条网关地址属于 10.112.112.0/24 网络的路由。 |
| **disabled**（*yes \| no*；默认值：**yes**） | 启用/禁用隧道。 |
| **keepalive-timeout**（*integer [1..4294967295]*；默认值：**60s**） | 自 v6.0rc13 起，隧道 keepalive 超时时间，单位为秒。 |
| **max-mru**（*integer*；默认值：**1450**） | 最大接收单元。L2TP 接口在不进行数据包分片的情况下能够接收的最大数据包大小。 |
| **max-mtu**（*integer*；默认值：**1450**） | 最大传输单元。L2TP 接口在不进行数据包分片的情况下能够发送的最大数据包大小。 |
| **mrru**（*disabled \| integer*；默认值：**disabled**） | 链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，它将被拆分为多个数据包，从而允许通过隧道发送完整大小的 IP 或以太网数据包。 |
| **name**（*string*；默认值：） | 接口的描述性名称。 |
| **password**（*string*；默认值：**""**）*[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于认证的密码。 |
| **profile**（*name*；默认值：**default-encryption**） | 指定建立隧道时使用的 PPP profile 配置。 |
| **user**（*string*；默认值：） | 用于认证的用户名。 |
| **use-ipsec**（*yes \| no*；默认值：**no**） | 启用此选项后，将添加动态 IPSec 对等体配置和策略（传输模式），以把 L2TP 连接封装到 IPSec 隧道中。<br/><br/><strong>注意：</strong>此模式下，位于同一 NAT 之后的多个 L2tp/ipsec 客户端将无法工作。要实现此类场景，请禁用 use-ipsec，并为启用了 tunnel=yes、level=unique 设置的客户端配置静态策略。<br/><br/> |
| **allow-fast-path**（*yes \| no*；默认值：） | 允许在 Linux 内核中转发数据包而不进行额外处理。 |
| **l2tp-proto-version**（ l2tpv2 *\| l2tpv3-ip \| l2tpv3-udp \| l2tpv3*；默认值： **l2tpv2** ） | 指定协议版本。 |
| **l2tpv3-cookie-length**（ 0 *\| 4-bytes \| 8-bytes* ；默认值： **0** ） | 配置 L2TPv3 伪线静态会话 cookie。 |
| **l2tpv3-digest-hash**（*md5 \| none \| sha1* ；默认值：**md5** ） | 指定要使用的哈希函数。 |
| **use-peer-dns**（*yes \| no \| exclusively*；默认值： **no** ） | 使用对端 DNS。 |
| **copy-from** | 复制已创建的对等体。 |
| **src-address** | 指定源地址。 |
| **l2tpv3-circuit-id** | 设置虚拟电路标识符，以绑定 L2TPv3 控制通道的一端。 |
| **ipsec-secret**（*string*；默认值：）*[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 启用 use-ipsec 时使用的预共享密钥。 |

## L2TP 服务器 {#l2tp-server}

为每个连接到给定服务器而建立的隧道创建一个接口。L2TP 服务器配置中有两类接口：

- 静态接口由管理员手动添加，适用于需要引用为特定用户创建的特定接口名称（在防火墙规则或其他位置）的场景。
- 动态接口会在用户连接且其用户名不匹配任何现有静态条目时自动添加到该列表中（或者在该条目已处于活动状态的情况下，因为同一个名称无法引用两个独立的隧道接口）。

Dynamic interfaces appear when a user connects and disappear once the user disconnects, so it is impossible to reference the tunnel created for that user in the router configuration (for example, in the firewall), so if you need persistent rules for that user, create a static entry for him/her. Otherwise, it is safe to use a dynamic configuration.

:::warning
In both cases PPP users must be configured properly - static entries do not replace PPP configuration.
:::

### Properties {#properties-1}

| Property | Description |
| :-- | :-- |
| **authentication** (*pap \| chap \| mschap1 \| mschap2*; Default: **mschap1,mschap2**) | Authentication methods that the server will accept. |
| **default-profile** (*name*; Default: **default-encryption**) | default profile to use |
| **enabled** (*yes \| no*; Default: **no**) | Defines whether the L2TP server is enabled or not. |
| **max-mru** (*integer*; Default: **1450**) | Maximum Receive Unit. Max packet size that L2TP interface will be able to receive without packet fragmentation. |
| **keepalive-timeout** (*integer*; Default: **30**) | If the server during keepalive-timeout period does not receive any packets, it will send keepalive packets every second, five times. If the server still does not receive any response from the client, then the client will be disconnected after 5 seconds. Logs will show 5x "LCP missed echo reply" messages and then disconnect. |
| **max-mtu** (*integer*; Default: **1450**) | Maximum Transmission Unit. Max packet size that L2TP interface will be able to send without packet fragmentation. |
| **use-ipsec** (*no \| yes \| require*; Default: **no**) | When this option is enabled, dynamic IPSec peer configuration is added to suit most of the L2TP road-warrior setups. When require is selected, the server will accept only those L2TP connection attempts that were encapsulated in the IPSec tunnel. |
| **ipsec-secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Preshared key used when use-ipsec is enabled |
| **accept-proto-version** ( all *\|* l2tpv2 *\|* l2tpv3; Default: **all** ) cli-only | Specify protocol version. |
| **accept-pseudowire-type** ( all *\|* ether *\|* ppp; Default: **all** ) | Set the pseudowire signaling protocol for a specific pseudowire type. |
| **allow-fast-path** (*no \| yes*; Default: **no** ) | To forward packets without additional processing in the Linux kernel. |
| **caller-id-type** ( ip-address *\|* number; Default: **ip-address**) | If the same source IP address is used for multiple clients, set the id type to number. |
| **max-sessions** ( unlimited / number; Default: **unlimited** ) | Set the number of needed sessions. |
| **one-session-per-host**( *no \| yes*; Default: **no** ) | To allow one session per host. |
| **l2tpv3-circuit-id** (Default: ) | Set the virtual circuit identifier to bind one end of the L2TPv3 control channel. |
| **l2tpv3-cookie-length** (0 *\|* 4-bytes *\|* 8-bytes; Default: **0** ) | Configures an L2TP pseudowire static session cookie. |
| **l2tpv3-digest-hash** ( md5 *\|* none *\|* sha1; Default: **md5** ) | Specifies which hash function to use. |
| **l2tpv3-ether-interface-list** (Default: ) | Set your interface list for example the default ones- all, dynamic, none, static. |
| **mrru** (*disabled \| integer*; Default: **disabled**) | Maximum packet size that can be received on the link. If a packet is bigger than tunnel MTU, it will be split into multiple packets, allowing full size IP or Ethernet packets to be sent over the tunnel. |

## Quick Example

![](/img/f2cf148d94cfeff8.webp)

### L2TP Server {#l2tp-server-1}

On the server side we will enable L2TP-server and create a PPP profile for a particular user:

```ros
[admin@MikroTik] > /interface/l2tp-server/server/set enabled=yes
[admin@MikroTik] > /ppp/secret/add local-address=10.0.0.2 name=MT-User password=StrongPass profile=default-encryption remote-address=10.0.0.1 service=l2tp
```

### L2TP Client {#l2tp-client-1}

L2TP client setup in RouterOS is very simple.  In the following example, we already have a preconfigured 3 unit setup. We will take a more detailed look at how to set up an L2TP client with username "MT-User", password "StrongPass" and server 192.168.51.3:

```ros
[admin@MikroTik] > /interface/l2tp-client \
add connect-to=192.168.51.3 disabled=no name=MT-User password=StrongPass user=MT-User
[admin@MikroTik] > /interface/l2tp-client/print 
Flags: X - disabled, R - running 
0 R name="MT-User" max-mtu=1450 max-mru=1450 mrru=disabled connect-to=192.168.51.3 user="MT-User" 
password="StrongPass" profile=default-encryption keepalive-timeout=60 use-ipsec=no ipsec-secret="" 
allow-fast-path=no add-default-route=no dial-on-demand=no allow=pap,chap,mschap1,mschap2
```

## L2TP Ether

## Overview

Layer 2 Tunnel Protocol Version 3 (L2TPv3) is defined by [RFC 3931](https://tools.ietf.org/html/rfc3931) from the Internet Engineering Task Force (IETF). It introduces various improvements to the original L2TP, allowing the encapsulation of Layer 2 (L2) payloads within L2TP. More precisely, L2TPv3 outlines the protocol for tunnelling Layer 2 payloads across an IP core network using L2 virtual private networks (VPNs).

To establish an **L2TP Ether** tunnel, the **L2TP Ether interface** must be created on the **client side**, while the **L2TP server** must be enabled on the **remote (server) side**. Once both sides are configured correctly, a **dynamic interface** is automatically created between them, forming a transparent Layer 2 connection across the IP network.

---

##### **Server Side (L2TP Server)**

`/interface/l2tp-server/server/set enabled=yes`

##### **Client Side (L2TP Ether Interface)**

`/interface/l2tp-ether/add` connect-to=1.1.1.1 disabled=no

## Properties {#properties-2}

| Property | Description |
| :-- | :-- |
| **connect-to** ( *IP*; Default: ) | Remote address of L2TP server. <br/> |
| **comment** ( *string*; Default: ) | Short description of the tunnel. |
| **disabled** ( *yes \| no*; Default: **yes**) | Enables/disables tunnel. |
| **mac-address** ( string; Default: **auto**) | Set desired mac address of interface. |
| **unmanaged-mode** ( *yes \| no*; Default: **no**) | Sets unmanaged mode active. The configuration for additional settings will be possible, such as: **peer-cookie, send-cookie, local-tunnel-id, local-session-id, remote-tunnel-id, remote-session-id, local-address.** |
| **local-tunnel-id ( string; Default: disabled)** | Sets the value for local-tunnel-id; an integer is required. |
| **local-session-id ( string; Default: disabled)** | Sets the value for local-session-id; an integer is required. |
| **remote-tunnel-id (** string; Default: **disabled)** | Sets the value for remote-tunnel-id; an integer is required. |
| **remote-session-id (** string; Default: **disabled)** | Sets the value for remote-session-id; an integer is required. |
| **peer-cookie (** string; Default: **disabled)** | Sets optional peer cookie. To enable the cookie, enter the remote cookie value (8 or 16 character hex string value expected); to disable, leave empty. |
| **send-cookie (** string; Default: **disabled)** | Sets optional cookie. To enable the cookie, enter the remote cookie value (8 or 16 character hex string value expected); to disable, leave empty. |
| **mtu** (*auto*; Default: **1420**) | Maximum Transmission Unit. Max packet size that L2TP interface will be able to send without packet fragmentation. |
| **name** (*string*; Default: ) | Descriptive name of the interface. |
| **local-address** (*IP address*; Default: ) | Set local address for **unmanaged** mode. |
| **use-ipsec** (*yes \| no*; Default: **no**) | When this option is enabled, dynamic IPSec peer configuration and policy are added to encapsulate L2TP connection into IPSec tunnel. |
| **allow-fast-path** (*yes \| no*; Default: **no** ) | Allows forwarding packets without additional processing in the Linux kernel. |
| **l2tp-proto-version** ( *l2tpv3-ip \| l2tpv3-udp* ; Default: ***l2tpv3-udp***) | Specifies protocol version. |
| **cookie-length** ( 0 *\| 4-bytes \| 8-bytes* ; Default:  **0** ) | Configures an L2TPv3 pseudowire static session cookie. |
| **digest-hash** (*md5 \| none \| sha1* ; Default: **md5** ) | Specifies which hash function to be used. |
| **use-l2-specific-sublayer** ( *yes \| no*; Default: **no**) | Enables L2TPv3 ethernet pseudowire level 2 default sublayer. |
| **circuit-id** | Sets the virtual circuit identifier to bind one end of the L2TPv3 control channel. This works as an identifier for each redundant pseudowire. |
| **ipsec-secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Preshared key used when use-ipsec is enabled. |
