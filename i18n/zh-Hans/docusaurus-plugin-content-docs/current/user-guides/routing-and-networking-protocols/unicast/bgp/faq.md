---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bgp/faq"
sidebar_position: 5
title: "FAQ"
description: 'Answers to common BGP questions in RouterOS: eBGP to a loopback address, network synchronization, hiding or removing AS numbers from the path, best-path selection across instances, routes that are not advertised, and SNMP polling with a full table.'
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bgp/faq
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## 为什么 eBGP 无法连接到环回地址？ {#why-does-ebgp-not-connect-to-a-loopback-address}

未启用 [`multihop`](/docs/cli-reference/routing/bgp/connection#multihop) 的 eBGP 会话只能连接到直连网络上的对等体。对等体的环回地址不在直连网络上，因此会话无法启动。如果同时未设置 `local.address`，连接会显示注释 `cannot listen to incoming connections, missing 'local-address'`。在两台路由器上都设置 `multihop=yes`，并将 `local.address` 设置为各自的环回地址。

## BGP 网络同步是什么意思？ {#what-does-bgp-network-synchronization-mean}

只有当路由表中存在前缀完全相同的活动路由（例如直连路由或静态路由）时，BGP 才会通告 [`output.network`](/docs/cli-reference/routing/bgp/connection#output.network) 地址列表中的前缀。覆盖该前缀的更短前缀路由并不足够。如需在任何情况下都通告某个前缀，可为它添加一条 blackhole 路由，或在 [`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection) 中将 [`output.network-blackhole`](/docs/cli-reference/routing/bgp/connection#output.network-blackhole) 设置为 `yes`：此时路由器会为列表中的每个前缀添加一条 blackhole 路由。

## 如何隐藏自己的 AS？ {#how-to-hide-my-own-as}

Set [`output.default-prepend`](/docs/cli-reference/routing/bgp/connection#output.default-prepend) to 0
on the connection, or set `bgp-path-prepend 0` in the output
[routing filter](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering). The router then sends the routes without its own AS
number in AS_PATH.

## Remote peer prepends its AS several times. How to override the prepend?

Set `bgp-path-peer-prepend 1` in the BGP input [routing filter](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering). The
peer's AS number is then in the path only once, and best-path selection compares the shorter path.

## BGP does not pick the route with the shortest AS path, or other attributes are ignored

Best-path selection compares only the routes of one [BGP instance](/docs/cli-reference/routing/bgp/instance).
Routes for the same prefix from two instances are compared by distance, and with equal distances both are
installed as ECMP routes. See
[Multiple instances](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp#multiple-instances).

## BGP routes received from one peer are not advertised to another peer

The usual causes:

- An output [routing filter](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering) rejects the routes.
- The two peers belong to different [BGP instances](/docs/cli-reference/routing/bgp/instance). Set
  `output.redistribute=bgp` on the connection to send the routes of the other instance.
- Both peers are iBGP peers. A router does not advertise routes from one iBGP peer to another. Use a route
  reflector (`local.role=ibgp-rr`), see [Peering sessions](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions).
- The routes carry the Only to Customer (OTC) attribute and the peer is a provider or a lateral peer, see
  [Route leak prevention](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention).

## Why does SNMP monitoring degrade performance with a full BGP feed?

With a full feed, the routing table holds hundreds of thousands of routes. Some monitoring tools collect the routing
table by walking the `ipCidrRouteTable` MIB subtree (`1.3.6.1.2.1.4.24.4`). Walking this table makes the SNMP agent
read and encode every route, which uses CPU and memory and can degrade routing performance on a busy router.

When a tool does not need routing-table data, deny the OID for the community that the tool uses. For the default
`public` community:

```ros
/snmp/community/set [find name=public] denied-oids=1.3.6.1.2.1.4.24.4
```

A walk of the routing table then returns nothing for the denied subtree, and the rest of the MIB answers as before,
so the rest of the monitoring continues to work. The setting is per
[community](/docs/cli-reference/snmp/community#denied-oids). Set it on every community that can be used to
poll the routing table.
