---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bfd"
sidebar_position: 1
title: "BFD"
description: 'Bidirectional Forwarding Detection (BFD) in RouterOS: allow sessions in /routing/bfd/configuration, use BFD with BGP (single-hop and multihop), OSPF, RIP and static routes, set the timers, check sessions, ports and timer negotiation.'
tags:
  - 'routing'
  - 'bfd'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bfd
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

双向转发检测（BFD）用于检查通往邻居路由器的路径是否双向转发数据包。两台路由器以较短的间隔互相发送 BFD 控制数据包。如果在检测时间内没有收到数据包，会话就会中断，使用该会话的路由协议会立即做出反应，而无需等待其自身的保持计时器或失效计时器。

BFD 不交换路由。在 RouterOS 中，BFD 会话由其用户启动：

- 带有 [`use-bfd`](/docs/cli-reference/routing/bgp/connection#use-bfd) 的 BGP 连接。
- 带有 [`use-bfd`](/docs/cli-reference/routing/ospf/interface-template#use-bfd) 的 OSPF 接口模板。
- 带有 [`check-gateway=bfd`](/docs/cli-reference/ip/route#check-gateway) 的静态路由。
- 带有 [`use-bfd`](/docs/cli-reference/routing/rip/interface-template#use-bfd) 的 RIP 接口模板。

每个用户运行各自的会话：BGP 和 OSPF 到同一邻居会建立两个 BFD 会话。会话可在 IPv4 和 IPv6 上运行。

会话仅在 [`/routing/bfd/configuration`](/docs/cli-reference/routing/bfd/configuration) 中的条目允许时才会运行。没有匹配的条目时，会话将保持非活动状态。

Standards:

- [RFC 5880 Bidirectional Forwarding Detection (BFD)](https://datatracker.ietf.org/doc/rfc5880/)
- [RFC 5881 BFD for IPv4 and IPv6 (Single Hop)](https://datatracker.ietf.org/doc/rfc5881/)
- [RFC 5882 Generic Application of BFD](https://datatracker.ietf.org/doc/rfc5882/)
- [RFC 5883 BFD for Multihop Paths](https://datatracker.ietf.org/doc/rfc5883/)

RouterOS 不支持 BFD echo 模式或 BFD 认证。

## 将 BFD 与 BGP 配合使用 {#use-bfd-with-bgp}

在本示例中，R1（AS 65001，ether2 上的 10.0.12.1）和 R2（AS 65002，10.0.12.2）是直连链路上的 eBGP 邻居。R1 在 ether2 上允许 BFD：

```ros
/routing/bfd/configuration
add interfaces=ether2
/routing/bgp/instance
add name=bgp1 as=65001 router-id=10.255.0.1
/routing/bgp/connection
add name=to-r2 instance=bgp1 remote.address=10.0.12.2 \
    local.role=ebgp use-bfd=yes
```

R2 通过邻居地址而不是接口来允许 BFD：

```ros
/routing/bfd/configuration
add addresses=10.0.12.1/32
/routing/bgp/instance
add name=bgp1 as=65002 router-id=10.255.0.2
/routing/bgp/connection
add name=to-r1 instance=bgp1 remote.address=10.0.12.1 \
    local.role=ebgp use-bfd=yes
```

带有 `use-bfd=yes` 的 BGP 连接只有在 BFD 会话建立后才会建立其会话。在此之前，`route,bgp,info` 日志会显示 `Cannot make BGP session. BFD session was not established`。当 BFD 会话断开时，BGP 会话也随之断开；当 BFD 恢复后，BGP 会再次建立会话。

在使用默认防火墙的路由器上，还需在 BFD 接口上接受 BFD 控制数据包（UDP 端口 3784），请参阅 [允许路由协议](/docs/firewall-and-quality-of-service/firewall/filter#allow-routing-protocols)。

### 在多跳 BGP 中使用 BFD {#use-bfd-with-multihop-bgp}

对于环回地址之间的 BGP 会话，BFD 会运行多跳会话。多跳会话没有接口，因此 `interfaces` 条目无法允许该会话：请使用 `addresses` 或 `address-list` 中的防火墙地址列表来匹配邻居地址。在此示例中，R1（环回 10.255.0.1）和 R3（AS 65003，环回 10.255.0.3）通过 R2（R2-R3 链路 10.0.23.0/30）相互访问对方的环回地址。即使没有 BGP 会话，这些环回地址也必须可达，此处通过静态路由实现。在 R1 上：

```ros
/interface/bridge
add name=loopback
/ip/address
add address=10.255.0.1/32 interface=loopback
/ip/route
add dst-address=10.255.0.3/32 gateway=10.0.12.2
/routing/bfd/configuration
add addresses=10.255.0.3/32
/routing/bgp/connection
add name=to-r3 instance=bgp1 remote.address=10.255.0.3 \
    local.address=10.255.0.1 local.role=ebgp multihop=yes use-bfd=yes
```

On R2:

```ros
/ip/route
add dst-address=10.255.0.1/32 gateway=10.0.12.1
add dst-address=10.255.0.3/32 gateway=10.0.23.2
```

在 R3 上，使用地址列表：

```ros
/interface/bridge
add name=loopback
/ip/address
add address=10.255.0.3/32 interface=loopback
/ip/route
add dst-address=10.255.0.1/32 gateway=10.0.23.1
/ip/firewall/address-list
add list=bfd-peers address=10.255.0.1
/routing/bfd/configuration
add address-list=bfd-peers
/routing/bgp/instance
add name=bgp1 as=65003 router-id=10.255.0.3
/routing/bgp/connection
add name=to-r1 instance=bgp1 remote.address=10.255.0.1 \
    local.address=10.255.0.3 local.role=ebgp multihop=yes use-bfd=yes
```

多跳控制数据包使用 UDP 端口 4784。在采用默认防火墙的路由器上，还需允许来自邻居地址的此端口，请参阅[允许路由协议](/docs/firewall-and-quality-of-service/firewall/filter#allow-routing-protocols)。

在 R1 上检查两个会话：

```ros
[admin@MikroTik] > /routing/bfd/session/print detail
Flags: U - UP
0  U multihop=no vrf=main remote-address=10.0.12.2%ether2
     local-address=10.0.12.1 state=up state-changes=1 uptime=1m
     desired-tx-interval=200ms actual-tx-interval=200ms required-min-rx=200ms
     remote-min-rx=200ms remote-min-tx=200ms multiplier=5 hold-time=1s
     packets-rx=345 packets-tx=345

1  U multihop=yes vrf=main remote-address=10.255.0.3 local-address=10.255.0.1
     state=up state-changes=2 uptime=20s desired-tx-interval=200ms
     actual-tx-interval=200ms required-min-rx=200ms remote-min-rx=200ms
     remote-min-tx=200ms multiplier=5 hold-time=1s packets-rx=120
     packets-tx=117
```

## 将 BFD 与 OSPF 配合使用 {#use-bfd-with-ospf}

在 OSPF 接口模板上设置 [`use-bfd`](/docs/cli-reference/routing/ospf/interface-template#use-bfd)，并在两个邻居的 `/routing/bfd/configuration` 中允许该接口。当 BFD 会话断开时，OSPF 会立即断开邻居并记录 `bfd down`。与 BGP 不同，OSPF 不会等待 BFD：如果没有任何配置条目允许该会话，OSPF 邻居仍会达到 `Full`，而 BFD 会话会保持未激活状态。[OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) 页面提供了完整示例。

## 将 BFD 与 RIP 配合使用 {#use-bfd-with-rip}

在 RIP 接口模板上设置 [`use-bfd`](/docs/cli-reference/routing/rip/interface-template#use-bfd)，并在两个邻居的 `/routing/bfd/configuration` 中允许该接口。[`/routing/rip/interface`](/docs/cli-reference/routing/rip/interface) 随后会显示 `bfd=yes`。当 BFD 会话断开时，路由器会删除从该邻居学到的路由，而无需等待 `route-timeout`。请参阅 [RIP](/docs/user-guides/routing-and-networking-protocols/unicast/rip)。

## 使用 BFD 处理静态路由 {#use-bfd-for-a-static-route}

使用 [`check-gateway=bfd`](/docs/cli-reference/ip/route#check-gateway)，路由器通过 BFD 会话检查静态路由的网关。当会话断开时，该路由处于非活动状态。允许网关地址：

```ros
/routing/bfd/configuration
add addresses=10.0.12.2/32
/ip/route
add dst-address=192.0.2.0/24 gateway=10.0.12.2 check-gateway=bfd
```

网关处的路由器也需要与本路由器建立 BFD 会话：为其自身路由配置 `check-gateway=bfd`，并为该路由器的地址添加一条配置项。在 R2 上：

```ros
/routing/bfd/configuration
add addresses=10.0.12.1/32
/ip/route
add dst-address=198.51.100.0/24 gateway=10.0.12.1 check-gateway=bfd
```

`check-gateway` 会话是多跳会话，使用 UDP 端口 4784。在启用默认防火墙的路由器上，允许来自网关地址的该端口，详情请参阅 [允许路由协议](/docs/firewall-and-quality-of-service/firewall/filter#allow-routing-protocols)。

## 允许和禁止会话 {#allow-and-forbid-sessions}

`/routing/bfd/configuration` 中的条目按顺序检查，第一个与某会话匹配的条目起决定作用。条目按以下条件匹配：

- `interfaces`：单跳会话的接口。也可以使用接口列表，例如内置的 `static` 列表，其中包含所有非动态接口。
- `addresses` 或 `address-list`：邻居的地址，适用于单跳和多跳会话。
- `vrf`：会话的 VRF。不带 `vrf` 的条目会匹配所有 VRF 中的会话。

当 `forbid-bfd=yes` 时，匹配的条目会禁止该会话。要禁止 ether3 上的 BFD，并允许其他所有静态接口上的 BFD：

```ros
/routing/bfd/configuration
add interfaces=ether3 forbid-bfd=yes
add interfaces=static
```

forbid 条目必须放在最前面：如果 `static` 条目在前，它也会匹配 ether3 并允许该会话。使用 `move` 更改现有条目的顺序。

要允许 VRF 中某个网络的邻居，例如 VRF `vrf1` 中的 10.0.99.0/24：

```ros
/routing/bfd/configuration
add addresses=10.0.99.0/24 vrf=vrf1
```

## 设置定时器 {#set-the-timers}

每个配置条目都会设置其允许会话的定时器：

- `min-tx`：本路由器希望发送控制数据包的频率。默认值：200 ms。
- `min-rx`：本路由器接受来自邻居的数据包的最短间隔。默认值：
  200 ms。
- `multiplier`：邻居在宣告会话失效前等待的间隔数，取值范围为 1 到 255。
  默认值：5。

`min-tx` 和 `min-rx` 可接受最大 4294 秒的值。

使用默认值时，会话在 1 秒内没有数据包即失效。间隔越长，检测到故障的时间越晚。
若要在
R1 到 R2 的链路上使用 500 ms 和 multiplier 为 3：

```ros
/routing/bfd/configuration
set [find interfaces=ether2] min-tx=500ms min-rx=500ms multiplier=3
```

R2 保持默认值。随后 R1 的会话会显示两端的值：

```ros
[admin@MikroTik] > /routing/bfd/session/print detail where multihop=no
Flags: U - UP
1  U multihop=no vrf=main remote-address=10.0.12.2%ether2
     local-address=10.0.12.1 state=up state-changes=1 uptime=1m28s
     desired-tx-interval=500ms actual-tx-interval=500ms required-min-rx=500ms
     remote-min-rx=200ms remote-min-tx=200ms multiplier=3 hold-time=2s500ms
     packets-rx=419 packets-tx=420
```

R1 sends every 500 ms, the slower of its own `min-tx` and R2's `min-rx`. R2 sends every 500 ms too,
because R1 accepts no faster packets. `hold-time` is R1's detection time: R2's multiplier (5) times
500 ms. R2 declares the session down after R1's multiplier (3) times 500 ms, 1.5 seconds. Set the same
timers at both ends to get the same detection time in both directions.

## Check sessions

[`/routing/bfd/session`](/docs/cli-reference/routing/bfd/session) lists the sessions that BGP, OSPF,
RIP and static routes have started. The `state` field shows the BFD state:

- `up`: both routers receive each other's packets.
- `init`: this router receives packets, but the neighbor does not see this router's packets.
- `down`: the session is not up, for example because no packets arrive from the neighbor.
- `admin-down`: the AdminDown state of RFC 5880.

A session that the configuration does not allow is inactive (`I`), with a comment that says why. Here a
forbid entry for ether2 stopped R1's session to R2:

```ros
[admin@MikroTik] > /routing/bfd/session/print detail where multihop=no
Flags: I - INACTIVE
1  I ;;; BFD forbidden for interface
     multihop=no vrf=main remote-address=10.0.12.2%ether2
     local-address=10.0.12.1 desired-tx-interval=0ms required-min-rx=0ms
     multiplier=0
```

- `BFD forbidden for interface`: a single-hop session with no matching entry, or a matching entry with
  `forbid-bfd=yes`.
- `BFD forbidden for destination address`: a multihop session with no matching `addresses` or
  `address-list` entry.

A session in `down` with `packets-rx=0` receives nothing from the neighbor. Check that the neighbor runs
BFD for this session (`use-bfd`, a configuration entry) and that no firewall drops the packets.

## Technical details

### Ports and packets

- Single-hop control packets: UDP destination port 3784, IP TTL 255.
- Multihop control packets: UDP destination port 4784, IP TTL 64.
- Source port: from the range 49152-65535.

### Timer negotiation

- The transmit interval of a session that is up is the larger of the local `min-tx` and the neighbor's
  `min-rx`.
- A session that is not up sends one packet per second (`actual-tx-interval=1s`).
- The detection time (`hold-time`) is the neighbor's multiplier times the larger of the local `min-rx`
  and the neighbor's desired transmit interval (its `min-tx`).

All properties are described in the CLI reference:
[`/routing/bfd/configuration`](/docs/cli-reference/routing/bfd/configuration) and
[`/routing/bfd/session`](/docs/cli-reference/routing/bfd/session).
