---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bfd"
sidebar_position: 1
title: "BFD"
description: "RouterOS 中的双向转发检测（BFD）：允许在 `/routing/bfd/configuration` 中建立会话，将 BFD 与 BGP（单跳和多跳）、OSPF、RIP 和静态路由配合使用，设置定时器，检查会话、端口和定时器协商情况。"
tags:
  - 'routing'
  - 'bfd'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bfd
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T04:52:41.242Z"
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

在 R2 上：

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

R1 每隔 500 ms 发送一次，发送间隔取自身的 `min-tx` 和 R2 的 `min-rx` 中较慢的一个。R2 也是每隔 500 ms 发送一次，因为 R1 不接受更快的报文。`hold-time` 是 R1 的检测时间：即 R2 的 multiplier（5）乘以 500 ms。R2 在 R1 的 multiplier（3）乘以 500 ms 后判定会话断开，即 1.5 秒。在两端设置相同的定时器，即可在两个方向上获得相同的检测时间。

## 检查会话 {#check-sessions}

[`/routing/bfd/session`](/docs/cli-reference/routing/bfd/session) 列出 BGP、OSPF、RIP 和静态路由已启动的会话。`state` 字段显示 BFD 状态：

- `up`：两台路由器都能收到对方的数据包。
- `init`：本路由器能收到数据包，但邻居收不到本路由器发出的数据包。
- `down`：会话未建立，例如因为邻居没有数据包到达。
- `admin-down`：RFC 5880 中的 AdminDown 状态。

配置不允许的会话处于非活动状态（`I`），并附带说明原因的注释。此处 ether2 的 forbid 条目阻止了 R1 到 R2 的会话：

```ros
[admin@MikroTik] > /routing/bfd/session/print detail where multihop=no
Flags: I - INACTIVE
1  I ;;; BFD forbidden for interface
     multihop=no vrf=main remote-address=10.0.12.2%ether2
     local-address=10.0.12.1 desired-tx-interval=0ms required-min-rx=0ms
     multiplier=0
```

- `BFD forbidden for interface`：单跳会话没有匹配条目，或匹配条目设置了 `forbid-bfd=yes`。
- `BFD forbidden for destination address`：多跳会话没有匹配的 `addresses` 或 `address-list` 条目。

处于 `down` 且 `packets-rx=0` 的会话不会从邻居收到任何数据包。检查邻居是否为此会话运行 BFD（`use-bfd`，配置条目），并检查是否有防火墙规则丢弃了这些数据包。

## 技术细节 {#technical-details}

### 端口和数据包 {#ports-and-packets}

- 单跳控制数据包：UDP 目标端口 3784，IP TTL 255。
- 多跳控制数据包：UDP 目标端口 4784，IP TTL 64。
- 源端口：范围为 49152-65535。

### 计时器协商 {#timer-negotiation}

- 处于 up 状态的会话，其发送间隔为本地 `min-tx` 与邻居 `min-rx` 中的较大值。
- 未处于 up 状态的会话每秒发送一个数据包（`actual-tx-interval=1s`）。
- 检测时间（`hold-time`）为邻居的 multiplier 乘以本地 `min-rx` 与邻居期望的发送间隔（其 `min-tx`）中的较大值。

所有属性均已在 CLI 参考中说明：
[`/routing/bfd/configuration`](/docs/cli-reference/routing/bfd/configuration) 和
[`/routing/bfd/session`](/docs/cli-reference/routing/bfd/session)。
