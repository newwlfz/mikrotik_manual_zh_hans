---
title: "PPTP"
description: "本页介绍 MikroTik RouterOS 中 PPTP（Point-to-Point Tunneling Protocol）的实现，涵盖客户端和服务器配置选项，包括认证方法、MTU/MRRU 设置和 TCP 端口要求。文中重点说明安全限制，并提供 PPTP 客户端连接的示例配置命令。"
tags:
  - 'pptp'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/pptp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T03:30:40.001Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Point-to-Point Tunneling Protocol（PPTP）是一种旧式 VPN 协议，用于为远程访问连接封装 PPP 流量。许多操作系统和网络设备都广泛支持 PPTP，因此在以兼容性为先的环境中，部署和配置都非常简单。

由于存在多个已知的加密和协议级漏洞，PPTP 在保护敏感或不可信网络流量方面并不被视为安全。其用途通常仅限于兼容性场景、测试环境，或加密强度并非首要需求的网络。

PPTP 不支持 IPv6 传输，也不支持 IPv6 流量转发。

PPTP 使用 TCP 端口 1723 进行隧道管理，并使用 Generic Routing Encapsulation（GRE，IP 协议 47）传输数据，这些均由 Internet Assigned Numbers Authority（IANA）分配。要使 PPTP 通过防火墙或路由器正常工作，必须允许并正确转发 TCP 端口 1723 和 GRE 流量。

PPTP 为每个客户端会话支持 PPP 认证、加密和计费机制。认证和计费可在本地执行，也可通过外部 RADIUS 服务器执行。

## PPTP 客户端 {#pptp-client}

### 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **add-default-route** (*yes \| no*; Default: **no**) | 是否将 PPTP 远端地址添加为默认路由。 |
| **allow** (*mschap2 \| mschap1 \| chap \| pap*; Default: **mschap2, mschap1, chap, pap**) | 允许的认证方式。 |
| **connect-to** (*IP*; Default: ) | PPTP 服务器的远端地址 |
| **default-route-distance** (*byte [0..255]*; Default: **1**) | 设置自动创建的默认路由所使用的距离值（若同时选择了 add-default-route） |
| **dial-on-demand** (*yes \| no*; Default: **no**) | 仅在产生出站流量时才连接到 PPTP 服务器。若选择此项，则在连接尚未建立期间，会添加一条网关地址属于 10.112.112.0/24 网络的路由。 |
| **disabled** (*yes \| no*; Default: **yes**) | 接口是否被禁用。默认情况下为禁用状态 |
| **keepalive-timeout** (*integer*; Default: **60**) | 设置保活超时时间，单位为秒。 |
| **max-mru** (*integer*; Default: **1450**) | 最大接收单元。PPTP 接口在不进行数据包分片的情况下能够接收的最大数据包大小。 |
| **max-mtu** (*integer*; Default: **1450**) | 最大传输单元。PPTP 接口在不进行数据包分片的情况下能够发送的最大数据包大小。 |
| **mrru** (*disabled \| integer*; Default: **disabled**) | 链路上能够接收的最大数据包大小。如果数据包大于隧道 MTU，它将被拆分为多个数据包，从而允许通过隧道发送完整大小的 IP 或以太网数据包。 |
| **name** (*string*; Default: ) | 接口的描述性名称。 |
| **password** (*string*; Default: **""**) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于认证的密码。 |
| **profile** (*name*; Default: **default-encryption**) |  |
| **user** (*string*; Default: ) | 用于认证的用户名。 |

## PPTP 服务器 {#pptp-server}

**子菜单：** `/interface/pptp-server`

为每个连接到给定服务器的隧道创建一个接口。PPTP 服务器配置中有两种类型的接口：

- 若需要在防火墙规则或其他位置引用为特定用户创建的特定接口名称，则需手动添加静态接口。
- 当用户已连接且其用户名不匹配任何现有静态条目时，动态接口会自动添加到此列表（如果该条目已处于活动状态，因为同一名称无法引用两个独立的隧道接口）。

动态接口在用户连接时出现，并在用户断开后消失，因此无法在路由器配置（例如防火墙）中引用为该用户创建的隧道；所以若需要为该用户设置持久规则，请为其创建静态条目。否则，使用动态配置是安全的。

:::warning
无论哪种情况，都必须正确配置 PPP 用户：静态条目不能替代 PPP 配置。
:::

### *Properties* {#properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **authentication**（*pap \| chap \| mschap1 \| mschap2*；默认值：**mschap1,mschap2**） | 服务器接受的身份验证方法。 |
| **default-profile**（*name*；默认值：**default-encryption**） |  |
| **enabled**（*yes \| no*；默认值：**no**） | 定义是否启用 PPTP 服务器。 |
| **keepalive-timeout**（*time*；默认值：**30**） | 如果服务器在 keepalive 周期内未收到任何数据包，则将每秒发送一次 keepalive 数据包，共发送五次。如果服务器未收到来自客户端的响应，则在 5 秒后断开连接。日志将显示 5 条“LCP missed echo reply”消息，然后断开连接。 |
| **max-mru**（*integer*；默认值：**1450**） | 最大接收单元。PPTP 接口在不进行数据包分片的情况下能够接收的最大数据包大小。 |
| **max-mtu**（*integer*；默认值：**1450**） | 最大传输单元。PPTP 接口在不进行数据包分片的情况下能够发送的最大数据包大小。 |
| **mrru**（*disabled \| integer*；默认值：**disabled**） | 链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，则会拆分为多个数据包，从而可以通过隧道发送完整大小的 IP 或以太网数据包。 |

## 示例 {#example}

![](/img/35df5d1aa3979ebf.webp)

### PPTP 客户端 {#pptp-client-1}

以下示例演示如何使用用户名 “MT-User”、密码 “StrongPass” 和服务器 192.168.62.2 配置 PPTP 客户端：

```ros
[admin@MikroTik] > /interface/pptp-client/add connect-to=192.168.62.2 disabled=no name=pptp-out1 password=StrongPass user=MT-User
[admin@MikroTik] > /interface/pptp-client/print 
Flags: X - disabled; R - running 
 0  R name="pptp-out1" max-mtu=1450 max-mru=1450 mrru=disabled connect-to=192.168.62.2 user="MT-User" 
      password="StrongPass" profile=default-encryption keepalive-timeout=60 add-default-route=no 
      dial-on-demand=no allow=pap,chap,mschap1,mschap2 
```

### PPTP 服务器 {#pptp-server-1}

在另一端，只需启用 PPTP 服务器并为特定用户创建 PPP secret：

```ros
[admin@MikroTik] >  /interface/pptp-server/server/set enabled=yes
[admin@MikroTik] >  /ppp/secret/add local-address=10.0.0.1 name=MT-User password=StrongPass profile=default-encryption remote-address=10.0.0.5 service=pptp
[admin@MikroTik] >  interface pptp-server print
Flags: D - dynamic; R - running
Columns: NAME, USER, MTU, CLIENT-ADDRESS, UPTIME, ENCODING
#      NAME            USER     MTU  CLIENT-ADDRESS  UPTIM  ENCODING         
0  DR  <pptp-MT-User>  MT-User  1450  192.168.51.3   44m8s  MPPE128 stateless
```
