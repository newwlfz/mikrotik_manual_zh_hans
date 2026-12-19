---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/ospf/faq"
sidebar_position: 5
title: "故障排除"
description: "查明 OSPF 邻居为何无法达到 Full 状态或路由缺失：邻居状态、OSPF 日志消息、防火墙、参数不匹配、MTU、Router ID 和身份验证。"
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/ospf/faq
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "故障排除"
---

## 检查邻居状态 {#check-the-neighbor-state}

先从两台路由器上的邻居列表开始：

```ros
/routing/ospf/neighbor/print
```

正常工作的邻接关系处于 `Full` 状态。

| 看到的情况 | 常见原因 |
| :-- | :-- |
| 邻居没有对应条目 | Hello 数据包未到达或被丢弃：防火墙、区域 ID、Hello 或 Dead 间隔、网络掩码、区域类型或认证不一致。请查看日志。 |
| `TwoWay` | 对于在广播或 NBMA 网络上均为 `dr-other` 的两台路由器，该状态正常。它们通过 DR 和 BDR 交换路由，因此请检查两者与 DR 和 BDR 是否均为 `Full`。 |
| `Init` | 本路由器能收到邻居的 Hello 数据包，但邻居收不到本路由器的 Hello 数据包。请检查防火墙和反方向的链路。 |
| `ExStart` | 两台路由器能看到彼此，但数据库交换未开始：MTU 不匹配或 Router ID 重复。 |
| `Full`，但缺少路由 | 该前缀不在 OSPF 中（没有接口模板匹配该接口或网络），区域类型对其进行了过滤（stub、NSSA），区域范围或路由过滤器将其抑制，链路两端的网络类型不同（例如 `broadcast` 和 `ptp`），或者该区域未连接到骨干区域（需要一个[虚拟链路](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links)）。 |

## 查看 OSPF 日志 {#read-the-ospf-log}

OSPF 将状态变化写入 `route,ospf,info` 主题，将丢弃的数据包写入 `route,ospf,warning` 主题。警告消息中会指明原因，因此请先查看警告：

```ros
/log/print where topics~"ospf"
```

| 日志消息 | 原因 |
| :-- | :-- |
| `dropping Hello from <address> - hello interval mismatch` | [`hello-interval`](/docs/cli-reference/routing/ospf/interface-template#hello-interval) 不一致。 |
| `dropping Hello from <address> - dead interval mismatch` | [`dead-interval`](/docs/cli-reference/routing/ospf/interface-template#dead-interval) 不一致。 |
| `dropping Hello from <address> - network mask mismatch` | 广播或 NBMA 链路上的地址具有不同的前缀长度。 |
| `dropping Hello from <address> - external capability mismatch` | 区域类型不同，例如一台路由器上为 stub 区域，另一台上为标准区域。在该区域的所有路由器上将区域 [`type`](/docs/cli-reference/routing/ospf/area#type) 设置为相同的值。 |
| `dropping DD from <address> - mtu size too large` | 接口 MTU 不同。邻居会保持在 `ExStart` 状态。 |
| `authentication failed from <address> message has no authentication` | 仅在一台路由器上配置了认证。 |
| `authentication failed from <address> wrong SA ID` | [`auth-id`](/docs/cli-reference/routing/ospf/interface-template#auth-id) 不一致。 |

区域 ID 不匹配不会产生警告。邻居会从列表中消失，日志中仅显示邻居超时。请比较两台路由器上的 [`area-id`](/docs/cli-reference/routing/ospf/area#area-id)。

## 在防火墙中允许 OSPF {#allow-ospf-in-the-firewall}

OSPF 使用 IP 协议 89。Hello 数据包发往组播地址 224.0.0.5，该地址永远不会匹配
`connection-state=established` 规则。使用默认配置的路由器会丢弃 `LAN` 接口列表之外接口上的
所有流量，因此位于 WAN 端口或其他非 LAN 接口上的 OSPF 无法建立邻居。
在丢弃规则之前，在 OSPF 接口（此处为 ether2）上接受 OSPF：

```ros
/ip/firewall/filter
add chain=input protocol=ospf in-interface=ether2 action=accept \
    comment="accept OSPF" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

对于 OSPFv3，将同一规则添加到 IPv6 防火墙：

```ros
/ipv6/firewall/filter
add chain=input protocol=ospf in-interface=ether2 action=accept \
    comment="accept OSPF" \
    place-before=[find comment="defconf: drop everything else not coming from LAN"]
```

关于 BFD 和其他路由协议，请参阅 [允许路由协议](/docs/firewall-and-quality-of-service/firewall/filter#allow-routing-protocols)。

## 使用唯一的 Router ID {#use-a-unique-router-id}

OSPF 域中的每台路由器都需要有各自的 Router ID。Router ID 相同的两个邻居会一直停留在 `ExStart` 状态。请显式设置 [`router-id`](/docs/cli-reference/routing/ospf/instance#router-id)，例如将其设为环回地址，而不要依赖 RouterOS 自动选择的地址。

## 会丢失组播的链路 {#links-that-lose-multicast}

OSPF 在广播网络和点对点网络上通过组播 Hello 报文发现邻居。如果二层设备阻止或修改组播，或者无线链路无法可靠地传输组播，就会导致邻居状态反复震荡或始终无法出现。在此类链路上，请使用 `nbma` 网络类型，并在两端配置静态邻居，使 OSPF 仅发送单播数据包：

```ros
/routing/ospf/interface-template
set [find interfaces=ether4 and area=area1] type=nbma
/routing/ospf/static-neighbor
add area=area1 address=10.0.12.2%ether4
```

两台路由器都需要 `nbma` 类型和一个指向另一台路由器的静态邻居。详情请参阅 [NBMA 子网上的发现](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship#discovery-on-nbma-subnets)。
