---
title: "LDP"
description: "本页介绍 MikroTik RouterOS 的 Label Distribution Protocol（LDP），用于建立 IPv4/IPv6 Label Switched Paths（LSPs），并详述环回 IP 地址和 IP 连通性等前提条件，以及四台路由器的示例配置。"
tags:
  - 'mpls'
  - 'ldp'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/mpls/ldp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-21T04:52:41.242Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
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

在 R3 上：

```ros
/mpls/ldp
add afi=ip lsr-id=111.111.111.3 transport-addresses=111.111.111.3
/mpls/ldp/interface
add interface=ether2   
add interface=ether3   

```

在 R4 上：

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

RFC4950 为 MPLS 引入了 ICMP 协议扩展。其基本思想是：某些 ICMP 消息可以携带 MPLS“标签栈对象”，即引发特定 ICMP 消息的数据包当时所携带的标签列表。与 MPLS 相关的 ICMP 消息是 Time Exceeded 和 Fragmentation Needed。

MPLS 标签不仅携带标签值，还携带 TTL 字段。为 IP 数据包压入标签时，MPLS TTL 设置为 IP 首部中的值；当从 IP 数据包中移除最后一个标签时，IP TTL 设置为 MPLS TTL 的值。因此，可以借助支持 MPLS 扩展的 traceroute 工具诊断 MPLS 交换网络。

例如，从 R1 到 R4 的 traceroute 结果如下：

```text
[admin@R1] /mpls/ldp/neighbor> /tool/traceroute 111.111.111.4 src-address=111.111.111.1
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV, STATUS
#  ADDRESS        LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV  STATUS         
1  111.11.0.2     0%       2  0.7ms  0.7  0.7   0.7          0  <MPLS:L=19,E=0>
2  111.12.0.2     0%       2  0.4ms  0.4  0.4   0.4          0  <MPLS:L=19,E=0>
3  111.111.111.4  0%       2  0.5ms  0.5  0.5   0.5          0 
```

Traceroute 结果显示了产生 ICMP Time Exceeded 时数据包上的 MPLS 标签。上述内容表明：当 R3 收到 MPLS TTL 为 1 的数据包时，该数据包带有标签 19。这与 R3 为 111.111.111.4 通告的标签相符。同样，在下一轮 traceroute 迭代中，R2 在数据包上观察到标签 19，即 R2 将标签 19 交换为标签 19，如上所述。R4 收到的数据包不带标签，即 R3 执行了倒数第二跳弹出（penultimate hop popping），如上所述。

### 在 MPLS 网络中使用 traceroute 的缺点 {#drawbacks-of-using-traceroute-in-mpls-network}

#### 标签交换 ICMP 错误 {#label-switching-icmp-errors}

在 MPLS 网络中使用 traceroute 的缺点之一是 MPLS 处理所产生的 ICMP 错误的方式。在 IP 网络中，ICMP 错误只会被路由回导致该错误的数据包的源地址。在 MPLS 网络中，产生错误消息的路由器甚至可能没有通往该 IP 数据包源地址的路由（例如，在非对称标签交换路径或某种 MPLS 隧道的情况下，例如用于传输 MPLS VPN 流量）。

因此，所产生的 ICMP 错误不会被路由到导致该错误的数据包的源地址，而是沿着标签交换路径继续交换，前提是标签交换路径端点收到 ICMP 错误时，将知道如何正确地将其路由回源地址。

这会导致在 MPLS 网络中无法像在 IP 网络中那样使用 Traceroute，即无法用它确定网络中的故障点。如果标签交换路径在中间任意位置中断，就不会有 ICMP 回应返回，因为这些回应无法到达标签交换路径的远端端点。

#### 倒数第二跳弹出与 Traceroute 源地址 {#penultimate-hop-popping-and-traceroute-source-address}

要理解并避免倒数第二跳弹出给 Traceroute 带来的问题，必须深入理解倒数第二跳的行为和路由。

在示例配置中，从 R5 到 R1 执行常规 Traceroute 将得到以下结果：

```
[admin@R5] > /tool/traceroute 9.9.9.1
     ADDRESS                                    STATUS
   1         0.0.0.0 timeout timeout timeout
   2         2.2.2.2 37ms 4ms 4ms
                      mpls-label=17
   3         9.9.9.1 4ms 2ms 11ms

```

对比：

```
[admin@R5] > /tool/traceroute 9.9.9.1 src-address=9.9.9.5
     ADDRESS                                    STATUS
   1         4.4.4.3 15ms 5ms 5ms
                      mpls-label=17
   2         2.2.2.2 5ms 3ms 6ms
                      mpls-label=17
   3         9.9.9.1 6ms 3ms 3ms

```

第一次 Traceroute 未收到 R3 响应的原因是，默认情况下 R5 上的 Traceroute 使用源地址 4.4.4.5 发送其探测报文，因为对于通往 9.9.9.1/32 下一跳的可达路由而言，该地址是首选源地址：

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

当第一个 Traceroute 探测报文发出时（源：4.4.4.5，目的：9.9.9.1），R3 会将其丢弃，并生成 ICMP 错误消息（源：4.4.4.3，目的：4.4.4.5），该消息被交换转发一直到 R1。随后 R1 发回 ICMP 错误，该错误沿标签交换路径交换至 4.4.4.5。

R2 是网络 4.4.4.0/24 的倒数第二跳弹出路由器，因为 4.4.4.0/24 直连到 R3。因此，R2 移除最后一个标签，并向 R3 发送无标签的 ICMP 错误：

```
[admin@R2] > /mpls/forwarding-table/print
 # IN-LABEL             OUT-LABELS           DESTINATION        INTERFACE            NEXTHOP
 ...
 3 19                                        4.4.4.0/24         ether2               2.2.2.3
 ...

```

R3 丢弃收到的 IP 数据包，因为它收到一个以自身地址为源地址的数据包。后续探测产生的 ICMP 错误能够正确返回，因为 R3 收到的是源地址为 2.2.2.2 和 9.9.9.1 的无标签数据包，而路由器可以接受这些地址。

Command:

```
[admin@R5] > /tool/traceroute 9.9.9.1 src-address=9.9.9.5
 ...

```

可产生预期结果，因为 traceroute 探测的源地址是 9.9.9.5。当 ICMP 错误从 R1 返回 R5 时，9.9.9.5/32 网络的倒数第二跳弹出发生在 R3，因此它永远不会路由以自身地址为源地址的数据包。

## 优化标签分发 {#optimizing-label-distribution}

### 标签绑定过滤 {#label-binding-filtering}

在实施上述示例设置的过程中可以明确，并非所有标签绑定都是必要的。例如，无需在 R1 与 R3 或 R2 与 R4 之间交换 IP 路由标签绑定，因为这些绑定不可能被用到。此外，如果给定的网络核心仅用于为前述客户以太网段提供连通性，那么为连接各路由器之间的网络分发标签并没有实际用途。真正重要的路由只有指向端点或所连接客户网络的 /32 路由。

可使用标签绑定过滤来仅分发指定的标签集，以降低资源占用和网络负载。

标签绑定过滤器有 2 种类型：

- 应向 LDP 邻居通告哪些标签绑定，在 `/mpls/ldp/advertise-filter` 菜单中配置。
- 应从 LDP 邻居接受哪些标签绑定，在 `/mpls/ldp/accept-filter` 菜单中配置。

过滤器按有序列表组织，其中指定的前缀必须包含针对过滤器和邻居（或通配符）进行测试的前缀。

在给定的示例设置中，可将所有路由器配置为仅对能够到达隧道端点的路由通告标签。为此，需要在所有路由器上配置 2 个 advertise 过滤器：

```ros
/mpls/ldp/advertise-filter/add prefix=111.111.111.0/24 advertise=yes
/mpls/ldp/advertise-filter/add prefix=0.0.0.0/0 advertise=no
```

该过滤器使路由器仅通告被 111.111.111.0/24 前缀所包含的路由的绑定，该前缀涵盖环回地址（111.111.111.1/32、111.111.111.2/32 等）。第二条规则是必需的，因为在没有规则匹配时，默认过滤结果是允许该操作。

在给定设置中，无需设置 accept 过滤器，因为按照上述 2 条规则引入的约定，任何 LDP 路由器都不会分发不必要的绑定。

注意，过滤器更改不会影响现有映射；因此要使过滤器生效，需要重置邻居之间的连接：可以从 LDP 邻居表中删除邻居，或重启 LDP 实例。

因此在 R2 上，例如，会得到：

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

## IPv6 和双栈链路上的 LDP {#ldp-on-ipv6-and-dual-stack-links}

RouterOS 实现 RFC 7552，以支持双栈链路上的 LDP。

支持的 AFI 既可以按 LDP 实例选择，也可以针对每个 LDP 接口显式配置。

```ros
/mpls/ldp
add afi=ip,ipv6 lsr-id=111.111.111.1 preferred-afi=ipv6
/mpls/ldp/interface
add interface=ether2 afi=ip
add interface=ether3 afi=ipv6
```

上面的示例通过 `preferred-afi` 参数使 LDP 实例可以使用 IPv4 和 IPv6 地址族，并将首选地址族设为 IPv6。而 LDP 接口配置则显式指定 **ether2** 仅支持 IPv4，**ether3** 仅支持 IPv6。

主要问题在于：当不同的 AFI 混合存在时，AFI 是如何选择的；以及当某个受支持的 AFI 发生震荡时又会怎样。

发送 hello 报文的逻辑如下：

- 如果接口只有一个 AFI：
  - 不发送双栈元素。
  - 仅当接口上存在对应 AFI 的 IP 地址时才发送 hello。
- 如果接口同时具有两个 AFI：
  - 始终发送双栈元素，并包含来自 preferred-afi 的值。
  - 如果接口上存在对应地址，则分别在每个 AFI 上发送 hello。

对端根据收到的所有 hello 确定用于连接的 AFI，以及要在哪些 AFI 上绑定并发送标签。LDP 要使用特定 AFI，必须收到针对该 AFI 的 hello。Hello 数据包包含 LDP 正常运行所需的传输地址。通过比较收到的 AFI 地址，确定主动/被动角色。

接收和处理 hello 的逻辑如下：

- 如果 LDP 实例只有一个 AFI（即所有接口上只能运行该特定 AFI）：
  - 丢弃来自不受支持的 AFI 的 hello。
  - 忽略/遗忘 hello 数据包中的双栈元素。
  - 仅针对这一个特定 AFI 确定角色。
  - 仅针对这一个特定 AFI 发送标签。
- 如果 LDP 实例同时具有两个 AFI（接口可以具有不同的受支持 AFI 组合）：
  - 丢弃那些在接口上未配置为受支持的 AFI 发来的 hello。
  - 如果接口只有一个受支持的 AFI，则忽略/遗忘 hello 数据包中的双栈元素（不考虑优先级）。
  - 如果双栈元素中收到的优先级与配置的 `preferred-afi` 不匹配，则丢弃该 hello。

如果 hello 数据包发生变化，则仅在标签使用的地址族发生变化时终止现有会话，否则保留会话。

仅当接口被判定为双栈兼容时，才会设置 hello 数据包中的双栈元素：

- 通常，此类接口应能够接收来自两个 AFI 的 hello：
  - 在继续处理之前，LDP 应等待来自首选 AFI 的 hello。
  - 如果仅从一个 AFI 收到 hello：
    - 如果未收到来自首选 AFI 的 hello，则视为错误。
    - 否则，等待缺失的 hello x 秒（x = 3 \* hello-interval）：
      - 如果缺失的 hello 在该时间间隔内出现，则认为对端为双栈。
      - 如果缺失的 hello 未出现，则认为对端为单栈。
      - 如果缺失的 hello 在该时间间隔之后出现，则重启会话。
- 双栈元素表示 LDP 希望为两个 AFI 分发标签。

综上所述，假设 preferred-afi=ipv6，以下 AFI 与双栈元素（ds6）的组合是可能的：

1. ipv4 - 等待 X 秒，如果无变化，则使用 IPv4 LDP 会话并分发 IPv4 标签。
2. ipv4+ds6 - 等待 IPv6 hello，双栈元素表示应存在 IPv6。
3. ipv6 - 等待 X 秒，如果无变化，则使用 IPv6 LDP 会话并分发 IPv6 标签。
4. ipv6+ds6 - 使用 IPv6 LDP 会话并分发 IPv6 标签。
5. ipv4,ipv6 - 使用 IPv6 LDP 会话并分发 IPv4 和 IPv6 标签。
6. ipv4,ipv6+ds6 - 使用 IPv6 LDP 会话并分发 IPv4 和 IPv6 标签。
