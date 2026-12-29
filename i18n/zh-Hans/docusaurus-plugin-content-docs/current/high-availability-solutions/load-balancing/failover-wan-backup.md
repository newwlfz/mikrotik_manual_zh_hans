---
sidebar_key: "high-availability-solutions/load-balancing/failover-wan-backup"
sidebar_position: 1
title: "故障转移（WAN 备份）"
description: "RouterOS 中的 WAN 故障转移：当第一条互联网链路发生故障时使用第二条互联网链路，通过 check-gateway 检查链路，使用递归路由检测提供商网关之后的故障，并查看当前正在使用哪条链路。"
tags:
  - 'failover'
source: https://manual.mikrotik.com/docs/high-availability-solutions/load-balancing/failover-wan-backup
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "故障转移（WAN 备份）"
---

配备两条互联网链路的路由器可以在第一条链路故障时使用第二条链路。本页介绍仅通过路由实现该功能的两种方法：

- 检查每个运营商的网关。此方法简单，但无法发现运营商网络内部的故障。
- 通过递归路由，经每条链路检查互联网上的主机。此方法还能发现网关后方的故障。

![A router with a LAN and two links to two internet providers](/img/e885236b5be34b63.webp)

在示例中，第一个运营商（ISP1）位于 `ether1`，网关为 10.111.0.1；第二个运营商（ISP2）位于 `ether2`，网关为 10.112.0.1。ISP1 是主链路。

## 准备 NAT {#prepare-nat}

LAN 中的设备必须能通过两条链路访问互联网，因此每个 WAN 接口都需要一条 masquerade 规则：

```ros
/ip/firewall/nat
add chain=srcnat action=masquerade out-interface=ether1
add chain=srcnat action=masquerade out-interface=ether2
```

在默认配置下，masquerade 规则使用接口列表 `WAN`，因此不需要这两条规则。将第二个 WAN 端口从 LAN 网桥中移出，并将其添加到该列表中。这样，默认防火墙也会对它进行保护。否则，经过第二条链路的流量不会被转换，也就无法收到应答：

```ros
/interface/bridge/port/remove [find interface=ether2]
/interface/list/member/add list=WAN interface=ether2
```

本页的路由为静态路由，需要每个网关的地址。如果链路通过 DHCP 或 PPPoE 客户端获取设置，请参阅本页关于 DHCP 和 PPPoE 链路的部分。

## 检查网关 {#check-the-gateways}

为每条链路添加一条默认路由。在路由处于活动状态时，将使用 `distance` 较低的那条路由：

```ros
/ip/route
add distance=1 gateway=10.111.0.1 check-gateway=ping
add distance=2 gateway=10.112.0.1 check-gateway=ping
```

使用 `check-gateway=ping` 时，路由器会 Ping 该路由的网关。当网关不应答时，该路由变为非活动状态，由下一 distance 的路由接管。当网关再次应答时，第一条路由重新变为活动状态。[路由决策](../../user-guides/routing-and-networking-protocols/routing-decision.md)介绍了检查的计时机制。

在 `/ip/route/print` 中，ISP1 的路由带有标志 `A`（活动）。当 ISP1 的网关停止应答后，该路由获得标志 `I`（非活动），ISP2 的路由变为活动状态。路由器每 10 秒 Ping 一次网关，并且需要连续三次检查失败，因此在默认计时下这大约需要 20 秒。

### 更改网关检查的计时 {#change-the-gateway-check-timing}

要更快地检测链路故障，例如避免支付终端和远程桌面会话超时，请在 `/routing/settings` 中缩短网关检查时间：

```ros
/routing/settings
set check-gateway-ping-interval=1s check-gateway-ping-timeout=500ms \
    check-gateway-ping-count=1
```

随后，路由器每秒检查一次网关，最多等待 500 ms 获取回复，并在连续两次检查未收到回复后将网关标记为不可达，因此故障切换大约需要 2 秒。这些设置适用于路由器上所有带有 `check-gateway=ping` 的路由。间隔越短，发送的探测越多，并会在短时间内丢失回复时将路由标记为非活动，因此请根据链路质量选择合适的取值。

网关的应答仅表明路由器与网关之间的链路正常。网关可以应答，而运营商没有连接到互联网，此时路由器会继续使用一条无法工作的链路。

## 检查互联网上的主机 {#check-hosts-on-the-internet}

要检查通往互联网的路径，请通过每条链路 Ping 一台互联网上的主机。选择两台能响应 Ping 的可靠主机，每条链路一台。本示例使用公共 DNS 服务器 8.8.8.8 和 8.8.4.4。

首先为每台主机添加一条通过其链路到达的路由。然后添加以这些主机为网关的默认路由：

```ros
/ip/route
add dst-address=8.8.8.8 scope=10 gateway=10.111.0.1
add dst-address=8.8.4.4 scope=10 gateway=10.112.0.1
add distance=1 gateway=8.8.8.8 target-scope=11 check-gateway=ping
add distance=2 gateway=8.8.4.4 target-scope=11 check-gateway=ping
```

这些是递归路由：默认路由的网关不是直连的，路由器通过另一条路由找到到达该网关的路径。`scope` 和 `target-scope` 决定哪些路由可用于此：路由通过其 `scope` 不大于该路由 `target-scope` 的路由来解析其网关。主机路由的 `scope=10`，默认路由的 `target-scope=11`。

`scope=10` 起了作用。静态路由的默认 `scope` 为 30，而保留默认值的主机路由无法解析 `target-scope=11` 的路由的网关：这样默认路由就没有有效的下一跳，会保持非活动状态。[路由决策](../../user-guides/routing-and-networking-protocols/routing-decision.md)列出了 connected、IGP、静态和 BGP 路由的默认 `scope` 与 `target-scope`。

detail 输出在 `immediate-gw` 中显示每条默认路由的实际下一跳：

```ros
[admin@Router] > /ip/route/print detail where dst-address=0.0.0.0/0
Flags: A - ACTIVE; s - STATIC
0 As dst-address=0.0.0.0/0 routing-table=main gateway=8.8.8.8
     immediate-gw=10.111.0.1%ether1 check-gateway=ping distance=1 scope=30
     target-scope=11
1  s dst-address=0.0.0.0/0 routing-table=main gateway=8.8.4.4
     immediate-gw=10.112.0.1%ether2 check-gateway=ping distance=2 scope=30
     target-scope=11
```

- 当 ISP1 的主机停止响应时，第一条默认路由会在约 20 秒后变为非活动状态，与网关检查的时间相同；同时，即使 ISP1 的网关仍有响应，流量也会使用 ISP2。当该主机再次响应时，路由会重新变为活动状态。
- 主机路由是必需的。没有它们，两条默认路由都会处于非活动状态。
- 每台主机只能通过其各自的链路访问。不要使用你的网络需要通过另一条链路访问的地址，例如 LAN 使用的 DNS 服务器。

## 为每条链路检查两台主机 {#check-two-hosts-for-each-link}

每条链路只配置一台主机时，仅该主机失去响应就会将流量切换到备用链路。要在至少一台主机响应时保持主链路，请为每条链路配置两台主机：ISP1 使用 8.8.8.8 和 208.67.222.222，ISP2 使用 8.8.4.4 和 208.67.220.220。第一对主机的主机路由已经存在。添加第二对：

```ros
/ip/route
add dst-address=208.67.222.222 scope=10 gateway=10.111.0.1
add dst-address=208.67.220.220 scope=10 gateway=10.112.0.1
```

将上一节的两条默认路由替换为四条，每条链路两条：

```ros
/ip/route
remove [find dst-address=0.0.0.0/0]
add distance=1 gateway=8.8.8.8 target-scope=11 check-gateway=ping
add distance=1 gateway=208.67.222.222 target-scope=11 \
    check-gateway=ping
add distance=2 gateway=8.8.4.4 target-scope=11 check-gateway=ping
add distance=2 gateway=208.67.220.220 target-scope=11 \
    check-gateway=ping
```

距离为 1 的两条路由构成一条 ECMP 路由（标志 `+`），前提是 ISP1 的两台主机均有应答。当其中一台主机停止应答时，ISP1 的另一条路由保持活动状态，流量继续使用 ISP1。只有当 ISP1 的两台主机均不应答时，流量才会通过距离为 2 的活动路由转移到 ISP2。

## 使用 DHCP 和 PPPoE 的链路 {#links-with-dhcp-and-pppoe}

本例中，ISP1 位于 `ether1`，并通过 DHCP 分配地址，与默认配置相同。ISP2 位于 `ether2`，并使用 PPPoE。

### 使用客户端的默认路由 {#use-the-default-routes-of-the-clients}

默认配置下，`ether2` 是 LAN 网桥的一个端口。如果计算机连接到该端口，请将网线移到另一个 LAN 端口。然后将 `ether2` 从网桥中移除：

```ros
/interface/bridge/port/remove [find interface=ether2]
```

每个客户端都会添加自己的默认路由。为备份链路的路由设置更高的 distance，并将 PPPoE 接口添加到 `WAN` 列表，因为流量经由该接口离开，而不是经由 `ether2`：

```ros
/interface/pppoe-client
add name=pppoe-out1 interface=ether2 user=user1 \
    password=Example-pass-1 add-default-route=yes \
    default-route-distance=2 use-peer-dns=yes disabled=no
/interface/list/member
add list=WAN interface=pppoe-out1
```

如果 ISP2 也使用 DHCP，请用 DHCP Client 替代 PPPoE 客户端：

```ros
/ip/dhcp-client
add interface=ether2 default-route-distance=2
/interface/list/member
add list=WAN interface=ether2
```

两条路由都在路由表中，且 distance 为 1 的路由处于活动状态：

```ros
[admin@MikroTik] > /ip/route/print where dst-address=0.0.0.0/0
Flags: D - DYNAMIC; A - ACTIVE; d - DHCP, v - VPN
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS  GATEWAY     ROUTING-TABLE  DISTANCE
DAd 0.0.0.0/0    10.111.0.1  main                  1
D v 0.0.0.0/0    pppoe-out1  main                  2
```

当 `ether1` 失去链路时，ISP2 的路由变为活动。

路由器还可以检查 ISP1 的网关是否响应。先 Ping `GATEWAY` 列中的地址。仅当它响应时，才启用检查；否则 ISP1 的路由变为非活动：

```ros
/ip/dhcp-client/set [find interface=ether1] check-gateway=ping
```

此设置无法检测网关之后的故障。

### 检查互联网上的主机 {#check-hosts-on-the-internet-1}

要同时检测网关之后的故障，请使用递归路由。DHCP 链路的网关可能变化，因此 DHCP 客户端的脚本会将其写入主机路由。对于 PPPoE 链路，网关就是接口：

```ros
/ip/route
add dst-address=8.8.8.8 scope=10 gateway=ether1 comment="ISP1 host"
add dst-address=8.8.4.4 scope=10 gateway=pppoe-out1
add distance=1 gateway=8.8.8.8 target-scope=11 check-gateway=ping
add distance=2 gateway=8.8.4.4 target-scope=11 check-gateway=ping
/ip/dhcp-client
set [find interface=ether1] add-default-route=no script={
    :if ($bound = 1) do={
        /ip/route/set [find comment="ISP1 host"] \
            gateway=$"gateway-address"
    }
}
release [find interface=ether1]
/interface/pppoe-client
set pppoe-out1 add-default-route=no
```

脚本在客户端每次获取租约时运行。`release` 会使客户端请求新租约，以便脚本立即运行。通过 ISP1 的连接会短暂中断。

如果 ISP2 也使用 DHCP，其主机路由也需要脚本。使用这些命令替换包含 `pppoe-out1` 的行：

```ros
/ip/route
add dst-address=8.8.4.4 scope=10 gateway=ether2 comment="ISP2 host"
/ip/dhcp-client
set [find interface=ether2] add-default-route=no script={
    :if ($bound = 1) do={
        /ip/route/set [find comment="ISP2 host"] \
            gateway=$"gateway-address"
    }
}
release [find interface=ether2]
```

检查主机路由使用的是真实网关，而不是接口 `ether1`：

```ros
/ip/route/print detail where comment="ISP1 host"
```

当服务商提供另一个网关时，脚本更新路由。当 ISP1 的网关后方互联网不可用时，流量在约 30 秒内切换到 ISP2。

## 已打开的连接会怎样 {#what-happens-to-open-connections}

路由变化时已打开的连接可能会中断。设备会重新打开该连接。新连接使用活动路由所对应的链路。

如需同时使用两条链路，请参阅[按连接分类器](./per-connection-classifier.md)。

## 阅读更多 {#read-more}

- [`/ip/route`](../../cli-reference/ip/route.md)
- [路由决策](../../user-guides/routing-and-networking-protocols/routing-decision.md)
- [负载均衡](../load-balancing.md)
- [每连接分类器](./per-connection-classifier.md)
