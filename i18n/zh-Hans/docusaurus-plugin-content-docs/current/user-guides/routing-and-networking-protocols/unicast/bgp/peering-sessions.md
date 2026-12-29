---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions"
sidebar_position: 2
title: "对等会话"
description: "在 RouterOS 中配置 BGP 对等会话：eBGP 会话、带有从环回地址范围接受动态会话的路由反射器的 iBGP、基于 IPv6 链路本地地址的 BGP unnumbered、如何选择本地地址，以及如何检查、停止、清除和刷新会话。"
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "对等会话"
---

RouterOS 中的 BGP 会话由三个菜单组成：

- instance（[`/routing/bgp/instance`](../../../../cli-reference/routing/bgp/instance.md)）保存本地
  AS 号和 router ID。
- connection（[`/routing/bgp/connection`](../../../../cli-reference/routing/bgp/connection.md)）
  描述对等体：其地址、会话角色、地址族、过滤器以及要通告的内容。connection 连接到对等体，并接受对等体的连接。
- session（[`/routing/bgp/session`](../../../../cli-reference/routing/bgp/session.md)）是 RouterOS 在对等体应答时
  创建的只读状态。

template（[`/routing/bgp/template`](../../../../cli-reference/routing/bgp/template.md)）保存多个 connection 共享的参数。
connection 菜单同样具有 template 参数，因此简单配置无需 template。

eBGP 会话在自治系统之间交换路由。它通常运行在网络边缘直连的路由器之间。使用默认设置时，与不在直连网络上的对等体之间的 eBGP 会话不会启动：对于此类对等体，请将 [`multihop`](../../../../cli-reference/routing/bgp/connection.md#multihop) 设置为 `yes`，例如在 loopback 地址之间建立 eBGP 时。

AS_PATH 属性用于防止路由环路：如果路由的 AS 路径中包含路由器自身的 AS 号，路由器会丢弃该路由。某些场景会有意接受此类路由，例如 MPLS L3VPN 客户站点接收到另一个具有相同 AS 号的站点的路由。[`input.allow-as`](../../../../cli-reference/routing/bgp/connection.md#input.allow-as) 参数用于设置路径中允许出现自身 AS 号的次数。

默认情况下，在 eBGP 会话中，路由器会将自身地址作为下一跳发送。将 [`nexthop-choice`](../../../../cli-reference/routing/bgp/connection.md#nexthop-choice) 设置为 `propagate`，可改为保留接收到的下一跳。[下一跳选择](./nexthop-selection.md) 页面介绍了相关规则。

## 配置 eBGP 会话 {#configure-an-ebgp-session}

Router1（AS 65531）和 Router2（AS 65532）通过 `ether2` 连接，地址为 10.0.12.0/30。Router1 向 Router2 通告其前缀 198.51.100.0/24。

Router1:

```ros
/ip/address/add address=10.0.12.1/30 interface=ether2
/ip/firewall/address-list/add list=bgp-networks \
    address=198.51.100.0/24
/routing/bgp/instance/add name=bgp1 as=65531 router-id=10.0.12.1
/routing/bgp/connection/add name=toR2 instance=bgp1 \
    remote.address=10.0.12.2 local.role=ebgp \
    output.network=bgp-networks output.network-blackhole=yes
```

Router2:

```ros
/ip/address/add address=10.0.12.2/30 interface=ether2
/routing/bgp/instance/add name=bgp1 as=65532 router-id=10.0.12.2
/routing/bgp/connection/add name=toR1 instance=bgp1 \
    remote.address=10.0.12.1 local.role=ebgp
```

各参数的作用：

- [`local.role`](../../../../cli-reference/routing/bgp/connection.md#local.role) 为必填项。对于普通 eBGP 会话为 `ebgp`，对于 iBGP 为 `ibgp` 或 `ibgp-rr`。其他值为
  [路由泄漏防护](./route-leak-prevention.md) 中的 eBGP 角色。
- 该连接无需配置对端 AS 号：路由器从对端的 OPEN 消息中获知该 AS 号。设置
  [`remote.as`](../../../../cli-reference/routing/bgp/connection.md#remote.as) 可仅接受该 AS：AS 号不同的对端会被拒绝，日志中会显示 `Invalid remote AS (<received>), expected <remote.as>`。
- [`output.network`](../../../../cli-reference/routing/bgp/connection.md#output.network) 指定一个包含待通告前缀的地址列表。仅当路由表中存在前缀完全相同的活动路由时，BGP 才会通告该列表中的前缀。`output.network-blackhole=yes` 会以 distance 255 添加该黑洞路由，因此即使该前缀没有其他路由，也会被通告。更具体的路由（例如该前缀内的直连网络）仍用于转发。
- 未设置本地地址：对于位于直连网络上的对端，路由器使用其在该网络上的地址（请参阅本页的本地地址章节）。

在启用默认防火墙的路由器上，接受来自对端的 TCP 端口 179，详情请参阅
[允许路由协议](../../../../firewall-and-quality-of-service/firewall/filter.md#allow-routing-protocols)。

:::warning
仅凭此配置，不要添加第二个提供商。具有到两个提供商的 eBGP 会话的路由器会将一个提供商的路由传递给另一个，并可能在它们之间转发流量。[使用 BGP 连接两个提供商](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/two-providers) 展示了包含必要过滤器的配置。
:::

### 检查会话 {#check-the-session}

`E` 标志表示已建立的会话：

```ros
[admin@MikroTik] > /routing/bgp/session/print
Flags: E - ESTABLISHED
0  E name="toR2-1" instance=bgp1 remote.address=10.0.12.2 .as=65532
     .id=10.0.12.2 .capabilities=mp,rr,enhe,gr,as4 .afi=ip .messages=1
     .bytes=19 .eor="" local.address=10.0.12.1 .as=65531 .id=10.0.12.1
     .cluster-id=10.0.12.1 .capabilities=mp,rr,enhe,gr,as4 .afi=ip .messages=2
     .bytes=67 .eor="" output.procid=20 .network=bgp-networks input.procid=20
     ebgp hold-time=3m keepalive-time=1m uptime=8s770ms
     last-started=2026-12-02 13:43:21 prefix-count=0
```

该会话名称由连接名称加编号组成（`toR2-1`）。大多数值按前缀分组：`remote.*` 描述对端（其 AS、router ID、能力、地址族，以及从对端接收的消息和字节），`local.*` 描述本路由器（发送的消息和字节），`output.*` 和 `input.*` 分别表示通告侧和接收侧。`hold-time` 和 `keepalive-time` 是协商后的计时器。`prefix-count` 会定期更新，因此在会话启动后的短时间内可能保持为 0。

Router2 已安装该路由：

```ros
[admin@MikroTik] > /ip/route/print where bgp
Flags: D - DYNAMIC; A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY    ROUTING-TABLE  DISTANCE
DAb 198.51.100.0/24  10.0.12.1  main                 20
```

advertisements 菜单显示 Router1 发送给每个对端的内容：

```ros
[admin@MikroTik] > /routing/bgp/advertisements/print
Columns: DST, PEER, AFI, NEXTHOP
DST              PEER    AFI  NEXTHOP
198.51.100.0/24  toR2-1  ip   10.0.12.1
```

`print detail` 会添加每条通告路由的属性（origin、AS path、local preference、MED、communities）。

## 检查会话和故障排查 {#check-and-troubleshoot-sessions}

- RouterOS 在对端应答时创建会话条目。不应答的对端没有会话条目。日志显示连接尝试和状态变化：`/log/print where topics~"bgp"`。
- 当对端关闭会话或会话被停止时，在该会话上接收到的路由会被移除。会话条目保留，不带 `E` 标志，并带有 `last-started` 和 `last-stopped`。禁用连接会移除其会话条目。
- 更改连接或模板参数（例如 `hold-time`、`local.role` 或 `output.network`）会重启使用该参数的会话。新的 `remote.as` 在下次会话启动时检查。
- `output.last-notification` 保存路由器发送的最后一条 NOTIFICATION 消息，`input.last-notification` 保存其接收的最后一条，以十六进制表示。例如，`FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF0015030601` 是错误代码 6（Cease）、子代码 1（达到最大前缀数量）。
- 当对端发送更多前缀时，收到的前缀限制（[`input.limit-process-routes-ipv4`](../../../../cli-reference/routing/bgp/connection.md#input.limit-process-routes-ipv4)）会用该 Cease 消息关闭会话。会话会获得 `limit-exceeded` 标志并保持 down 状态，即使提高限制也是如此。如有需要，提高限制，然后清除该标志：

  ```ros
  /routing/bgp/session/clear [find] flag=limit-exceeded
  ```

- `/routing/bgp/session/stop` 关闭会话并使其保持 down（`stopped` 标志）。该会话的路由会被移除。使用 `/routing/bgp/session/clear [find] flag=stopped` 再次启动它。
- `/routing/bgp/session/refresh <session> afi=ip` 请求对端重新发送其所有路由（ROUTE-REFRESH）。`resend` 会再次向对端发送路由器自身的路由。
- 要保留发送给对端的路由副本，将 [`output.keep-sent-attributes`](../../../../cli-reference/routing/bgp/connection.md#output.keep-sent-attributes) 设置为 `yes`。然后 `/routing/bgp/session/dump-saved-advertisements <session> save-to=<file>` 会将这些路由写入 PCAP 文件。未启用该设置时，命令会失败并显示 `output.keep-sent-attributes not enabled`。

## 选择本地地址 {#choose-the-local-address}

[`local.address`](../../../../cli-reference/routing/bgp/connection.md#local.address) 是会话使用的地址（其他厂商路由器上的 `update-source`）。未设置时，路由器会自行选择一个地址，并在连接中将其显示为 `local.default-address`：

- eBGP 且未使用 `multihop`：路由器在邻居地址所属网络上的地址。当邻居不在直连网络上时，连接为非活动状态，注释为 `cannot listen to incoming connections, missing 'local-address'`。
- iBGP，以及带 `multihop=yes` 的 eBGP：路由器最高的 /32 地址（环回地址，如果存在），可位于任意接口上。没有 /32 地址时，使用邻居所在网络上的地址；当邻居不在直连网络上时，使用路由器的其他地址。

添加或删除地址时，路由器会重新选择，连接随之迁移到新地址。请在 iBGP 会话和环回地址之间的会话上设置 `local.address`，这样路由器上新增的 /32 地址就不会导致会话迁移。

## iBGP 和路由反射 {#ibgp-and-route-reflection}

iBGP 在 AS 内部交换路由，并将从 eBGP 对等体学到的路由传播到整个网络。iBGP 会话默认是多跳的（会话中为 `multihop=yes`），通常运行在环回地址之间，而 [OSPF](../ospf.md) 等 IGP 使这些环回地址可达。路由器通过 IGP 路由解析 iBGP 路由的下一跳。iBGP 路由的距离为 200。

将 [`nexthop-choice`](../../../../cli-reference/routing/bgp/connection.md#nexthop-choice) 设置为 `force-self` 时，路由器改为通告自身的地址作为下一跳。这样对等体无需到达原始下一跳的路由，例如在没有 IGP、iBGP 运行在直连地址上的小型网络中。

iBGP 不会将自身的 AS 号添加到 AS 路径中，因此 AS 路径无法检测 AS 内部的环路。取而代之的是，路由器不会将从某个 iBGP 对等体学到的路由通告给另一个 iBGP 对等体。因此，该 AS 中的所有 iBGP 路由器之间都需要建立会话，即全互联（full mesh）：

```mermaid
graph LR
    R1 <--> R2
    R2 <--> R3
    R3 <--> R1
```

全网格需要为 `n` 台路由器建立 `n*(n-1)/2` 个会话。路由反射器消除了这一需求：客户端只需与反射器建立对等会话，总共 `n-1` 个会话，反射器再将每个客户端的路由传递给其他客户端。

```mermaid
graph TB
    R2(R2 RR) <--> R1
    R2 <--> R3
```

使用 `local.role=ibgp-rr` 的连接会使路由器成为该连接对等方的路由反射器。由于反射打破了这条 iBGP 规则，反射器会添加两个用于防止环路的属性：CLUSTER_LIST，包含反射器的集群 ID（未设置 [`cluster-id`](../../../../cli-reference/routing/bgp/instance.md#cluster-id) 时使用路由器 ID），以及 ORIGINATOR_ID。反射器不会将路由回传给其来源客户端，并会保留反射路由的下一跳。

### 与路由反射器的动态会话 {#dynamic-sessions-with-a-route-reflector}

路由反射器可以接受来自整个地址范围的会话，因此新增客户端时无需在反射器上做任何更改。此处 R1 是反射器（loopback 10.255.0.1），为客户端 R2、R3 和 R4（loopback 10.255.0.2 到 10.255.0.4）提供服务，它们全部位于 AS 65000：

```mermaid
graph LR
    r1["<b>R1, RR</b><br />lo 10.255.0.1"] --- r2["<b>R2</b><br />lo 10.255.0.2"]
    r2 --- r3["<b>R3</b><br />lo 10.255.0.3"]
    r3 --- r4["<b>R4</b><br />lo 10.255.0.4"]
    r4 --- r1
```

Prerequisites:

- 链路上的地址（`ether2`、`ether3`）以及其上运行的 OSPF，区域名称为 `backbone`（参见
  [OSPF](../ospf.md)）。

在路由反射器上添加环回地址，在 OSPF 中通告该地址，并添加一个模板和一个监听环回范围的连接：

```ros
/ip/address/add address=10.255.0.1 interface=lo
/routing/ospf/interface-template/add area=backbone interfaces=lo passive
/routing/bgp/instance/add name=bgp1 as=65000 router-id=10.255.0.1
/routing/bgp/template/add name=rr-clients afi=ip,ipv6 hold-time=1m
/routing/bgp/connection/add name=clients instance=bgp1 \
    remote.address=10.255.0.0/24 listen=yes templates=rr-clients \
    local.address=10.255.0.1 local.role=ibgp-rr
```

该连接从 `rr-clients` 模板获取地址族和保持时间。客户端仅通告 `ip`（默认值），因此这些会话承载 IPv4 路由。在 `remote.address` 中指定范围并设置 `listen=yes` 时，它会接受该范围内每个地址发起的会话。

:::warning
监听某个范围的连接会接受来自该范围内任意地址的会话。在不可信主机能够访问该范围的场景中不要使用它，并用防火墙保护路由器：大量传入会话可能使路由器过载。
请参阅 [`listen`](../../../../cli-reference/routing/bgp/connection.md#listen) 参数。
:::

在每个客户端上，添加其环回地址以及到反射器环回地址的连接。在 R2 上：

```ros
/ip/address/add address=10.255.0.2 interface=lo
/routing/ospf/interface-template/add area=backbone interfaces=lo passive
/routing/bgp/instance/add name=bgp1 as=65000 router-id=10.255.0.2
/routing/bgp/connection/add name=toRR instance=bgp1 \
    remote.address=10.255.0.1 local.address=10.255.0.2 \
    local.role=ibgp
```

用各自的环回地址（10.255.0.3 和 10.255.0.4）以相同方式配置 R3 和 R4。然后让 R3 发布 203.0.113.0/24：

```ros
/ip/firewall/address-list/add list=bgp-networks \
    address=203.0.113.0/24
/routing/bgp/connection/set toRR output.network=bgp-networks \
    output.network-blackhole=yes
```

反射器与每个客户端都有一个会话。会话使用模板的保持时间：

```ros
[admin@MikroTik] > /routing/bgp/session/print
Flags: E - ESTABLISHED
0  E name="clients-1" instance=bgp1 remote.address=10.255.0.3 .as=65000
     .id=10.255.0.3 .capabilities=mp,rr,enhe,gr,as4 .afi=ip .messages=2
     .bytes=68 .eor="" local.role=ibgp-rr .address=10.255.0.1 .as=65000
     .id=10.255.0.1 .cluster-id=10.255.0.1 .capabilities=mp,rr,enhe,gr,as4
     .afi=ip,ipv6 .messages=1 .bytes=19 .eor="" output.procid=20
     input.procid=20 ibgp multihop=yes hold-time=1m keepalive-time=20s
     uptime=15s40ms last-started=2026-12-02 13:43:51 prefix-count=1

1  E name="clients-2" instance=bgp1 remote.address=10.255.0.2 .as=65000
     .id=10.255.0.2 .capabilities=mp,rr,enhe,gr,as4 .afi=ip .messages=1
     .bytes=19 .eor="" local.role=ibgp-rr .address=10.255.0.1 .as=65000
     .id=10.255.0.1 .cluster-id=10.255.0.1 .capabilities=mp,rr,enhe,gr,as4
     .afi=ip,ipv6 .messages=2 .bytes=83 .eor="" output.procid=21
     input.procid=21 ibgp multihop=yes hold-time=1m keepalive-time=20s
     uptime=14s580ms last-started=2026-12-02 13:43:52 prefix-count=0

2  E name="clients-3" instance=bgp1 remote.address=10.255.0.4 .as=65000
     .id=10.255.0.4 .capabilities=mp,rr,enhe,gr,as4 .afi=ip .messages=1
     .bytes=19 .eor="" local.role=ibgp-rr .address=10.255.0.1 .as=65000
     .id=10.255.0.1 .cluster-id=10.255.0.1 .capabilities=mp,rr,enhe,gr,as4
     .afi=ip,ipv6 .messages=2 .bytes=83 .eor="" output.procid=22
     input.procid=22 ibgp multihop=yes hold-time=1m keepalive-time=20s
     uptime=13s640ms last-started=2026-12-02 13:43:53 prefix-count=0
```

R4 通过反射器获得 R3 的路由，下一跳为 R3 的环回地址：

```ros
[admin@MikroTik] > /ip/route/print where bgp
Flags: D - DYNAMIC; A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS     GATEWAY     ROUTING-TABLE  DISTANCE
DAb 203.0.113.0/24  10.255.0.3  main                200
```

若要添加另一个客户端，为其分配 10.255.0.0/24 中的环回地址，并建立到 10.255.0.1 的连接。[EVPN](../evpn.md) 页面在其 overlay 中使用相同方法，请参阅 [BGP EVPN overlay](../evpn.md#bgp-evpn-overlay) 和 [Use a route reflector instead of eBGP](../evpn.md#use-a-route-reflector-instead-of-ebgp)。

## BGP unnumbered

RouterOS 可在没有全局 IPv6 地址、也未配置对端地址的链路上建立 BGP 会话（BGP unnumbered 连接）。路由器通过 IPv6 邻居发现（[RFC 4861](https://datatracker.ietf.org/doc/html/rfc4861)）查找对端的 IPv6 链路本地地址，并使用 IPv6 下一跳通告 IPv4 前缀（[RFC 8950](https://datatracker.ietf.org/doc/html/rfc8950)）。这适用于具有大量点对点链路的网络，例如用于 EVPN 的 eBGP underlay。

当 [`remote.address`](../../../../cli-reference/routing/bgp/connection.md#remote.address) 为空且 [`local.address`](../../../../cli-reference/routing/bgp/connection.md#local.address) 为接口时，该连接即为 unnumbered。它在该接口上接受一个对端。对端必须发送 IPv6 路由器通告，使邻居表将其列出并带有 `R`（路由器）标志。没有全局 IPv6 地址的路由器会在两台路由器上都设置此项后发送通告：

```ros
/ipv6/nd/prefix/add prefix=none interface=ether3
```

Router1（AS 65001）和 Router4（AS 65004）通过 `ether3` 建立对等关系。Router1：

```ros
/routing/bgp/instance/add name=bgp1 as=65001 router-id=10.255.0.1
/routing/bgp/connection/add name=unnumbered instance=bgp1 \
    local.address=ether3 local.role=ebgp afi=ip,ipv6
```

Router4:

```ros
/routing/bgp/instance/add name=bgp1 as=65004 router-id=10.255.0.4
/routing/bgp/connection/add name=unnumbered instance=bgp1 \
    local.address=ether3 local.role=ebgp afi=ip,ipv6
```

无编号连接的地址族默认是 `ipv6`。`afi=ip,ipv6` 可让它同时承载 IPv4 路由。
Router4 通告 203.0.113.0/24：

```ros
/ip/firewall/address-list/add list=bgp-networks \
    address=203.0.113.0/24
/routing/bgp/connection/set unnumbered output.network=bgp-networks \
    output.network-blackhole=yes
```

在 Router1 上，邻居表中 Router4 被标记为 router，并且该连接使用 `ether3` 的链路本地地址：

```ros
[admin@MikroTik] > /ipv6/neighbor/print where interface=ether3
Flags: D - DYNAMIC; R - ROUTER
Columns: ADDRESS, MAC-ADDRESS, INTERFACE, VRF, STATUS
#    ADDRESS                    MAC-ADDRESS        INTERFACE  VRF   STATUS
0 DR fe80::4054:43ff:fe1c:5ad9  42:54:43:1C:5A:D9  ether3     main  reachable
```

```ros
[admin@MikroTik] > /routing/bgp/connection/print
0  name="unnumbered" instance=bgp1 local.address=ether3
   .default-address=fe80::8846:1eff:fe21:58a7%ether3 .role=ebgp
   routing-table=main as=65001 afi=ip,ipv6
```

```ros
[admin@MikroTik] > /routing/bgp/session/print
Flags: E - ESTABLISHED
0  E name="unnumbered-1" instance=bgp1
     remote.address=fe80::4054:43ff:fe1c:5ad9%ether3 .as=65004 .id=10.255.0.4
     .capabilities=mp,rr,enhe,gr,as4 .afi=ip,ipv6 .messages=2 .bytes=85 .eor=""
     local.address=fe80::8846:1eff:fe21:58a7%ether3 .as=65001 .id=10.255.0.1
     .cluster-id=10.255.0.1 .capabilities=mp,rr,enhe,gr,as4 .afi=ip,ipv6
     .messages=1 .bytes=19 .eor="" output.procid=20 input.procid=20 ebgp
     hold-time=3m keepalive-time=1m uptime=13s340ms
     last-started=2026-12-02 13:44:13 prefix-count=0
```

该 IPv4 路由以 Router4 的链路本地地址作为网关（`enhe` 能力，即扩展下一跳编码）：

```ros
[admin@MikroTik] > /ip/route/print where bgp
Flags: D - DYNAMIC; A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS     GATEWAY                           ROUTING-TABLE  DISTANCE
DAb 203.0.113.0/24  fe80::4054:43ff:fe1c:5ad9%ether3  main                 20
```

所有菜单的属性：[`/routing/bgp/instance`](../../../../cli-reference/routing/bgp/instance.md)、
[`/routing/bgp/connection`](../../../../cli-reference/routing/bgp/connection.md)、
[`/routing/bgp/template`](../../../../cli-reference/routing/bgp/template.md)、
[`/routing/bgp/session`](../../../../cli-reference/routing/bgp/session.md)、
[`/routing/bgp/advertisements`](../../../../cli-reference/routing/bgp/advertisements.md)。
