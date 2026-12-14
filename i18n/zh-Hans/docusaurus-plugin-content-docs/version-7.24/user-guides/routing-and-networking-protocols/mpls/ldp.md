---
title: "LDP"
description: 'This page introduces MikroTik RouterOS''s Label Distribution Protocol (LDP) for establishing IPv4/IPv6 Label Switched Paths (LSPs), detailing prerequisites like loopback IP addresses and IP connectivity, along with an example setup for four routers.'
tags:
  - 'mpls'
  - 'ldp'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/mpls/ldp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T23:46:09.377Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MikroTik RouterOS 针对 IPv4 和 IPv6 地址族实现 Label Distribution Protocol（RFC 3036、RFC 5036 和 RFC 7552）。LDP 是一种协议，负责执行一系列过程并交换消息；标签交换路由器（LSR）将网络层路由信息直接映射到数据链路层交换路径，从而通过这些过程在网络中建立标签交换路径（LSP）。

## MPLS 前提条件 {#prerequisites-for-mpls}

### “环回”IP 地址 {#loopback-ip-address}

尽管这不是严格要求，但建议为参与 MPLS 网络的路由器配置“环回”IP 地址（不绑定到任何实际网络接口），供 LDP 用于建立会话。

这有两个目的：

- 由于任意两台路由器之间只有一个 LDP 会话，无论它们之间有多少条链路相连，环回 IP 地址都能确保该 LDP 会话不受接口状态或地址变化的影响。
- 使用环回地址作为 LDP 传输地址，可确保在数据包上附加多个标签时（如 VPLS 的情况）正确执行倒数第二跳弹出行为。

在 RouterOS 中，可以通过创建一个没有任何端口的虚拟网桥接口，并将地址添加到该接口上，来配置“环回”IP 地址。例如：

```ros
/interface/bridge/add name=lo
/ip/address/add address=10.255.255.1/32 interface=lo
```

### IP 连通性 {#ip-connectivity}

LDP 为活动路由分发标签，因此基本要求是正确配置 IP 路由。LDP 默认会为活动的 IGP 路由（即直连路由、静态路由以及由路由协议学习到的路由，BGP 除外）分发标签。

有关如何正确设置 IGP 的说明，请参阅相应的文档章节：

- [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf)
- [静态路由](/docs/user-guides/routing-and-networking-protocols/routing-decision)
- 等

LDP 支持 ECMP 路由。

在继续配置 LDP 之前，应能从网络中的任意位置访问任意环回地址。可通过从一个环回地址向另一个环回地址运行 ping 工具来验证连通性。

## 示例配置 {#example-setup}

假设已有四台配置好的路由器，且 IP 连通性正常。

```mermaid
graph LR
    R1["<b>R1</b><br/>(lo:111.111.111.1)"]
    R2["<b>R2</b><br/>(lo:111.111.111.2)"]
    R3["<b>R3</b><br/>(lo:111.111.111.3)"]
    R4["<b>R4</b><br/>(lo:111.111.111.4)"]

    R1 ---|"111.11.0.0/24"| R2
    R2 ---|"111.12.0.0/24"| R3
    R3 ---|"111.13.0.0/24"| R4
```

### IP 可达性 {#ip-reachability}

这里不深入讨论路由设置，以下是 IP 和 OSPF 配置的快速导出：

```ros
#R1
/interface/bridge
add name=loopback
/ip/address
add address=111.11.0.1/24 interface=ether2
add address=111.111.111.1 interface=loopback

/routing/ospf/instance
add name=default_ip4 router-id=111.111.111.1
/routing/ospf/area
add instance=default_ip4 name=backbone_ip4
/routing/ospf/interface-template
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.111.111.1 
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.11.0.0/24 

#R2
/interface/bridge
add name=loopback
/ip/address
add address=111.11.0.2/24 interface=ether2
add address=111.12.0.1/24 interface=ether3
add address=111.111.111.2 interface=loopback

/routing/ospf/instance
add name=default_ip4 router-id=111.111.111.2
/routing/ospf/area
add instance=default_ip4 name=backbone_ip4
/routing/ospf/interface-template
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.111.111.2
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.11.0.0/24
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.12.0.0/24

#R3
/interface/bridge
add name=loopback

/ip/address
add address=111.12.0.2/24 interface=ether2
add address=111.13.0.1/24 interface=ether3
add address=111.111.111.3 interface=loopback

/routing/ospf/instance
add name=default_ip4 router-id=111.111.111.3
/routing/ospf/area
add instance=default_ip4 name=backbone_ip4
/routing/ospf/interface-template
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.111.111.3
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.12.0.0/24
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.13.0.0/24

#R4
/interface/bridge
add name=loopback
/ip/address
add address=111.13.0.2/24 interface=ether2
add address=111.111.111.4 interface=loopback

/routing/ospf/instance
add name=default_ip4 router-id=111.111.111.4
/routing/ospf/area
add instance=default_ip4 name=backbone_ip4
/routing/ospf/interface-template
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.111.111.4
add area=backbone_ip4 dead-interval=10s hello-interval=1s networks=111.13.0.0/24

```

验证 IP 连通性和路由是否正常工作

```text
[admin@R4] /ip/address> /tool/traceroute 111.111.111.1 src-address=111.111.111.4
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV
#  ADDRESS        LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV
1  111.13.0.1     0%       4  0.6ms  0.6  0.6   0.6    0      
2  111.12.0.1     0%       4  0.5ms  0.6  0.5   0.6    0.1    
3  111.111.111.1  0%       4  0.6ms  0.6  0.6   0.6    0      

```

### LDP 设置 {#ldp-setup}

为了开始分发标签，在连接其他 LDP 路由器的接口上启用 LDP，而在连接客户网络的接口上不启用 LDP。

在 R1 上，显示如下：

```ros
/mpls/ldp
add afi=ip lsr-id=111.111.111.1 transport-addresses=111.111.111.1
/mpls/ldp/interface
add interface=ether2    

```

:::info
请注意，传输地址会被设置为 111.111.111.1。这会使路由器使用该地址发起 LDP 会话连接，并将该地址作为传输地址通告给 LDP 邻居。
:::

其他路由器的配置方式类似。

R2:

```ros
/mpls/ldp
add afi=ip lsr-id=111.111.111.2 transport-addresses=111.111.111.2
/mpls/ldp/interface
add interface=ether2   
add interface=ether3   

```

On R3:

```ros
/mpls/ldp
add afi=ip lsr-id=111.111.111.3 transport-addresses=111.111.111.3
/mpls/ldp/interface
add interface=ether2   
add interface=ether3   

```

On R4:

```ros
/mpls/ldp
add afi=ip lsr-id=111.111.111.4 transport-addresses=111.111.111.4
/mpls/ldp/interface
add interface=ether2   

```

在 LDP 会话建立后，R2 应有两个 LDP 邻居：

```text
[admin@R2] /mpls/ldp/neighbor> print 
Flags: D, I - INACTIVE; O, T - THROTTLED; p - PASSIVE
Columns: TRANSPORT, LOCAL-TRANSPORT, PEER, ADDRESSES
#     TRANSPORT      LOCAL-TRANSPORT  PEER             ADDRESSES    
0 DO  111.111.111.1  111.111.111.2    111.111.111.1:0  111.11.0.1   
                                                       111.111.111.1
1 DOp 111.111.111.3  111.111.111.2    111.111.111.3:0  111.12.0.2   
                                                       111.13.0.1   
                                                       111.111.111.3
```

本地映射表显示哪个标签分配给了哪条路由，以及路由器已将标签分发给了哪些对等体。

```text
[admin@R2] /mpls/ldp/local-mapping> print 
Flags: I - INACTIVE; D - DYNAMIC; E - EGRESS; G - GATEWAY; L - LOCAL
Columns: VRF, DST-ADDRESS, LABEL, PEERS
#       VRF   DST-ADDRESS      LABEL      PEERS          
0  D G  main  10.0.0.0/8       16         111.111.111.1:0
                                          111.111.111.3:0
1 IDE L main  10.155.130.0/25  impl-null  111.111.111.1:0
                                          111.111.111.3:0
2 IDE L main  111.11.0.0/24    impl-null  111.111.111.1:0
                                          111.111.111.3:0
3 IDE L main  111.12.0.0/24    impl-null  111.111.111.1:0
                                          111.111.111.3:0
4 IDE L main  111.111.111.2    impl-null  111.111.111.1:0
                                          111.111.111.3:0
5  D G  main  111.111.111.1    17         111.111.111.1:0
                                          111.111.111.3:0
6  D G  main  111.111.111.3    18         111.111.111.1:0
                                          111.111.111.3:0
7  D G  main  111.111.111.4    19         111.111.111.1:0
                                          111.111.111.3:0
8  D G  main  111.13.0.0/24    20         111.111.111.1:0
                                          111.111.111.3:0

```

另一方面，远程映射表显示相邻 LDP 路由器为路由分配并通告给本路由器的标签：

```text
[admin@R2] /mpls/ldp/remote-mapping> print 
Flags: I - INACTIVE; D - DYNAMIC
Columns: VRF, DST-ADDRESS, NEXTHOP, LABEL, PEER
 #    VRF   DST-ADDRESS      NEXTHOP     LABEL      PEER           
 0 ID main  10.0.0.0/8                   16         111.111.111.1:0
 1 ID main  10.155.130.0/25              impl-null  111.111.111.1:0
 2 ID main  111.11.0.0/24                impl-null  111.111.111.1:0
 3 ID main  111.12.0.0/24                17         111.111.111.1:0
 4  D main  111.111.111.1    111.11.0.1  impl-null  111.111.111.1:0
 5 ID main  111.111.111.2                19         111.111.111.1:0
 6 ID main  111.111.111.3                20         111.111.111.1:0
 7 ID main  111.111.111.4                21         111.111.111.1:0
 8 ID main  111.13.0.0/24                18         111.111.111.1:0
 9 ID main  0.0.0.0/0                    impl-null  111.111.111.3:0
10 ID main  111.111.111.2                16         111.111.111.3:0
11 ID main  111.111.111.1                18         111.111.111.3:0
12  D main  111.111.111.3    111.12.0.2  impl-null  111.111.111.3:0
13  D main  111.111.111.4    111.12.0.2  19         111.111.111.3:0
14 ID main  10.155.130.0/25              impl-null  111.111.111.3:0
15 ID main  111.11.0.0/24                17         111.111.111.3:0
16 ID main  111.12.0.0/24                impl-null  111.111.111.3:0
17  D main  111.13.0.0/24    111.12.0.2  impl-null  111.111.111.3:0

```

可以看出，该路由器已收到来自两个邻居 R1 和 R3 的所有路由的标签绑定。

远程映射表仅对具有直连下一跳的目的地才有活动映射。例如，仔细查看 111.111.111.4 的映射。路由表表明，网络 111.111.111.4 可通过 111.12.0.2（R3）到达：

```text
[admin@R2] /ip/route> print where dst-address=111.111.111.4
Flags: D - DYNAMIC; A - ACTIVE; o, y - COPY
Columns: DST-ADDRESS, GATEWAY, DISTANCE
    DST-ADDRESS       GATEWAY            DISTANCE
DAo 111.111.111.4/32  111.12.0.2%ether3       110
```

再来看远端映射表，唯一生效的映射是从 R3 收到的、分配了标签 19 的那条。这意味着当 R2 向该网络转发流量时，会压入标签 19。

```text
17  D main  111.111.111.4    111.12.0.2  19         111.111.111.3:0
```

标签交换规则可以在转发表中看到：

```text
[admin@R2] /mpls/forwarding-table> print 
Flags: L, V - VPLS
Columns: LABEL, VRF, PREFIX, NEXTHOPS
#   LABEL  VRF   PREFIX         NEXTHOPS                                            
0 L    16  main  10.0.0.0/8     { nh=10.155.130.1; interface=ether1 }               
1 L    18  main  111.111.111.3  { label=impl-null; nh=111.12.0.2; interface=ether3 }
2 L    19  main  111.111.111.4  { label=19; nh=111.12.0.2; interface=ether3 }       
3 L    20  main  111.13.0.0/24  { label=impl-null; nh=111.12.0.2; interface=ether3 }
4 L    17  main  111.111.111.1  { label=impl-null; nh=111.11.0.1; interface=ether2 }
```

查看第 2 条规则，该规则说明：当 R2 收到带有标签 19 的数据包时，会将标签改为新的标签 19（由 R3 分配）。

从这个例子可以看到，路径上的标签并非必须唯一。

现在来看 R3 的转发表：

```text
[admin@R3] /mpls/forwarding-table> print 
Flags: L, V - VPLS
Columns: LABEL, VRF, PREFIX, NEXTHOPS
#   LA  VRF   PREFIX         NEXTHOPS                                            
0 L 19  main  111.111.111.4  { label=impl-null; nh=111.13.0.2; interface=ether3 }
1 L 17  main  111.11.0.0/24  { label=impl-null; nh=111.12.0.1; interface=ether2 }
2 L 16  main  111.111.111.2  { label=impl-null; nh=111.12.0.1; interface=ether2 }
3 L 18  main  111.111.111.1  { label=17; nh=111.12.0.1; interface=ether2 } 
```

规则编号 0 显示，出标签为“**impl-null**”。原因是 R3 是 111.111.111.4 可达之前的最后一跳，因此无需交换为任何真实标签。已知 R4 是 111.111.111.4 网络的出口点（对于直连网络，路由器就是出口点，因为流量的下一跳不是 MPLS 路由器），因此它为该路由通告“implicit null”标签。这告诉 R3：将发往目标 111.111.111.4/32 的流量以无标签方式转发给 R4，这正是 R3 转发表项所表达的内容。

:::warning
当标签未交换为任何真实标签时，执行的操作称为 **Penultimate hop popping**。它确保在事先已知路由器必须对数据包进行路由时，路由器不必进行不必要的标签查找。
:::

## 在 MPLS 网络中使用 traceroute {#using-traceroute-in-mpls-networks}

RFC4950 introduces extensions to the ICMP protocol for MPLS. The basic idea is that some ICMP messages may carry an MPLS "label stack object" (a list of labels that were on the packet when it caused a particular ICMP message). ICMP messages of interest for MPLS are Time Exceeded and Fragmentation Needed.

An MPLS label carries not only a label value, but also a TTL field. When imposing a label on an IP packet, MPLS TTL is set to the value in the IP header. When the last label is removed from the IP packet, IP TTL is set to the value in MPLS TTL. Therefore, an MPLS switching network can be diagnosed by means of a traceroute tool that supports the MPLS extension.

For example, the traceroute from R1 to R4 looks like this:

```text
[admin@R1] /mpls/ldp/neighbor> /tool/traceroute 111.111.111.4 src-address=111.111.111.1
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV, STATUS
#  ADDRESS        LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV  STATUS         
1  111.11.0.2     0%       2  0.7ms  0.7  0.7   0.7          0  <MPLS:L=19,E=0>
2  111.12.0.2     0%       2  0.4ms  0.4  0.4   0.4          0  <MPLS:L=19,E=0>
3  111.111.111.4  0%       2  0.5ms  0.5  0.5   0.5          0 
```

Traceroute results show MPLS labels on the packet when it produced ICMP Time Exceeded. The above means that when R3 received a packet with MPLS TTL 1, it had label 19 on it. This matches the advertised label by R3 for 111.111.111.4. In the same way, R2 observed label 19 on the packet on the next traceroute iteration - R2 switched label 19 to label 19, as explained above. R4 received a packet without labels - R3 did penultimate hop popping as explained above.

### Drawbacks of using traceroute in MPLS network

#### Label switching ICMP errors

One of the drawbacks of using traceroute in MPLS networks is the way MPLS handles produced ICMP errors. In IP networks, ICMP errors are simply routed back to the source of the packet that caused the error. In an MPLS network, it is possible that a router that produces an error message does not even have a route to the source of the IP packet (for example, in the case of asymmetric label switching paths or some kind of MPLS tunneling, e.g. to transport MPLS VPN traffic).

Due to this, produced ICMP errors are not routed to the source of the packet that caused the error but switched further along the label switching path, assuming that when the label switching path endpoint receives an ICMP error, it will know how to properly route it back to the source.

This causes the situation that traceroute in an MPLS network can not be used the same way as in an IP network - to determine the failure point in the network. If the label switched path is broken anywhere in the middle, no ICMP replies will come back, because they will not make it to the far endpoint of the label switching path.

#### Penultimate hop popping and traceroute source address

A thorough understanding of penultimate hop behavior and routing is necessary to understand and avoid problems that penultimate hop popping causes for traceroute.

In the example setup, a regular traceroute from R5 to R1 would yield the following results:

```
[admin@R5] > /tool/traceroute 9.9.9.1
     ADDRESS                                    STATUS
   1         0.0.0.0 timeout timeout timeout
   2         2.2.2.2 37ms 4ms 4ms
                      mpls-label=17
   3         9.9.9.1 4ms 2ms 11ms

```

compared to:

```
[admin@R5] > /tool/traceroute 9.9.9.1 src-address=9.9.9.5
     ADDRESS                                    STATUS
   1         4.4.4.3 15ms 5ms 5ms
                      mpls-label=17
   2         2.2.2.2 5ms 3ms 6ms
                      mpls-label=17
   3         9.9.9.1 6ms 3ms 3ms

```

The reason why the first traceroute does not get a response from R3 is that by default traceroute on R5 uses source address 4.4.4.5 for its probes because it is the preferred source for a route over which the next-hop to 9.9.9.1/32 is reachable:

```
[admin@R5] > /ip/route/print
Flags: X - disabled, A - active, D - dynamic,
C - connect, S - static, r - rip, b - bgp, o - ospf, m - mme,
B - blackhole, U - unreachable, P - prohibit
 #      DST-ADDRESS        PREF-SRC        G GATEWAY         DISTANCE             INTERFACE
 ...
 3 ADC  4.4.4.0/24         4.4.4.5                           0                    ether1
 ...
 5 ADo  9.9.9.1/32                         r 4.4.4.3         110                  ether1
 ...

```

When the first traceroute probe is transmitted (source: 4.4.4.5, destination 9.9.9.1), R3 drops it and produces an ICMP error message (source 4.4.4.3, destination 4.4.4.5) that is switched all the way to R1. R1 then sends an ICMP error back - it gets switched along the label switching path to 4.4.4.5.

R2 is the penultimate hop popping router for network 4.4.4.0/24 because 4.4.4.0/24 is directly connected to R3. Therefore R2 removes the last label and sends an ICMP error to R3 unlabelled:

```
[admin@R2] > /mpls/forwarding-table/print
 # IN-LABEL             OUT-LABELS           DESTINATION        INTERFACE            NEXTHOP
 ...
 3 19                                        4.4.4.0/24         ether2               2.2.2.3
 ...

```

R3 drops the received IP packet because it receives a packet with its own address as a source address. ICMP errors produced by following probes come back correctly because R3 receives unlabelled packets with source addresses 2.2.2.2 and 9.9.9.1, which are acceptable to a router.

Command:

```
[admin@R5] > /tool/traceroute 9.9.9.1 src-address=9.9.9.5
 ...

```

produces expected results, because the source address of traceroute probes is 9.9.9.5. When ICMP errors are traveling back from R1 to R5, the penultimate hop popping for the 9.9.9.5/32 network happens at R3, therefore it never gets to route a packet with its own address as a source address.

## Optimizing label distribution

### Label binding filtering

During the implementation of the given example setup, it has become clear that not all label bindings are necessary. For example, there is no need to exchange IP route label bindings between R1 and R3 or R2 and R4, as there is no chance they will ever be used. Also, if the given network core is providing connectivity only for the mentioned customer ethernet segments, there is no real use to distribute labels for networks that connect routers between themselves. The only routes that matter are /32 routes to endpoints or attached customer networks.

Label binding filtering can be used to distribute only specified sets of labels to reduce resource usage and network load.

There are 2 types of label binding filters:

- Which label bindings should be advertised to LDP neighbors, configured in the `/mpls/ldp/advertise-filter` menu.
- Which label bindings should be accepted from LDP neighbors, configured in the `/mpls/ldp/accept-filter` menu.

Filters are organized in the ordered list, specifying prefixes that must include the prefix that is tested against the filter and neighbor (or wildcard).

In the given example setup, all routers can be configured so that they advertise labels only for routes that allow reaching the endpoints of tunnels. For this, 2 advertise filters need to be configured on all routers:

```ros
/mpls/ldp/advertise-filter/add prefix=111.111.111.0/24 advertise=yes
/mpls/ldp/advertise-filter/add prefix=0.0.0.0/0 advertise=no
```

This filter causes routers to advertise only bindings for routes that are included by the 111.111.111.0/24 prefix which covers loopbacks (111.111.111.1/32, 111.111.111.2/32, etc.) The second rule is necessary because the default filter results when no rule matches are to allow the action in question.

In the given setup there is no need to set up an accept filter because by convention introduced by the 2 abovementioned rules no LDP router will distribute unnecessary bindings.

Note that filter changes do not affect existing mappings, so to take the filter into effect, connections between neighbors need to be reset, either by removing neighbors from the LDP neighbor table or by restarting the LDP instance.

So on R2, for example, we get:

```text
[admin@R2] /mpls/ldp/remote-mapping> print 
Flags: I - INACTIVE; D - DYNAMIC
Columns: VRF, DST-ADDRESS, NEXTHOP, LABEL, PEER
#    VRF   DST-ADDRESS    NEXTHOP     LABEL      PEER           
0 ID main  111.111.111.2              17         111.111.111.3:0
1 ID main  111.111.111.1              16         111.111.111.3:0
2  D main  111.111.111.3  111.12.0.2  impl-null  111.111.111.3:0
3  D main  111.111.111.4  111.12.0.2  18         111.111.111.3:0
4 ID main  111.111.111.2              16         111.111.111.1:0
5  D main  111.111.111.1  111.11.0.1  impl-null  111.111.111.1:0
6 ID main  111.111.111.3              17         111.111.111.1:0
7 ID main  111.111.111.4              18         111.111.111.1:0
```

## LDP on Ipv6 and Dual-Stack links

RouterOS implements RFC 7552 to support LDP on dual-stack links.

Supported AFIs can be selected by LDP instance, as well as explicitly configured per LDP interface.

```ros
/mpls/ldp
add afi=ip,ipv6 lsr-id=111.111.111.1 preferred-afi=ipv6
/mpls/ldp/interface
add interface=ether2 afi=ip
add interface=ether3 afi=ipv6
```

The example above enables the LDP instance to use IPv4 and IPv6 address families and sets the preference to IPv6 with the `preferred-afi` parameter. LDP interface configuration on the other hand explicitly sets that **ether2** supports only IPv4 and **ether3** supports only IPv6.

The main question is how AFI is selected when there is a mix of different AFIs and what if one of the supported AFIs flaps.

The logic behind sending hellos is as follows:

- If an interface has only one AFI:
  - Dual-stack element is not sent.
  - Sends hello only if there is an IP address on the interface from the corresponding AFI.
- If an interface has both AFIs:
  - Dual-stack element is always sent and contains the value from preferred-afi.
  - Sends hellos on each AFI if a corresponding address is present on the interface.

From all received hellos, the peer determines which AFI to use for connection and for which AFIs to bind and send labels. For LDP to be able to use a specific AFI, receiving a hello for that specific AFI is mandatory. The Hello packet contains the transport address necessary for proper LDP operation. By comparing received AFI addresses, the active/passive role is determined.

The logic behind receiving and processing hellos is as follows:

- If the LDP instance has only one AFI (it means that all interfaces can have only that specific AFI operational):
  - Drop hellos from AFIs that are not supported.
  - Ignore/forget the dual-stack element for the hello packet.
  - The role is determined only for this one specific AFI.
  - Labels are sent only for this one specific AFI.
- If the LDP instance has both AFIs (interfaces can have different combinations of supported AFIs):
  - Drop hellos from AFIs that are not configured as supported on the interface.
  - Ignore/forget the dual-stack element (preference is not taken into account) for hello packets, if an interface has only one supported AFI.
  - Drop the hello if the received preference in the dual-stack element does not match the configured `preferred-afi`.

If there are changes in hello packets, the existing session is terminated only if the address family used by labels is changed, otherwise, the session is preserved.

The dual-stack element in hello packets is set only if an interface is determined to be dual-stack compatible:

- Normally such an interface should be able to receive hellos from both AFIs:
  - Before proceeding LDP should wait for a hello from the preferred AFI.
  - If hello is received only from one AFI:
    - If hello from the preferred AFI is not received then it is considered an error.
    - Otherwise, wait for missing hello for x seconds (x = 3 \* hello-interval):
      - If the missing hello appears within a time interval consider the peer to be dual-stack.
      - If the missing hello did not appear, then consider the peer to be single-stack.
      - If the missing hello appeared after the time interval then restart the session.
- The dual-stack element indicates that LDP wants to distribute labels for both AFIs.

In summary, the following combinations of AFIs and dual-stack element (ds6) are possible assuming that preferred-afi=ipv6:

1. ipv4 - wait X seconds, if no changes, then use the IPv4 LDP session and distribute IPv4 labels.
2. ipv4+ds6 - wait for IPv6 hello, the dual-stack element indicates that there should be IPv6.
3. ipv6 - wait X seconds, if no changes, then use the IPv6 LDP session and distribute IPv6 labels.
4. ipv6+ds6 - use IPv6 LDP session and distribute IPv6 labels.
5. ipv4,ipv6 - use IPv6 LDP session and distribute IPv4 and IPv6 labels.
6. ipv4,ipv6+ds6 - use IPv6 LDP session and distribute IPv4 and IPv6 labels.
