---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/rip"
sidebar_position: 6
title: "RIP"
description: 'Configure RIP in RouterOS: a three-router RIPv2 example, checking neighbors and routes, default route, passive and strict interfaces, static neighbors, interface cost, MD5 authentication, routing filters and RIPng for IPv6.'
tags:
  - 'routing'
  - 'rip'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/rip
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

RIP（Routing Information Protocol）是一种距离矢量路由协议。每台路由器大约每 30 秒向其邻居发送路由，邻居将更新到达接口的开销（默认为 1）加到度量值中。度量值为 16 的路由不可达，因此 RIP 适用于任何路径都不超过 15 跳的网络。

RouterOS 对 IPv4 运行 RIP 版本 2（[RFC 2453](https://datatracker.ietf.org/doc/html/rfc2453)），对 IPv6 运行 RIPng（[RFC 2080](https://datatracker.ietf.org/doc/html/rfc2080)）。不支持版本 1（[RFC 1058](https://datatracker.ietf.org/doc/html/rfc1058)）。

RIP 配置包含以下部分：

- [`/routing/rip/instance`](/docs/cli-reference/routing/rip/instance) 中的实例设置地址族、VRF、RIP 通告的路由（`redistribute`、`originate-default`）以及路由过滤器。
- [`/routing/rip/interface-template`](/docs/cli-reference/routing/rip/interface-template) 中的接口模板选择 RIP 运行的接口，并设置其模式、开销和认证。
- [`/routing/rip/static-neighbor`](/docs/cli-reference/routing/rip/static-neighbor) 中的可选静态邻居，以及 [`/routing/rip/keys`](/docs/cli-reference/routing/rip/keys) 中的认证密钥。

[`/routing/rip/interface`](/docs/cli-reference/routing/rip/interface) 和
[`/routing/rip/neighbor`](/docs/cli-reference/routing/rip/neighbor) 显示状态。

在使用默认防火墙的路由器上，在 RIP 接口上接受 RIP（UDP 端口 520），详情请参阅[允许路由协议](/docs/firewall-and-quality-of-service/firewall/filter#allow-routing-protocols)。
对于 RIPng，在 `/ipv6/firewall/filter` 中接受 UDP 端口 521。

## 在三台路由器上配置 RIP {#configure-rip-on-three-routers}

三台路由器依次相连：R1 的 ether2（10.0.12.1/30）连接到 R2 的 ether2（10.0.12.2/30），R2
的 ether3（10.0.23.1/30）连接到 R3 的 ether2（10.0.23.2/30）。R1 在 `bridge` 上拥有 LAN 192.168.1.0/24，R3 在
`bridge` 上拥有 192.168.3.0/24。R1 还通过 ether1 连接到互联网。RIP 使这两个 LAN 可以互相访问。

RIP 会传递从邻居学习到的路由。其他路由（包括 RIP 接口所在网段）只有在类型列入 `redistribute` 时才会被通告，因此 R1 和 R3 会重分发各自的直连网段。`redistribute=connected` 涵盖所有直连网段，包括 ether1 上的 WAN 网段，因此使用路由过滤器将通告路由限制为 192.168.0.0/16。在 R1 上：

```ros
/routing/filter/rule
add chain=rip-out rule="if (dst in 192.168.0.0/16) { accept }"
/routing/rip/instance
add name=rip1 redistribute=connected out-filter-chain=rip-out
/routing/rip/interface-template
add instance=rip1 interfaces=ether2
add instance=rip1 interfaces=bridge mode=passive
```

LAN 接口是 `mode=passive` 的 RIP 接口：路由器不向 LAN 设备发送 RIP 更新，但仍接受 LAN 上路由器发送的更新。

R2 只传递路由，因此无需设置 `redistribute`：

```ros
/routing/rip/instance
add name=rip1
/routing/rip/interface-template
add instance=rip1 interfaces=ether2
add instance=rip1 interfaces=ether3
```

R3 使用与 R1 相同的配置：

```ros
/routing/filter/rule
add chain=rip-out rule="if (dst in 192.168.0.0/16) { accept }"
/routing/rip/instance
add name=rip1 redistribute=connected out-filter-chain=rip-out
/routing/rip/interface-template
add instance=rip1 interfaces=ether2
add instance=rip1 interfaces=bridge mode=passive
```

## 检查邻居和路由 {#check-neighbors-and-routes}

当路由器收到来自某个邻居的 RIP 更新时，会将其列为邻居。在 R1 上：

```ros
[admin@MikroTik] > /routing/rip/neighbor/print detail
Flags: D - DYNAMIC
0  D instance=rip1 address=10.0.12.2%ether2 routes=1 packets-total=5
     last-update=12s
```

`routes` 是从该邻居接收到的路由数量。邻居的 `routes=0` 是可能的，例如该邻居没有可通告的路由时。当邻居在 `route-timeout`（默认 180 秒）内未发送更新时，其路由将从路由表中移除。

RIP 路由的距离为 120。`rip.metric` 是到达目的地的跳数：R3 以 metric 1 通告其 LAN，R2 加 1，R1 再加 1：

```ros
[admin@MikroTik] > /routing/route/print detail where rip
Flags: A - ACTIVE; r - RIP
Ar afi=ip contribution=active dst-address=192.168.3.0/24 routing-table=main
   gateway=10.0.12.2%ether2 immediate-gw=10.0.12.2%ether2 distance=120 scope=20
   target-scope=10 belongs-to="rip1" rip.tag=0 .metric=3
   debug.fwp-ptr=0x203C2420
```

当邻居或路由缺失时，检查日志：RIP 日志使用 `route` 和 `rip` 主题。

## 通告默认路由 {#advertise-a-default-route}

`originate-default` 用于通告默认路由：

- `never` - 不通告默认路由。
- `always` - 始终通告默认路由。
- `if-installed` - 仅当路由器已有一条活动默认路由时才通告默认路由。

出过滤器同样适用于默认路由。要让 R1 通过 ether1 向其他路由器通告其默认路由：

```ros
/routing/filter/rule
add chain=rip-out rule="if (dst == 0.0.0.0/0) { accept }"
/routing/rip/instance
set [find name=rip1] originate-default=if-installed
```

R2 随后会获得一条经由 R1 的 RIP 默认路由。使用 `/ip/route/print where dst-address=0.0.0.0/0` 检查该路由。

## 使用 passive 和 strict 接口 {#use-passive-and-strict-interfaces}

接口模板的 `mode` 决定 RIP 如何使用该接口：

- `passive` - 路由器不在该接口上发送更新，但会接收更新。
- `strict` - 路由器仅以单播方式向静态邻居发送该接口上的更新，并忽略组播更新。

被动接口不发送任何内容，也不会向静态邻居发送。

未设置 `mode` 时，路由器向组播地址 224.0.0.9 发送更新，并接收该接口上任何路由器发送的更新。

## 添加静态邻居 {#add-static-neighbors}

在组播无法到达邻居的链路上，在 [`/routing/rip/static-neighbor`](/docs/cli-reference/routing/rip/static-neighbor) 中添加该邻居。路由器以单播方式向静态邻居发送更新。未指定 `mode` 时，它也会发送组播更新。使用 `mode=strict` 时，路由器仅与静态邻居通信。在 R2 上：

```ros
/routing/rip/interface-template
set [find interfaces=ether3] mode=strict
/routing/rip/static-neighbor
add instance=rip1 address=10.0.23.2
```

严格接口会忽略 R3 的组播更新，因此 R3 也会向 R2 发送单播更新：

```ros
/routing/rip/static-neighbor
add instance=rip1 address=10.0.23.1
```

## 更改接口开销 {#change-the-interface-cost}

路由器会将接口模板的 `cost` 加到它在该接口上接收到的每条路由的度量值中。开销越高，路径的优先级越低。要在 R1 的 ether2 上将开销设为 5 而不是 1：

```ros
/routing/rip/interface-template
set [find interfaces=ether2] cost=5
```

R1 到达 192.168.3.0/24 的度量值变为 2 + 5：

```ros
[admin@MikroTik] > /routing/route/print detail where rip
Flags: A - ACTIVE; r - RIP
Ar afi=ip contribution=active dst-address=192.168.3.0/24 routing-table=main
   gateway=10.0.12.2%ether2 immediate-gw=10.0.12.2%ether2 distance=120 scope=20
   target-scope=10 belongs-to="rip1" rip.tag=0 .metric=7
   debug.fwp-ptr=0x203C2420
```

## 对 RIP 消息进行认证 {#authenticate-rip-messages}

RIP 使用密钥链中的 MD5 密钥对消息进行认证。在链路两端的路由器上创建相同的密钥链，并在接口模板中设置该密钥链。在 R1 和 R2 上创建密钥链：

```ros
/routing/rip/keys
add chain=rip-keys key-id=1 key=Ex4mple-key
```

然后在链路上使用该密钥链：

```ros
/routing/rip/interface-template
set [find interfaces=ether2] key-chain=rip-keys
```

The key is at most 16 characters long, and `key-id` is from 0 to 254. Both ends must use the same key ID
and key, and the chain names can differ. Until both ends use the key, the router does not accept the
neighbor's routes and logs a `route,rip,warning` message for each update: `message without authentication` when the neighbor has no key, `message crypto
auth failed` when the keys differ. On R1, before R2 has the key (`%*1c` is the internal ID of the
interface):

```text
 2026-12-01 11:32:45 route,rip,warning instance { 0 IP } message without authentication from 10.0.12.2%*1c
```

[`password`](/docs/cli-reference/routing/rip/interface-template#password) 则用于设置明文认证：每次更新时密码都以未加密方式发送，因此优先使用密钥链。当两者都设置时，路由器使用密钥链。

## 过滤 RIP 路由 {#filter-rip-routes}

RIP 使用[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)：实例的 `in-filter-chain` 过滤从邻居接收的路由，`out-filter-chain` 过滤 RIP 通告的路由。到达链末尾而未匹配 `accept` 的路由会被拒绝。RouterOS 没有前缀列表：请直接在过滤规则中写入前缀。要仅接受来自 R1 邻居的 192.168.0.0/16 网络：

```ros
/routing/filter/rule
add chain=rip-in rule="if (dst in 192.168.0.0/16) { accept }"
/routing/rip/instance
set [find name=rip1] in-filter-chain=rip-in
```

被 in 过滤器拒绝的路由仍保留在 `/routing/route` 中，并带有 `F`（filtered）标记，但不会安装到 `/ip/route` 中。

过滤器也可以修改路由。在 in 过滤器中，`set distance 100` 会以距离 100 而不是 120 安装该路由。在 out 过滤器中，`set rip-ext-metric 5` 会以度量值 5 而不是 1 通告该路由，例如在 R3 上：

```ros
/routing/filter/rule
add chain=rip-out rule="if (dst == 192.168.3.0/24) { set rip-ext-metric 5; accept }" \
    place-before=([find chain=rip-out]->0)
```

## 运行 IPv6 的 RIPng {#run-ripng-for-ipv6}

使用 `afi=ipv6` 的实例运行 RIPng。邻居使用其链路本地地址。在 R1 上，LAN 配置为 2001:db8:1::/64，并使用与 IPv4 相同的 out 过滤器：

```ros
/ipv6/address
add address=2001:db8:1::1/64 interface=bridge
/routing/filter/rule
add chain=rip6-out rule="if (dst in 2001:db8::/32) { accept }"
/routing/rip/instance
add name=rip6 afi=ipv6 redistribute=connected out-filter-chain=rip6-out
/routing/rip/interface-template
add instance=rip6 interfaces=ether2
add instance=rip6 interfaces=bridge mode=passive
```

On R2:

```ros
/routing/rip/instance
add name=rip6 afi=ipv6
/routing/rip/interface-template
add instance=rip6 interfaces=ether2
```

R2 以 R1 的链路本地地址作为网关来学习 LAN：

```ros
[admin@MikroTik] > /ipv6/route/print where rip
Flags: D - DYNAMIC; A - ACTIVE; r - RIP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY                           ROUTING-TABLE  DISTANCE
DAr 2001:db8:1::/64  fe80::90e8:17ff:fe7b:46cc%ether2  main                120
```

## 技术细节 {#technical-details}

### Packets

- RIPv2 更新发送至组播地址 224.0.0.9 的 UDP 端口 520，IP TTL 为 1，或以单播方式发送至静态邻居。
- RIPng 更新从链路本地地址发送至 ff02::9 的 UDP 端口 521，跳数限制为 255。
- 发生变化时（例如新增或移除直连网络），立即以触发更新方式发送，无需等待更新间隔。
- 使用 key chain 时，每条更新都携带包含 key ID 的认证头以及 MD5 尾部。

### 度量值与水平分割 {#metric-and-split-horizon}

- 重分发的路由以度量值 1 通告。接收路由器会加上接口开销，并以距离 120 安装该路由。
- 默认情况下，路由器会在学习到该路由的接口上以度量值 16 回传通告该路由（毒性逆转）。使用 `poison-reverse=no` 时，路由器不会在该接口上通告该路由（水平分割）。

### 定时器 {#timers}

- `update-interval`: the interval between updates, 1 to 1800 seconds. Updates are sent about every 30
  seconds by default.
- `route-timeout`: when no update for a route arrives for this time, the route is removed from the
  routing table and advertised with metric 16. 5 to 1800 seconds. Default: 180.
- `route-gc-timeout`: how long the router keeps advertising a timed-out route with metric 16 before it
  stops advertising it. 5 to 1800 seconds.

All properties are described in the CLI reference, starting from
[`/routing/rip/instance`](/docs/cli-reference/routing/rip/instance).
