---
title: "PPTP"
description: "本页介绍 MikroTik RouterOS 中 PPTP（Point-to-Point Tunneling Protocol）的实现，涵盖客户端和服务器配置选项，包括认证方法、MTU/MRRU 设置和 TCP 端口要求。文中重点说明安全限制，并提供 PPTP 客户端连接的示例配置命令。"
tags:
  - 'pptp'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.25/virtual-private-networks/pptp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

Point-to-Point Tunneling Protocol（PPTP）是一种旧式 VPN 协议，用于为远程访问连接封装 PPP 流量。许多操作系统和网络设备都广泛支持 PPTP，因此在以兼容性为先的环境中，部署和配置都非常简单。

由于存在多个已知的加密和协议级漏洞，PPTP 在保护敏感或不可信网络流量方面并不被视为安全。其用途通常仅限于兼容性场景、测试环境，或加密强度并非首要需求的网络。

PPTP 不支持 IPv6 传输，也不支持 IPv6 流量转发。

PPTP 使用 TCP 端口 1723 进行隧道管理，并使用 Generic Routing Encapsulation（GRE，IP 协议 47）传输数据，这些均由 Internet Assigned Numbers Authority（IANA）分配。要使 PPTP 通过防火墙或路由器正常工作，必须允许并正确转发 TCP 端口 1723 和 GRE 流量。

PPTP 为每个客户端会话支持 PPP 认证、加密和计费机制。认证和计费可在本地执行，也可通过外部 RADIUS 服务器执行。

## 静态接口和动态接口 {#static-and-dynamic-interfaces}

每建立一条通向服务器的隧道，就会创建一个接口。PPTP 服务器配置中的接口分为两种类型：

- 静态接口由管理员添加，适用于需要引用为特定用户创建的特定接口名称时（例如在防火墙规则或其他位置）。
- 当用户连接且其用户名不匹配任何现有静态条目时（或者该条目已处于活动状态时，因为同一名称不能引用两个独立的隧道接口），动态接口会自动加入此列表。

动态接口在用户连接时出现，并在用户断开连接时消失，因此无法在路由器配置中（例如在防火墙中）引用为该用户创建的隧道。如果确需为该用户保留持久规则，请为该用户创建静态条目。否则，使用动态配置是安全的。

:::warning
无论哪种情况，都必须正确配置 PPP 用户——静态条目不能替代 PPP 配置。
:::

## 示例 {#example}

![](/img/35df5d1aa3979ebf.webp)

### PPTP 客户端 {#pptp-client}

以下示例演示如何使用用户名 “MT-User”、密码 “StrongPass” 和服务器 192.168.62.2 配置 PPTP 客户端：

```ros
[admin@MikroTik] > /interface/pptp-client/add connect-to=192.168.62.2 disabled=no name=pptp-out1 password=StrongPass user=MT-User
[admin@MikroTik] > /interface/pptp-client/print 
Flags: X - disabled; R - running 
 0  R name="pptp-out1" max-mtu=1450 max-mru=1450 mrru=disabled connect-to=192.168.62.2 user="MT-User" 
      password="StrongPass" profile=default-encryption keepalive-timeout=60 add-default-route=no 
      dial-on-demand=no allow=pap,chap,mschap1,mschap2 
```

### PPTP 服务器 {#pptp-server}

在另一侧，启用 PPTP 服务器，并为特定用户创建 PPP secret：

```ros
[admin@MikroTik] >  /interface/pptp-server/server/set enabled=yes
[admin@MikroTik] >  /ppp/secret/add local-address=10.0.0.1 name=MT-User password=StrongPass profile=default-encryption remote-address=10.0.0.5 service=pptp
[admin@MikroTik] >  interface pptp-server print
Flags: D - dynamic; R - running
Columns: NAME, USER, MTU, CLIENT-ADDRESS, UPTIME, ENCODING
#      NAME            USER     MTU  CLIENT-ADDRESS  UPTIM  ENCODING         
0  DR  <pptp-MT-User>  MT-User  1450  192.168.51.3   44m8s  MPPE128 stateless
```
