---
title: "L2TP"
description: "本页介绍 MikroTik RouterOS L2TP 配置，涵盖客户端和服务器设置，涉及身份验证方法、MTU/MRRU 设置、IPsec 集成以及 Layer Two Tunneling Protocol 场景中的动态接口管理等属性。"
tags:
  - 'l2tp'
  - 'ppp'
  - 'ipsec'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/l2tp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-16T22:36:29.799Z"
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

用户在连接时会创建动态接口，断开连接后接口随即消失，因此无法在路由器配置（例如防火墙）中引用为该用户创建的隧道。如果需要为该用户保留持久规则，请为其创建静态条目。否则，使用动态配置是安全的。

:::warning
无论哪种情况，都必须正确配置 PPP 用户：静态条目不能替代 PPP 配置。
:::

### 属性 {#properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **authentication** (*pap \| chap \| mschap1 \| mschap2*; Default: **mschap1,mschap2**) | 服务器接受的认证方式。 |
| **default-profile** (*name*; Default: **default-encryption**) | 要使用的默认配置文件。 |
| **enabled** (*yes \| no*; Default: **no**) | 指定是否启用 L2TP 服务器。 |
| **max-mru** (*integer*; Default: **1450**) | 最大接收单元。L2TP 接口在不进行数据包分片的情况下能够接收的最大数据包大小。 |
| **keepalive-timeout** (*integer*; Default: **30**) | 如果在 keepalive-timeout 周期内服务器未收到任何数据包，它将每秒发送一次 keepalive 数据包，共五次。如果服务器仍未收到客户端的任何响应，则客户端将在 5 秒后断开连接。日志将显示 5 条“LCP missed echo reply”消息，然后断开连接。 |
| **max-mtu** (*integer*; Default: **1450**) | 最大传输单元。L2TP 接口在不进行数据包分片的情况下能够发送的最大数据包大小。 |
| **use-ipsec** (*no \| yes \| require*; Default: **no**) | 启用该选项后，将添加动态 IPsec 对端配置，以适应大多数 L2TP 移动办公场景。选择 require 时，服务器仅接受封装在 IPsec 隧道中的 L2TP 连接尝试。 |
| **ipsec-secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 启用 use-ipsec 时使用的预共享密钥。 |
| **accept-proto-version** ( all *\|* l2tpv2 *\|* l2tpv3; Default: **all** ) cli-only | 指定协议版本。 |
| **accept-pseudowire-type** ( all *\|* ether *\|* ppp; Default: **all** ) | 为特定的伪线类型设置伪线信令协议。 |
| **allow-fast-path** (*no \| yes*; Default: **no** ) | 在 Linux 内核中转发数据包而不进行额外处理。 |
| **caller-id-type** ( ip-address *\|* number; Default: **ip-address**) | 如果多个客户端使用相同的源 IP 地址，请将 id 类型设置为 number。 |
| **max-sessions** ( unlimited / number; Default: **unlimited** ) | 设置所需的会话数。 |
| **one-session-per-host**( *no \| yes*; Default: **no** ) | 允许每个主机使用一个会话。 |
| **l2tpv3-circuit-id** (Default: ) | 设置虚拟电路标识符，以绑定 L2TPv3 控制通道的一端。 |
| **l2tpv3-cookie-length** (0 *\|* 4-bytes *\|* 8-bytes; Default: **0** ) | 配置 L2TP 伪线静态会话 cookie。 |
| **l2tpv3-digest-hash** ( md5 *\|* none *\|* sha1; Default: **md5** ) | 指定要使用的哈希函数。 |
| **l2tpv3-ether-interface-list** (Default: ) | 设置接口列表，例如默认的 all、dynamic、none、static。 |
| **mrru** (*disabled \| integer*; Default: **disabled**) | 链路上能够接收的最大数据包大小。如果数据包大于隧道 MTU，它将被拆分为多个数据包，从而允许通过隧道发送完整大小的 IP 或以太网数据包。 |

## 快速示例 {#quick-example}

![](/img/f2cf148d94cfeff8.webp)

### L2TP 服务器 {#l2tp-server-1}

在服务器端启用 L2TP-server，并为特定用户创建 PPP 配置文件：

```ros
[admin@MikroTik] > /interface/l2tp-server/server/set enabled=yes
[admin@MikroTik] > /ppp/secret/add local-address=10.0.0.2 name=MT-User password=StrongPass profile=default-encryption remote-address=10.0.0.1 service=l2tp
```

### L2TP 客户端 {#l2tp-client-1}

在 RouterOS 中配置 L2TP 客户端非常简单。在以下示例中，已有预先配置好的 3 台设备。下面详细介绍如何配置用户名为“MT-User”、密码为“StrongPass”、服务器为 192.168.51.3 的 L2TP 客户端：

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

## 概述 {#overview}

Layer 2 Tunnel Protocol Version 3（L2TPv3）由互联网工程任务组（IETF）的 [RFC 3931](https://tools.ietf.org/html/rfc3931) 定义。它对原始 L2TP 进行了多项改进，允许在 L2TP 内封装二层（L2）载荷。更准确地说，L2TPv3 描述了使用 L2 虚拟专用网络（VPN）在 IP 核心网络上通过隧道传输二层载荷的协议。

要建立 **L2TP Ether** 隧道，必须在**客户端**创建 **L2TP Ether 接口**，同时在**远程（服务器）端**启用 **L2TP 服务器**。两侧均正确配置后，它们之间会自动创建一个**动态接口**，从而跨 IP 网络形成透明的二层连接。

---

##### **服务器端（L2TP 服务器）** {#server-side-l2tp-server}

`/interface/l2tp-server/server/set enabled=yes`

##### **客户端（L2TP Ether 接口）** {#client-side-l2tp-ether-interface}

`/interface/l2tp-ether/add` connect-to=1.1.1.1 disabled=no

## 属性 {#properties-2}

| 属性 | 描述 |
| :-- | :-- |
| **connect-to** ( *IP*; Default: ) | L2TP 服务器的远程地址。<br/> |
| **comment** ( *string*; Default: ) | 隧道的简短描述。 |
| **disabled** ( *yes \| no*; Default: **yes**) | 启用/禁用隧道。 |
| **mac-address** ( string; Default: **auto**) | 设置接口所需的 MAC 地址。 |
| **unmanaged-mode** ( *yes \| no*; Default: **no**) | 启用 unmanaged 模式。启用后可配置其他附加设置，例如：**peer-cookie、send-cookie、local-tunnel-id、local-session-id、remote-tunnel-id、remote-session-id、local-address。** |
| **local-tunnel-id ( string; Default: disabled)** | 设置 local-tunnel-id 的值；需要整数。 |
| **local-session-id ( string; Default: disabled)** | 设置 local-session-id 的值；需要整数。 |
| **remote-tunnel-id (** string; Default: **disabled)** | 设置 remote-tunnel-id 的值；需要整数。 |
| **remote-session-id (** string; Default: **disabled)** | 设置 remote-session-id 的值；需要整数。 |
| **peer-cookie (** string; Default: **disabled)** | 设置可选的 peer cookie。要启用 cookie，请输入远程 cookie 值（应为 8 或 16 个字符的十六进制字符串）；要禁用，请留空。 |
| **send-cookie (** string; Default: **disabled)** | 设置可选的 cookie。要启用 cookie，请输入远程 cookie 值（应为 8 或 16 个字符的十六进制字符串）；要禁用，请留空。 |
| **mtu** (*auto*; Default: **1420**) | 最大传输单元。L2TP 接口在不进行数据包分片的情况下能够发送的最大数据包大小。 |
| **name** (*string*; Default: ) | 接口的描述性名称。 |
| **local-address** (*IP address*; Default: ) | 为 **unmanaged** 模式设置本地地址。 |
| **use-ipsec** (*yes \| no*; Default: **no**) | 启用该选项后，将添加动态 IPsec 对等体配置和策略，以将 L2TP 连接封装到 IPsec 隧道中。 |
| **allow-fast-path** (*yes \| no*; Default: **no** ) | 允许在 Linux 内核中转发数据包而无需额外处理。 |
| **l2tp-proto-version** ( *l2tpv3-ip \| l2tpv3-udp* ; Default: ***l2tpv3-udp***) | 指定协议版本。 |
| **cookie-length** ( 0 *\| 4-bytes \| 8-bytes* ; Default:  **0** ) | 配置 L2TPv3 伪线静态会话 cookie。 |
| **digest-hash** (*md5 \| none \| sha1* ; Default: **md5** ) | 指定要使用的哈希函数。 |
| **use-l2-specific-sublayer** ( *yes \| no*; Default: **no**) | 启用 L2TPv3 以太网伪线二层默认子层。 |
| **circuit-id** | 设置虚拟电路标识符，以绑定 L2TPv3 控制通道的一端。它可作为每个冗余伪线的标识符。 |
| **ipsec-secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 启用 use-ipsec 时使用的预共享密钥。 |
