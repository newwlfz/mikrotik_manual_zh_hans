---
title: "常见问题"
description: "常见问题。"
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/unicast/bgp/faq
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "常见问题"
---

## 为什么 eBGP 无法连接到环回地址？ {#why-ebgp-does-not-connect-to-loopback-address}

eBGP 默认只能连接一跳。环回地址还要多一跳，因为它通过直连网络路由。对于 multihop 会话，请设置 [`multihop`](../../../../cli-reference/routing/bgp/connection.md#multihop)`=yes`。

## BGP 网络同步具体是什么意思？ {#what-does-bgp-network-synchronization-exactly-mean}

除非路由表中存在匹配的活动 IGP 或直连路由（前缀完全匹配），否则 BGP 不会通告该网络。同步的主要原因是避免路由环路。如果 IGP 不可靠，或者必须始终通告网络，则为每个要通告的网络前缀添加静态 blackhole 路由，或者在 [`/routing/bgp/connection`](../../../../cli-reference/routing/bgp/connection.md#output.network) 配置中设置 [`output.network-blackhole=yes`](../../../../cli-reference/routing/bgp/connection.md)，为每个 BGP 网络自动添加活动的 blackhole 路由。

## 如何隐藏自己的 AS？ {#how-to-hide-my-own-as}

如果 [`output.default-prepend`](../../../../cli-reference/routing/bgp/connection.md#output.default-prepend) 在 [`/routing/bgp/connection`](../../../../cli-reference/routing/bgp/connection.md) 配置中设置为 0，或者 `bgp-path-prepend` 在输出[路由过滤器](../../../../cli-reference/routing/filter/rule.md)中设置为 0，则对端自身的 AS 会从 **AS_PATH** 中移除。

## 远端对端多次前置其 AS。如何覆盖该前置操作？ {#remote-peer-prepends-its-as-several-times-how-to-override-the-prepend}

在 BGP 输入[路由过滤器](../../../../cli-reference/routing/filter/rule.md)中设置 `bgp-path-peer-prepend 1`，即可移除远端对端的前置操作。

## BGP 不选择 AS 路径最短的路由，或忽略其他度量值 {#bgp-does-not-pick-route-with-shortest-as-path-or-other-metrics-are-ignored}

BGP 最佳路径选择仅对从同一个 [BGP 实例](../../../../cli-reference/routing/bgp/instance.md) 接收的路由生效。

## BGP 从一个对等体收到的路由不会通告给另一个对等体 {#bgp-routes-received-from-one-peer-are-not-advertised-to-another-peer}

最常见的错误配置：

- 输出[过滤器](../../../../cli-reference/routing/filter/rule.md)正在阻止重分发。
- 两个对等体未运行在同一个 [BGP 实例](../../../../cli-reference/routing/bgp/instance.md)上。
