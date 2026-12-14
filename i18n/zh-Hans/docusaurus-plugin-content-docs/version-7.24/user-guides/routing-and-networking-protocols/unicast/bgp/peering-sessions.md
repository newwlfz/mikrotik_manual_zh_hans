---
title: "Peering Sessions"
description: 'Introduction on how to establish BGP sessions.'
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T00:45:15.804Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**eBGP** 会话用于在自治系统（AS）之间交换路由信息。通常，eBGP 会话建立在网络出口点处的直连物理或逻辑网络（单跳链路）上；使用默认参数时，如果对端相隔多跳，将无法建立连接。  
在 EVPN 环境中，运维人员通常会在由 IGP 路由的环回地址上运行 eBGP 会话。这意味着连接不再位于直连网络上，除非配置 [`multihop`](/docs/cli-reference/routing/bgp/connection#multihop)`=yes`，否则将失败。

AS_PATH 属性用于防止路由环路。如果该列表中包含自身的 AS 号（ASN），则该路由会被丢弃；但在某些特定部署中，这并不是期望的行为。例如，MPLS L3VPN 部署需要通过 [`input.allow-as`](/docs/cli-reference/routing/bgp/connection#input.allow-as) 参数覆盖默认的防环机制，以允许 CE 路由器接受来自多归属或互连站点、且包含其自身 ASN 的路由。

默认情况下，出于显而易见的原因，下一跳会被改为自身；但同样，在某些部署（例如 EVPN 覆盖网络）中，这种行为并不可取。要覆盖默认行为，请将 [`nexthop-choice`](/docs/cli-reference/routing/bgp/connection#nexthop-choice) 参数设置为 `propagate`。

## 内部 BGP（iBGP）对等 {#internal-bgp-ibgp-peering}

与 **eBGP** 不同，**iBGP** 用于在自治系统内部交换路由信息。它会将学自 eBGP 对等体的外部路由传播到内部网络。

默认情况下，**iBGP** 会话被视为多跳，并运行在内部网关协议（IGP）之上，例如 [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links) 或 ISIS，由 IGP 提供环回地址之间的可达性。外部路由的下一跳会被传播，并由 IGP 负责下一跳解析。在较小规模的部署中，为降低配置复杂度，可将 [`nexthop-choice`](/docs/cli-reference/routing/bgp/connection#nexthop-choice) 参数设置为 `force-self`，并在直连网络上运行 iBGP 会话，从而在不依赖底层 IGP 的情况下使用 iBGP。

在 iBGP 对等体之间传播路由时，自身的 AS 号不会添加到 AS Path 列表中；而是使用水平分割进行环路防护，即从某个 iBGP 对等体学到的路由不会再通告给另一个 iBGP 对等体。为克服水平分割的限制，每台 iBGP 路由器都必须与其他所有 iBGP 路由器建立连接，从而形成**全互联**。

```mermaid
graph LR
    R1 <--> R2
    R2 <--> R3
    R3 <--> R1
```

全互联的问题在于可扩展性，其连接总数为 `n*(n-1)/2`。为简化大规模 iBGP 网络，可使用[路由反射器（RR）](#dynamic-sessions)来消除对全互联的需求。它建立客户端与服务器的关系，其中客户端仅与路由反射器建立对等关系，从而将连接数减少至 `n-1`。

```mermaid
graph TB
    R2(R2 RR) <--> R1
    R2 <--> R3
```

引入 RR 会打破标准的水平分割规则，以便启用路由反射；因此使用 **ORIGINATOR_ID** 和 **CLUSTER_LIST** 属性来防止路由环路。

## 会话配置 {#session-configuration}

[`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection) 菜单定义 BGP 出站连接，同时充当入站 BGP 连接的模板匹配器。

下面是一个非常基础的 BGP 配置示例。假设 Router1 的 IP 为 192.168.1.1，AS 为 65531；Router2 的 IP 为 192.168.1.2，AS 为 65532：

```ros
#Router1
/routing/bgp/instance
add name=myInstance as=65531

/routing/bgp/connection
add name=toR2 remote.address=192.168.1.2 instance=myInstance local.role=ebgp
```

```ros
#Router2
/routing/bgp/instance
add name=myInstance as=65532

/routing/bgp/connection
add name=toR1 remote.address=192.168.1.1 instance=myInstance local.role=ebgp
```

[`local.role`](/docs/cli-reference/routing/bgp/connection#local.role) 是必选参数，用于描述会话的性质：是 **eBGP** 会话（如本例）、[**iBGP**](#internal-bgp-ibgp-peering) 会话，还是充当 iBGP **route-reflector**。此外，还有用于**路由泄漏防范与检测**的其他模式，这些模式来自 [RFC 9234](https://datatracker.ietf.org/doc/rfc9234/)。

连接不需要指定远端 AS 号；RouterOS 会根据收到的第一条 **OPEN** 报文动态确定它。

与其他厂商及旧版 RouterOS 的 `update-source` 等效的参数是 [`local.address`](/docs/cli-reference/routing/bgp/connection#local.address)。多数情况下，可以不配置该参数，路由器会自行确定地址。

未指定本地地址时，BGP 会尝试根据当前配置进行推断：

- 如果对等体是 iBGP
  - 如果存在环回接口
    - 选择最高的环回地址
  - 如果不存在环回接口
    - 选择路由器上最高的 IP 地址
- 如果对等体是 eBGP
  - 如果远端对等体的 IP 不属于直连网络：
    - 如果未设置 multihop，BGP 会报错
    - 如果启用了 multihop：
      - 如果存在环回接口
        - 选择最高的环回地址
      - 如果不存在环回接口
        - 选择路由器上最高的 IP 地址
  - 如果远端对等体的 IP 属于直连网络：
    - 如果未设置 multihop：
      - 选择路由器在该直连网络中的 IP 地址
    - 如果设置了 multihop：
      - 如果存在环回接口
        - 选择最高的环回地址
      - 如果不存在环回接口
        - 选择路由器上最高的 IP 地址

该菜单还直接提供模板专用参数，因此在不需要模板的简单场景中配置更加方便。

:::warning
不应在不安全的环境中启用子网监听；此类配置可能导致拒绝服务（DoS）。  
必须配置防火墙以保护路由器。  
详情请参阅 [`listen`](/docs/cli-reference/routing/bgp/connection#listen) 参数。
:::

### 活动会话列表 {#active-session-list}

检查 [`/routing/bgp/session`](/docs/cli-reference/routing/bgp/session) 菜单，查看会话是否已建立：

```ros
[admin@MikroTik] /routing/bgp/session> print 
Flags: E - established 
 0 E name="toR2" instance=myInstance 
     remote.address=192.168.1.2 .as=65532 .id=192.168.1.1 .refused-cap-opt=no 
     .capabilities=mp,rr,as4 .afi=ip,ipv6 .messages=43346 .bytes=3635916 .eor="" 
     local.address=192.168.1.1 .as=65531 .id=192.168.44.2 .capabilities=mp,rr,gr,as4 .messages=2 
     .bytes=71 .eor="" 
     output.procid=97 .keep-sent-attributes=no 
     .last-notification=ffffffffffffffffffffffffffffffff0015030601 
     input.procid=97 .limit-process-routes=500000 ebgp limit-exceeded 
     hold-time=3m keepalive-time=1m uptime=4s70ms
```

该菜单显示只读的缓存 BGP 会话信息：当前状态、标志、最后收到的通知以及协商后的会话参数。

即使 BGP 会话已不再活跃，缓存仍可能保留一段时间。只有在缓存过期后，从特定会话接收的路由才会被移除，这有助于在 BGP 会话振荡时缓解大规模的路由表重算。

如果 BGP 首次尝试建立会话，而 TCP 连接因 MD5 认证错误、防火墙拦截或任何其他阻止连接的原因而无法发起，则不会创建会话条目。

### 参数分组 {#parameter-grouping}

您可能已经注意到，大多数参数都分组在 `output`、`input`、`local` 和 `remote` 部分中，这使配置更易读，也更容易理解该选项是应用于 `input` 还是 `output`，或者它影响的是路由器本地的值，还是尝试匹配远端对等体的参数。  
例如：

- 要指定输出选择链，请设置 [`output.filter-chain`](/docs/cli-reference/routing/bgp/connection#output.filter-chain)`=myBgpChain`。
- 会话列表中的 `local.bytes` 表示已发送的字节数。
- `remote.messages` 表示远端对等体已发送的数据包数。
- 以此类推。

### BGP unnumbered

RouterOS 能够动态建立 BGP 会话，无需接口上存在全局 IPv6 地址，也无需指定远端链路本地地址（BGP Unnumbered 连接）。该机制依赖 IPv6 邻居发现（[RFC 4861](https://datatracker.ietf.org/doc/html/rfc4861)）获取邻居的链路本地地址，并依赖 [RFC5549](https://datatracker.ietf.org/doc/html/rfc5549) 通告带 IPv6 下一跳的 IPv4 NLRI。

An unnumbered connection is configured if [`remote.address`](/docs/cli-reference/routing/bgp/connection#remote.address) is empty and [`local.address`](/docs/cli-reference/routing/bgp/connection#local.address) is an interface. In this mode, only one connection per interface is accepted.
It is useful in setups with a lot of point-to-point links, for example, if eBGP is used as an EVPN underlay.

For a router without configured global addresses to send replies for RAs, apply the following ND config:

```ros
/ipv6/nd/prefix/add prefix=none interface=sfp-sfpplus1
```

```ros
[admin@CCR2004_2XS_111] /ipv6/neighbor> print 
Flags: D - DYNAMIC; R - ROUTER
Columns: ADDRESS, MAC-ADDRESS, INTERFACE, VRF
#    ADDRESS                    MAC-ADDRESS        INTERFACE     VRF 
0 DR fe80::de2c:6eff:fec5:a7ff  DC:2C:6E:C5:A7:FF  sfp-sfpplus1  main
```

Add the unnumbered connection config:

```ros
/routing bgp connection
add instance=myInstance local.address=sfp-sfpplus1 .role=ibgp name=unnumbered_2
```

```ros
[admin@CCR2004_2XS_111] /routing/bgp/connection> print 
Flags: D - DYNAMIC, X - DISABLED, I - INACTIVE 
 0   name="unnumbered_2" instance=myInstance 
     local.address=sfp-sfpplus1 .default-address=fe80::de2c:6eff:fea4:b42f%sfp-sfpplus1 .role=ibgp 
     routing-table=main as=333 

[admin@CCR2004_2XS_111] /routing/bgp/session> print 
Flags: E - ESTABLISHED 
 0 E name="unnumbered_2-1" instance=v6_test 
     remote.address=fe80::de2c:6eff:fec5:a7ff%sfp-sfpplus1 .as=333 .id=203.0.113.2 .capabilities=mp,rr,enhe,gr,as4 .afi=ipv6 
     .messages=5181 .bytes=98439 .eor="" 
     local.role=ibgp .address=fe80::de2c:6eff:fea4:b42f%sfp-sfpplus1 .as=333 .id=203.0.113.1 .cluster-id=203.0.113.1 
     .capabilities=mp,rr,enhe,gr,as4 .afi=ipv6 .messages=5181 .bytes=98439 .eor="" 
     output.procid=20 
     input.procid=20 ibgp 
     multihop=yes hold-time=3m keepalive-time=1m uptime=3d14h20m55s640ms last-started=2026-02-12 18:26:59 prefix-count=0 
```

### Dynamic sessions

BGP peer configuration can be quite complex and not very scalable; for example, hub-and-spoke setups or iBGP route reflector setups.

Let's say we have a setup with a route reflector where two peers are connected. To simplify the configuration and make it scalable, we will utilize a BGP template to set common parameters and configure the connection to listen on a loopback address range, which will allow us to add more peers without any configuration on the route reflector.

![](/img/1e7153e081012e2a.jpg#gh-light-mode-only)
![](/img/06064657f8d95d19.png#gh-dark-mode-only)

**Prerequisites**

- IP connectivity on interfaces
- Configured and running OSPF on interfaces

**Route reflector**

Before configuring BGP, we need to add a loopback address and enable OSPF to distribute the loopback route:

```routeros
/ip address
add address=203.0.255.1 interface=lo
/routing ospf interface-template add interfaces=lo area=backbone passive
```

Next create a BGP template with common parameters and a BGP session to listen on our loopback (203.0.255.0/24) address range:

```routeros
/routing bgp instance
add as=65000 name=bgp_inst
/routing bgp template
set default afi=ip multihop=yes nexthop-choice=propagate hold-time=10s
/routing bgp connection
add instance=bgp_inst local.address=203.0.255.1 .role=ibgp-rr name=rr remote.address=\
    203.0.255.0/24 templates=default listen=yes
```

To add a new BGP peer, create an IP connection between the peer and the route reflector, and configure BGP to connect to the reflector's loopback address:

**Peer_1**

```routeros
/ip address
add address=203.0.255.11 interface=lo
/routing ospf interface-template add interfaces=lo area=backbone passive

/routing bgp instance
add as=65000 name=bgp_inst
/routing bgp connection
add instance=bgp_inst local.role=ibgp name=to_rr remote.address=203.0.255.1
```

**Peer_2**

```routeros
/ip address
add address=203.0.255.12 interface=lo
/routing ospf interface-template add interfaces=lo area=backbone passive

/routing bgp instance
add as=65000 name=bgp_inst
/routing bgp connection
add instance=bgp_inst local.role=ibgp name=to_rr remote.address=203.0.255.1
```

**Peer_N**

```routeros
/ip address
add address=203.0.255.1N interface=lo
/routing ospf interface-template add interfaces=lo area=backbone passive

/routing bgp instance
add as=65000 name=bgp_inst
/routing bgp connection
add instance=bgp_inst local.role=ibgp name=to_rr remote.address=203.0.255.1
```

For further use cases, see EVPN, where this method is used in the [EVPN Overlay](/docs/user-guides/routing-and-networking-protocols/unicast/evpn#bgp-evpn-overlay) setup.
