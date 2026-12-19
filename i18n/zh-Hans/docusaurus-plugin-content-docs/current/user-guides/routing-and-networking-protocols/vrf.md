---
sidebar_key: "user-guides/routing-and-networking-protocols/vrf"
sidebar_position: 5
title: "VRF"
description: "在 RouterOS 中配置 VRF：创建 VRF 及其路由表、VRF 中的路由和网关、支持 VRF 的服务、针对 VRF 接口的防火墙规则、使用 NAT 的 VRF-lite 互联网访问、通过静态路由和 BGP VPN 实现路由泄露，以及两台 PE 路由器之间的 MPLS VPN（L3VPN）。"
tags:
  - 'routing'
  - 'vrf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/vrf
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

虚拟路由转发实例（VRF）是一张独立的路由表，拥有自己的一组接口。到达 VRF 某个接口的流量由该 VRF 的路由进行转发（除非防火墙 Mangle 规则设置了其他路由标记），因此多个客户或网络可以共用同一台路由器，即使 IP 前缀重叠也能保持隔离。

RouterOS 以两种方式使用 VRF：

- VRF-lite：在一台路由器上使用 VRF，并在每个 VRF 内运行静态路由或路由协议。
- BGP/MPLS IP VPN（L3VPN，[RFC 4364](https://www.rfc-editor.org/rfc/rfc4364)）：PE 路由器通过多协议 BGP 以 VPNv4 路由的形式交换各自 VRF 的路由，并通过 [MPLS](/docs/user-guides/routing-and-networking-protocols/mpls) 网络转发流量。与承载二层帧的 BGP VPLS 不同，L3VPN 交换的是 IP 前缀。

BGP VPN 还可以在同一台路由器的不同 VRF 之间复制路由，而无需建立 BGP 会话。

## Create a VRF

VRF 在 [`/ip/vrf`](/docs/user-guides/routing-and-networking-protocols/vrf) 菜单中创建，需指定名称和接口列表。每个 VRF 都会获得一个与其同名的动态路由表，以及一个同名的虚拟接口。以下示例在一台 `ether2` 连接到互联网服务提供商的路由器上创建两个客户 VRF：

```ros
/ip/vrf
add name=cust-a interfaces=ether3
add name=cust-b interfaces=ether4
/ip/address
add address=172.16.1.2/24 interface=ether2
add address=192.168.1.1/24 interface=ether3
add address=192.168.2.1/24 interface=ether4
```

```text
[admin@MikroTik] > /ip/vrf/print
Flags: * - BUILTIN
0   name="cust-b" interfaces=ether4

1   name="cust-a" interfaces=ether3

2 * name="main" interfaces=all
```

```text
[admin@MikroTik] > /routing/table/print
Flags: D - DYNAMIC
0  D name="main" fib

1  D name="cust-a" fib

2  D name="cust-b" fib
```

```text
[admin@MikroTik] > /interface/print where type=vrf
Flags: R - RUNNING
Columns: NAME, TYPE, ACTUAL-MTU, MAC-ADDRESS
#   NAME    TYPE  ACTUAL-MTU  MAC-ADDRESS
0 R cust-a  vrf        65536  32:C5:67:C6:DA:17
1 R cust-b  vrf        65536  D2:A3:59:94:81:02
```

位于某个 VRF 中的接口，其直连路由会安装到该 VRF 的路由表中。网关中 VRF 显示在 `@` 之后：

```text
[admin@MikroTik] > /ip/route/print where routing-table=cust-a
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS     GATEWAY        ROUTING-TABLE  DISTANCE
DAc 192.168.1.0/24  ether3@cust-a  cust-a                0
```

即使 VRF 中列出了某个网桥端口，该端口仍留在 `main` 中：其地址和直连路由仍保留在 `main` 表中。在采用默认配置的路由器上，请先从 `bridge` 中移除该端口（在 `/interface/bridge/port` 中），然后再将其添加到 VRF。

:::warning
路由器的各项服务仍留在 `main` 中（请参阅本页后面的服务章节）。通过已移入 VRF 的接口建立的 WinBox、SSH 或 Web 会话会被中断，并且无法再通过该接口连接。请改用其他接口连接，或使用 [Safe Mode](/docs/management-tools/console#safe-mode)，该模式会在会话丢失时撤销此次更改。
:::

### VRF 条目的顺序 {#order-of-the-vrf-entries}

接口归属于从上往下第一个列出该接口的 VRF 条目。内置的 `main` VRF 具有 `interfaces=all`，始终位于最后一条且无法移动。新添加的 VRF 会置于列表顶部。当两个 VRF 列出同一接口时，位于上方的 VRF 获得该接口。该 VRF 被禁用时，其路由表会被移除，接口则转移到下一个列出它的条目。

:::info
每个 VRF 都有各自的路由表，因此路由器最多可支持 1024 个 VRF。
:::

## 向 VRF 添加路由 {#add-routes-to-a-vrf}

使用 [`/ip/route`](/docs/cli-reference/ip/route) 的 `routing-table` 参数向 VRF 添加路由。VRF 的路由表仅在创建 VRF 后才存在：请在单独的步骤中添加路由，不要在创建 VRF 的同一脚本中添加。若在同一脚本中操作，路由会失败并报错 `input does not match any value of routing-table`。

不带 `@` 的网关在 `main` 表中解析，即使该路由位于 VRF 表中也是如此。要在 VRF 中解析网关，请追加 `@` 和 VRF 名称。在本示例中，两个客户 VRF 均通过提供商位于 `main` 表中的网关获得默认路由：

```ros
/ip/route
add gateway=172.16.1.1@main routing-table=cust-a
add gateway=172.16.1.1@main routing-table=cust-b
```

```text
[admin@MikroTik] > /ip/route/print where routing-table~"cust"
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, s - STATIC
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#     DST-ADDRESS     GATEWAY        ROUTING-TABLE  DISTANCE
0  As 0.0.0.0/0       172.16.1.1     cust-a                1
  DAc 192.168.1.0/24  ether3@cust-a  cust-a                0
1  As 0.0.0.0/0       172.16.1.1     cust-b                1
  DAc 192.168.2.0/24  ether4@cust-b  cust-b                0
```

这些网关写法适用于任何表中的路由，包括 `main` 表：

| 网关 | 解析位置 |
| :-- | :-- |
| `172.16.1.1` | 在 `main` 表中。 |
| `172.16.1.1@main` | 在 `main` 表中。 |
| `192.168.2.2@cust-b` | 在 `cust-b` VRF 中。 |
| `192.168.2.2%ether4@cust-b` | 在 `cust-b` VRF 中的 `ether4` 上。 |
| `ether4@cust-b` | 在 `cust-b` VRF 中的 `ether4` 上，用于该链路上的目标。 |
| `cust-b@cust-b` | VRF 接口：路由进入 `cust-b` VRF，包括路由器在该 VRF 中的自身地址。 |

VRF 的接口若未带有 `@vrf`（`gateway=ether4` 或 `gateway=192.168.2.2%ether4`），则路由在另一个表中会处于非活动状态。这也适用于隧道等点对点接口：`cust-b` 中的隧道接口只有写为 `tunnel-name@cust-b` 时，才能在另一个表中作为网关使用。网关位于另一个表中的路由会在 VRF 之间转发流量（路由泄漏）：请参阅本页后文的 route leaking 示例。

当服务提供商的网关来自 DHCP Client 时，该客户端可将其默认路由添加到 VRF 表，而不是 `main`：在 [`/ip/dhcp-client`](/docs/network-management/dhcp/client) 中设置 `default-route-tables=cust-a,cust-b`。随后，默认路由将使用该客户端接收到的网关。

## 在 VRF 中运行服务 {#run-services-in-a-vrf}

VRF 中的接口会在该 VRF 中获得其直连路由，但路由器的服务不会跟随 IP 地址：默认情况下，这些服务在 `main` 表中监听和连接。服务只有支持 VRF，并通过其 `vrf` 参数或在其连接的地址后添加 `@vrf` 将其设置为该 VRF 时，才能在该 VRF 中工作。例如，仅在 `cust-a` 的接口上接受 WinBox 连接：

```ros
/ip/service
set winbox vrf=cust-a
```

```text
[admin@MikroTik] > /ip/service/print where name=winbox
Columns: NAME, PORT, PROTO, VRF, MAX-SESSIONS
# NAME    PORT  PROTO  VRF     MAX-SESSIONS
0 winbox  8291  tcp    cust-a            20
```

:::warning
设置为某个 VRF 的服务仅在该 VRF 中监听。除非能通过该 VRF 访问路由器，否则不要将当前连接所使用的服务移至 VRF。
:::

支持 VRF 的服务及其使用的参数：

| Service | Configuration |
| :-- | :-- |
| [BGP](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp) | <code>/routing/bgp/template/add name=bgp-template1 vrf=vrf1</code><br/><code>/routing/bgp/vpls/add name=bgp-vpls1 site-id=10 vrf=vrf1</code><br/><code>/routing/bgp/vpn/add instance=bgp1 vrf=vrf1 ...</code> |
| [DHCP relay](/docs/network-management/dhcp/relay) | <code>/ip/dhcp-relay/add dhcp-server-vrf=vrf1 ...</code><br/>Not needed when the DHCP server is in the same VRF as the client. |
| [DNS](/docs/network-management/dns) | <code>/ip/dns/set vrf=vrf1</code> sets the VRF where the router listens for DNS queries.<br/><code>/ip/dns/set servers=8.8.8.8@vrf1</code> sets the VRF used to reach an upstream server. |
| [Email](/docs/system-information-and-utilities/e-mail) | `/tool/e-mail/set server=192.168.88.1 vrf=vrf1` |
| [EoIP](/docs/virtual-private-networks/eoip) | `/interface/eoip/add remote-address=192.168.1.1@vrf1 tunnel-id=1` |
| [Fetch](/docs/system-information-and-utilities/fetch) | `/tool/fetch address=192.168.1.2@vrf1 mode=ftp src-path=file.txt` |
| [GRE](/docs/virtual-private-networks/gre) | `/interface/gre/add remote-address=192.168.1.1@vrf1` |
| [IP services](/docs/system-information-and-utilities/services) | <code>/ip/service/set ftp vrf=vrf1</code><br/>Each service in <code>/ip/service</code> has its own <code>vrf</code>: <code>ftp</code>, <code>ssh</code>, <code>telnet</code>, <code>www</code>, <code>www-ssl</code>, <code>winbox</code>, <code>api</code>, <code>api-ssl</code> and <code>reverse-proxy</code>. |
| [IPIP](/docs/virtual-private-networks/ipip) | `/interface/ipip/add remote-address=192.168.1.1@vrf1` |
| [L2TP client](/docs/virtual-private-networks/l2tp) | `/interface/l2tp-client/add connect-to=192.168.88.1@vrf1 name=l2tp-out1 user=l2tp-client` |
| [L2TP-ether](/docs/virtual-private-networks/l2tp) | `/interface/l2tp-ether/add connect-to=192.168.2.2@vrf1` |
| [MPLS LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) | `/mpls/ldp/add afi=ip vrf=vrf1 lsr-id=192.168.1.1` |
| [Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch) | <code>/tool/netwatch/add host=192.168.88.1@vrf1</code><br/>The probe target accepts <code>@vrf</code>. The <code>dns</code> probe's <code>dns-server</code> field does not. Use a VRF-qualified upstream server in <code>/ip/dns</code>. |
| [NTP](/docs/system-information-and-utilities/ntp) | <code>/system/ntp/client/set vrf=vrf1</code><br/><code>/system/ntp/server/set vrf=vrf1</code> |
| [OpenVPN server and client](/docs/virtual-private-networks/openvpn) | <code>/interface/ovpn-client/add connect-to=192.168.1.1@vrf1</code><br/>The OpenVPN server has a <code>vrf</code> parameter in <code>/interface/ovpn-server/server</code>. |
| [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) | `/routing/ospf/instance/add name=ospf-instance-1 vrf=vrf1` |
| [Ping](/docs/diagnostics-monitoring-and-troubleshooting/ping) | `/ping 192.168.88.1 vrf=vrf1` |
| [RADIUS](/docs/authentication-authorization-accounting/radius) | <code>/radius/add address=192.168.88.1@vrf1</code><br/><code>/radius/incoming/set vrf=vrf1</code> |
| [Remote logging](/docs/diagnostics-monitoring-and-troubleshooting/log) | `/system/logging/action/add name=remote1 target=remote remote=192.168.1.1 vrf=vrf1` |
| [RIP](/docs/user-guides/routing-and-networking-protocols/unicast/rip) | `/routing/rip/instance/add name=rip-instance-1 vrf=vrf1` |
| [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) | `/routing/rpki/add group=rpki1 address=192.168.1.2 port=323 vrf=vrf1` |
| [SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp) | `/snmp/set vrf=vrf1` |
| [SSTP client](/docs/virtual-private-networks/sstp) | `/interface/sstp-client/add connect-to=192.168.1.1@vrf1` |
| [VXLAN](/docs/bridging-and-switching/vxlan) | <code>/interface/vxlan/add vni=10 vtep-vrf=vrf1 port=8472</code><br/>VXLAN interfaces with different <code>vtep-vrf</code> values need different UDP ports. |

## 在防火墙中匹配 VRF 流量 {#match-vrf-traffic-in-the-firewall}

当接口位于某个 VRF 中时，防火墙过滤规则匹配的是 VRF 接口，而不是成员端口。请在 `in-interface` 和 `out-interface` 中使用 VRF 名称：

```ros
/ip/firewall/filter
add chain=input action=accept protocol=icmp in-interface=cust-a
```

在 `in-interface` 或 `out-interface` 中指定 VRF 成员端口的过滤规则会被标记为无效，且不会匹配：

```text
[admin@MikroTik] > /ip/firewall/filter/print
Flags: I - INVALID
0    chain=input action=accept protocol=icmp in-interface=cust-a

1  I ;;; in/out-interface matcher not possible when interface (ether3) belongs
         to vrf - use 'cust-a' interface instead
     chain=input action=accept in-interface=ether3
```

Interface lists match the member port: a rule with `in-interface-list=LAN` matches the traffic of a VRF port that
is a member of `LAN`. On a router with the default configuration, `LAN` lists the `bridge`. A port that you remove from
the bridge and add to a VRF is no longer in `LAN`: add it to the list (`/interface/list/member/add list=LAN
interface=ether3`), or the default input rule that drops traffic not from `LAN` drops its traffic to the router.

要仅匹配 VRF 的多个接口中的一个，请在 mangle 的 `prerouting` 链中标记连接（其中 `in-interface` 接受该成员端口），然后在过滤规则中匹配连接标记：

```ros
/ip/firewall/mangle
add chain=prerouting action=mark-connection connection-state=new \
    in-interface=ether3 new-connection-mark=from-ether3 passthrough=yes
/ip/firewall/filter
add chain=input action=accept connection-mark=from-ether3
```

从 `ether3` 上的主机执行 Ping 后，该规则会统计数据包：

```text
[admin@MikroTik] > /ip/firewall/filter/print stats
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN  ACTION  BYTES  PACKETS
0 input  accept    168        3
```

## VRF-lite：为两个客户提供互联网访问 {#vrf-lite-internet-access-for-two-customers}

前几节中的路由器将两个客户（`ether3` 上的 `cust-a` 和 `ether4` 上的 `cust-b`）连接到 `ether2` 上的互联网服务提供商。每个 VRF 都有一条经由 `main` 中 172.16.1.1 的默认路由。为客户添加源 NAT，并将回复发回正确的 VRF：

```ros
/ip/firewall/nat
add chain=srcnat action=masquerade out-interface=ether2
/ip/firewall/mangle
add chain=prerouting action=mark-connection connection-state=new \
    in-interface=cust-a new-connection-mark=cust-a-conn passthrough=no
add chain=prerouting action=mark-connection connection-state=new \
    in-interface=cust-b new-connection-mark=cust-b-conn passthrough=no
add chain=prerouting action=mark-routing in-interface=ether2 \
    connection-mark=cust-a-conn new-routing-mark=cust-a passthrough=no
add chain=prerouting action=mark-routing in-interface=ether2 \
    connection-mark=cust-b-conn new-routing-mark=cust-b passthrough=no
```

回复到达位于 `main` 的 `ether2`。如果没有路由标记，路由器会按 `main` 表转发这些回复，而该表中没有通往客户网络的路由，因此客户收不到回复。连接标记记录每条连接所属的 VRF，路由标记则把其回复发送到该 VRF 对应的表中。

在每个客户网络中的主机上（例如 192.168.1.2 和 192.168.2.2）进行检查，确认互联网地址能够应答（这些输出中的主机是 RouterOS 路由器）：

```text
[admin@MikroTik] > /ping 198.51.100.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 198.51.100.1                               56  63 2ms458us
    1 198.51.100.1                               56  63 1ms38us
    2 198.51.100.1                               56  63 1ms74us
    sent=3 received=3 packet-loss=0% min-rtt=1ms38us avg-rtt=1ms523us
   max-rtt=2ms458us
```

```text
[admin@MikroTik] > /ping 198.51.100.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 198.51.100.1                               56  63 1ms479us
    1 198.51.100.1                               56  63 791us
    2 198.51.100.1                               56  63 778us
    sent=3 received=3 packet-loss=0% min-rtt=778us avg-rtt=1ms16us
   max-rtt=1ms479us
```

`main` 中经由提供商网关的默认路由并不能让各客户互通：路由器只在各客户自己的 VRF 表中查找其流量，而网关只在 `main` 中解析。检查各客户是否保持隔离。
从 `cust-b` 中的主机 192.168.2.2 出发，`cust-a` 中的主机 192.168.1.2 无应答：

```text
[admin@MikroTik] > /ping 192.168.1.2 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.2                                                  timeout
    1 192.168.1.2                                                  timeout
    2 192.168.1.2                                                  timeout
    sent=3 received=0 packet-loss=100%
```

在路由器本身上，除非用 `vrf` 指定 VRF，否则 Ping 使用 `main` 表：

```text
[admin@MikroTik] > /ping 192.168.1.2 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.2                                                  timeout
    1 192.168.1.2                                                  timeout
    2 192.168.1.2                                                  timeout
    sent=3 received=0 packet-loss=100%
```

```text
[admin@MikroTik] > /ping 192.168.1.2 vrf=cust-a count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.2                                56  64 521us
    1 192.168.1.2                                56  64 524us
    2 192.168.1.2                                56  64 516us
    sent=3 received=3 packet-loss=0% min-rtt=516us avg-rtt=520us
   max-rtt=524us
```

## 在 VRF 之间泄漏路由 {#leak-routes-between-vrfs}

VRF 使各客户彼此隔离。当两个 VRF 必须互相通信时，在它们之间复制路由（路由泄漏）。
路由数量较多时，在路由器上使用 BGP VPN：它按 route target 复制路由，无需 BGP 会话。对于单个网络，静态路由即可满足需求。

### 直连网络的静态泄漏 {#static-leaking-of-connected-networks}

在此示例中，`cust-a`（192.168.1.0/24）和 `cust-b`（192.168.2.0/24）中的主机可以互相访问。每个 VRF
都会获得一条通往另一个 VRF 的直连网络的路由，并以该网络的接口和 VRF 作为网关：

```ros
/ip/route
add dst-address=192.168.2.0/24 gateway=ether4@cust-b \
    routing-table=cust-a
add dst-address=192.168.1.0/24 gateway=ether3@cust-a \
    routing-table=cust-b
```

```text
[admin@MikroTik] > /ip/route/print where dst-address in 192.168.0.0/16
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, s - STATIC
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#     DST-ADDRESS     GATEWAY        ROUTING-TABLE  DISTANCE
  DAc 192.168.1.0/24  ether3@cust-a  cust-a                0
2  As 192.168.2.0/24  ether4@cust-b  cust-a                1
3  As 192.168.1.0/24  ether3@cust-a  cust-b                1
  DAc 192.168.2.0/24  ether4@cust-b  cust-b                0
```

从 `cust-b` 中的主机访问时，`cust-a` 中的主机 192.168.1.2 会响应，但
`cust-a` 中路由器自身的地址 192.168.1.1 不会响应：

```text
[admin@MikroTik] > /ping 192.168.1.2 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.2                                56  63 755us
    1 192.168.1.2                                56  63 1ms243us
    2 192.168.1.2                                56  63 711us
    sent=3 received=3 packet-loss=0% min-rtt=711us avg-rtt=903us
   max-rtt=1ms243us
```

```text
[admin@MikroTik] > /ping 192.168.1.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.1                                                  timeout
    1 192.168.1.1                                                  timeout
    2 192.168.1.1                                                  timeout
    sent=3 received=0 packet-loss=100%
```

`interface@vrf` 网关仅适用于转发流量。要同时访问另一个 VRF 中路由器的地址，
请使用 VRF 接口作为网关：

```ros
/ip/route
set [find dst-address=192.168.2.0/24 routing-table=cust-a] \
    gateway=cust-b@cust-b
set [find dst-address=192.168.1.0/24 routing-table=cust-b] \
    gateway=cust-a@cust-a
```

```text
[admin@MikroTik] > /ip/route/print where dst-address in 192.168.0.0/16
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, s - STATIC
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#     DST-ADDRESS     GATEWAY        ROUTING-TABLE  DISTANCE
  DAc 192.168.1.0/24  ether3@cust-a  cust-a                0
2  As 192.168.2.0/24  cust-b@cust-b  cust-a                1
3  As 192.168.1.0/24  cust-a@cust-a  cust-b                1
  DAc 192.168.2.0/24  ether4@cust-b  cust-b                0
```

```text
[admin@MikroTik] > /ping 192.168.1.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.1                                56  64 393us
    1 192.168.1.1                                56  64 307us
    2 192.168.1.1                                56  64 308us
    sent=3 received=3 packet-loss=0% min-rtt=307us avg-rtt=336us
   max-rtt=393us
```

:::warning
在 VRF 之间泄漏重叠网络不可行。
:::

### 将单台服务器泄漏到 main 及从 main 泄漏 {#leak-one-server-to-and-from-main}

单台主机也可以按照相同方式在 VRF 与 `main` 之间泄漏。在本示例中，`main` 一侧（`ether2` 所在网络）上地址为 172.16.1.1 的监控服务器可访问 `cust-a` 中的主机 192.168.1.2。`main` 表获得一条通往该主机的路由，`cust-a` 则获得一条返回该服务器所在网络的路由：

```ros
/ip/route
add dst-address=192.168.1.2/32 gateway=192.168.1.2@cust-a
add dst-address=172.16.1.0/24 gateway=ether2@main \
    routing-table=cust-a
```

```text
[admin@MikroTik] > /ip/route/print where dst-address=192.168.1.2/32 || (dst-address=172.16.1.0/24 && routing-table=cust-a)
Flags: A - ACTIVE; s - STATIC
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#    DST-ADDRESS     GATEWAY             ROUTING-TABLE  DISTANCE
8 As 192.168.1.2/32  192.168.1.2@cust-a  main                  1
9 As 172.16.1.0/24   ether2              cust-a                1
```

服务器需要通过路由器（172.16.1.2）到达 192.168.1.2 的路由，该主机则需要通过 192.168.1.1 到达 172.16.1.0/24 的路由。服务器可以访问该主机，但无法访问路由器在 `cust-a` 中的地址 192.168.1.1，因为该地址未被泄漏：

```text
[admin@MikroTik] > /ping 192.168.1.2 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.2                                56  63 923us
    1 192.168.1.2                                56  63 980us
    2 192.168.1.2                                56  63 1ms21us
    sent=3 received=3 packet-loss=0% min-rtt=923us avg-rtt=974us
   max-rtt=1ms21us
```

```text
[admin@MikroTik] > /ping 192.168.1.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.1                                                  timeout
    1 192.168.1.1                                                  timeout
    2 192.168.1.1                                                  timeout
    sent=3 received=0 packet-loss=100%
```

泄漏的路由会在两个网络之间转发所有流量。若只允许其中一部分流量，在 `forward` 链中添加防火墙过滤规则，并在 `in-interface` 或 `out-interface` 中指定 VRF 接口（`cust-a`）。

### 使用 BGP VPN 进行动态泄漏 {#dynamic-leaking-with-bgp-vpn}

[`/routing/bgp/vpn`](/docs/cli-reference/routing/bgp/vpn) 使用导出路由目标导出 VRF 的路由，并导入其路由目标位于导入列表中的路由。在单台路由器上，这会在 VRF 之间复制路由，而无需 BGP 会话。BGP VPN 需要一个 BGP 实例。本例替换上一示例中的静态路由，并泄漏两个 VRF 的直连 IPv4 和 IPv6 网络：

```ros
/ip/route
remove [find dst-address=192.168.2.0/24 routing-table=cust-a]
remove [find dst-address=192.168.1.0/24 routing-table=cust-b]
/ipv6/address
add address=2001:db8:1::1/64 interface=ether3 advertise=no
add address=2001:db8:2::1/64 interface=ether4 advertise=no
/routing/bgp/instance
add name=bgp1 as=65000 router-id=172.16.1.2
/routing/bgp/vpn
add name=cust-a instance=bgp1 vrf=cust-a \
    route-distinguisher=65000:1 label-allocation-policy=per-vrf \
    export.redistribute=connected export.route-targets=65000:1 \
    import.route-targets=65000:2
add name=cust-b instance=bgp1 vrf=cust-b \
    route-distinguisher=65000:2 label-allocation-policy=per-vrf \
    export.redistribute=connected export.route-targets=65000:2 \
    import.route-targets=65000:1
```

现在每个 VRF 都拥有另一个 VRF 的网络，并以该 VRF 接口作为网关（标志 `y`）：

```text
[admin@MikroTik] > /ip/route/print where dst-address in 192.168.0.0/16
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, y - BGP-MPLS-VPN
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS     GATEWAY        ROUTING-TABLE  DISTANCE
DAc 192.168.1.0/24  ether3@cust-a  cust-a                0
DAy 192.168.2.0/24  cust-b@cust-b  cust-a              200
DAy 192.168.1.0/24  cust-a@cust-a  cust-b              200
DAc 192.168.2.0/24  ether4@cust-b  cust-b                0
```

```text
[admin@MikroTik] > /ipv6/route/print where dst-address in 2001:db8::/32
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, y - BGP-MPLS-VPN
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY        ROUTING-TABLE  DISTANCE
DAc 2001:db8:1::/64  ether3@cust-a  cust-a                0
DAy 2001:db8:2::/64  cust-b@cust-b  cust-a              200
DAy 2001:db8:1::/64  cust-a@cust-a  cust-b              200
DAc 2001:db8:2::/64  ether4@cust-b  cust-b                0
```

导入的路由携带其来源 VPN 的路由目标和路由标识符：

```text
[admin@MikroTik] > /routing/route/print detail where routing-table=cust-a && dst-address=192.168.2.0/24
Flags: A - ACTIVE; y - BGP-MPLS-VPN
Ay afi=ip contribution=active dst-address=192.168.2.0/24 routing-table=cust-a
   gateway=cust-b@cust-b immediate-gw=cust-b distance=200 scope=20
   target-scope=10 belongs-to="cust-a-cust-b-connected-export-import"
   bgp.ext-communities=rt:65000:2 .origin=incomplete
   route-distinguisher="65000:2" debug.fwp-ptr=0x20282660
```

只有 `export.redistribute` 中的路由类型会被导出：VRF 的静态默认路由保留在各自的 VRF 中。`cust-b` 中的主机可以到达 `cust-a` 中的主机和路由器地址：

```text
[admin@MikroTik] > /ping 192.168.1.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.1                                56  64 250us
    1 192.168.1.1                                56  64 334us
    2 192.168.1.1                                56  64 330us
    sent=3 received=3 packet-loss=0% min-rtt=250us avg-rtt=304us
   max-rtt=334us
```

## 两台 PE 路由器之间的 MPLS VPN {#mpls-vpn-between-two-pe-routers}

在本示例中，由两台运营商边缘路由器（PE1 和 PE2）组成的 MPLS 骨干网络连接客户 `cust-one` 的两个站点 CE1 和 CE2。从 PE 到客户路由器的链路位于 `cust-one` VRF 中。两台 PE 在骨干链路上运行 [LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp)，并通过其环回地址之间的 iBGP 以 VPNv4 路由的形式交换 VRF 路由。

```mermaid
graph LR
    ce1["<b>CE1</b><br />10.1.1.1"] ---|"cust-one<br />10.1.1.0/24"| pe1["<b>PE1</b><br />lo 10.5.5.2"]
    pe1 ---|"MPLS backbone<br />10.2.2.0/24"| pe2["<b>PE2</b><br />lo 10.5.5.3"]
    pe2 ---|"cust-one<br />10.3.3.0/24"| ce2["<b>CE2</b><br />10.3.3.4"]
```

**CE1**

```ros
/ip/address
add address=10.1.1.1/24 interface=ether2
/ip/route
add dst-address=10.3.3.0/24 gateway=10.1.1.2
```

**CE2**

```ros
/ip/address
add address=10.3.3.4/24 interface=ether2
/ip/route
add dst-address=10.1.1.0/24 gateway=10.3.3.3
```

**PE1**（`ether2` 连接 PE2，`ether3` 连接 CE1）

```ros
/ip/address
add address=10.5.5.2/32 interface=lo
add address=10.2.2.2/24 interface=ether2
add address=10.1.1.2/24 interface=ether3
/ip/route
add dst-address=10.5.5.3/32 gateway=10.2.2.3
/mpls/ldp
add afi=ip lsr-id=10.5.5.2 transport-addresses=10.5.5.2
/mpls/ldp/interface
add interface=ether2
/ip/vrf
add name=cust-one interfaces=ether3
/routing/bgp/instance
add name=bgp1 as=65000 router-id=10.5.5.2
/routing/bgp/connection
add name=to-pe2 instance=bgp1 remote.address=10.5.5.3 \
    local.address=10.5.5.2 local.role=ibgp afi=vpnv4
/routing/bgp/vpn
add name=cust-one instance=bgp1 vrf=cust-one \
    route-distinguisher=1.1.1.1:111 label-allocation-policy=per-vrf \
    import.route-targets=1.1.1.1:111 export.route-targets=1.1.1.1:111 \
    export.redistribute=connected
```

**PE2**（`ether2` 连接 PE1，`ether3` 连接 CE2）

```ros
/ip/address
add address=10.5.5.3/32 interface=lo
add address=10.2.2.3/24 interface=ether2
add address=10.3.3.3/24 interface=ether3
/ip/route
add dst-address=10.5.5.2/32 gateway=10.2.2.2
/mpls/ldp
add afi=ip lsr-id=10.5.5.3 transport-addresses=10.5.5.3
/mpls/ldp/interface
add interface=ether2
/ip/vrf
add name=cust-one interfaces=ether3
/routing/bgp/instance
add name=bgp1 as=65000 router-id=10.5.5.3
/routing/bgp/connection
add name=to-pe1 instance=bgp1 remote.address=10.5.5.2 \
    local.address=10.5.5.3 local.role=ibgp afi=vpnv4
/routing/bgp/vpn
add name=cust-one instance=bgp1 vrf=cust-one \
    route-distinguisher=1.1.1.2:111 label-allocation-policy=per-vrf \
    import.route-targets=1.1.1.1:111 export.route-targets=1.1.1.1:111 \
    export.redistribute=connected
```

在本示例中，使用指向对端 PE 环回地址的静态路由替代 IGP。在较大的骨干网中，应在 PE 与 P 路由器之间运行
[OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) 或其他 IGP，如 [LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) 页面所示。每个 PE
使用各自的路由区分符（每个站点一个，本页后文将说明），且两者使用相同的路由目标 1.1.1.1:111，因此每个 PE 都会导入对端 PE 的 `cust-one` 路由。

### 检查 MPLS VPN {#check-the-mpls-vpn}

BGP 会话承载 `vpnv4` 地址族：

```text
[admin@MikroTik] > /routing/bgp/session/print
Flags: E - ESTABLISHED
0  E name="to-pe2-1" instance=bgp1 remote.address=10.5.5.3 .as=65000
     .id=10.5.5.3 .capabilities=mp,rr,enhe,gr,as4 .afi=vpnv4 .messages=2
     .bytes=105 .eor="" local.role=ibgp .address=10.5.5.2 .as=65000
     .id=10.5.5.2 .cluster-id=10.5.5.2 .capabilities=mp,rr,enhe,gr,as4
     .afi=vpnv4 .messages=2 .bytes=105 .eor="" output.procid=20 input.procid=20
     ibgp multihop=yes hold-time=3m keepalive-time=1m uptime=29s130ms
     last-started=2026-12-02 10:56:11 prefix-count=1
```

PE1 上的 `cust-one` 表包含 CE1 的直连网络和从 PE2 学到的 CE2 网络（标志 `y`）：

```text
[admin@MikroTik] > /ip/route/print where routing-table=cust-one
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, y - BGP-MPLS-VPN
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS  GATEWAY          ROUTING-TABLE  DISTANCE
DAc 10.1.1.0/24  ether3@cust-one  cust-one              0
DAy 10.3.3.0/24  10.5.5.3         cust-one            200
```

VPNv4 路由位于 `main` 表中：一条是从 VRF 导出的本地网络，另一条是从 PE2 接收的远端网络。目的地址在 `&` 之后携带路由区分符，`label` 为 VPN 标签：

```text
[admin@MikroTik] > /routing/route/print detail where afi=vpnv4
Flags: A - ACTIVE; b - BGP, y - BGP-MPLS-VPN
Ay afi=vpnv4 contribution=active dst-address=10.1.1.0/24&1.1.1.1:111
   routing-table=main label=16 gateway=ether3@cust-one immediate-gw=ether3
   distance=200 scope=40 target-scope=30 belongs-to="cust-one-connected-export"
   .ext-communities=rt:1.1.1.1:111 .origin=incomplete debug.fwp-ptr=0x20282540

Ab afi=vpnv4 contribution=active dst-address=10.3.3.0/24&1.1.1.2:111
   routing-table=main label=16 gateway=10.5.5.3 immediate-gw=10.2.2.3%ether2
   distance=200 scope=40 target-scope=30 belongs-to="bgp-VPNv4-10.5.5.3"
   bgp.session=to-pe2-1 .ext-communities=rt:1.1.1.1:111 .local-pref=100
   .origin=incomplete debug.fwp-ptr=0x202825A0
```

10.3.3.0/24 路由被导入 `cust-one`，因为其扩展团体属性（`rt:1.1.1.1:111`）中的路由目标位于该 VPN 的 `import.route-targets` 中。CE1 可以访问 CE2，并且 traceroute 显示骨干跳上带有标签：

```text
[admin@MikroTik] > /ping 10.3.3.4 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 10.3.3.4                                   56  62 1ms983us
    1 10.3.3.4                                   56  62 3ms547us
    2 10.3.3.4                                   56  62 4ms97us
    sent=3 received=3 packet-loss=0% min-rtt=1ms983us avg-rtt=3ms209us
   max-rtt=4ms97us
```

```text
[admin@MikroTik] > /tool/traceroute 10.3.3.4 count=1
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV, STATUS
#  ADDRESS   LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV  STATUS
0  10.1.1.2  0%       1  1.3ms  1.3  1.3   1.3          0
1  10.2.2.3  0%       1  0.7ms  0.7  0.7   0.7          0  <MPLS:L=16,E=0>
2  10.3.3.4  0%       1  1.3ms  1.3  1.3   1.3          0
```

Traceroute 中的标签是该路由的 VPN 标签 16。PE2 为其环回地址（即 BGP 下一跳）宣告 implicit-null LDP 标签，因此 PE1 仅使用 VPN 标签发送数据包。仍需另一台 PE 环回地址的 LDP 标签映射：当在 PE1 上禁用 LDP 时，10.3.3.0/24 路由会保留在 `cust-one` 中，但 CE1 无法再到达 CE2。

### 按站点或按客户分配路由区分符 {#route-distinguisher-per-site-or-per-customer}

一个客户网络可以连接到多台 PE，例如一个拥有两条上联链路的站点。在本示例中，网络 10.12.0.0/24 连接到 PE1（`ether5`，10.12.0.1）和 PE2（10.12.0.2），两者均属于 `cust-one`。[路由区分符](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target) 可通过两种方式分配：

- 按客户：该 VPN 在每台 PE 上使用相同的路由区分符。
- 按站点：每台 PE 为该 VPN 使用各自的路由区分符。

使用相同的路由区分符时，两台 PE 导出相同的 VPNv4 路由 10.12.0.0/24&1.1.1.1:111。BGP 为其选择一条最佳路由，且每台 PE 都优先选择自己导出的路由。来自另一台 PE 的路由在 VPNv4 表中作为候选保留，不会被导入 VRF。当本地网络发生故障时，该 PE 撤销自己的路由，选择另一台 PE 的路由并将其导入 VRF。只有到那时，流量才能使用另一站点。当导出的路由是从 CE 学习到的 BGP 路由时，也会出现类似的选择过程，此时由 BGP 最佳路径选择从中挑选一条。

为每个站点配置一个路由区分符时，两条 VPNv4 路由具有不同的目的地（10.12.0.0/24&1.1.1.1:111 和 10.12.0.0/24&1.1.1.2:111）。两条路由都会保留，并都会导入 VRF，其中来自另一站点的路由作为候选与直连路由并列等待。示例中 PE1 和 PE2 分别使用 1.1.1.1:111 和 1.1.1.2:111，原因就在于按站点使用路由区分符。在两台 PE 上都将共享网络添加到 `cust-one`：

**PE1**

```ros
/ip/vrf
set [find name=cust-one] interfaces=ether3,ether5
/ip/address
add address=10.12.0.1/24 interface=ether5
```

**PE2**

```ros
/ip/vrf
set [find name=cust-one] interfaces=ether3,ether5
/ip/address
add address=10.12.0.2/24 interface=ether5
```

在 PE1 上，直连路由处于活动状态，而来自 PE2 的路由作为候选在 `cust-one` 中等待（标志为 `y`，不含 `A`）：

```text
[admin@MikroTik] > /ip/route/print where dst-address=10.12.0.0/24
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, y - BGP-MPLS-VPN
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS   GATEWAY          ROUTING-TABLE  DISTANCE
DAc 10.12.0.0/24  ether5@cust-one  cust-one              0
D y 10.12.0.0/24  10.5.5.3         cust-one            200
```

```text
[admin@MikroTik] > /routing/route/print detail where dst-address=10.12.0.0/24
Flags: A - ACTIVE; c - CONNECT, b - BGP, y - BGP-MPLS-VPN
Ac afi=ip contribution=active dst-address=10.12.0.0/24 routing-table=cust-one
   gateway=ether5@cust-one immediate-gw=ether5 distance=0 scope=10
   target-scope=5 belongs-to="connected"
   local-address=10.12.0.1%ether5@cust-one debug.fwp-ptr=0x20282660

 y afi=ip contribution=best-candidate dst-address=10.12.0.0/24
   routing-table=cust-one label=16 gateway=10.5.5.3
   immediate-gw=10.2.2.3%ether2 distance=200 scope=40 target-scope=30
   belongs-to="cust-one-bgp-VPNv4-10.5.5.3-import" bgp.session=to-pe2-1
   .ext-communities=rt:1.1.1.1:111 .local-pref=100 .origin=incomplete
   route-distinguisher="1.1.1.2:111" debug.fwp-ptr=0x20282600

Ay afi=vpnv4 contribution=active dst-address=10.12.0.0/24&1.1.1.1:111
   routing-table=main label=16 gateway=ether5@cust-one immediate-gw=ether5
   distance=200 scope=40 target-scope=30 belongs-to="cust-one-connected-export"
   .ext-communities=rt:1.1.1.1:111 .origin=incomplete debug.fwp-ptr=0x20282360

Ab afi=vpnv4 contribution=active dst-address=10.12.0.0/24&1.1.1.2:111
   routing-table=main label=16 gateway=10.5.5.3 immediate-gw=10.2.2.3%ether2
   distance=200 scope=40 target-scope=30 belongs-to="bgp-VPNv4-10.5.5.3"
   bgp.session=to-pe2-1 .ext-communities=rt:1.1.1.1:111 .local-pref=100
   .origin=incomplete debug.fwp-ptr=0x202825A0
```

如需影响最终使用哪条路由，请参阅[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)。

下一节会添加第二个客户，其 VPN 导入 `cust-one`。继续之前，请在两台 PE 上从 `cust-one` 中移除共享网络：

```ros
/ip/address
remove [find interface=ether5]
/ip/vrf
set [find name=cust-one] interfaces=ether3
```

### 在两个客户之间交换路由 {#exchange-routes-between-two-customers}

默认情况下，一个 VPN 的站点无法访问另一个 VPN：相互独立的路由可保证客户之间的隔离，并允许前缀重叠。在 VPN 之间交换路由会破坏这两点，但有时确实需要，例如在两个客户迁移到同一个网络的过程中。本示例承接双 PE 示例，在移除上一节的共享网络之后继续。PE2 增加第二个客户，即 `ether4` 上的 `cust-two`（10.4.4.0/24，CE3 位于 10.4.4.5），两个 VPN 互相导入对方的路由目标。

```mermaid
graph LR
    ce1["<b>CE1, cust-one</b><br />10.1.1.1"] ---|"cust-one<br />10.1.1.0/24"| pe1["<b>PE1</b><br />lo 10.5.5.2"]
    pe1 ---|"MPLS backbone<br />10.2.2.0/24"| pe2["<b>PE2</b><br />lo 10.5.5.3"]
    pe2 ---|"cust-one<br />10.3.3.0/24"| ce2["<b>CE2, cust-one</b><br />10.3.3.4"]
    pe2 ---|"cust-two<br />10.4.4.0/24"| ce3["<b>CE3, cust-two</b><br />10.4.4.5"]
```

**PE1**

```ros
/routing/bgp/vpn
set [find name=cust-one] import.route-targets=1.1.1.1:111,2.2.2.2:222
```

**PE2**

```ros
/ip/address
add address=10.4.4.3/24 interface=ether4
/ip/vrf
add name=cust-two interfaces=ether4
/routing/bgp/vpn
set [find name=cust-one] import.route-targets=1.1.1.1:111,2.2.2.2:222
add name=cust-two instance=bgp1 vrf=cust-two \
    route-distinguisher=2.2.2.2:222 label-allocation-policy=per-vrf \
    import.route-targets=1.1.1.1:111,2.2.2.2:222 \
    export.route-targets=2.2.2.2:222 export.redistribute=connected
```

**CE1**

```ros
/ip/route
add dst-address=10.4.4.0/24 gateway=10.1.1.2
```

**CE2**

```ros
/ip/route
add dst-address=10.4.4.0/24 gateway=10.3.3.3
```

**CE3**

```ros
/ip/address
add address=10.4.4.5/24 interface=ether2
/ip/route
add dst-address=10.1.1.0/24 gateway=10.4.4.3
add dst-address=10.3.3.0/24 gateway=10.4.4.3
```

现在，PE2 上的两个 VRF 表都包含两个客户的网络：

```text
[admin@MikroTik] > /ip/route/print where routing-table~"cust"
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, y - BGP-MPLS-VPN
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS  GATEWAY            ROUTING-TABLE  DISTANCE
DAy 10.1.1.0/24  10.5.5.2           cust-one            200
DAc 10.3.3.0/24  ether3@cust-one    cust-one              0
DAy 10.4.4.0/24  cust-two@cust-two  cust-one            200
DAy 10.1.1.0/24  10.5.5.2           cust-two            200
DAy 10.3.3.0/24  cust-one@cust-one  cust-two            200
DAc 10.4.4.0/24  ether4@cust-two    cust-two              0
```

10.1.1.0/24 来自 PE1，并被导入到两个表中。10.3.3.0/24 和 10.4.4.0/24 各自连接在一个表中，并被导入到另一个表：PE2 将它们导出到其本地 VPNv4 表，并按路由目标再次导入。此类路由以 VRF 接口作为网关，且没有 BGP 会话属性：

```text
[admin@MikroTik] > /routing/route/print detail where routing-table=cust-one && dst-address=10.4.4.0/24
Flags: A - ACTIVE; y - BGP-MPLS-VPN
Ay afi=ip contribution=active dst-address=10.4.4.0/24 routing-table=cust-one
   gateway=cust-two@cust-two immediate-gw=cust-two distance=200 scope=20
   target-scope=10 belongs-to="cust-one-cust-two-connected-export-import"
   bgp.ext-communities=rt:2.2.2.2:222 .origin=incomplete
   route-distinguisher="2.2.2.2:222" debug.fwp-ptr=0x202C27E0
```

`cust-one` 的 CE1 可到达 `cust-two` 的 CE3：

```text
[admin@MikroTik] > /ping 10.4.4.5 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 10.4.4.5                                   56  62 1ms355us
    1 10.4.4.5                                   56  62 2ms490us
    2 10.4.4.5                                   56  62 1ms18us
    sent=3 received=3 packet-loss=0% min-rtt=1ms18us avg-rtt=1ms621us
   max-rtt=2ms490us
```

### 与 Cisco PE 互通 {#interoperate-with-a-cisco-pe}

PE2 可以是 Cisco 路由器。以下 Cisco 配置与 PE1 的 `cust-one` VPN 相匹配。该配置使用路由区分符 1.1.1.1:111 和路由目标 1.1.1.1:111，并通告 `FastEthernet1/0` 上连接的网络 10.3.3.0/24。路由区分符不必与 PE1 的一致：与 RouterOS PE2 一样，每个站点使用单独的路由区分符即可。路由目标必须一致。

```text
ip vrf cust-one
rd 1.1.1.1:111
route-target export 1.1.1.1:111
route-target import 1.1.1.1:111
exit

interface Loopback0
ip address 10.5.5.3 255.255.255.255

mpls ldp router-id Loopback0 force
mpls label protocol ldp

interface FastEthernet0/0
ip address 10.2.2.3 255.255.255.0
mpls ip

interface FastEthernet1/0
ip vrf forwarding cust-one
ip address 10.3.3.3 255.255.255.0

router bgp 65000
neighbor 10.5.5.2 remote-as 65000
neighbor 10.5.5.2 update-source Loopback0
address-family vpnv4
neighbor 10.5.5.2 activate
neighbor 10.5.5.2 send-community both
exit-address-family
address-family ipv4 vrf cust-one
redistribute connected
exit-address-family

ip route 10.5.5.2 255.255.255.255 10.2.2.2
```

Cisco PE 上的 VPNv4 和 VRF 表：

```text
PE2#show ip bgp vpnv4 all
BGP table version is 5, local router ID is 10.5.5.3
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
r RIB-failure, S Stale
Origin codes: i - IGP, e - EGP, ? - incomplete
Network Next Hop Metric LocPrf Weight Path
Route Distinguisher: 1.1.1.1:111 (default for vrf cust-one)
*>i10.1.1.0/24 10.5.5.2 100 0 ?
*> 10.3.3.0/24 0.0.0.0 0 32768 ?

PE2#show ip route vrf cust-one
Routing Table: cust-one
Codes: C - connected, S - static, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2
i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
ia - IS-IS inter area, * - candidate default, U - per-user static route
o - ODR, P - periodic downloaded static route

Gateway of last resort is not set
10.0.0.0/24 is subnetted, 1 subnets
B 10.1.1.0 [200/0] via 10.5.5.2, 00:05:33
10.0.0.0/24 is subnetted, 1 subnets
C 10.3.3.0 is directly connected, FastEthernet1/0
```

对于第二个客户，Cisco 配置会添加 `cust-two` VRF 以及跨客户路由目标：

```text
ip vrf cust-one
rd 1.1.1.1:111
route-target export 1.1.1.1:111
route-target import 1.1.1.1:111
route-target import 2.2.2.2:222
exit

ip vrf cust-two
rd 2.2.2.2:222
route-target export 2.2.2.2:222
route-target import 1.1.1.1:111
route-target import 2.2.2.2:222
exit

interface FastEthernet2/0
ip vrf forwarding cust-two
ip address 10.4.4.3 255.255.255.0

router bgp 65000
address-family ipv4 vrf cust-two
redistribute connected
exit-address-family
```

## 技术细节 {#technical-details}

### VRF interface

每个 VRF 都会添加一个类型为 `vrf`、以该 VRF 名称命名的接口。它是通往该 VRF 的路由的网关（`cust-a@cust-a`），是防火墙过滤规则针对该 VRF 端口流量在 `in-interface` 和 `out-interface` 中匹配的接口，也是 BGP VPN 从同一路由器上的另一个 VRF 导入的路由的网关。

### 硬件卸载 {#hardware-offloading}

在支持 L3 硬件卸载的设备上，VRF 路由可以卸载：请参阅[硬件卸载的 VRF](/docs/bridging-and-switching/l3-hardware-offloading#hardware-offloaded-vrf)。

## References

- [RFC 4364：BGP/MPLS IP 虚拟专用网络（VPN）](https://www.rfc-editor.org/rfc/rfc4364)
- Luc De Ghein，*MPLS Fundamentals*，第 7 章，Cisco Press，2006。

有关所有属性，请参阅 [`/ip/vrf`](/docs/user-guides/routing-and-networking-protocols/vrf) 和 [`/routing/bgp/vpn`](/docs/cli-reference/routing/bgp/vpn) 的 CLI 参考。
