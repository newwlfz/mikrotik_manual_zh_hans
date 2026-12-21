---
title: "L2TP"
description: "本页介绍 MikroTik RouterOS L2TP 配置，涵盖客户端和服务器设置，涉及身份验证方法、MTU/MRRU 设置、IPsec 集成以及 Layer Two Tunneling Protocol 场景中的动态接口管理等属性。"
tags:
  - 'l2tp'
  - 'ppp'
  - 'ipsec'
source: https://manual.mikrotik.com/docs/7.25/virtual-private-networks/l2tp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T10:10:18.654Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

本节介绍 L2TP 示例。可用其配置 LAC 与 LNS 场景以及相关的 L2TP 互操作案例。

Layer Two Tunneling Protocol“L2TP”扩展了 PPP 模型，允许 L2 和 PPP 端点驻留在由分组交换网络互联的不同设备上。L2TP 为每个 L2TP 连接提供 PPP 认证和计费。每个连接的完整认证和计费可通过 RADIUS 客户端或本地完成。L2TP 流量的控制数据包和数据包均使用 UDP 协议。UDP 端口 1701 仅用于链路建立，后续流量使用任意可用的 UDP 端口（可能不同于 1701）。这意味着，只要允许 UDP 流量通过防火墙或路由器，L2TP 便可与大多数防火墙和路由器（甚至 NAT）配合使用。L2TP 标准定义于 [RFC 2661](https://tools.ietf.org/html/rfc2661)。L2TPv3 支持在 7.1 版本中加入。它支持 IPv4 和 IPv6。

## 简介 {#introduction}

L2TP 可像其他任何隧道协议一样使用，无论是否加密。L2TP 标准规定，加密数据最安全的方式是使用 L2TP over IPsec（这是 Microsoft L2TP 客户端的默认模式），因为对于特定隧道，所有 L2TP 控制包和数据包在 IPsec 系统中都表现为同质的 UDP/IP 数据包。

支持 Multilink PPP（MP），以提供 MRRU（能够传输完整大小的 1500 及更大数据包），并借助 Bridge Control Protocol（BCP）在 PPP 链路上实现桥接；BCP 允许通过 PPP 链路发送原始 Ethernet 帧。这样无需 EoIP 即可建立桥接。网桥中应包含一个由管理员设置的 MAC 地址，或包含一个类似 Ethernet 的接口，因为 PPP 链路没有 MAC 地址。

:::warning
L2TP 不为隧道流量提供加密机制。可使用 IPsec 提供额外的安全层。
:::

## 快速示例 {#quick-example}

![](/img/f2cf148d94cfeff8.webp)

### L2TP 服务器 {#l2tp-server}

在服务器端，启用 L2TP-server 并为特定用户创建 PPP 配置文件：

```ros
[admin@MikroTik] > /interface/l2tp-server/server/set enabled=yes
[admin@MikroTik] > /ppp/secret/add local-address=10.0.0.2 name=MT-User password=StrongPass profile=default-encryption remote-address=10.0.0.1 service=l2tp
```

### L2TP 客户端 {#l2tp-client}

以下示例为用户名“MT-User”、密码“StrongPass”、服务器 192.168.51.3 配置一个 L2TP 客户端：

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

### 概述 {#overview}

Layer 2 Tunnel Protocol Version 3（L2TPv3）由互联网工程任务组（IETF）的 [RFC 3931](https://tools.ietf.org/html/rfc3931) 定义。它对原始 L2TP 引入了多项改进，允许在 L2TP 内封装二层（L2）载荷，以供 L2 虚拟专用网络（VPN）使用。L2TP Ether 隧道在两个端点之间传输原始以太网帧（以太网伪线，Pseudowire-Type 5）。

要建立 L2TP Ether 隧道，必须在客户端一侧创建 L2TP Ether 接口，同时在远端（服务器）一侧启用 L2TP 服务器。两侧配置正确后，它们之间会自动创建一个动态接口，从而在 IP 网络上形成透明的二层连接。

L2TP Ether 可通过 UDP（`l2tp-proto-version=l2tpv3-udp`，默认）或直接通过 IP（`l2tp-proto-version=l2tpv3-ip`）进行封装。支持 IPv4 和 IPv6 叠加网络；`connect-to` 可接受 IPv4 或 IPv6 地址。

### 拓扑与角色 {#topology-and-roles}

L2TP Ether 隧道有两种不同的角色：

- **主动（客户端）侧** — 创建一条 `/interface/l2tp-ether` 条目，并将 `connect-to=` 指向服务器。该侧发起 L2TPv3 控制连接和以太网会话。
- **被动（服务器）侧** — 只需启用 L2TP 服务器（`/interface/l2tp-server/server`）。当主动侧发起连接时，RouterOS 会在服务器上**自动创建动态的** `l2tp-ether` 接口（标志 `D`），无需在服务器上手动配置。

通常将这两个接口都加入同一个网桥，使两个站点共享同一个二层域。

### 配置示例 {#configuration-example}

本示例在两台路由器之间建立 L2TP Ether 隧道。

#### 服务器端（L2TP Server） {#server-side-l2tp-server}

```ros
/interface/l2tp-server/server/set enabled=yes
```

#### 客户端（L2TP Ether 接口） {#client-side-l2tp-ether-interface}

```ros
/interface/l2tp-ether/add connect-to=1.1.1.1 disabled=no
```

在活动侧验证会话（示例输出）：

```ros
[admin@MikroTik] > /interface/l2tp-ether/print
Flags: X - disabled, R - running, D - dynamic, u - unmanaged 
 0 R name="l2tp-ether1" mac-address=02:3D:2B:00:00:00 connect-to=1.1.1.1 ...
```

在被动侧，**动态**接口（标志 `D`）会在隧道建立后自动出现（示例输出）：

```ros
[admin@MikroTik] > /interface/l2tp-ether/print
Flags: X - disabled, R - running, D - dynamic, u - unmanaged 
 0 DR name="l2tp-ether1" mac-address=02:3D:2B:00:00:01 connect-to=0.0.0.0 ...
```

### 服务器端会话接受 {#server-side-session-acceptance}

服务器是否接受传入的以太网会话，由 `/interface/l2tp-server/server` 中的 L2TP 服务器设置控制。完整属性列表请参阅 [CLI 参考](/docs/cli-reference/interface/l2tp-server/server)。

| 设置 | 控制内容 |
|---|---|
| `max-sessions` | 服务器上并发 L2TP 会话的最大数量。达到该限制后，服务器会拒绝新会话。 |
| `accept-proto-version` | 要接受的 L2TP 协议版本（`all`、`l2tpv2`、`l2tpv3`）。 |
| `accept-pseudowire-type` | 要接受的伪线类型（`all`、`ether`、`ppp`）。对于 L2TP Ether 隧道，必须允许 `ether`。 |
| `l2tpv3-ether-interface-list` | 动态以太网伪线端点关联到的接口列表。 |
| `l2tpv3-circuit-id` | 服务器用于传入会话的 L2TPv3 电路标识符。 |
| `l2tpv3-cookie-length` | 服务器通告的 L2TPv3 cookie 长度。 |
| `l2tpv3-digest-hash` | 服务器使用的 L2TPv3 摘要哈希算法。 |

### 匹配 circuit-id 和 Cookie {#matching-circuit-id-and-cookies}

当服务器设置 `l2tpv3-circuit-id`、`l2tpv3-cookie-length` 或 `l2tpv3-digest-hash` 时，客户端侧 `l2tp-ether` 条目（`circuit-id`、`cookie-length`、`digest-hash`）中应具有对应的值。如果这些值不一致，即使控制连接已建立，会话也可能失败——请检查两端是否一致。有关客户端侧属性，请参阅 [L2TP Ether CLI 参考](/docs/cli-reference/interface/l2tp-ether)。

### 验证和故障排除 {#verify-and-troubleshoot}

如果 L2TP 控制连接已建立，但以太网会话立即被拆除，则即使传输层看起来正常，隧道也无法工作。

| 症状 | 可能原因 | 检查 |
|---|---|---|
| 日志显示 `maximum session count reached`，随后出现 CDN（`Result-Code=4`），隧道断开 | 达到服务器会话上限时会话被拒绝——这是需要检查的常见原因，并非确定诊断 | 确认 `/interface/l2tp-server/server` 上的 `max-sessions` 未限制新会话 |
| 会话被拒绝，服务器上没有动态接口 | 伪线或协议类型未被接受 | `accept-pseudowire-type` 应允许 `ether`；`accept-proto-version` 应允许 `l2tpv3` |
| 被动侧没有动态接口 | 接口列表未覆盖隧道端点 | 检查 `l2tpv3-ether-interface-list` |
| 会话已建立但没有流量通过 | 客户端与服务器之间的 `circuit-id` / `cookie-length` / `digest-hash` 不一致 | 比较 `l2tp-ether` 和 `l2tp-server` 的设置 |

可随时使用 [monitor](/docs/cli-reference/interface/l2tp-ether/monitor) 命令检查实时会话：

```ros
/interface/l2tp-ether/monitor l2tp-ether1
```
