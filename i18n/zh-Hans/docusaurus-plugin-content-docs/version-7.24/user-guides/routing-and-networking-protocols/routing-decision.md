---
title: "Routing Decision"
description: 'Routing decision in MikroTik RouterOS involves selecting paths for packet transmission using FIB and RIB tables, managing connected networks, default routes, and hardware offloading for efficient packet forwarding.'
tags:
  - 'routing'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/routing-decision
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T00:45:15.804Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

路由是在网络中为将数据包从一台主机移动到另一台主机而选择路径的过程。路径选择也称为路由决策，它依赖于路由信息表。该表包含路由条目，每个条目指定一个目的地以及用于到达该目的地的下一跳。当数据包从一个网段传递到另一个网段时，就发生一次*跳*。

![](/img/dc73cdd40b388a8d.jpg)

通常，路由信息分为两部分，RouterOS 也不例外：

* **FIB**：用于进行数据包转发决策的转发信息库。它包含转发所需路由信息的一个子集。
* **RIB**：路由信息库，包含从直连网络、静态路由、BGP、RIP 和 OSPF 等路由来源学习到的所有前缀。

![](/img/5320679317d7ded4.png#gh-light-mode-only)![](/img/12b5c0b90aa64070.png#gh-dark-mode-only)

## 路由信息库 {#routing-information-base}

RIB 包含完整的路由信息，包括静态路由、直连网络，以及从动态协议和 MPLS 标签绑定协议（如 OSPF、BGP 和 LDP）学习到的路由。  
RIB 不仅仅存储路由：它会对路由信息进行过滤，为每个目标前缀计算最佳路由，构建并更新 FIB，并在各路由协议之间分发路由。

默认情况下，所有路由都组织在单个 **main** 路由表中。

### 直连网络 {#connected-networks}

直连路由表示主机可直接访问的网络（直接连接到二层广播域）。对于每个在 `/ip/address` 或 `/ipv6/address` 下配置了至少一个已启用接口的 IP 网络，RouterOS 都会自动创建一条直连路由。RIB 会跟踪直连路由的状态，但不会修改这些路由。每条直连路由都有一个对应的 IP 地址项，满足以下条件：

* 直连路由的 `dst-address` 中的 **address** 部分等于 IP 地址条目的网络。
* 直连路由的 `dst-address` 中的 **netmask** 部分等于 IP 地址条目的地址中的 netmask 部分。
* 直连路由的 **gateway** 等于 IP 地址条目的 [`actual-interface`](/docs/cli-reference/ip/address#actual-interface)（与接口相同，但网桥接口端口除外），表示可访问特定三层网络中直连主机的接口。

直连网络示例：

```text
[admin@TempTest] /ip/route> print where connect 
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY  ROUTING-TABLE  DISTANCE
DAc 10.155.125.0/24  ether1   main                  0
DAc 192.168.1.0/24   vlan2    main                  0
```

### 默认路由 {#default-route}

当表中没有其他路由与目标匹配时，使用默认路由。在 RouterOS 中，默认路由的 `dst-address` 对于 IPv4 为 **0.0.0.0/0**，对于 IPv6 为 **::/0**。如果路由表中包含活动的默认路由，则该表中的查找始终成功。

通常，家用路由器的路由表只包含直连网络和一条默认路由，用于将所有出站流量转发到 ISP 的网关：

```text
[admin@TempTest] /ip/route> add gateway=10.155.125.1  
[admin@TempTest] /ip/route> print where dst-address=/0  
Flags: A - ACTIVE; s - STATIC
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#    DST-ADDRESS  GATEWAY       ROUTING-TABLE  DISTANCE
4 As 0.0.0.0/0    10.155.125.1  main                  1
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
/ip route set [find where static && dst-address!="192.168.3.0/24"] suppress-hw-offload=yes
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

![](/img/3ba4d5b0852934b4.png)

ECMP（Equal Cost Multi-Path，等价多路径）路由具有多个网关（下一跳）值。所有可达的下一跳都会复制到 [**FIB**](#forwarding-information-base) 中，用于数据包转发。

可以手动创建这些路由，也可以由 OSPF、BGP 或 RIP 等协议动态学习。指向同一目的地的多条等价优选路由会带有 **+** 标志，并由 RouterOS 自动分组（见下方示例）。

```text
[admin@TempTest] /ip/route> print 
Flags: D - DYNAMIC; I - INACTIVE, A - ACTIVE; C - CONNECT, S - STATIC, m - MODEM; + - ECMP
Columns: DST-ADDRESS, GATEWAY, DISTANCE
#       DST-ADDRESS      GATEWAY       D
0   AS+ 192.168.2.0/24   10.155.125.1  1
1   AS+ 192.168.2.0/24   172.16.1.2    1
```

默认情况下，ECMP 使用 **Layer3** 哈希策略，该策略对源 IP 地址和目的 IP 地址（IPv4）或源/目的 IP、流标签和 IP 协议（IPv6）进行哈希。  
可以在 `/ip/settings` 和 `/ipv6/settings` 中将哈希策略更改为 **Layer4** 或 **inner Layer3** 哈希。  
支持的哈希方法包括：

|          | IPv4                  | IPv6                                      |
|:--|:--|:--|
| L3       | srcIPv4, dstIPv4      | srcIPv6, dstIPv6, flow label, IP proto    |
| L4       | srcIPv4, dstIPv4, srcPort, dstPort, IP proto | srcIPv6, dstIPv6, srcPort, dstPort, IP Proto |
| L3-Inner | <ul><li>srcIPv4, dstIPv4（内部为 IPv4 时）</li><li>srcIPv6, dstIPv6, flow label, IP proto（内部为 IPv6 时）</li><li>如果不存在内部头部，则与 L3 相同。</li></ul> | <ul><li>srcIPv4, dstIPv4（内部为 IPv4 时）</li><li>srcIPv6, dstIPv6, flow label, IP proto（内部为 IPv6 时）</li><li>如果不存在内部头部，则与 L3 相同。</li></ul> |

当 ECMP 通过 [L3 hardware offloading](/docs/bridging-and-switching/l3-hardware-offloading) 卸载到硬件时，交换芯片使用自身的哈希掩码，其中包含用于 TCP/UDP 的 L4 端口；对于由硬件转发的 ECMP，配置的哈希策略会被忽略。[FastPath](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path) 按目标地址缓存路由，因此 **Layer4** 和 **inner Layer3** 策略不会为 FastPath 缓存的流量提供按流分发。

### 路由选择 {#route-selection}

同一目标地址的多条路由可由不同协议或静态配置学习到，但转发时只使用一条最优路由。RIB 运行路由选择算法，为每个目标地址从候选路由中选出最优路由。

只有满足以下条件的路由才参与路由选择：

* 路由未被禁用。
* 如果路由类型为 *unicast*，则必须至少有一个可达的下一跳。（如果网关来自已连接的网络，且存在活动的已连接路由，则该网关被视为可达。）
* 路由不应为 *synthetic*。

距离最低的候选路由将成为活动路由。如果多个候选路由的距离相同，则任意选择一条作为活动路由。

例如，

```text
[admin@RB5009_108] /ip/route> print where dst-address=203.0.113.1
Flags: D - DYNAMIC; A - ACTIVE; s - STATIC, o - OSPF
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#     DST-ADDRESS     GATEWAY                  ROUTING-TABLE  DISTANCE
  D o 203.0.113.1/32  111.13.0.2%sfp-sfpplus1  main                110
2  As 203.0.113.1/32  111.13.0.2               main                  1
```

在此示例中，静态路由和 OSPF 路由指向同一目的地。与静态路由（距离为 1）相比，OSPF 以更高的默认距离（110）安装其路由。距离更低的路由被选为最佳路由。

### 下一跳查找 {#nexthop-lookup}

下一跳查找是路由选择过程的一部分。其主要目的是找到可直接到达的网关地址（下一跳）。只有在选定有效的下一跳之后，路由器才知道使用哪个接口进行数据包转发。

如果路由的网关地址与本路由器相隔数跳（例如 iBGP、multihop eBGP），下一跳查找会变得更复杂。此类路由会在下一跳选择算法确定可直接到达的/直连网关地址（由 `immediate-gw` 参数显示）之后安装到 FIB 中。

有必要限制可用于查找直连下一跳的路由集合。例如，RIP 或 OSPF 路由的下一跳值应当可直接到达，并且只应使用 connected 路由进行查找。这一点通过 scope 和 target-scope 属性实现。

`scope` 大于最大可接受值的路由不用于下一跳查找。每条路由都在 `target-scope` 属性中为其下一跳指定最大可接受的 scope 值。该属性的默认值仅允许通过直连路由查找下一跳，但 iBGP 路由除外：其默认值更大，还可通过 IGP 和静态路由查找下一跳。
<Columns>
<Column>
<center>
| Scope | Route type      | Target scope |
|:--|:--      |:--|
| 0     |                 |              |
| 10    | Connected       | 5            |
| 20    | IGP (OSPF, RIP) | 10           |
| 30    | Static          | 10           |
| 40    | eBGP            | 10           |
| 40    | iBGP            | 30           |
</center>
</Column>
<Column>
矩阵显示在默认的 scope 和 target-scope 值下，各路由类型（行）能够解析哪些路由类型（列）的网关。
<center>
|             | IGP | Static | eBGP | iBGP |
|:--|:--|:--|:--|:--|
| **Connected** |  +  |   +    |  +   |  +   |
| **IGP**       |     |        |      |  +   |
| **Static**    |     |        |      |  +   |
| **eBGP**      |     |        |      |      |
| **iBGP**      |     |        |      |      |
</center>
</Column>
</Columns>

可以通过调整 `target-scope` 值来改变默认行为。例如，在多跳 eBGP 场景中，最好通过 IGP 协议路由或静态路由来解析这些路由的下一跳。为此，可以设置输入路由过滤器，将 `target-scope` 改为大于 IGP 或静态路由 `scope` 的值。甚至可以通过调整 `scope` 和 `target-scope` 值，让 eBGP 路由经由 iBGP 路由解析。

作用域调整的灵活性甚至允许搭建奇特的配置，例如通过 eBGP 解析 OSPF。

路由按 scope 顺序处理，对 scope 较大的路由所做的更新不会影响 scope 较小的路由的下一跳查找状态。

RIB 为每个地址保留多个 nexthop 对象，每个 scope 和网关检查的组合各对应一个对象。

更改路由的 `target-scope` 或网关检查 ***不会影响其他路由***，因为这些属性附加在 nexthop 对象上，而不是路由上。

无效的 scope 值会自动修正：

* 如果 nexthop scope 设置为 255，RouterOS 会在内部将此错误修正，将其 scope 设置为 254。
* 如果路由的 scope 不大于网关查找可接受的最大 scope，RouterOS 会通过将 nexthop scope 设置为 `target-scope + 1` 来修正此错误

可在 `/routing/nexthop` 菜单中查看实际的 `scope` 和 `target-scope` 值。

通过设置 `check-gateway` 参数可以扩展网关检查。路由器通过 ARP 探测、ICMP 消息或活动 BFD 会话验证网关可达性。默认情况下，它每 10 秒发送一次 ICMP 回显请求（*ping*）或 ARP 请求（*arp*）。如果网关在 1 秒内未响应，请求将超时；两次超时后，网关会被标记为不可达。收到回复后，网关会重新变为可达，并重置超时计数器。可在 `/routing/settings` 菜单中调整这些间隔。

```
[admin@CCR2004_2XS_111] /routing/settings> print 
               single-process: no 
  check-gateway-ping-interval: 10s
   check-gateway-ping-timeout: 1s 
     check-gateway-ping-count: 2  
```

:::danger
`gateway` 设置为非点对点接口时，不能用于转发目标位于多跳之外的数据包。
:::

无法在此类网关上使用 `check-gateway` 参数，因为目标 IP 未知。

### 路由存储 {#route-storage}

在常见情况下，路由信息的存储方式旨在尽量减少内存占用。这些优化可能带来并不直观的最坏情况，并会影响性能。

所有路由和网关都按前缀/地址保存在单一层次结构中。

```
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

* **private**：从对端收到的内容，在通过 in-filters 之前。
* **updated**：应用 in-filters 后的结果。
* **current**：路由当前使用的属性。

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

* L1 Data - 所有标志、额外属性列表、as-path；
* L2 Data – nexthops、RIP 或 OSPF 度量、BGP 度量、路由标记、originator 等类似属性。
* L3 Data – distance、scope、kernel 类型和 MPLS 信息。
* 额外属性 - communities、originator、aggregator-id、cluster-list、unknown

例如，`distance` 和 `scope` 路由属性有大量不同组合时会占用更多内存！

使用 regexp 匹配 communities 或 as-path 时会缓存结果，以加快过滤速度。每个 as-path 或 community 值都有一个针对所有 regexp 的缓存，该缓存按需填充匹配结果。  
:::info
**最坏情况**：在 `in-filter` 中更改属性会使路由程序占用更多内存！因为 ***private*** 和 ***updated*** 属性会有所不同！大量不同的正则表达式会使匹配变慢并占用大量内存！因为每个值都会有一个包含数千条目的缓存！
:::

在 `/routing/stats/memory` 菜单中可查看路由协议已用内存的详细信息。

## 转发信息库 {#forwarding-information-base}

FIB（Forwarding Information Base，转发信息库）包含数据包转发所必需的信息副本：

* VRF 表
* 活动路由
* 策略路由规则
* 其他路由决策规则

每条路由都有一个 **dst-address** 属性，用于指定该路由可适用的所有目的地址。如果有多条路由适用于某个特定 IP 地址，则使用最具体的一条（网络掩码最长）。如果路由表中包含多条具有相同 **dst-address** 和网络掩码的路由，则将所有同等最优的路由合并为一条 [ECMP](#multipath-ecmp-routes) 路由，安装到 FIB 中并标记为 ''active''

数据包转发只能使用一条最优路由。  
查找与给定地址匹配的最具体路由称为**路由表查找**。

当转发决策使用额外信息（例如数据包的源地址）时，称为**策略路由**。策略路由通过一组策略路由规则实现，这些规则根据数据包的目的地址、源地址、源接口和路由标记（可由防火墙 Mangle 规则修改）选择不同的路由表。

### Routing table lookup

FIB uses the following information from the packet to determine its destination:

* source address
* destination address
* source interface
* routing mark

Possible routing decisions are:

* receive packet locally
* discard the packet (either silently or by sending an ICMP message to the sender of the packet)
* send the packet to a specific IP address on a specific interface

Routing decision actions are determined by policy rules defined in [/routing/settings](/docs/cli-reference/routing/settings) via the `policy-rules` parameter.  
By default:

```ros
[admin@CCR2004_2S+_107] /routing/settings> print 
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

* Look up the destination in the routing table marked by mangle rule.
* If interface belongs to a VRF or packet was steered to a VRF, then try to lookup in the VRF table.
* If VRF lookup fails reject the packet.
* Check that the packet has to be locally delivered (the destination address is the address of the router).
* process user defined [routing rules](/docs/cli-reference/routing/rule) (from "user" chain)
* Look up the destination in the `main` routing table.

Depending on the complexity of required tasks, you can change the order of default rules or fine tune the setup by adding your custom rules.

For example, if destination 1.2.3.4 must be resolved only in the `other_table` and additionaly you intend to use mangle, then add your routing rule and move mangle action below your custom rule:

```ros
[admin@r1] /routing/settings> set policy-rules=vrf-lookup,vrf-unreach,local,user,mangle,main
[admin@r1] /routing/rule> add dst-address=1.2.3.4 action=lookup-only-in-table table=other_table
[admin@r1] /routing/rule> print 
Flags: X - disabled, I - inactive; * - default 
 0    dst-address=1.2.3.4 action=lookup-only-in-table table=other_table 
 ```

If a rule has action:

* `drop` or `unreachable`, then it is returned as a result of the routing decision process.
* `lookup` then the destination address of the packet is looked up in the routing table that is specified in the rule. If the lookup fails (no route matches the destination address of the packet), then FIB proceeds to the next rule.
* `lookup-only-in-table` is similar to `lookup` except that lookup fails if none of the routes in the table matches the packet.

Otherwise:

* If the type of the route is blackhole, then return this action as the routing decision result.
* If this is a connected route or route with an interface as the gateway value, then return this interface and the destination address of the packet as the routing decision result.
* If this route has an IP address as the value of the gateway, then return this address and associated interface as the routing decision result.
* If this route has multiple values of nexthop, then pick one of them in a round-robin fashion based on configured [hash policy](#multipath-ecmp-routes).

Keep in mind that setting an interface as a gateway for static routes in general is not a good idea. Interface gateways are useful only in two scenarios:

* on point-to-point type interfaces;
* on interfaces where the destination address is directly connected.

If the routing decision returns an interface and the destination address of the packet as the result on a broadcast network, the router will try to resolve the packet's destination address over the interface by sending ARP probes. If none of the hosts in the same broadcast domain has the IP address, forwarding will fail, so such gateways cannot be used to route packets whose destination is multiple hops away.
