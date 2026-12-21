---
sidebar_key: "virtual-private-networks/eoip"
sidebar_position: 2
title: "EoIP"
description: "MikroTik RouterOS 中的 Ethernet over IP (EoIP) 是一种二层隧道协议，它在 GRE 数据包内承载两个路由器之间的完整以太网帧，从而将同一个广播域扩展到任意 IP 网络之上，并支持网桥、隧道上的 RSTP、MAC 地址控制、可选的 IPsec 加密以及两端匹配的 tunnel-id。"
tags:
  - 'eoip'
  - 'bridging'
source: https://manual.mikrotik.com/docs/virtual-private-networks/eoip
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

EoIP（Ethernet over IP）是一种 MikroTik RouterOS 协议，用于在两台路由器之间通过 IP 网络创建以太网隧道。它基于 GRE 封装（RFC 1701 和 RFC 1702），通过路由式 IP 基础设施传输完整的以太网帧，从而在远程站点之间有效地扩展一个二层网络。EoIP 使用其自己的 GRE 协议类型，因此 EoIP 隧道不会与通用 GRE 或 Ethernet-over-GRE 隧道互通。EoIP 是 MikroTik 的协议，未发布规范。其他一些系统包含各自非官方的实现，例如 OpenBSD 中的 `eoip` 接口；MikroTik 不维护这些实现，也不保证与之兼容。

EoIP 隧道接口在 RouterOS 中显示为虚拟以太网接口。将其加入网桥后，它会转发所有以太网流量——广播、组播和非 IP 协议——就如同两端点通过物理以太网链路连接一样。RouterOS 通过任意 IP 传输（直连链路或互联网）连接两个端点，因此 EoIP 通常用于跨路由网络或无线链路桥接 LAN 网段，并与 IPsec 结合时用于跨加密隧道扩展 LAN。

EoIP 在 [`/interface/eoip`](/docs/virtual-private-networks/eoip)（基于 IPv4）和 [`/interface/eoipv6`](/docs/cli-reference/interface/eoipv6)（基于 IPv6）菜单中配置。

## 隧道工作原理 {#how-the-tunnel-works}

在 IPv4 上，路由器会将整个以太网帧（目的 MAC 地址、源 MAC 地址、EtherType 和载荷）封装到 GRE 数据包（外层 IP 协议 47）中，并发送到远端隧道端点。接收方路由器对其进行解封装，并将原始帧注入本地网桥。隧道承载对端网桥发送的任何内容：广播、ARP、RSTP 及其他协议帧都会穿过隧道，因此被桥接的网络表现得如同一个以太网段。

基于 IPv6 的 EoIP（`/interface/eoipv6`）使用不同的封装方式，而非 GRE：以太网帧前有一个携带隧道 ID 的 2 字节头部，整体封装在下一头部为 97（EtherIP）的 IPv6 数据包中。该头部布局与标准 EtherIP（RFC 3378）不同，因此 EoIPv6 隧道无法与标准 EtherIP 隧道或承载于 IPv6 中的基于 GRE 的 EoIP 互通。

在远端做出应答后，路由器将该隧道视为 **运行中**（`R` 标志）。Keepalive 用于维持该状态：路由器每隔一个 keepalive 间隔探测远端，当对端在 `interval × retries` 时间内不应答时，运行标志会被移除。Keepalive 默认启用（`10s,10`）；最小间隔为 1 秒，将间隔设置为禁用值（`0,0`、`off`、`none`）会被拒绝。可以通过取消设置 `keepalive` 属性来关闭它（IPv4 隧道使用 `/interface/eoip/unset <name> keepalive`，`/interface/eoipv6` 上同理）——关闭 keepalive 后，即使对端停止应答，运行标志也不会被移除。如需更快的故障切换，请缩短间隔：使用 `keepalive=1s,2` 时，失效对端会在约两秒内被检测到。

每条隧道由 `tunnel-id`（0 到 65535 之间的任意值）标识。两端必须使用相同的 `tunnel-id` 才能传输流量——携带不同 id 的隧道帧和 keepalive 会被路由器丢弃。id 不匹配时不会出现运行标志；当运行中的隧道某一端的 id 发生变化时，该标志会在 `interval × retries` 之后被移除。关闭 keepalive 后，无论 id 如何，运行标志都会保持。

:::tip
EoIP 会为其发送的每个隧道帧增加 42 字节（8 字节带密钥的 GRE 头、14 字节内层以太网头、20 字节外层 IP 头）。使用默认的 `mtu=auto` 时，路由器会相应计算隧道大小：在 1500 字节路径上，EoIP over IPv4 的 `actual-mtu` 为 1458。EoIP over IPv6 增加 56 字节（2 字节 EoIPv6 头、14 字节内层以太网头、40 字节 IPv6 头），因此其 `actual-mtu` 为 1444。两种情况下 `l2mtu` 均保持为 65535。使用默认的 `dont-fragment=no` 时，大于路径可不分片承载的帧会在外层数据包上被拆分为 IP 分片（若 `dont-fragment=inherit` 且设置了 DF 位，则该帧会被丢弃）。网桥转发的帧最大可达 `l2mtu`（65535），因此超大帧会到达隧道并在外层数据包上被分片——应确保底层路径 MTU 足够大，能承载你桥接的帧，并且在巨型帧或全尺寸帧必须穿越隧道时，避免依赖分片。
:::

所有 EoIP 属性均在 [`/interface/eoip`](/docs/virtual-private-networks/eoip) 和 [`/interface/eoipv6`](/docs/cli-reference/interface/eoipv6) CLI 参考中说明。

## MAC 地址 {#mac-addresses}

为网桥上的每个隧道分配独立的 MAC 地址——生成树和 MAC 学习假设每个网桥端口都有不同的 MAC 地址。隧道的 MAC 地址自动生成为本地管理地址（例如 `FE:...`），RouterOS 也接受你设置的任何值。自动生成的地址无法保证在路由器之间唯一，因此在桥接环境中使用多个隧道时，请为每个隧道分配一个自己指定的不同地址：

```ros
/interface/eoip/set eoip-main mac-address=02:00:5E:80:00:01
```

为自己指定的地址设置本地管理位（第一个字节的第二位，如 `02:...`）；IANA 保留范围 **00:00:5E:80:00:00 - 00:00:5E:FF:FF:FF** 专用于此类私有单播地址。更改运行中隧道的 MAC 会短暂清除 running 标志，直到远端再次响应。

## Encrypting the tunnel

在两端设置 `ipsec-secret`，以预共享密钥加密隧道——RouterOS 随后会自动为该隧道创建动态 IPsec 对等体和策略。

在 `/interface/eoip`（IPv4）上，IPsec 和 fast path 互斥：请先在隧道上设置 `allow-fast-path=no`，否则路由器会拒绝 `ipsec-secret` 值。仅移除密钥并不会重新启用 fast path——该限制会一直保留，直到删除隧道（同时也会移除动态 IPsec 对象）。`/interface/eoipv6` 没有 `allow-fast-path` 属性，因此无需该步骤即可使用 IPsec。

## 示例：通过无线链路桥接两个站点 {#example-bridge-two-sites-over-a-wireless-link}

本示例通过无线点对点链路桥接两个站点的 LAN，使两个站点共享同一个二层广播域。无线站点无法直接桥接；如果不使用 WDS，在无线链路上建立 EoIP 隧道即可达到相同效果。

![EoIP tunnel between two routers](/img/f10b94c88193db8a.webp)

假设路由器之间的无线链路已建立——此处仅展示 EoIP 和桥接配置。相同的命令适用于路由器之间的任意 IP 链路，无论是有线链路还是经由互联网的链路。

在 AP 路由器上创建 EoIP 隧道：

```ros
/interface/eoip/add name=eoip-remote remote-address=10.0.0.2 tunnel-id=1
```

名称可任意指定（AP 上为 `eoip-remote`，station 上为 `eoip-main`）——关键在于两个 `tunnel-id` 必须一致，且各自的 `remote-address` 指向另一台路由器。

验证隧道已创建——远端响应后即出现 `R` 标志：

```ros
/interface/eoip/print
```

运行中的隧道输出如下所示（注意 `R` 标志、1500 字节路径上的 `mtu=auto` 与 `actual-mtu=1458`，以及本地管理的 `FE:...` MAC）：

```text
Flags: R - RUNNING
0 R name="eoip-remote" mtu=auto actual-mtu=1458 l2mtu=65535
    mac-address=FE:7D:4A:93:14:56 arp=enabled arp-timeout=auto arp-accept=no
    loop-protect=default loop-protect-status=off loop-protect-send-interval=5s
    loop-protect-disable-time=5m local-address=0.0.0.0 remote-address=10.0.0.2
    tunnel-id=1 keepalive=10s,10 dscp=inherit clamp-tcp-mss=yes
    dont-fragment=no allow-fast-path=yes
```

在 station 路由器上创建匹配的隧道——`tunnel-id` 和 `remote-address` 必须指向另一端：

```ros
/interface/eoip/add name=eoip-main remote-address=10.0.0.1 tunnel-id=1
```

将本地接口与 EoIP 隧道桥接。检查每台路由器上哪个网桥已承载 LAN 端口：

```ros
/interface/bridge/port/print
```

在 AP 路由器上，将 EoIP 接口添加到承载本地 LAN 的网桥——RouterOS 默认配置中已存在这样一个网桥：

```ros
/interface/bridge/port/add bridge=bridge1 interface=eoip-remote
```

在 station 路由器上，将 EoIP 隧道添加到同一个 LAN 网桥：

```ros
/interface/bridge/port/add bridge=bridge1 interface=eoip-main
```

:::note
在 RouterOS 默认配置中，所有 LAN 端口都已加入默认网桥，因此 EoIP 隧道只需加入该网桥——一个接口只能属于一个网桥，所以不要为它再创建第二个网桥。如果路由器是从空配置开始，则创建网桥，并将 LAN 端口和 EoIP 隧道都添加到其中：

```ros
/interface/bridge/add name=bridge1
/interface/bridge/port/add bridge=bridge1 interface=ether2
/interface/bridge/port/add bridge=bridge1 interface=eoip-main
```

当两个站点共用同一个广播域后，只能有一台路由器充当 DHCP Server 和网关——RouterOS 默认配置会在其 LAN 网桥上运行 DHCP Server，因此在第二台路由器上将其禁用。
:::

两个站点现在位于同一个二层广播域中。通过为两端的网桥分配同一子网中的地址，并跨隧道执行 Ping 进行验证——在 AP 路由器上：

```ros
/ip/address/add address=10.1.1.10/24 interface=bridge1
```

以及在 station 路由器上：

```ros
/ip/address/add address=10.1.1.11/24 interface=bridge1
```

从 station 路由器向 AP 路由器的网桥地址执行 Ping，该 Ping 会经由隧道传输：

```ros
/ping 10.1.1.10
```

## 示例：通过 IPv6 桥接两个站点 {#example-bridge-two-sites-over-ipv6}

此示例用于桥接两个站点的 LAN，这两个站点仅通过 IPv6 连接互联网，例如当 ISP 不提供公网 IPv4 地址时。隧道运行在 IPv6 之上（`/interface/eoipv6`），并承载 IPv4 LAN `192.168.88.0/24`，因此两个站点共享同一个二层网络。

两台路由器均运行默认配置。每台路由器都有一个对端站点可访问的全局 IPv6 地址：Site1 为 **2001:db8:1::1**，Site2 为 **2001:db8:2::1**。使用 `/ipv6/address/print` 检查这些地址，并替换为你自己的地址。

在 Site1 路由器上创建隧道，并将其加入 LAN 网桥：

```ros
/interface/eoipv6/add name=eoip-site2 local-address=2001:db8:1::1 \
    remote-address=2001:db8:2::1 tunnel-id=10
/interface/bridge/port/add bridge=bridge interface=eoip-site2
```

在 Site2 路由器上，先关闭默认的 DHCP Server，并将路由器移动到同一子网中的另一个地址。网桥将两个 LAN 连接起来后，Site1 路由器是唯一的 DHCP 服务器和网关：

```ros
/ip/dhcp-server/disable [find interface=bridge]
/ip/address/set [find address="192.168.88.1/24"] address=192.168.88.2/24
```

然后在 Site2 路由器上创建对应的隧道。两端的 `tunnel-id` 相同，每个 `remote-address` 指向另一台路由器：

```ros
/interface/eoipv6/add name=eoip-site1 local-address=2001:db8:2::1 \
    remote-address=2001:db8:1::1 tunnel-id=10
/interface/bridge/port/add bridge=bridge interface=eoip-site1
```

默认防火墙无需更改。两端都会发送 keepalive，防火墙会将远端发送的数据包视为路由器自身所发起连接的应答而予以接受。

在 Site1 路由器上检查隧道。`R` 标志表示远端有应答，在 1500 字节路径上 `actual-mtu` 为 1444：

```ros
/interface/eoipv6/print where name=eoip-site2
```

```text
Flags: R - RUNNING
0 R name="eoip-site2" mtu=auto actual-mtu=1444 l2mtu=65535
    mac-address=FE:72:17:C2:ED:9D arp=enabled arp-timeout=auto arp-accept=no
    loop-protect=default loop-protect-status=off loop-protect-send-interval=5s
    loop-protect-disable-time=5m local-address=2001:db8:1::1
    remote-address=2001:db8:2::1 tunnel-id=10 keepalive=10s,10 dscp=inherit
    clamp-tcp-mss=yes dont-fragment=no
```

然后从 Site1 路由器 Ping Site2 路由器的 LAN 地址。Ping 会经过隧道：

```ros
/ping 192.168.88.2 count=3
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 192.168.88.2                               56  64 465us     
    1 192.168.88.2                               56  64 309us     
    2 192.168.88.2                               56  64 389us     
    sent=3 received=3 packet-loss=0% min-rtt=309us avg-rtt=387us 
   max-rtt=465us 
```

如果 ISP 可以更改站点的 IPv6 地址，请将 `remote-address` 设置为带有 AAAA 记录的 DNS 名称，该记录会跟随该地址。路由器会解析该名称，在 `current-remote-address` 中显示该地址，并在记录发生变化时跟随更新。`/interface/eoip` 的 `remote-address` 也接受 DNS 名称。

## 故障排除 {#troubleshooting}

- **隧道没有 running 标志。** 对端未应答：使用 `/ping <remote-address>` 检查隧道端点是否可达，确认隧道在两台路由器上都存在，并且 `local-address` 设置正确。只有在对端响应后，running 标志才会出现。常见原因是两端的 `tunnel-id` 值不匹配，因为携带不同 id 的 keepalive 会被丢弃：检查两台路由器上的 `tunnel-id`（`/interface/eoip/print`，有效值为 0 到 65535）并使之一致。同时检查端点之间没有任何规则过滤 IP 协议 47（GRE），或 EoIPv6 的 IP 协议 97，并确认隧道流量未被 NAT。
- **running 标志已启用，但没有任何流量通过。** 关闭 keepalive 后，即使 `tunnel-id` 值不匹配，running 标志也会保持启用，因此请在两台路由器上比较这两个值。
- **大流量停滞或消失。** 如果端点之间的路径无法在不分片的情况下承载全尺寸帧，隧道会对封装后的外层数据包进行分片，而某些路径会丢弃分片或将其重新排序。尽可能提高路径 MTU（例如在连接链路上使用巨型帧），并避免将隧道尺寸设置得超过路径 MTU。
- **VLAN 标签在大流量带标签流量下表现异常。** 在 MTU 紧张的路径上，带标签的 VLAN 帧会在 EoIP 开销之上再增加 4 字节，并且在某些情况下 MSS clamp 不适用于带标签的流量，因此隧道上的大型 TCP 连接可能停滞。仅在路径 MTU 有足够空间容纳这些额外字节的链路上承载带标签流量，或在端点处降低 MSS。
- **网桥上出现重复、震荡或环路。** 网桥化的隧道共享同一个 L2 域，因此每条隧道都需要自己的 MAC 地址；当多条隧道被桥接在一起时，生成树（RSTP）必须能够破除环路——它默认通过隧道运行，因此不要禁用它。
