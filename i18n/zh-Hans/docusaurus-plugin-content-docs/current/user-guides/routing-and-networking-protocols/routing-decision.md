---
sidebar_key: "user-guides/routing-and-networking-protocols/routing-decision"
sidebar_position: 1
title: "Routing Decision"
description: 'Routing decision in MikroTik RouterOS involves selecting paths for packet transmission using FIB and RIB tables, managing connected networks, default routes, and hardware offloading for efficient packet forwarding.'
tags:
  - 'routing'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/routing-decision
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

路由是在网络中为将数据包从一台主机移动到另一台主机而选择路径的过程。路径选择也称为路由决策，它依赖于路由信息表。该表包含路由条目，每个条目指定一个目的地以及用于到达该目的地的下一跳。当数据包从一个网段传递到另一个网段时，就发生一次*跳*。

![Host A sends a packet to host B through Router1 and Router2: hop 1 from Router1 to Router2, hop 2 from Router2 to host B](/img/dc73cdd40b388a8d.jpg)

通常，路由信息分为两部分，RouterOS 也不例外：

- **FIB** – 转发信息库（Forwarding Information Base），用于做出数据包转发决策。它包含转发所需的路由信息子集。
- **RIB** – 路由信息库（Routing Information Base），包含从直连网络、静态路由、BGP、RIP 和 OSPF 等路由来源学习到的所有前缀。

![Connected, static, OSPF, RIP and BGP routes go into the RIB, and the RIB fills the FIB](/img/5320679317d7ded4.png#gh-light-mode-only)
![Connected, static, OSPF, RIP and BGP routes go into the RIB, and the RIB fills the FIB](/img/12b5c0b90aa64070.png#gh-dark-mode-only)

## 路由信息库 {#routing-information-base}

RIB 包含完整的路由信息，包括静态路由、已连接网络，以及从动态协议和 MPLS 标签绑定协议（如 OSPF、BGP 和 LDP）学习到的路由。
RIB 的作用不仅是存储路由：它还会过滤路由信息以计算每个目标前缀的最佳路由、构建并更新 FIB，并在各路由协议之间分发路由。

默认情况下，所有路由都组织在单个 **main** 路由表中。

### 已连接网络 {#connected-networks}

直连路由表示主机可直接访问的网络（直接连接到二层广播域）。对于每个在 `/ip/address` 或 `/ipv6/address` 下配置了至少一个已启用接口的 IP 网络，RouterOS 都会自动创建一条直连路由。RIB 会跟踪直连路由的状态，但不会修改这些路由。每条直连路由都有一个对应的 IP 地址项，满足以下条件：

- 直连路由 `dst-address` 的 **address** 部分等于 IP address 条目的网络。
- 直连路由 `dst-address` 的 **netmask** 部分等于 IP address 条目地址的 netmask 部分。
- 直连路由的 **gateway** 等于 IP address 条目的 [`actual-interface`](/docs/cli-reference/ip/address#actual-interface)（与接口相同，但 bridge 接口端口除外），表示可到达该特定 Layer3 网络中直连主机的接口。

直连网络示例：

```ros
[admin@MikroTik] > /ip/route/print where connect
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY  ROUTING-TABLE  DISTANCE
DAc 172.16.1.0/24    ether2   main                  0
DAc 172.16.2.0/24    ether3   main                  0
DAc 198.51.100.0/24  ether1   main                  0
DAc 192.168.1.0/24   ether4   main                  0
```

### 默认路由 {#default-route}

当表中没有其他路由与目标匹配时，使用默认路由。在 RouterOS 中，默认路由的 `dst-address` 对于 IPv4 为 **0.0.0.0/0**，对于 IPv6 为 **::/0**。如果路由表中包含活动的默认路由，则该表中的查找始终成功。

典型家用路由器的路由表只包含直连网络和一条默认路由，该路由将所有其他流量发送到互联网提供商的网关。使用 `/ip/route/add dst-address=0.0.0.0/0 gateway=172.16.1.1` 添加静态默认路由。在以下示例中，ether1 上的 DHCP client 添加了默认路由：

```ros
[admin@MikroTik] > /ip/route/print where dst-address=0.0.0.0/0
Flags: D - DYNAMIC; A - ACTIVE; d - DHCP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS  GATEWAY       ROUTING-TABLE  DISTANCE
DAd 0.0.0.0/0    198.51.100.1  main                  1
```

### 硬件卸载路由 {#hardware-offloaded-route}

支持[三层硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading)（L3HW，也称为 IP 交换或硬件路由）的设备可以将数据包转发卸载到交换芯片。启用 L3HW 后，符合条件的路由会显示 **H** 标志：

```text
[admin@MikroTik] > /ip/route print where static
Flags: A - ACTIVE; s - STATIC, y - COPY; H - HW-OFFLOADED
Columns: DST-ADDRESS, GATEWAY, DISTANCE
#     DST-ADDRESS       GATEWAY         D
0 AsH 0.0.0.0/0         172.16.2.1      1
1 AsH 10.0.0.0/8        10.155.121.254  1
2 AsH 192.168.3.0/24    172.16.2.1      1
```

默认情况下，所有路由都是硬件卸载的候选对象。可以通过在单条 IPv4 或 IPv6 静态路由上启用或禁用 [`suppress-hw-offload`](/docs/cli-reference/ip/route#suppress-hw-offload) 选项来微调卸载行为。
例如，如果大部分流量都发往某个服务器网络，则只为该目标启用卸载：

```ros
/ip/route/set [find where static && dst-address!="192.168.3.0/24"] \
    suppress-hw-offload=yes
```

现在只有通往 **192.168.3.0/24** 的路由带有 H-flag，这表明它是唯一有资格被选中进行硬件卸载的路由：

```text
[admin@MikroTik] > /ip/route print where static
Flags: A - ACTIVE; s - STATIC, y - COPY; H - HW-OFFLOADED
Columns: DST-ADDRESS, GATEWAY, DISTANCE
#     DST-ADDRESS       GATEWAY         D
0 As  0.0.0.0/0         172.16.2.1      1
1 As  10.0.0.0/8        10.155.121.254  1
2 AsH 192.168.3.0/24    172.16.2.1      1
```

:::warning
H-flag 并不表示该路由实际上已进行硬件卸载，而仅表示该路由可被选中进行硬件卸载。
:::

### 多路径（ECMP）路由 {#multipath-ecmp-routes}

某些配置（例如负载均衡）需要多条通往同一目的地的路径。

```mermaid
flowchart TB
  R[Router] -- ECMP --> GW1["Gateway 1<br/>172.16.1.1"]
  R -- ECMP --> GW2["Gateway 2<br/>172.16.2.1"]
```

ECMP（等价多路径）路由具有多个网关（下一跳）值。所有可达的下一跳都会复制到 FIB，用于数据包转发。

可以手动创建这些路由，也可以由 OSPF、BGP 或 RIP 等协议动态学习。RouterOS 将到同一目的地且优先级相同的路由分组为一条 ECMP 路由，并用 **+** 标志标记它们。例如，两条目的地址和距离相同的静态路由：

```ros
/ip/route
add dst-address=192.168.2.0/24 gateway=172.16.1.1
add dst-address=192.168.2.0/24 gateway=172.16.2.1
```

```ros
[admin@MikroTik] > /ip/route/print where dst-address=192.168.2.0/24
Flags: A - ACTIVE; s - STATIC; + - ECMP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#     DST-ADDRESS     GATEWAY     ROUTING-TABLE  DISTANCE
0 As+ 192.168.2.0/24  172.16.1.1  main                  1
1 As+ 192.168.2.0/24  172.16.2.1  main                  1
```

默认情况下，ECMP 使用 **Layer3** 哈希策略，该策略会对源 IP 地址和目标 IP 地址（IPv4）或源/目标 IP、流标签和 IP 协议（IPv6）进行哈希。  
可以使用 [`/ip/settings`](/docs/user-guides/routing-and-networking-protocols/docs/cli-reference/ip/settings) 中的 `ipv4-multipath-hash-policy` 和 `/ipv6/settings` 中的 `multipath-hash-policy`，将哈希策略更改为 **Layer4** 或 **inner Layer3** 哈希。  
支持的哈希方法包括：

|          | IPv4                  | IPv6                                      |
|:--|:--|:--|
| L3       | srcIPv4, dstIPv4      | srcIPv6, dstIPv6, flow label, IP proto    |
| L4       | srcIPv4, dstIPv4, srcPort, dstPort, IP proto | srcIPv6, dstIPv6, srcPort, dstPort, IP Proto |
| L3-Inner | <ul><li>srcIPv4, dstIPv4 (if inner IPv4)</li><li>srcIPv6, dstIPv6, flow label, IP proto (if inner IPv6)</li><li>Same as L3 if inner is not present.</li></ul> | <ul><li>srcIPv4, dstIPv4 (if inner IPv4)</li><li>srcIPv6, dstIPv6, flow label, IP proto (if inner IPv6)</li><li>Same as L3 if inner is not present.</li></ul> |

当 ECMP 由 [L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading) 卸载时，交换芯片使用自身的哈希掩码，其中包含用于 TCP/UDP 的 L4 端口；对于硬件转发的 ECMP，配置的哈希策略会被忽略。[FastPath](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path) 对 IPv4 和 IPv6 流量应用 **Layer4** 策略，因此到同一目的地的流可以使用不同的下一跳。FastPath 不读取内层报头，因此 **inner Layer3** 策略不会为 FastPath 缓存的流量提供按流分发。

### 路由选择 {#route-selection}

同一目标地址的多条路由可由不同协议或静态配置学习到，但转发时只使用一条最优路由。RIB 运行路由选择算法，为每个目标地址从候选路由中选出最优路由。

只有满足以下条件的路由才参与路由选择：

- 路由未禁用。
- 如果路由类型为 *unicast*，则必须至少有一个可达的下一跳。位于直连网络且具有活动直连路由的网关是可达的。
- 路由不应为 *synthetic*。

distance 最小的候选路由成为活动路由。具有相同最小 distance 的候选路由会合并为一条 ECMP 路由，即使它们来自不同协议。

在以下示例中，一条静态路由和一条 OSPF 路由指向同一目的地。OSPF 以默认 distance 110 安装其路由，静态路由的 distance 为 1，因此静态路由处于活动状态：

```ros
[admin@MikroTik] > /ip/route/print where dst-address=203.0.113.1/32
Flags: D - DYNAMIC; A - ACTIVE; s - STATIC, o - OSPF
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#     DST-ADDRESS     GATEWAY            ROUTING-TABLE  DISTANCE
  D o 203.0.113.1/32  172.16.1.1%ether2  main                110
0  As 203.0.113.1/32  172.16.1.1         main                  1
```

在静态路由上配置 `distance=110` 时，两条路由的 distance 相同，并合并为一条 ECMP 路由：

```ros
/ip/route/set [find dst-address=203.0.113.1/32 && static] distance=110
```

```ros
[admin@MikroTik] > /ip/route/print where dst-address=203.0.113.1/32
Flags: D - DYNAMIC; A - ACTIVE; s - STATIC, o - OSPF; + - ECMP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#      DST-ADDRESS     GATEWAY            ROUTING-TABLE  DISTANCE
  DAo+ 203.0.113.1/32  172.16.1.1%ether2  main                110
0  As+ 203.0.113.1/32  172.16.1.1         main                110
```

### 下一跳查找 {#nexthop-lookup}

下一跳查找是路由选择过程的一部分。其主要目的是找到可直接到达的网关地址（下一跳）。只有在选定有效的下一跳之后，路由器才知道使用哪个接口进行数据包转发。

如果路由的网关地址与本路由器相隔数跳（例如 iBGP 或多跳 eBGP），下一跳查找会变得更复杂。此类路由在下一跳选择算法确定直接可达/直连网关的地址（由 `immediate-gw` 参数显示）后，才会安装到 FIB 中。

有必要限制可用于查找直连下一跳的路由集合。例如，RIP 或 OSPF 路由的下一跳值应当可直接到达，并且只应使用 connected 路由进行查找。这一点通过 scope 和 target-scope 属性实现。

`scope` 大于最大接受值的路由不用于下一跳查找。每条路由通过 `target-scope` 属性为其下一跳指定最大可接受的 scope 值。该属性的默认值仅允许通过直连路由进行下一跳查找，但 iBGP 和多跳 eBGP 路由除外，它们具有更大的默认值（30），也可通过 IGP 和静态路由查找下一跳。

<Columns>
<Column>

| Scope | Route type      | Target scope |
|:--|:--      |:--|
| 0     |                 |              |
| 10    | Connected       | 5            |
| 20    | IGP (OSPF, RIP) | 10           |
| 30    | Static          | 10           |
| 40    | eBGP            | 10           |
| 40    | iBGP, multihop eBGP | 30       |

</Column>
<Column>
Matrix shows which route type (line) can resolve gateways of route types (columns) based on default scope and target-scope values.

|             | IGP | Static | eBGP | iBGP, multihop eBGP |
|:--|:--|:--|:--|:--|
| **Connected** |  +  |   +    |  +   |  +   |
| **IGP**       |     |        |      |  +   |
| **Static**    |     |        |      |  +   |
| **eBGP**      |     |        |      |      |
| **iBGP**      |     |        |      |      |

</Column>
</Columns>

多跳 eBGP 会话无需为此做任何更改：使用 [`multihop=yes`](/docs/cli-reference/routing/bgp/connection#multihop) 时，其路由的 target scope 为 30，并通过 IGP 和静态路由解析，请参阅[下一跳选择](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/nexthop-selection)。要更改默认行为，请使用路由过滤器调整 `scope` 和 `target-scope` 值。例如，可按此方式通过 iBGP 路由解析 eBGP 路由。

路由按 scope 顺序处理，对 scope 较大的路由所做的更新不会影响 scope 较小的路由的下一跳查找状态。

RIB 为每个地址保留多个 nexthop 对象，每个 scope 和网关检查的组合各对应一个对象。

更改路由的 `target-scope` 或网关检查 ***不会影响其他路由***，因为这些属性附加在 nexthop 对象上，而不是路由上。

RouterOS 会自动修正无效的 scope 值：如果路由的 scope 不大于其 `target-scope`，RouterOS 会将 `/routing/nexthop` 中该路由 nexthop 的 scope 设置为 `target-scope + 1`。

可以在 [`/routing/nexthop`](/docs/cli-reference/routing/nexthop) 菜单中查看实际的 `scope` 和 `target-scope` 值。

可以使用路由的 [`check-gateway`](/docs/cli-reference/ip/route#check-gateway) 参数扩展网关检查。路由器随后通过 ARP 请求（`arp`）、ICMP echo 请求（`ping`）或 BFD 会话（`bfd`）检查网关。[`/routing/settings`](/docs/cli-reference/routing/settings) 中的 `check-gateway-ping-interval`、`check-gateway-ping-timeout` 和 `check-gateway-ping-count` 设置分别指定路由器检查的频率（默认 10 秒）、等待回复的时长（1 秒）以及可容忍的未回复次数（默认 2 次）。在默认设置下，网关会在下一次未收到回复时变为不可达，即在三次未收到回复后。收到回复会重置计数，并使网关重新变为可达。

:::warning
将 `gateway` 设置为非点对点接口时，无法用于转发目的地址相距多跳的数据包。
:::

无法在此类网关上使用 `check-gateway` 参数，因为目标 IP 未知。

### 路由存储 {#route-storage}

在常见情况下，路由信息的存储方式旨在尽量减少内存占用。这些优化可能带来并不直观的最坏情况，并会影响性能。

所有路由和网关都按前缀/地址保存在单一层次结构中。

```text
    Dst [4]/0 1/0+4                             18  <-- number of prefixes
         ^  ^ ^ ^ ^
         |  | | | |
         |  | | | \- bytes taken by Route distinguisher or Interface Id
         |  | | \--- vrf/routing table
         |  | \----- AFI
         |  \------- netmask length of prefix
         \---------- bytes taken by prefix value

         [subject to change without notice]
    
```

每个 'Dst' 条目对应一个唯一的 'dst-address'（对于路由）或网关地址。每个 'Dst' 条目需要一个或多个 'T2Node' 对象。

所有具有相同 'dst-address' 的路由都保存在 Dst 中，并按路由优先级排序成一个列表。  
:::info
**最坏情况**：存在大量具有相同 'dst-address' 的路由时，速度会非常慢，即使这些路由处于非活动状态。对数万个元素的有序列表进行更新会降低性能。
:::
只有当路由属性发生变化时，路由顺序才会改变。如果路由变为活动或非活动状态，顺序不会改变。

每条 Route 都有三份路由属性副本：

- **private** -- 从对等体接收到的内容，尚未经过 in-filters 处理。
- **updated** -- 应用 in-filters 后的结果。
- **current** -- 路由当前使用的属性。

定期（在需要时），会根据 ***private*** 属性计算 ***update*** 属性。当收到路由更新或 in-filter 被更新时，会执行此操作。

重新计算路由表时，***current*** 属性会被设置为 ***updated*** 属性中的值。

```mermaid
---
config:
  layout: elk
---
graph LR
    subgraph **RIB**
        direction LR
        P[**Private**] --> F{"in-filter"}
        F --> U[**Update**]
        U --> calc{ Calculation }
        calc --> C[**Current**]
    end

    A@{ shape: f-circ } -->|prefix in| P
    C -->|BGP peer /<br /> protocol output| O@{ shape: f-circ }
```

这意味着，通常如果没有会更改路由属性的 in-filter，则 ***private***、***updated*** 和 ***current*** 的值相同。

路由属性分为以下几组：

- L1 Data - all flags, list of extra properties, as-path;
- L2 Data – nexthops, RIP or OSPF metrics, BGP metrics, route tags, originators, and similar attributes.
- L3 Data – distance, scope, kernel type, and MPLS information.
- extra properties - communities, originator, aggregator-id, cluster-list, unknown

Having, for example, many different combinations of `distance` and `scope` route attributes will use more memory!

Matching communities or as-path using regexp will cache the result, to speed up filtering. Each as-path or community value has a cache for all regexp, which is filled on-demand with match results.  
:::info
**WORST CASE**: changing attributes in `in-filter` will make the route program use more memory! Because ***private*** and ***updated*** attributes will be different! Having a lot of different regexps will make matching slow and use a lot of memory! Because each value will have a cache with thousands of entries!
:::

The [`/routing/stats/memory`](/docs/cli-reference/routing/stats/memory) menu shows the memory that the routing protocols use.

## Forwarding Information Base

FIB (Forwarding Information Base) contains a copy of the information that is necessary for the packet forwarding:

- vrf tables
- active routes
- policy routing rules
- other routing decision rules

Each route has a **dst-address** property, that specifies all destination addresses this route can be used for. If several routes apply to a particular IP address, the most specific one (with the largest netmask) is used. In cases where the routing table contains several routes with the same **dst-address** and netmask, all equally best routes are combined into one ECMP route, installed into FIB and marked as ''active''

Only one best route can be used for packet forwarding.  
Finding the most specific route that matches a given address is called **routing table lookup**.

When forwarding decision uses additional information, such as the source address of the packet, it is called **policy routing**. Policy routing is implemented as a list of policy routing rules, that select different routing tables based on the destination address, source address, source interface, and routing mark (which can be changed by firewall mangle rules) of the packet.

### Routing table lookup

FIB uses the following information from the packet to determine its destination:

- source address
- destination address
- source interface
- routing mark

Possible routing decisions are:

- receive packet locally
- discard the packet (either silently or by sending an ICMP message to the sender of the packet)
- send the packet to a specific IP address on a specific interface

Routing decision actions are determined by the `policy-rules` parameter in [`/routing/settings`](/docs/cli-reference/routing/settings).
By default:

```ros
[admin@MikroTik] > /routing/settings/print
               single-process: no
  check-gateway-ping-interval: 10s
   check-gateway-ping-timeout: 1s
     check-gateway-ping-count: 2
                 policy-rules: mangle
                               vrf-lookup
                               vrf-unreach
                               local
                               user
                               main
```

- Look up the destination in the routing table marked by mangle rule.
- If interface belongs to a VRF or packet was steered to a VRF, then try to lookup in the VRF table.
- If VRF lookup fails reject the packet.
- Check that the packet has to be locally delivered (the destination address is the address of the router).
- Process the user-defined [routing rules](/docs/user-guides/routing-and-networking-protocols/docs/cli-reference/routing/rule) (the "user" chain).
- Look up the destination in the `main` routing table.

Depending on the complexity of required tasks, you can change the order of default rules or fine tune the setup by adding your custom rules.

For example, to resolve the destination 1.2.3.4 only in `other_table` while you also use mangle, add the routing rule and move `mangle` after `user`. The new order applies to all traffic that mangle marks, not only to 1.2.3.4:

```ros
/routing/table/add name=other_table fib
/routing/settings/set policy-rules=vrf-lookup,vrf-unreach,local,user,mangle,main
/routing/rule/add dst-address=1.2.3.4 action=lookup-only-in-table \
    table=other_table
```

If a rule has action:

- `drop` or `unreachable`, then it is returned as a result of the routing decision process.
- `lookup` then the destination address of the packet is looked up in the routing table that is specified in the rule. If the lookup fails (no route matches the destination address of the packet), then FIB proceeds to the next rule.
- `lookup-only-in-table` is similar to `lookup`, except that the lookup ends there: if no route in the table matches the packet, the destination is unreachable.

Otherwise:

- If the type of the route is blackhole, then return this action as the routing decision result.
- If this is a connected route or route with an interface as the gateway value, then return this interface and the destination address of the packet as the routing decision result.
- If this route has an IP address as the value of the gateway, then return this address and associated interface as the routing decision result.
- If this route has multiple values of nexthop, then pick one of them with the configured hash policy.

An interface as the gateway of a static route is suitable only in two cases:

- on point-to-point type interfaces;
- on interfaces where the destination address is directly connected.

If the routing decision returns an interface and the destination address of the packet as the result on a broadcast network, the router will try to resolve the packet's destination address over the interface by sending ARP probes. If none of the hosts in the same broadcast domain has the IP address, forwarding will fail, so such gateways cannot be used to route packets whose destination is multiple hops away.
