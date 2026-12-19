---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bgp/nexthop-selection"
sidebar_position: 3
title: "下一跳选择"
description: "RouterOS BGP 如何处理下一跳：检查接收到的路由上的哪些内容、如何解析这些路由，以及如何通过 nexthop-choice、路由反射和路由过滤器选择发送给每个对等体的下一跳。"
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bgp/nexthop-selection
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "下一跳选择"
---

BGP 路由的 NEXT_HOP 属性是接收路由器将流量转发到的地址。本页介绍 RouterOS 如何读取接收路由的下一跳，以及它如何选择所发送的下一跳。

## 接收的路由 {#received-routes}

RouterOS 不会因为接收路由的下一跳不可达而拒绝该路由。它会存储该路由，并由路由表决定该下一跳是否可用。下一跳无法解析的路由会保留在表中，带有 `U`（不可达）标记且不被使用。下一跳的检查取决于你创建的[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)。

输入时会发生什么：

- 路由器从 NEXT_HOP 属性读取下一跳。
- 对于多协议 NLRI（IPv6、VPN 和其他地址族），检查下一跳的长度是否有效：
  - 如果长度无效，路由器发送 UPDATE 错误 NOTIFICATION 并停止处理该报文。
  - 否则存储下一跳。
  - 如果该更新还携带链路本地下一跳，路由器确定连接的接口
    并将链路本地地址与该接口一起存储。
- 输入路由过滤器可以更改下一跳（`set gw`、`set gw-ll`）。
- 路由进入路由表，在其中确定下一跳的可达性。

下一跳通过其他路由进行解析，如
[下一跳查找](/docs/user-guides/routing-and-networking-protocols/routing-decision#nexthop-lookup) 中所述。来自单跳 eBGP 对等体的路由目标范围为 10：
其下一跳必须位于直连网络上。来自 iBGP 对等体的路由，以及
[`multihop`](/docs/cli-reference/routing/bgp/connection#multihop) 设置为 `yes` 的 eBGP 对等体的路由，目标范围为 30，因此
其下一跳也可以通过 IGP 和静态路由解析。

## 通告的路由 {#advertised-routes}

路由器发送的下一跳取决于会话类型和
[`nexthop-choice`](/docs/cli-reference/routing/bgp/connection#nexthop-choice)。通常的结果如下：

| 会话 | 发送的下一跳 |
| :-- | :-- |
| eBGP，未设置 `nexthop-choice` | 该会话的路由器本地地址。 |
| eBGP，`nexthop-choice=propagate` | 路由的下一跳，或输出过滤器通过 `set gw` 设置的值。 |
| iBGP，由路由器发起路由（`output.network`） | 该会话的路由器本地地址。 |
| iBGP 路由反射器，反射的路由 | 路由的下一跳，保持不变。 |
| iBGP 或路由反射器，`nexthop-choice=force-self` | 该会话的路由器本地地址。 |
| IPv4 地址之间的会话上的 IPv6 路由 | 本地 IPv4 地址，表示为 IPv4 映射的 IPv6 地址，例如 `::ffff:10.0.12.2`。 |
| 未编号会话上的 IPv4 路由 | 路由器的 IPv6 链路本地地址。 |

路由器按以下顺序判断：

- 如果 [`nexthop-choice`](/docs/cli-reference/routing/bgp/connection#nexthop-choice) 不是 `force-self`，或者路由的地址族不是 IPv4 或 IPv6：
  - 如果对端是路由反射器，或 `nexthop-choice` 为 `propagate`，或对端不是 eBGP：
    - 检查下一跳的地址族，并尝试设置出站链路本地下一跳。
    - 检查下一跳的地址族，并尝试设置出站下一跳。
  - 如果出站下一跳仍未设置且对端不是多跳：
    - 遍历可用的直连下一跳，并尝试设置出站下一跳和链路本地下一跳。
  - 如果出站下一跳等于对端的 [`router-id`](/docs/cli-reference/routing/bgp/instance#router-id)，将其取消设置。
  - 如果出站下一跳等于对端地址，将其取消设置。
  - 如果对端地址所在的接口不是链路本地下一跳所在的接口，将出站链路本地下一跳取消设置。
  - 如果出站链路本地下一跳等于对端地址，将其取消设置。
- 如果出站下一跳仍未设置，检查地址族并使用该会话的本地地址。
- 如果出站下一跳仍未设置且路由的地址族为 IPv6 或 L2VPN：
  - 如果该会话的本地地址为 IPv4，将其作为 IPv4 映射的 IPv6 地址使用。

由输出路由过滤器（`set gw`）设置的下一跳会在 `nexthop-choice=propagate` 的会话上发送。在未设置该选项的 eBGP 会话上，无论过滤器设置了什么，路由器都发送其本地地址。当过滤器设置的是对端自身地址时，路由器改为发送其本地地址。
