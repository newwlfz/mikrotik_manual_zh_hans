---
sidebar_key: "virtual-private-networks/ipip"
sidebar_position: 4
title: "IPIP"
description: "IPIP（IP-in-IP）隧道在两个路由器之间以 IPv4 或 IPv6 数据包承载 IPv4 数据包。本页介绍封装、路由站点示例、keepalive、MTU 和分片、防火墙匹配、IPsec 保护以及 IPv6 变体。"
tags:
  - 'ip'
  - 'tunnel'
source: https://manual.mikrotik.com/docs/virtual-private-networks/ipip
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T04:52:41.242Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

IPIP（IP-in-IP）将一个 IPv4 数据包封装在另一个 IP 头部内，并在两个隧道端点之间发送。它适用于通过普通 IP 路径在两个网络之间建立路由链路，例如不需要二层或加密的站点到站点连接。该隧道仅承载 IPv4，在 IPv4 路径上增加 20 字节开销，在 IPv6 路径上增加 40 字节开销。

IPIP 接口是虚拟接口：为其分配地址并在其上创建路由，与物理链路一样。IPIP 不具备加密、认证或完整性保护。请使用 IPsec 保护隧道，或仅在可信路径上使用它。如需同时承载 IPv6 的隧道，请使用 [GRE](/docs/virtual-private-networks/gre)；如需扩展二层网段，请使用 [EoIP](/docs/virtual-private-networks/eoip)；如需不使用 IPsec 的加密隧道，请使用 [WireGuard](/docs/virtual-private-networks/wireguard)。

RouterOS 有两个 IPIP 菜单：

- [`/interface/ipip`](/docs/virtual-private-networks/ipip) 在 IPv4 内承载 IPv4。
- [`/interface/ipipv6`](/docs/cli-reference/interface/ipipv6) 在 IPv6 内承载 IPv4。

两个菜单的大部分属性相同；`/interface/ipip` 有 `allow-fast-path`，而 `/interface/ipipv6` 没有。开始之前，请确认 `local-address` 是已分配给路由器的地址，每台路由器都有一条到达另一台路由器端点地址且不使用该隧道的路由，并且路径能够放行隧道数据包。接口名称是本地名称，在另一台路由器上不必相同。

## 隧道工作原理 {#how-the-tunnel-works}

发送方路由器从隧道接口取走 IPv4 数据包，将其放到一个新的外层 IPv4 报头之后，然后把结果发送到远端端点。外层报头使用 IP 协议 4。接收方路由器移除外层报头并交付原始数据包，因此隧道内的数据包保留其地址和 DSCP 值。

对于 `/interface/ipipv6`，外层报头是 IPv6，其下一报头为 4（IPIP）。内层数据包仍然是 IPv4。

RouterOS 不会协商隧道：必须配置两端，每台路由器的 `local-address` 都要设置为另一台路由器作为 `remote-address` 访问的地址。随后隧道在两个方向上承载数据包；LAN 的路由需单独配置。

当隧道处于运行状态时，接口会显示 `R`（running）标志。是否移除此标志由 keepalive 决定：启用 keepalive 时，路由器向远端发送探测包，仅在对端应答期间保留该标志。未启用 keepalive 时，即使对端停止应答，路由器也不会移除该标志。

外部报头会占用路径 MTU 的空间。使用默认的 `mtu=auto` 时，路由器将 `actual-mtu` 设置为底层接口的 MTU 减去 20 字节（IPv4）或 40 字节（IPv6）：在 1500 字节的路径上分别为 1480 和 1460。固定设置的 `mtu` 会覆盖该值。

默认情况下，`dscp=inherit` 会把被隧道封装数据包的 DSCP 值复制到外部报头。将 `dscp` 设置为某个数字，则改用该值标记外部数据包，例如对于网络应优先处理的流量使用 `dscp=46`。

## 使用 IPIP 隧道连接两个站点 {#connect-two-sites-with-an-ipip-tunnel}

该示例通过 IPv4 路径连接 R1（LAN 192.168.10.0/24）和 R2（LAN 192.168.20.0/24）。两台路由器在直连链路上分别通过 192.0.2.1 和 192.0.2.2 相互通信，其 LAN 地址分别为 192.168.10.1 和 192.168.20.1。本示例假定这些地址已配置完成；请将其替换为你自己的地址，并确保两个 LAN 子网不同。该隧道使用子网 10.10.10.0/30，为两端各分配一个地址。

在使用默认防火墙的路由器上，需先允许来自对端的协议 4，隧道才能建立（请参阅下文的防火墙部分）。

在 R1 上：

```ros
/interface/ipip/add name=ipip1 local-address=192.0.2.1 \
    remote-address=192.0.2.2
/ip/address/add address=10.10.10.1/30 interface=ipip1
/ip/route/add dst-address=192.168.20.0/24 gateway=10.10.10.2
```

在 R2 上：

```ros
/interface/ipip/add name=ipip1 local-address=192.0.2.2 \
    remote-address=192.0.2.1
/ip/address/add address=10.10.10.2/30 interface=ipip1
/ip/route/add dst-address=192.168.10.0/24 gateway=10.10.10.1
```

静态路由将另一站点的 LAN 流量发送到隧道中。每台路由器都需要配置各自的路由；仅配置一台路由器无法使回程路径正常工作。

检查接口和隧道地址：

```ros
/interface/ipip/print
Flags: R - RUNNING
Columns: NAME, MTU, ACTUAL-MTU, LOCAL-ADDRESS, REMOTE-ADDRESS, KEEPALIVE, 
         DSCP
#   NAME   MTU   ACTUAL-MTU  LOCAL-ADDRESS  REMOTE-ADDRESS  KEEPALIVE  DSCP   
0 R ipip1  auto        1480  192.0.2.1      192.0.2.2       10s,10     inherit
```

远端端点响应 keepalive 探测后会出现 `R` 标志；使用默认的 `10s,10` 时，最多等待 10 秒。测试隧道和路由：

```ros
/ping 10.10.10.2 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 10.10.10.2                                 56  64 351us     
    1 10.10.10.2                                 56  64 257us     
    2 10.10.10.2                                 56  64 299us     
    sent=3 received=3 packet-loss=0% min-rtt=257us avg-rtt=302us 
   max-rtt=351us

/ping 192.168.20.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 192.168.20.1                               56  64 198us     
    1 192.168.20.1                               56  64 304us     
    2 192.168.20.1                               56  64 311us     
    sent=3 received=3 packet-loss=0% min-rtt=198us avg-rtt=271us 
   max-rtt=311us
```

第一个 Ping 到达 R2 的隧道地址，第二个 Ping 通过隧道到达 R2 的 LAN 地址。也要从每个 LAN 中的主机进行测试，因为从路由器发出的 Ping 不会经过转发路径。

## 保活 {#keepalive}

Keepalive 默认启用（`10s,10`）：路由器每 10 秒探测一次远端端点，在连续 10 次探测无应答后移除 `R` 标志，因此大约在对端停止应答 100 秒后触发。缩短该值可实现更快的故障切换，例如 `keepalive=1s,2` 约在 2 秒内检测到对端失效。间隔必须至少为 1 秒，重试次数必须至少为 1。

启用 keepalive 后，远端必须应答 RouterOS 的 keepalive 探测。Linux `ipip` 隧道不应答这些探测。此时隧道永远不会进入 `R` 标志状态，即使对端可达，也不会有流量通过。这种情况下请在 RouterOS 侧禁用 keepalive：

```ros
/interface/ipip/unset ipip1 keepalive
```

对于 `/interface/ipipv6`，在该菜单中使用相同命令。禁用 keepalive 后，对端停止应答时 `R` 标志会保持置位，因此隧道无法自行检测对端失效。当对端不支持 RouterOS keepalive 时使用此配置。

## MTU and fragmentation

`actual-mtu` 是隧道接受的最大内层数据包。使用 `mtu=auto` 时，它跟随底层接口的 MTU：当该接口的 MTU 更小时，`actual-mtu` 相应减小相同的值。自动模式不会跟踪路由器之外路径上更小的 MTU。如果路径 MTU 更低，或需要固定值，请显式设置 `mtu`：

```ros
/interface/ipip/set ipip1 mtu=1400
```

大于隧道 MTU 的数据包在外层报头允许分片时，会对外层数据包进行分片。为使 TCP 连接能够跨隧道正常工作，`clamp-tcp-mss`（默认启用）会将收到的 TCP SYN 数据包中的 MSS 调低以适配隧道；UDP 和 ICMP 流量则需要设置更小的 `mtu`。

`dont-fragment` 属性控制外层报头中的 DF 位：`no`（默认值）会清除该位，因此外层数据包可以被分片；`inherit` 会复制被隧道封装的数据包的 DF 标志，并在内部数据包的 DF 位已置位且超过隧道 MTU 时将其丢弃。

## 过滤隧道流量 {#filter-tunnel-traffic}

RouterOS 防火墙中的协议名 `ipip` 表示 IP 协议 94。IPIP 隧道本身使用 IP 协议 4，防火墙将其命名为 `ipencap`。在防火墙规则中使用 `protocol=ipencap`；使用 `protocol=ipip` 的规则永远不会匹配 IPIP 隧道。

在启用了默认防火墙的路由上，input 链会丢弃不是来自 LAN 的数据包，包括发往路由器的隧道数据包。请在该规则之前添加一条规则，接受来自远程端点的数据包：

```ros
/ip/firewall/filter/add chain=input action=accept protocol=ipencap \
    src-address=192.0.2.2 \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

在 `src-address` 中使用远程端点地址，并为每个对等端创建一条规则。如果路由器没有该默认规则，请在 input 链的顶部添加接受规则。

当 `allow-fast-path=yes`（默认值）时，已建立流的数据包可以绕过防火墙，因此规则计数器不会显示每个数据包。如果要求每个数据包都必须经过防火墙，请在隧道上设置 `allow-fast-path=no`；详情请参阅 [Packet flow in RouterOS](/docs/firewall-and-quality-of-service/packet-flow-in-routeros)。

## 使用 IPsec 保护隧道 {#protect-the-tunnel-with-ipsec}

在两端设置相同的 `ipsec-secret` 以加密隧道。RouterOS 会为隧道数据包添加一个动态 IPsec peer 和一个传输模式策略；keepalive 数据包同样受到保护。

在 `/interface/ipip` 上，先设置 `allow-fast-path=no`。RouterOS 不支持 FastPath 与 IPsec 同时使用，在启用 FastPath 时设置密钥会失败并提示 `cannot enable fastpath together with ipsec yet`：

```ros
/interface/ipip/set ipip1 allow-fast-path=no
/interface/ipip/set ipip1 ipsec-secret=change-this-secret
```

`/interface/ipipv6` 没有 `allow-fast-path` 属性，因此直接在其中设置 `ipsec-secret`。在 R1 和 R2 上运行这些命令，并使用相同的密钥。检查 peer 是否已建立：

```ros
/ip/ipsec/active-peers/print
Flags: R - RESPONDER
Columns: STATE, UPTIME, PH2-TOTAL, REMOTE-ADDRESS
#    STATE        UPTIME  PH2-TOTAL  REMOTE-ADDRESS
;;; ipip1
0    established  14s             2  192.0.2.2     
;;; ipip1
1 R  established  8s                 192.0.2.2     
```

两端都持有该密钥，因此每台路由器都会列出两个会话：它发起的会话和它应答的会话（标记为 `R - RESPONDER`）。状态为 `established` 且 `PH2-TOTAL` 非零，表明隧道已加密。

IPsec 会为外层数据包增加自身的开销，因此 `actual-mtu` 会变小：在本示例中，1500 字节路径上使用默认提议时为 1438 字节。如果通过隧道的大数据包连接出现停滞，请调整 `mtu` 或 MSS。

要移除加密和动态 IPsec 条目，请在两端取消 secret 设置：

```ros
/interface/ipip/unset ipip1 ipsec-secret
```

对于 `/interface/ipipv6`，请在该菜单中取消 secret 设置。

## IPv4 over IPv6

`/interface/ipipv6` 通过 IPv6 路径承载 IPv4，例如跨越仅提供 IPv6 的运营商建立 IPv4 站点到站点链路。请使用两个端点的 IPv6 地址；内部配置为 IPv4。本示例将端点置于具有全局地址的直接链路上；实际使用时请使用运营商分配的地址。

在 R1 上：

```ros
/interface/ipipv6/add name=ipipv6-1 local-address=2001:db8:0:5::1 \
    remote-address=2001:db8:0:5::2
/ip/address/add address=10.20.20.1/30 interface=ipipv6-1
```

在 R2 上，交换端点地址和隧道地址：

```ros
/interface/ipipv6/add name=ipipv6-1 local-address=2001:db8:0:5::2 \
    remote-address=2001:db8:0:5::1
/ip/address/add address=10.20.20.2/30 interface=ipipv6-1
```

```ros
/interface/ipipv6/print
Flags: R - RUNNING
Columns: NAME, MTU, ACTUAL-MTU, LOCAL-ADDRESS, REMOTE-ADDRESS, KEEPALIVE, 
         DSCP
#   NAME      MTU   ACTU  LOCAL-ADDRESS    REMOTE-ADDRESS   KEEPALIVE  DSCP   
0 R ipipv6-1  auto  1460  2001:db8:0:5::1  2001:db8:0:5::2  10s,10     inherit

/ping 10.20.20.2 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 10.20.20.2                                 56  64 380us     
    1 10.20.20.2                                 56  64 402us     
    2 10.20.20.2                                 56  64 382us     
    sent=3 received=3 packet-loss=0% min-rtt=380us avg-rtt=388us 
   max-rtt=402us
```

在 1500 字节的 IPv6 路径上，`actual-mtu` 为 1460：40 字节的 IPv6 报头大于 20 字节的 IPv4 报头。Keepalive、DSCP 和 MTU 的用法与 `/interface/ipip` 相同；IPsec 无需 `allow-fast-path` 步骤即可正常工作。参照 IPv4 示例为各 LAN 创建路由。

## 故障排除 {#troubleshooting}

### 隧道没有 `R` 标志 {#the-tunnel-has-no-r-flag}

- **接口已禁用。** 禁用的接口会在 `/interface/ipip/print` 中显示 `X` 标志。启用该接口，并等待最多一个 keepalive 间隔（默认 10 秒），该标志才会出现。
- **Keepalive 和对端。** 端点可能可达，但不响应 RouterOS 的 keepalive 探测，例如 Linux `ipip` 隧道就是如此。使用 `/interface/ipip/unset <name> keepalive` 禁用 keepalive，然后对远程隧道地址执行 ping：此时该标志不再能证明路径，而 ping 可以。
- **端点地址。** 每台路由器都必须通过一条不使用该隧道本身的路由到达对方的 `remote-address`，并且 `local-address` 必须是分配给该路由器的一个地址。使用 `/ping <remote-address> src-address=<local-address>` 测试路径。
- **防火墙。** input 链必须接受来自远程端点的 `protocol=ipencap`。写成 `protocol=ipip` 的规则匹配协议 94，因此不起作用。
- **两端。** 远程路由器必须有一个隧道，其本地地址和远程地址与本地相反。启用 keepalive 时，仅配置了一端的隧道永远不会获得该标志。

### 隧道正在运行，但流量无法通过 {#the-tunnel-is-running-but-traffic-does-not-pass}

- **返回路由。** 在远程路由器上为本地 LAN 创建一条路由。如果一个方向的 ping 成功而另一个方向失败，通常是因为缺少这条路由。
- **隧道地址。** 隧道两端的地址必须位于同一子网，并且不得与 LAN 重叠。
- **路径上的 NAT 或防火墙。** 外层数据包是来自端点地址的普通 IP 数据包；路径上阻止协议 4 的 NAT 规则或防火墙会阻断隧道。
- **IPsec 不匹配。** 两端需要相同的 `ipsec-secret`；如果只有一端配置了密钥，则通过隧道进行的 ping 双向都会失败。

### 大包传输失败 {#large-packets-fail}

将两端的 `mtu` 减小到可通过的最大内部数据包大小。对于 TCP，`clamp-tcp-mss=yes` 会协商更小的 MSS；UDP 和 ICMP 流量则需要较小的 `mtu`。在 1500 字节的路径上，使用 `size=1492 do-not-fragment` 的 Ping 会失败，因为该数据包超出了 1480 字节的隧道 MTU。使用 IPsec 时，应使用更小的值，因为 IPsec 头部和尾部会增加外部数据包的大小。

### 设置 IPsec 密钥失败 {#setting-the-ipsec-secret-fails}

在 `/interface/ipip` 上，启用 FastPath 时设置密钥会失败。请先设置 `allow-fast-path=no`；错误消息为 `cannot enable fastpath together with ipsec yet`。

## 技术细节 {#technical-details}

IPIP 数据包由外层 IPv4 头部（协议号 4）和未经修改的内层 IPv4 数据包组成。
该头部增加 20 字节，因此隧道 MTU 比路径 MTU 低 20 字节：达到隧道
MTU 的数据包（在 1500 字节路径上为 1480 字节）会恰好填满路径。`/interface/ipipv6` 使用 next header 为 4 的外层 IPv6
头部，并增加 40 字节。

keepalive 探测报文是载荷为空的外层数据包：对于 `/interface/ipip`，它是协议号为 4、
内层为不带数据的 IPv4 头部的 IPv4 数据包（外层数据包为 40 字节）；对于
`/interface/ipipv6`，它是 next header 为 41 的 IPv6 数据包，而不是数据所用的 next header 4。
探测报文从本地端点发往远程端点；只要收到回复，running 标志就保持置位。

IPIP 是无状态的：不进行会话建立，running 标志是唯一的状态。隧道
不对内层数据包进行分片：超过隧道 MTU 的数据包依赖外层分片或发送方减小其数据包大小。

IPv4 封装定义于 [RFC 2003](https://www.rfc-editor.org/rfc/rfc2003)。各菜单
和所有属性均在 [`/interface/ipip`](/docs/virtual-private-networks/ipip) 和
[`/interface/ipipv6`](/docs/cli-reference/interface/ipipv6) CLI 参考中描述。
