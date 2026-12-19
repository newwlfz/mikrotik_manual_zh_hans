---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bgp/faq"
sidebar_position: 5
title: "常见问题"
description: "RouterOS 中常见 BGP 问题的解答：eBGP 到环回地址、网络同步、隐藏或移除路径中的 AS 号、跨实例的最佳路径选择、未通告的路由，以及使用完整表进行 SNMP 轮询。"
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bgp/faq
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "常见问题"
---

## 为什么 eBGP 无法连接到环回地址？ {#why-does-ebgp-not-connect-to-a-loopback-address}

未启用 [`multihop`](/docs/cli-reference/routing/bgp/connection#multihop) 的 eBGP 会话只能连接到直连网络上的对等体。对等体的环回地址不在直连网络上，因此会话无法启动。如果同时未设置 `local.address`，连接会显示注释 `cannot listen to incoming connections, missing 'local-address'`。在两台路由器上都设置 `multihop=yes`，并将 `local.address` 设置为各自的环回地址。

## BGP 网络同步是什么意思？ {#what-does-bgp-network-synchronization-mean}

只有当路由表中存在前缀完全相同的活动路由（例如直连路由或静态路由）时，BGP 才会通告 [`output.network`](/docs/cli-reference/routing/bgp/connection#output.network) 地址列表中的前缀。覆盖该前缀的更短前缀路由并不足够。如需在任何情况下都通告某个前缀，可为它添加一条 blackhole 路由，或在 [`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection) 中将 [`output.network-blackhole`](/docs/cli-reference/routing/bgp/connection#output.network-blackhole) 设置为 `yes`：此时路由器会为列表中的每个前缀添加一条 blackhole 路由。

## 如何隐藏自己的 AS？ {#how-to-hide-my-own-as}

在连接上将 [`output.default-prepend`](/docs/cli-reference/routing/bgp/connection#output.default-prepend) 设置为 0，或在输出[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)中设置 `bgp-path-prepend 0`。随后路由器发送这些路由时，AS_PATH 中不包含自身的 AS 号。

## 远端对端多次前置其 AS。如何覆盖该前置操作？ {#remote-peer-prepends-its-as-several-times-how-to-override-the-prepend}

在 BGP 输入 [路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering) 中设置 `bgp-path-peer-prepend 1`。这样对端 AS 号在路径中只出现一次，最佳路径选择会比较出更短的路径。

## BGP 未选择 AS 路径最短的路由，或其他属性被忽略 {#bgp-does-not-pick-the-route-with-the-shortest-as-path-or-other-attributes-are-ignored}

最佳路径选择仅比较同一个 [BGP 实例](/docs/cli-reference/routing/bgp/instance) 的路由。来自两个实例的同一前缀路由按距离进行比较，距离相等时两者都作为 ECMP 路由安装。详情请参阅[多实例](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp#multiple-instances)。

## BGP 从一个对等体收到的路由不会通告给另一个对等体 {#bgp-routes-received-from-one-peer-are-not-advertised-to-another-peer}

常见原因：

- 输出[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)拒绝这些路由。
- 两个对等体属于不同的 [BGP 实例](/docs/cli-reference/routing/bgp/instance)。在连接上设置
  `output.redistribute=bgp`，以发送另一个实例的路由。
- 两个对等体均为 iBGP 对等体。路由器不会将一个 iBGP 对等体的路由通告给另一个。使用路由反射器（`local.role=ibgp-rr`），详情请参阅[对等会话](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions)。
- 路由带有 Only to Customer（OTC）属性，而对等体是提供商或横向对等体，详情请参阅[路由泄漏防护](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention)。

## 为什么 SNMP 监控在全量 BGP 路由下会降低性能？ {#why-does-snmp-monitoring-degrade-performance-with-a-full-bgp-feed}

使用全量路由时，路由表中包含数十万条路由。某些监控工具通过遍历 `ipCidrRouteTable` MIB 子树（`1.3.6.1.2.1.4.24.4`）来收集路由表。遍历该表会使 SNMP 代理读取并编码每条路由，从而占用 CPU 和内存，并可能在繁忙的路由器上降低路由性能。

当工具不需要路由表数据时，拒绝该工具所用社区的 OID。对于默认的 `public` 社区：

```ros
/snmp/community/set [find name=public] denied-oids=1.3.6.1.2.1.4.24.4
```

对路由表执行遍历时，被拒绝的子树将不返回任何内容，而 MIB 的其余部分仍像以前一样响应，因此其余监控可继续正常工作。该设置按[社区](/docs/cli-reference/snmp/community#denied-oids)分别生效。请在可用于轮询路由表的每个社区上设置该项。
