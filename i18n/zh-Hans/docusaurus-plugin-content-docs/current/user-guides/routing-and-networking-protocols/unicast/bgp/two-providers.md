---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bgp/two-providers"
sidebar_position: 6
title: "使用 BGP 连接两个提供商"
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bgp/two-providers
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "使用 BGP 连接两个提供商"
---

拥有自有 AS 号和自有 IP 前缀的网络可以连接到两个互联网提供商，并在其中一个故障时仍可通过相同地址保持可达。本页将提供商 A 设置为主链路，提供商 B 设置为备份。

如果提供商提供它们的地址，你无需使用 BGP：参见 [故障转移](/docs/high-availability-solutions/load-balancing/failover-wan-backup)。

在示例中，网络的 AS 为 64500，前缀为 192.0.2.0/24：

```mermaid
graph LR
    lan["Network192.0.2.0/24"] --- r["RouterAS 64500"]
    r ---|"ether110.0.12.0/30"| a["Provider AAS 64501, 10.0.12.1"]
    r ---|"ether210.0.14.0/30"| b["Provider BAS 64502, 10.0.14.1"]
    a --- net["Internet203.0.113.0/24"]
    b --- net
```

## 为什么需要过滤器 {#why-the-filters-are-necessary}

BGP 路由器会将一个 eBGP 对等体的路由通告给另一个。在有两个提供商且未配置过滤器的情况下，路由器会告诉提供商 B 它可以到达提供商 A 的网络。在未配置过滤器的测试中，提供商 B 随后会将发往提供商 A 的流量经由客户的路由器转发。

本页的输出过滤器可防止这种情况：它们仅允许发出你自己的前缀。角色 `ebgp-customer` 是第二层保护，仅当提供商也使用角色时才生效，参见 [Route Leak Prevention](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention)。即使提供商不使用角色，会话也会建立，因此在所有情况下都要保留输出过滤器。

## 配置路由器 {#configure-the-router}

开始前，要求两家提供商都接受来自你的 AS 号的前缀。许多提供商会在路由注册表或 [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) 中检查它，而一个不接受该前缀的备用链路，只会在你需要时才失效。

默认配置下，`ether2` 是 LAN 网桥的一个端口。将其移出并添加到 `WAN` 列表，以便防火墙也保护此链路：

```ros
/interface/bridge/port/remove [find interface=ether2]
/interface/list/member/add list=WAN interface=ether2
```

然后添加地址、过滤器和 BGP 连接：

```ros
/ip/address
add address=10.0.12.2/30 interface=ether1
add address=10.0.14.2/30 interface=ether2
/ip/firewall/address-list
add list=bgp-networks address=192.0.2.0/24
/routing/filter/rule
add chain=isp-in rule="if (dst in 192.0.2.0/24) { reject }"
add chain=isp-in rule="if (dst-len > 24) { reject }"
add chain=isp-a-in rule="jump isp-in"
add chain=isp-a-in rule="set bgp-local-pref 200; accept"
add chain=isp-b-in rule="jump isp-in"
add chain=isp-b-in rule="set bgp-local-pref 100; accept"
add chain=isp-a-out rule="if (dst == 192.0.2.0/24) { accept }"
add chain=isp-b-out \
    rule="if (dst == 192.0.2.0/24) { set bgp-path-prepend 3; accept }"
/routing/bgp/instance
add name=bgp1 as=64500 router-id=192.0.2.1
/routing/bgp/connection
add name=isp-a instance=bgp1 remote.address=10.0.12.1 remote.as=64501 \
    local.role=ebgp-customer input.filter=isp-a-in \
    output.filter-chain=isp-a-out output.network=bgp-networks \
    output.network-blackhole=yes
add name=isp-b instance=bgp1 remote.address=10.0.14.1 remote.as=64502 \
    local.role=ebgp-customer input.filter=isp-b-in \
    output.filter-chain=isp-b-out output.network=bgp-networks \
    output.network-blackhole=yes
```

- `isp-in` 链包含两个提供商的规则。它拒绝你自己的前缀（该前缀不得来自外部）以及长于 /24 的前缀。
- `bgp-local-pref` 决定出站流量使用哪条链路。值更高的路由胜出，因此当两个提供商都发送路由时，路由器使用提供商 A。
- `bgp-path-prepend 3` 使提供商 B 对入站流量的吸引力降低：提供商 B 收到的路径中包含你的 AS 号三次。其他网络看到更长的路径并优先选择提供商 A。这只是一个提示，每个网络自行决定。
- 输出链仅接受 192.0.2.0/24。没有规则接受的路由将被拒绝。
- `output.network-blackhole=yes` 为该前缀添加黑洞路由，以便 BGP 可以通告它。你网络中更具体的路由仍然使用。

### 调整默认防火墙 {#adapt-the-default-firewall}

默认配置会将所有发往互联网的流量的源地址替换掉，并丢弃来自互联网的新连接。对于公网前缀，将该前缀排除在源 NAT 之外，并接受必须可访问的服务。本例中，192.0.2.10 是一台 Web 服务器：

```ros
/ip/firewall/nat
add chain=srcnat action=accept src-address=192.0.2.0/24 \
    out-interface-list=WAN \
    place-before=[find comment="defconf: masquerade"]
/ip/firewall/filter
add chain=forward action=accept in-interface-list=WAN \
    dst-address=192.0.2.10 protocol=tcp dst-port=80 \
    place-before=[find comment~"drop all from WAN"]
```

还需接受来自提供商的 TCP 179 端口，参见 [允许路由协议](/docs/firewall-and-quality-of-service/firewall/filter#allow-routing-protocols)。

## 检查配置 {#check-the-configuration}

两个会话都必须带有标志 `E`（已建立）：

```ros
/routing/bgp/session/print
```

如果会话缺失或没有标志，请参阅 [检查和排查会话](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions#check-and-troubleshoot-sessions)。

然后检查你通告的内容。列表中只能包含你的前缀，每个提供商一行：

```ros
[admin@MikroTik] > /routing/bgp/advertisements/print
Columns: DST, PEER, AFI, NEXTHOP
DST           PEER     AFI  NEXTHOP  
192.0.2.0/24  isp-a-1  ip   10.0.12.2
192.0.2.0/24  isp-b-1  ip   10.0.14.2
```

两个提供商都发送路由，且提供商 A 的路由处于活动状态（标志 `A`）：

```ros
[admin@MikroTik] > /routing/route/print where bgp
Flags: A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, ROUTING-TABLE, DISTANCE, SCOPE, 
         TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS      GATEWAY    AFI  ROUT  DISTANCE  SCOPE  TA  IMMEDIATE-GW    
Ab 198.51.100.0/24  10.0.12.1  ip   main        20     40  10  10.0.12.1%ether1
 b 198.51.100.0/24  10.0.14.1  ip   main        20     40  10  10.0.14.1%ether2
Ab 203.0.113.0/24   10.0.12.1  ip   main        20     40  10  10.0.12.1%ether1
 b 203.0.113.0/24   10.0.14.1  ip   main        20     40  10  10.0.14.1%ether2
```

## 链路故障时 {#when-a-link-fails}

当 `ether1` 断开时，路由器移除提供商 A 的路由并使用提供商 B：

```ros
[admin@MikroTik] > /ip/route/print where bgp
Flags: D - DYNAMIC; A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY    ROUTING-TABLE  DISTANCE
DAb 198.51.100.0/24  10.0.14.1  main                 20
DAb 203.0.113.0/24   10.0.14.1  main                 20
```

入站流量依赖于提供商 A。如果其端口保持 up 状态，例如路由器之间存在交换机，提供商 A 会保留路由，直到会话的保持时间结束。默认值为 3 分钟，在此期间来自互联网的流量会丢失。

更短的保持时间会使此过程更快。对等体使用两者中较小的值。此更改会重启会话，因此先更改备份链路：

```ros
/routing/bgp/connection/set isp-b hold-time=30s
```

等待 `isp-b` 的会话再次具有标志 `E` 且其 uptime 超过一分钟，然后更改主链路：

```ros
/routing/bgp/connection/set isp-a hold-time=30s
```

在使用该值的测试中，网络在约 20 秒后可通过提供商 B 再次可达。BFD 能更快检测到故障。请先与提供商协商一致，因为启用 `use-bfd=yes` 时，BGP 会话仅在 BFD 正常工作时才启动，参见 [Use BFD with BGP](/docs/user-guides/routing-and-networking-protocols/unicast/bfd#use-bfd-with-bgp)。

在真正需要前测试故障转移：在空闲时段禁用 `ether1`，并从外部检查你的地址是否响应。

## 阅读更多 {#read-more}

- [Peering sessions](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions)
- [Route selection and filtering](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)
- [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki)
