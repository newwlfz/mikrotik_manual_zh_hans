---
sidebar_key: "user-guides/routing-and-networking-protocols/mpls/vpls"
title: "VPLS"
description: "在 RouterOS 中配置 VPLS：通过 MPLS 在客户站点之间建立透明以太网段，可使用 LDP 信令的伪线或 BGP 自动发现与信令，包含一个采用水平分割的三站点示例，以及如何检查伪线是否正常工作。"
tags:
  - 'vpls'
  - 'ldp'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/mpls/vpls
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

虚拟专用局域网服务（VPLS）接口是一种隧道接口，与 [EoIP](/docs/virtual-private-networks/eoip) 接口类似，通过 MPLS 网络在客户站点之间转发透明以太网段。每个 VPLS 接口对应通往一台远端路由器的一条伪线。每台运营商边缘（PE）路由器上的网桥将客户端口连接到通往其他站点的伪线。

伪线的两个端点通过 LDP 或 MP-BGP 交换各自使用的标签。伪线中的数据包携带两个标签：传输标签用于将数据包送达另一端点；伪线标签用于告知远端路由器该数据包属于哪个 VPLS 接口。

RouterOS 实现了以下 VPLS 功能：

- VPLS LDP 信令（[RFC 4762](https://www.rfc-editor.org/rfc/rfc4762)）。
- Cisco 风格的静态 VPLS 伪线（[RFC 4447](https://www.rfc-editor.org/rfc/rfc4447) FEC 类型 0x80）。
- VPLS 伪线分片与重组（[RFC 4623](https://www.rfc-editor.org/rfc/rfc4623)），请参阅 [Control word](/docs/user-guides/routing-and-networking-protocols/mpls/vpls/control-word)。
- VPLS MP-BGP 自动发现和信令（[RFC 4761](https://www.rfc-editor.org/rfc/rfc4761)）。
- Cisco VPLS 基于 BGP 的自动发现（[draft-ietf-l2vpn-signaling-08](https://datatracker.ietf.org/doc/html/draft-ietf-l2vpn-signaling-08)）。
- 用于基于 BGP 的 VPLS 的多个导入和导出路由目标（RFC 4761 和 draft-ietf-l2vpn-signaling-08）。

## 前提条件 {#prerequisites}

承载 VPLS 流量时，骨干网需运行标签分发机制：LDP、RSVP-TE 或静态标签绑定。
只有当路由器拥有通往远端路由器传输地址的标签时，VPLS 接口才会运行。
有关 [LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) 的前提条件（环回地址和 IP 路由），以及
[流量工程](/docs/user-guides/routing-and-networking-protocols/mpls/traffic-eng) 的前提条件，请参阅相关文档。

如果使用 BGP 进行 VPLS 发现和信令，则 PE 路由器需在其环回地址之间运行 iBGP，
最好配合路由反射器使用。

## 示例设置 {#example-setup}

该示例使用 [LDP 示例](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) 中的 LDP 网络：四台路由器组成一条链，
环回地址为 10.255.255.1 至 10.255.255.4，路由器之间的链路上运行 LDP。该示例中的
advertise 过滤器可以保留：伪线使用环回地址。

R2、R3 和 R4 通过 `ether5` 连接到客户 A 的站点。R2 和 R4 还通过 `ether6` 连接到客户 B 的站点。每个客户都需要在其各站点之间实现透明的二层连接。

### LDP 信令 VPLS {#ldp-signalled-vpls}

每条 pseudowire 都在其两端的路由器上各有一个 VPLS 接口，使用对端路由器的环回地址作为 `peer`，并在两端使用相同的 `vpls-id`。每个客户使用一个 `vpls-id`。VPLS 接口通过 `bridge` 参数直接加入该客户的网桥。

客户 A 有三个站点，因此其每台 PE 路由器都有两条通往另外两台路由器的 pseudowire（全互联）。pseudowire 上使用相同的 `bridge-horizon` 值，可阻止网桥将帧从一条 pseudowire 转发到另一条，从而防止三个站点之间形成环路。请参阅[网桥拆分水平](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#bridge-split-horizon-usage)。

R2:

```ros
/interface/bridge
add name=customer-a protocol-mode=none
add name=customer-b protocol-mode=none
/interface/bridge/port
add bridge=customer-a interface=ether5
add bridge=customer-b interface=ether6
/interface/vpls
add name=a-r3 peer=10.255.255.3 vpls-id=65000:10 bridge=customer-a \
    bridge-horizon=1
add name=a-r4 peer=10.255.255.4 vpls-id=65000:10 bridge=customer-a \
    bridge-horizon=1
add name=b-r4 peer=10.255.255.4 vpls-id=65000:20 bridge=customer-b
```

R3:

```ros
/interface/bridge
add name=customer-a protocol-mode=none
/interface/bridge/port
add bridge=customer-a interface=ether5
/interface/vpls
add name=a-r2 peer=10.255.255.2 vpls-id=65000:10 bridge=customer-a \
    bridge-horizon=1
add name=a-r4 peer=10.255.255.4 vpls-id=65000:10 bridge=customer-a \
    bridge-horizon=1
```

R4:

```ros
/interface/bridge
add name=customer-a protocol-mode=none
add name=customer-b protocol-mode=none
/interface/bridge/port
add bridge=customer-a interface=ether5
add bridge=customer-b interface=ether6
/interface/vpls
add name=a-r2 peer=10.255.255.2 vpls-id=65000:10 bridge=customer-a \
    bridge-horizon=1
add name=a-r3 peer=10.255.255.3 vpls-id=65000:10 bridge=customer-a \
    bridge-horizon=1
add name=b-r2 peer=10.255.255.2 vpls-id=65000:20 bridge=customer-b
```

### 检查 pseudowire {#check-the-pseudowires}

`R` 标志表示正在运行的 VPLS 接口。在 R2 上：

```text
[admin@MikroTik] > /interface/vpls/print
Flags: R - RUNNING
Columns: NAME, PEER, VPLS-ID
#   NAME  PEER          VPLS-ID
0 R a-r3  10.255.255.3  65000:10
1 R a-r4  10.255.255.4  65000:10
2 R b-r4  10.255.255.4  65000:20
```

`monitor` 显示伪线的标签。`local-label` 是本路由器分配的伪线标签，`remote-label` 是远端路由器分配的标签，本路由器会将其添加到数据包中。发往远端路由器的传输标签位于 `nexthops` 中：

```text
[admin@MikroTik] > /interface/vpls/monitor a-r4 once
   remote-label: 19
    local-label: 20
  remote-status:
       nexthops: { label=18; nh=10.0.23.2%ether3; interface=ether3 }
```

R2 和 R4 不是直连的 LDP 邻居。对于发往此类路由器的伪线，LDP 会向对端的环回地址发送定向 hello 并建立定向会话：在 `/mpls/ldp/neighbor` 中，`t` 标志标记收到定向 hello 的邻居，`v` 标志标记 LDP 信令 VPLS 所使用的邻居。LDP 使用 UDP 端口 646 发送 hello，使用 TCP 端口 646 建立会话（[RFC 5036](https://www.rfc-editor.org/rfc/rfc5036)）。如果路由器过滤入站流量，请对来自其他 LDP 路由器的流量同时放行这两个端口：缺少 UDP 端口 646 时邻居会消失，而缺少 TCP 端口 646 时，传输地址较小的路由器将无法建立会话。

[RFC 4447](https://www.rfc-editor.org/rfc/rfc4447) 要求伪线两端信令相同的 PW 类型和 MTU。当远端 PE 路由器来自其他厂商时，请设置 `pw-type` 和 `pw-l2mtu` 以与其匹配。

伪线标签在转发表中带有 `V` 标志：

```text
[admin@MikroTik] > /mpls/forwarding-table/print where vpls
Flags: V - VPLS
Columns: LABEL, VPLS
#   LABEL  VPLS
4 V    19  a-r3
5 V    20  a-r4
6 V    21  b-r4
```

要测试 PE 路由器的二层连接，请在两个或更多 PE 路由器上向客户网桥添加一个来自空闲子网的临时地址，在它们之间执行 Ping，随后删除这些地址。在 R2、R3 和 R4 上：

```ros
/ip/address
add address=192.168.10.2/24 interface=customer-a
```

```ros
/ip/address
add address=192.168.10.3/24 interface=customer-a
```

```ros
/ip/address
add address=192.168.10.4/24 interface=customer-a
```

从 R2 起：

```text
[admin@MikroTik] > /ping 192.168.10.4 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.10.4                               56  64 1ms449us
    1 192.168.10.4                               56  64 815us
    2 192.168.10.4                               56  64 835us
    sent=3 received=3 packet-loss=0% min-rtt=815us avg-rtt=1ms33us
   max-rtt=1ms449us
```

关于这些地址，[Control Word](/docs/user-guides/routing-and-networking-protocols/mpls/vpls/control-word) 页面会继续说明。

### BGP 信令 VPLS {#bgp-signalled-vpls}

使用 BGP 信令时，PE 路由器会相互发现：每台路由器使用路由目标通告其 VPLS 实例，并为每个通告匹配路由目标的远端路由器创建动态 VPLS 接口。VPLS 中的每台 PE 路由器都有自己的 `site-id`。`rd`（路由区分符）用于分隔不同 VPLS 实例的通告：请为每个 VPLS 使用唯一的 `rd`。请参阅[路由区分符和路由目标](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target)。

以下配置替换客户 A 的 LDP 信令伪线。首先在 R2、
R3 和 R4 上将其删除：

```ros
/interface/vpls/remove [find name~"^a-"]
```

iBGP 会话使用环回地址作为 `local.address`，并携带 `l2vpn` 地址族。在
更大的网络中，使用路由反射器，而不是全互联的会话网格。

R2:

```ros
/routing/bgp/instance
add name=bgp1 as=65000 router-id=10.255.255.2
/routing/bgp/connection
add name=to-r3 instance=bgp1 remote.address=10.255.255.3 \
    local.address=10.255.255.2 local.role=ibgp afi=l2vpn
add name=to-r4 instance=bgp1 remote.address=10.255.255.4 \
    local.address=10.255.255.2 local.role=ibgp afi=l2vpn
/routing/bgp/vpls
add name=customer-a site-id=2 rd=65000:10 \
    import-route-targets=65000:10 export-route-targets=65000:10 \
    bridge=customer-a bridge-horizon=1
```

R3:

```ros
/routing/bgp/instance
add name=bgp1 as=65000 router-id=10.255.255.3
/routing/bgp/connection
add name=to-r2 instance=bgp1 remote.address=10.255.255.2 \
    local.address=10.255.255.3 local.role=ibgp afi=l2vpn
add name=to-r4 instance=bgp1 remote.address=10.255.255.4 \
    local.address=10.255.255.3 local.role=ibgp afi=l2vpn
/routing/bgp/vpls
add name=customer-a site-id=3 rd=65000:10 \
    import-route-targets=65000:10 export-route-targets=65000:10 \
    bridge=customer-a bridge-horizon=1
```

R4:

```ros
/routing/bgp/instance
add name=bgp1 as=65000 router-id=10.255.255.4
/routing/bgp/connection
add name=to-r2 instance=bgp1 remote.address=10.255.255.2 \
    local.address=10.255.255.4 local.role=ibgp afi=l2vpn
add name=to-r3 instance=bgp1 remote.address=10.255.255.3 \
    local.address=10.255.255.4 local.role=ibgp afi=l2vpn
/routing/bgp/vpls
add name=customer-a site-id=4 rd=65000:10 \
    import-route-targets=65000:10 export-route-targets=65000:10 \
    bridge=customer-a bridge-horizon=1
```

R2 上的 BGP 会话：

```text
[admin@MikroTik] > /routing/bgp/session/print
Flags: E - ESTABLISHED
0  E name="to-r3-1" instance=bgp1 remote.address=10.255.255.3 .as=65000
     .id=10.255.255.3 .capabilities=mp,rr,enhe,gr,as4 .afi=l2vpn,l2vpn-cisco
     .messages=2 .bytes=109 .eor="" local.role=ibgp .address=10.255.255.2
     .as=65000 .id=10.255.255.2 .cluster-id=10.255.255.2
     .capabilities=mp,rr,enhe,gr,as4 .afi=l2vpn .messages=2 .bytes=109 .eor=""
     output.procid=20 input.procid=20 ibgp multihop=yes hold-time=3m
     keepalive-time=1m uptime=25s640ms last-started=2026-12-02 07:02:40
     prefix-count=1

1  E name="to-r4-1" instance=bgp1 remote.address=10.255.255.4 .as=65000
     .id=10.255.255.4 .capabilities=mp,rr,enhe,gr,as4 .afi=l2vpn,l2vpn-cisco
     .messages=2 .bytes=109 .eor="" local.role=ibgp .address=10.255.255.2
     .as=65000 .id=10.255.255.2 .cluster-id=10.255.255.2
     .capabilities=mp,rr,enhe,gr,as4 .afi=l2vpn .messages=2 .bytes=109 .eor=""
     output.procid=21 input.procid=21 ibgp multihop=yes hold-time=3m
     keepalive-time=1m uptime=24s720ms last-started=2026-12-02 07:02:41
     prefix-count=1
```

动态 VPLS 接口带有 `D` 标志，并显示创建它们的 BGP VPLS 实例。RouterOS 将其
添加到 `bridge` 指定的网桥中，horizon 由 `bridge-horizon` 设置。客户 B 的 LDP 信令伪线
保留：

```text
[admin@MikroTik] > /interface/vpls/print
Flags: R - RUNNING; D - DYNAMIC
Columns: NAME, PEER, VPLS-ID, BGP-VPLS
#    NAME   PEER          VPLS-ID   BGP-VPLS
0 R  b-r4   10.255.255.4  65000:20
1 RD vpls1  10.255.255.3            customer-a
2 RD vpls2  10.255.255.4            customer-a
```

所有 VPLS 参数均在
[`/interface/vpls`](/docs/user-guides/routing-and-networking-protocols/mpls/vpls) 和
[`/routing/bgp/vpls`](/docs/user-guides/routing-and-networking-protocols/mpls/vpls) 的 CLI 参考中说明。

<DocCardList />
