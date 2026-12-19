---
sidebar_key: "virtual-private-networks/gre"
sidebar_position: 3
title: "GRE"
description: "通用路由封装（GRE）是一种隧道协议，在 RouterOS 中将 IP 封装于 IP 之上，形成虚拟点对点链路，并支持 keepalive 监测、MTU 和 MSS 处理、DSCP 设置以及用于加密隧道的可选 IPsec-secret。"
tags:
  - 'gre'
source: https://manual.mikrotik.com/docs/virtual-private-networks/gre
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:11:35.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Generic Routing Encapsulation（GRE）是一种隧道协议，最初由 Cisco 开发，用于在 IP 网络上封装多种网络层协议。它在隧道端点之间创建虚拟点对点链路，使不同协议的流量能够跨路由基础设施传输。

在 RouterOS 中，GRE 以虚拟接口的形式实现，位于 [`/interface/gre`](/docs/virtual-private-networks/gre)（基于 IPv4）和 [`/interface/gre6`](/docs/cli-reference/interface/gre6)（基于 IPv6）菜单中。这些接口是路由式（三层）隧道：GRE 隧道在两个端点之间仅传输 IP 和 IPv6 数据包。如需在 IP 网络上实现二层连接（桥接以太网帧），请改用 [EoIP](/docs/virtual-private-networks/eoip)。

## 隧道工作原理 {#how-the-tunnel-works}

GRE 是无状态隧道，其行为与 [IPIP](/docs/virtual-private-networks/ipip) 和 EoIP 类似。端点之间不维护会话状态：即使远端变得不可达，路由器仍会继续向远端转发数据包，而隧道流量会被丢弃，直到连接恢复或隧道被重新配置。

当远端至少响应一次后，路由器即认为该隧道处于 **running** 状态（`R` 标志）。此后由 keepalive 监视远端：路由器每隔一个 keepalive 间隔向 remote-address 发送 GRE echo 探测包，并在隧道处于运行状态期间应答远端的探测包。keepalive 默认启用（`10s,10`，即间隔 10 秒、重试 10 次），该间隔最短可设为 1 秒以实现更快检测（设为 0 秒会被拒绝）。如果远端不再应答探测包，路由器会在配置的时间与重试次数之后移除 running 标志——使用默认值时约为 100 秒，缩短间隔则更快——在远端再次应答之前，隧道流量会被丢弃。若未启用 keepalive（未设置），则没有任何机制会移除 running 标志，因此指向不可达远端的隧道会一直保持 running 状态。如果自动故障切换需要响应失效的隧道，请监视 running 标志（其移除遵循 keepalive 超时）或直接探测远端。

:::tip
GRE 隧道会带来每个数据包的开销：在 IPv4 上为 24 字节（4 字节 GRE 头部 + 20 字节 IP 头部），在 IPv6 上为 44 字节（4 字节 GRE 头部 + 40 字节 IPv6 头部）。使用默认的 `mtu=auto` 时，路由器会自动相应地设置隧道 MTU —— 在 1500 字节的接口上，GRE over IPv4 的 `actual-mtu` 为 1476，GRE over IPv6 为 1456。该隧道仅承载 IP 和 IPv6 数据包（EtherType 0x0800 和 0x86DD）。当 GRE 隧道用作路由网关时，不要使用“Check gateway”选项 `arp`。
:::

所有 GRE 属性均在 [`/interface/gre`](/docs/virtual-private-networks/gre) 和 [`/interface/gre6`](/docs/cli-reference/interface/gre6) CLI 参考中介绍。

## 示例：连接两个站点 {#example-connect-two-sites}

该示例通过 GRE 隧道经互联网连接两个站点，并为每个站点提供对另一站点本地网络的第 3 层访问。

![GRE tunnel between two sites](/img/6412953c9c3ec94f.webp)

**Site1** 的本地网络为 **10.1.101.0/24**，**Site2** 的本地网络为 **10.1.202.0/24**。隧道端点是路由器的公网地址，此处为 **192.168.80.1**（Site1）和 **192.168.90.1**（Site2）——请替换为你自己的路由器互联网地址。

在 Site1 路由器上创建隧道：

```ros
/interface/gre/add name=myGre \
    remote-address=192.168.90.1 local-address=192.168.80.1
```

在 Site2 路由器上：

```ros
/interface/gre/add name=myGre \
    remote-address=192.168.80.1 local-address=192.168.90.1
```

:::note
示例将 keepalive 保留为默认值（`10s,10`）。远端响应后，隧道会显示 running 标志，并在远端持续响应探测期间保持该标志。GRE 是无状态的：如果一端变得不可达，running 标志会在 keepalive 超时后（默认情况下约为 100 s）被移除，并且在远端再次可达之前，进入隧道的流量会被丢弃。
:::

隧道两端现已建立，但需要地址才能通过隧道进行路由。请为隧道两端分配私有地址范围内的地址，并添加指向远端站点本地网络的路由。在 Site1 路由器上执行：

```ros
/ip/address/add address=172.16.1.1/30 interface=myGre
/ip/route/add dst-address=10.1.202.0/24 gateway=172.16.1.2
```

在 Site2 路由器上执行：

```ros
/ip/address/add address=172.16.1.2/30 interface=myGre
/ip/route/add dst-address=10.1.101.0/24 gateway=172.16.1.1
```

至此，两个站点已通过 GRE 隧道实现三层连通。请进行端到端验证：对远端隧道地址的 Ping 必须得到响应，且隧道在两端都必须显示 `R` 标志：

```ros
/ping 172.16.1.2
/interface/gre/print where name=myGre
```

## 示例：通过 IPv6 连接 IPv4 网络 {#example-connect-ipv4-networks-over-ipv6}

此示例连接两个站点的 IPv4 LAN，这两个站点都只有 IPv6 互联网连接，例如 ISP 不提供公网 IPv4 地址时。隧道通过 IPv6（`/interface/gre6`）运行，并在站点之间传输 IPv4。

两台路由器均运行默认配置。**Site1** 的 LAN 为 **192.168.1.0/24**，**Site2** 的 LAN 为 **192.168.2.0/24**。每台路由器都有一个对方站点可访问的全局 IPv6 地址：Site1 为 **2001:db8:1::1**，Site2 为 **2001:db8:2::1**。使用 `/ipv6/address/print` 检查地址，并替换为你自己的地址。

在 Site1 路由器上创建隧道，为其分配地址，并将 Site2 的 LAN 路由到隧道中：

```ros
/interface/gre6/add name=gre-site2 local-address=2001:db8:1::1 \
    remote-address=2001:db8:2::1
/ip/address/add address=172.16.1.1/30 interface=gre-site2
/ip/route/add dst-address=192.168.2.0/24 gateway=172.16.1.2
```

在 Site2 路由器上执行相反方向的操作：

```ros
/interface/gre6/add name=gre-site1 local-address=2001:db8:2::1 \
    remote-address=2001:db8:1::1
/ip/address/add address=172.16.1.2/30 interface=gre-site1
/ip/route/add dst-address=192.168.1.0/24 gateway=172.16.1.1
```

默认防火墙无需更改。两端都会发送 keepalive，防火墙会将远端发来的 GRE 数据包视为对本路由器所发起连接的应答。隧道接口不在 `WAN` 也不在 `LAN` 接口列表中。因此，默认防火墙会双向转发两个 LAN 之间的新建连接，远端站点可以 Ping 通本路由器，但无法连接其服务，例如 WinBox。

在 Site1 路由器上检查隧道。`R` 标志表示远端有应答，在 1500 字节路径上 `actual-mtu` 为 1456：

```ros
/interface/gre6/print where name=gre-site2
```

```text
Flags: R - RUNNING
0 R name="gre-site2" mtu=auto actual-mtu=1456 local-address=2001:db8:1::1
    remote-address=2001:db8:2::1 keepalive=10s,10 clamp-tcp-mss=yes
    dont-fragment=no
```

然后从 Site1 的 LAN 地址 Ping Site2 路由器的 LAN 地址：

```ros
/ping 192.168.2.1 src-address=192.168.1.1 count=3
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 192.168.2.1                                56  64 312us     
    1 192.168.2.1                                56  64 322us     
    2 192.168.2.1                                56  64 378us     
    sent=3 received=3 packet-loss=0% min-rtt=312us avg-rtt=337us 
   max-rtt=378us 
```

要从 Site2 的 LAN 管理 Site1 路由器，请在 Site1 路由器上将隧道添加到 `LAN` 列表。这样路由器就会将远端站点视为自己的 LAN：

```ros
/interface/list/member/add list=LAN interface=gre-site2
```

如果 ISP 可以更改站点的 IPv6 地址，将 `remote-address` 设置为带 AAAA 记录的 DNS 名称，该记录会跟随地址变化。路由器会解析该名称，在 `current-remote-address` 中显示地址，并在记录变化时跟随更新。

## 故障排除 {#troubleshooting}

- **隧道没有 running 标志。** 远端尚未响应。使用 `/ping <remote-address>` 检查隧道端点是否可达，检查远端路由器是否有匹配的隧道并将 `remote-address` 指向回本端，以及检查隧道的 `local-address` 是否设置正确。只有在远端响应后，running 标志才会出现。
- **通过隧道的流量丢失。** GRE 是无状态的：当远端不可达时，路由器会继续将隧道流量发送到隧道中，这些流量会被丢弃。检查 `remote-address` 的可达性，并将隧道的 `actual-mtu` 与站点之间的路径 MTU 进行比较（MTU 不匹配会丢弃过大的数据包）。
- **隧道已建立，但站点之间没有流量通过。** 站点之间的 WAN 防火墙必须允许两个隧道端点之间的 GRE（IP 协议 47）——如果隧道配置了 `ipsec-secret`，还必须允许 IPsec 端口——并且隧道流量不得经过 NAT。
- **远端地址已更改。** 更新另一端的 `remote-address`，或将其设置为跟随该地址的 DNS 名称。路由器会解析该名称，并在 `current-remote-address` 中显示该地址。
- **非 IP 流量无法通过。** GRE 是路由隧道，仅承载 IP 和 IPv6 数据包。要通过 IP 网络桥接以太网帧，请使用 [EoIP](/docs/virtual-private-networks/eoip)。
