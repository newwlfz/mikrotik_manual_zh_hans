---
title: "L2TP"
description: 'This page documents MikroTik RouterOS L2TP configuration, covering client and server setup with properties like authentication methods, MTU/MRRU settings, IPsec integration, and dynamic interface management for Layer Two Tunneling Protocol scenarios.'
tags:
  - 'l2tp'
  - 'ppp'
  - 'ipsec'
source: https://manual.mikrotik.com/docs/7.25/virtual-private-networks/l2tp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

### L2TP Server

在服务器端，启用 L2TP-server 并为特定用户创建 PPP 配置文件：

```ros
[admin@MikroTik] > /interface/l2tp-server/server/set enabled=yes
[admin@MikroTik] > /ppp/secret/add local-address=10.0.0.2 name=MT-User password=StrongPass profile=default-encryption remote-address=10.0.0.1 service=l2tp
```

### L2TP Client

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

To establish an L2TP Ether tunnel, the L2TP Ether interface must be created on the client side, while the L2TP server must be enabled on the remote (server) side. Once both sides are configured correctly, a dynamic interface is automatically created between them, forming a transparent Layer 2 connection across the IP network.

L2TP Ether can encapsulate over UDP (`l2tp-proto-version=l2tpv3-udp`, the default) or directly over IP (`l2tp-proto-version=l2tpv3-ip`). Both IPv4 and IPv6 overlay networks are supported; `connect-to` accepts either an IPv4 or an IPv6 address.

### Topology and roles

An L2TP Ether tunnel has two distinct roles:

- **Active (client) side** — you create an `/interface/l2tp-ether` entry with `connect-to=` pointing at the server. This side initiates the L2TPv3 control connection and the Ethernet session.
- **Passive (server) side** — you only enable the L2TP server (`/interface/l2tp-server/server`). When the active side connects, RouterOS **automatically creates a dynamic** `l2tp-ether` interface (flag `D`) on the server; you do not configure one by hand there.

Typically you add both interfaces to a bridge so the two sites share a Layer 2 domain.

### Configuration Example

This example establishes an L2TP Ether tunnel between two routers.

#### Server Side (L2TP Server)

```ros
/interface/l2tp-server/server/set enabled=yes
```

#### Client Side (L2TP Ether Interface)

```ros
/interface/l2tp-ether/add connect-to=1.1.1.1 disabled=no
```

Verify the session on the active side (example output):

```ros
[admin@MikroTik] > /interface/l2tp-ether/print
Flags: X - disabled, R - running, D - dynamic, u - unmanaged 
 0 R name="l2tp-ether1" mac-address=02:3D:2B:00:00:00 connect-to=1.1.1.1 ...
```

On the passive side, a **dynamic** interface (flag `D`) appears automatically once the tunnel is up (example output):

```ros
[admin@MikroTik] > /interface/l2tp-ether/print
Flags: X - disabled, R - running, D - dynamic, u - unmanaged 
 0 DR name="l2tp-ether1" mac-address=02:3D:2B:00:00:01 connect-to=0.0.0.0 ...
```

### Server-side session acceptance

Whether the server accepts an incoming Ethernet session is controlled by the L2TP server settings in `/interface/l2tp-server/server`. See the [CLI reference](/docs/cli-reference/interface/l2tp-server/server) for the full property list.

| Setting | What it controls |
|---|---|
| `max-sessions` | Maximum number of concurrent L2TP sessions on the server. Once the limit is reached, the server rejects new sessions. |
| `accept-proto-version` | Which L2TP protocol versions to accept (`all`, `l2tpv2`, `l2tpv3`). |
| `accept-pseudowire-type` | Which pseudowire types to accept (`all`, `ether`, `ppp`). This must allow `ether` for an L2TP Ether tunnel. |
| `l2tpv3-ether-interface-list` | The interface list the dynamic Ethernet pseudowire endpoints are attached to. |
| `l2tpv3-circuit-id` | The L2TPv3 circuit identifier the server uses for incoming sessions. |
| `l2tpv3-cookie-length` | The L2TPv3 cookie length the server advertises. |
| `l2tpv3-digest-hash` | The L2TPv3 digest hash algorithm the server uses. |

### Matching circuit-id and cookies

When the server sets `l2tpv3-circuit-id`, `l2tpv3-cookie-length` or `l2tpv3-digest-hash`, corresponding values are expected on the client-side `l2tp-ether` entry (`circuit-id`, `cookie-length`, `digest-hash`). If these do not align, the session may fail even though the control connection comes up — check that both ends agree. See the [L2TP Ether CLI reference](/docs/cli-reference/interface/l2tp-ether) for the client-side properties.

### Verify and troubleshoot

If the L2TP control connection comes up but the Ethernet session is immediately torn down, the tunnel will not work even though the transport appears healthy.

| Symptom | Likely cause | Check |
|---|---|---|
| Log shows `maximum session count reached`, then CDN (`Result-Code=4`) and the tunnel disconnects | Session rejected when the server session limit is reached — a common cause to check, not a guaranteed diagnosis | Confirm `max-sessions` on `/interface/l2tp-server/server` is not limiting new sessions |
| Session rejected, no dynamic interface on the server | Pseudowire or protocol type not accepted | `accept-pseudowire-type` should allow `ether`; `accept-proto-version` should allow `l2tpv3` |
| No dynamic interface on the passive side | The interface list does not cover the tunnel endpoint | Review `l2tpv3-ether-interface-list` |
| Session establishes but no traffic passes | `circuit-id` / `cookie-length` / `digest-hash` not aligned between client and server | Compare the `l2tp-ether` and `l2tp-server` settings |

Inspect a live session at any time with the [monitor](/docs/cli-reference/interface/l2tp-ether/monitor) command:

```ros
/interface/l2tp-ether/monitor l2tp-ether1
```
