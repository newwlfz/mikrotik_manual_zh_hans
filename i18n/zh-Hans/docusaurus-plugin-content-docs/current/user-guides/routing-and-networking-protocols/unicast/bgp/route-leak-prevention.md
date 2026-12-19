---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention"
sidebar_position: 4
title: "路由泄漏防护"
description: "通过 RouterOS 中的 BGP 角色（RFC 9234）防止路由泄露：讲解 local.role 的角色、OPEN 报文中的角色协商、Only to Customer（OTC）属性，以及针对中转提供商、客户、横向对等体和路由服务器的示例。"
tags:
  - 'routing'
  - 'bgp'
  - 'rfc-9234'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "路由泄漏防护"
---

当 BGP 发言者向某个对等体通告路由，而根据双方的业务关系该对等体本不应收到这些路由时，就会发生路由泄漏。例如，客户将一个中转提供商的路由通告给另一个提供商，就可能使第二个提供商的流量经过自己的网络。

[RFC 9234](https://datatracker.ietf.org/doc/rfc9234/) *Route Leak Prevention and Detection Using Roles in UPDATE and OPEN Messages* 为每个 eBGP 会话分配一个角色，用于描述两个对等体之间的关系。对等体在会话启动时检查彼此的角色，路由中的 Only to Customer (OTC) 属性可阻止路由回传给提供商和对等体。在 RouterOS 中，该角色是连接的 [`local.role`](/docs/cli-reference/routing/bgp/connection#local.role) 参数，每个连接都必须具备该角色。

## 角色 {#roles}

`ibgp`、`ibgp-rr` 和 `ebgp` 角色不参与 RFC 9234：路由器不会在这些会话上发送 BGP Role 能力。

其余五个角色为 RFC 9234 角色：

| 角色 | 本地路由器为 | 期望的对端角色 |
| :-- | :-- | :-- |
| `ebgp-provider` | 对端的中转提供商。 | `ebgp-customer` |
| `ebgp-customer` | 对端的中转客户。 | `ebgp-provider` |
| `ebgp-rs` | 路由服务器。 | `ebgp-rs-client` |
| `ebgp-rs-client` | 路由服务器的客户端。 | `ebgp-rs` |
| `ebgp-peer` | 横向对等体。 | `ebgp-peer` |

这些关系如下：

- 中转提供商与客户：提供商向客户出售中转服务，并向其发送完整的路由表
  （通常为整个 Internet）。客户向提供商发送自己的前缀及其自身客户的前缀。
  提供商位于上游，客户位于下游。
- 路由服务器与客户端：路由服务器通常位于 Internet 交换点（IXP），在其客户端之间
  传递路由，因此客户端之间无需建立会话。客户端之间直接发送流量，而不是
  经过路由服务器。
- 横向对等体：两个网络仅交换各自的路由及其客户的路由，通常无需付费
  （免费对等互联）。任何一方都不会向对方发送其从提供商或其他对等体学到的路由。

该角色同时也是 [ASPA 验证](/docs/user-guides/routing-and-networking-protocols/unicast/rpki#aspa-validation) 的输入：ASPA 根据会话的本地角色检查路由的 AS 路径。

## 角色协商 {#role-negotiation}

配置 RFC 9234 角色后，路由器会在其 OPEN 消息中发送 BGP Role 能力（能力代码 9）。当对端的 OPEN 消息到达时，路由器会将对方的角色与表中预期的远端角色进行比较：

- 角色匹配时，会话建立。
- 角色不匹配时，路由器会发送错误代码为 2（OPEN Message Error）、子代码为 11（Role Mismatch）的 NOTIFICATION 消息，会话不会建立。路由器会记录该不匹配，并重试。
- 对端未发送 Role 能力时（不支持 RFC 9234 的路由器，或角色为 `ebgp` 的 RouterOS 对端），会话在不进行该检查的情况下建立。RFC 9234 仅在其可选的严格模式下拒绝此类会话，而 RouterOS 未将该模式作为设置项提供。

## Only to Customer 属性 {#only-to-customer-attribute}

在已协商角色的会话中，路由器在发送路由时应用以下 OTC 规则：

- 向客户、横向对等体或路由服务器客户端发送路由时，会添加 OTC 并携带自身的 AS 号（RFC 9234 保留路由中已有的 OTC 值）。
- 不会将带有 OTC 的路由发送给提供商、横向对等体或路由服务器。

因此，发往客户或跨向对等体的路由不会再次向上或横向转发。同时拥有横向对等体的客户无需配置输出过滤器，也不会将提供商的路由传给对等体，或将对等体的路由传给提供商。前缀过滤器、[RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) 和 ASPA 仍然需要。

## 配置角色 {#configure-the-roles}

在 [`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection) 中设置 `local.role`。在本示例中，R1（AS 64500）是 R2（AS 64501）的传输提供商，R2 拥有横向对等体 R3（AS 64502）。每台路由器通告一个前缀。

R1，提供商：

```ros
/ip/address/add address=10.0.12.1/30 interface=ether2
/ip/firewall/address-list/add list=bgp-networks \
    address=198.51.100.0/24
/routing/bgp/instance/add name=bgp1 as=64500 router-id=10.0.12.1
/routing/bgp/connection/add name=to-customer instance=bgp1 \
    remote.address=10.0.12.2 local.role=ebgp-provider \
    output.network=bgp-networks output.network-blackhole=yes
```

R2，R1 的客户，也是 R3 的横向对等体：

```ros
/ip/address/add address=10.0.12.2/30 interface=ether2
/ip/address/add address=10.0.23.1/30 interface=ether3
/ip/firewall/address-list/add list=bgp-networks address=192.0.2.0/24
/routing/bgp/instance/add name=bgp1 as=64501 router-id=10.0.12.2
/routing/bgp/connection/add name=to-provider instance=bgp1 \
    remote.address=10.0.12.1 local.role=ebgp-customer \
    output.network=bgp-networks output.network-blackhole=yes
/routing/bgp/connection/add name=to-peer instance=bgp1 \
    remote.address=10.0.23.2 local.role=ebgp-peer \
    output.network=bgp-networks output.network-blackhole=yes
```

R3，R2 的横向对等体：

```ros
/ip/address/add address=10.0.23.2/30 interface=ether2
/ip/firewall/address-list/add list=bgp-networks \
    address=203.0.113.0/24
/routing/bgp/instance/add name=bgp1 as=64502 router-id=10.0.23.2
/routing/bgp/connection/add name=to-peer instance=bgp1 \
    remote.address=10.0.23.1 local.role=ebgp-peer \
    output.network=bgp-networks output.network-blackhole=yes
```

### 检查角色 {#check-the-roles}

在 [`/routing/bgp/session`](/docs/cli-reference/routing/bgp/session) 中，当对等体发送 Role capability 时，`remote.capabilities` 包含 `role`，`remote.role` 显示对等体的角色，`local.role` 显示本地角色：

```ros
[admin@MikroTik] > /routing/bgp/session/print
Flags: E - ESTABLISHED
0  E name="to-customer-1" instance=bgp1 remote.address=10.0.12.2 .as=64501
     .id=10.0.12.2 .capabilities=mp,rr,enhe,role,gr,as4 .afi=ip .messages=2
     .bytes=67 .eor="" .role=customer local.role=ebgp-provider
     .address=10.0.12.1 .as=64500 .id=10.0.12.1 .cluster-id=10.0.12.1
     .capabilities=mp,rr,enhe,role,gr,as4 .afi=ip .messages=2 .bytes=75 .eor=""
     output.procid=20 .network=bgp-networks input.procid=20 ebgp hold-time=3m
     keepalive-time=1m uptime=14s210ms last-started=2026-12-02 13:44:31
     prefix-count=0
```

在 R2 上，来自提供商的路由在 OTC 中携带 R1 的 AS 号，而来自横向对等体 R3 的路由则：

```ros
[admin@MikroTik] > /routing/route/print detail where bgp
Flags: A - ACTIVE; b - BGP
Ab afi=ip contribution=active dst-address=198.51.100.0/24 routing-table=main
   gateway=10.0.12.1 immediate-gw=10.0.12.1%ether2 distance=20 scope=40
   target-scope=10 belongs-to="bgp-IP-10.0.12.1" bgp.session=to-provider-1
   .as-path="64500" .origin=igp .otc=64500 debug.fwp-ptr=0x202824E0

Ab afi=ip contribution=active dst-address=203.0.113.0/24 routing-table=main
   gateway=10.0.23.2 immediate-gw=10.0.23.2%ether3 distance=20 scope=40
   target-scope=10 belongs-to="bgp-IP-10.0.23.2" bgp.session=to-peer-1
   .as-path="64502" .origin=igp .otc=64502 debug.fwp-ptr=0x20282480
```

R2 不会转发这些路由。R3 只收到 R2 自己的前缀，而非提供商的 198.51.100.0/24：

```ros
[admin@MikroTik] > /ip/route/print where bgp
Flags: D - DYNAMIC; A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS   GATEWAY    ROUTING-TABLE  DISTANCE
DAb 192.0.2.0/24  10.0.23.1  main                 20
```

R1 只收到 R2 自己的前缀，而非对等体的 203.0.113.0/24：

```ros
[admin@MikroTik] > /ip/route/print where bgp
Flags: D - DYNAMIC; A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS   GATEWAY    ROUTING-TABLE  DISTANCE
DAb 192.0.2.0/24  10.0.12.2  main                 20
```

### 角色不匹配 {#role-mismatch}

当 R2 也配置为 `ebgp-provider` 时，角色不匹配：

```ros
/routing/bgp/connection/set to-provider local.role=ebgp-provider
```

会话会中断，并且在角色匹配之前，每次新的尝试都会失败。`route,bgp,error` 日志显示收到的角色代码（0 为 provider，3 为 customer，如 RFC 9234 所述）：

```ros
[admin@MikroTik] > /log/print where topics~"bgp" and topics~"error"
 2026-12-02 13:44:47 route,bgp,error to-customer-1 {l_addr: 10.0.12.1, r_addr: 10.0.12.2} Starter {openOk: false} remote role (0) mismatch
 2026-12-02 13:44:47 route,bgp,error to-customer-1 {l_addr: 10.0.12.1, r_addr: 10.0.12.2} Starter {openOk: false} remote role (0) mismatch
 2026-12-02 13:44:51 route,bgp,error to-customer-1 {l_addr: 10.0.12.1, r_addr: 10.0.12.2} Starter {openOk: false} remote role (0) mismatch
 2026-12-02 13:44:51 route,bgp,error to-customer-1 {l_addr: 10.0.12.1, r_addr: 10.0.12.2} Starter {openOk: false} remote role (0) mismatch
 2026-12-02 13:44:57 route,bgp,error to-customer-1 {l_addr: 10.0.12.1, r_addr: 10.0.12.2} Starter {openOk: false} remote role (0) mismatch
 2026-12-02 13:44:57 route,bgp,error to-customer-1 {l_addr: 10.0.12.1, r_addr: 10.0.12.2} Starter {openOk: false} remote role (0) mismatch
 2026-12-02 13:45:01 route,bgp,error to-customer-1 {l_addr: 10.0.12.1, r_addr: 10.0.12.2} Starter {openOk: false} remote role (0) mismatch
 2026-12-02 13:45:01 route,bgp,error to-customer-1 {l_addr: 10.0.12.1, r_addr: 10.0.12.2} Starter {openOk: false} remote role (0) mismatch
```

会话的 `input.last-notification` 字段包含从对端收到的十六进制编码的 NOTIFICATION 消息（错误代码 2，子代码 11）。

### 路由服务器和客户端 {#route-server-and-clients}

一个 IXP 路由服务器 R1（AS 65500）和两个客户端。`ebgp-rs` 角色不会改变路由服务器处理 AS 路径和下一跳的方式：默认情况下，它会添加自己的 AS 号，并将自己的地址作为下一跳发送，与任何 eBGP 路由器一样。`rs-clients` 模板保留客户端的下一跳，并将路由服务器的 AS 号从路径中省略，因此客户端可以直接交换流量。仅当客户端彼此共享同一个网络（即交换 LAN）时，它们才能到达对方的下一跳。在本示例中，它们位于不同的链路上：

```ros
/ip/address/add address=10.0.12.1/30 interface=ether2
/ip/address/add address=10.0.41.2/30 interface=ether3
/routing/bgp/instance/add name=bgp1 as=65500 router-id=10.0.12.1
/routing/bgp/template/add name=rs-clients nexthop-choice=propagate \
    output.default-prepend=0
/routing/bgp/connection/add name=rs-client1 instance=bgp1 \
    remote.address=10.0.12.2 local.role=ebgp-rs templates=rs-clients
/routing/bgp/connection/add name=rs-client2 instance=bgp1 \
    remote.address=10.0.41.1 local.role=ebgp-rs templates=rs-clients
```

A client (AS 64601):

```ros
/ip/address/add address=10.0.12.2/30 interface=ether2
/routing/bgp/instance/add name=bgp1 as=64601 router-id=10.0.12.2
/routing/bgp/connection/add name=to-rs instance=bgp1 \
    remote.address=10.0.12.1 local.role=ebgp-rs-client
```

第二个客户端使用其自己的地址和 AS 号以相同方式配置。路由服务器会以 `route-server-client` 角色看到这两个客户端。来自一个客户端的一条路由到达另一个客户端时，会带有第一个客户端的 AS 路径和下一跳，且 OTC 设置为路由服务器的 AS 号：

```ros
[admin@MikroTik] > /routing/bgp/session/print proplist=name,remote.role,local.role
Flags: E - ESTABLISHED
0  E name="rs-client1-1" remote.role=route-server-client local.role=ebgp-rs

1  E name="rs-client2-1" remote.role=route-server-client local.role=ebgp-rs
```

### iBGP 和路由反射器 {#ibgp-and-route-reflectors}

iBGP 会话使用 `ibgp` 角色，路由反射器在与客户端建立的连接上使用 `ibgp-rr`。这些角色不协商 RFC 9234 角色。有关 iBGP 和路由反射器的示例，请参阅 [对等会话](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions)。
