---
sidebar_key: "firewall-and-quality-of-service/connection-tracking"
sidebar_position: 3
title: "连接跟踪"
description: "连接跟踪会记录经过路由器或以路由器为终点的连接。它是状态防火墙和 NAT 的基础：查看连接列表，在防火墙规则中使用连接状态，调整超时时间，并对已建立的连接启用 FastTrack。"
tags:
  - 'connection-tracking'
  - 'firewall'
  - 'fasttrack'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/connection-tracking
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "连接跟踪"
---

连接跟踪记录经过路由器或以路由器为终点的逻辑连接，并将每个数据包与其所属的连接关联起来。状态防火墙和 NAT 均建立在此基础上：

- 防火墙规则可以匹配数据包所属连接的状态，对于没有自身连接的协议（如 UDP 和 ICMP）同样适用。
- NAT 以相同方式转换同一连接的所有数据包。

在默认设置下，当路由器存在 filter、mangle 或 NAT 规则时，连接跟踪即会启动，因此采用默认配置的路由器会跟踪连接。无需手动启用。

## 查看连接 {#view-the-connections}

跟踪的 IPv4 连接位于 `/ip/firewall/connection` 菜单中：

```ros
/ip/firewall/connection/print where src-address=192.168.88.10
```

```text
Flags: S - SEEN-REPLY; A - ASSURED; C - CONFIRMED; s - SRCNAT
Columns: PROTOCOL, SRC-ADDRESS, SRC-PORT, DST-ADDRESS, DST-PORT, TCP-STATE, 
         TIMEOUT, ORIG-RATE
#      PROT  SRC-ADDRESS    SRC-P  DST-ADDRESS      DST-  TCP-STATE  TIM  ORIG
0   C  udp   192.168.88.10   5678  255.255.255.255  5678             27s  0bps
1 S Cs icmp  192.168.88.10         10.2.0.2                          9s   0bps
2 S Cs udp   192.168.88.10  51769  10.2.0.2           53             28s  0bps
3 SACs tcp   192.168.88.10  53812  10.2.0.2           80  time-wait  7s   0bps
```

每个条目对应一个连接。该命令列出主机 192.168.88.10 已打开的连接。另一台主机向该主机发起的连接（例如通过端口转发）会在 `reply-src-address` 中显示该主机的地址。

- `S` 标志表示目标已回复。
- `A`（assured）标志在 TCP 连接完成握手后设置，并在 UDP 连接形成流后设置。
- `C`（confirmed）标志表示连接的第一个数据包已离开路由器。
- `s` 和 `d` 标志表示路由器对该连接应用源 NAT 或目标 NAT。
- `E`（expected）标志标记连接助手为相关连接创建的连接，`h`（uses-helper）标志标记由助手处理的连接。`D`（dying）标志标记正在被删除的条目。`F`（fasttrack）标志在 [FastTrack](./connection-tracking.md#fasttrack) 中介绍。
- `TCP-STATE` 是 TCP 连接的状态，例如 `established`，已关闭的连接则为 `time-wait`。
- `TIMEOUT` 是超时时间；如果路由器未再看到该连接的数据包，将在此时间后删除该条目。

控制台会缩短列名以适应终端宽度。此输出中的第一个条目是该主机发送的广播数据包。

要查看连接的所有属性，请使用 `print detail`。它会显示双向的数据包和字节计数器，以及回复数据包的地址。在该输出中，`reply-dst-address` 是路由器的地址，因为路由器对该连接应用了源 NAT：

```ros
/ip/firewall/connection/print detail where dst-port=53
```

```text
Flags: S - SEEN-REPLY; C - CONFIRMED; s - SRCNAT
2 SCs protocol=udp src-address=192.168.88.10 src-port=51769
      dst-address=10.2.0.2 dst-port=53 reply-src-address=10.2.0.2
      reply-src-port=53 reply-dst-address=10.2.0.1 reply-dst-port=51769
      timeout=28s orig-packets=1 orig-bytes=54 orig-fasttrack-packets=0
      orig-fasttrack-bytes=0 repl-packets=1 repl-bytes=70
      repl-fasttrack-packets=0 repl-fasttrack-bytes=0 orig-rate=0bps
      repl-rate=0bps
```

要统计连接数，请使用 `/ip/firewall/connection/print count-only`。

IPv6 连接位于 `/ipv6/firewall/connection` 菜单中，具有相同的属性：

```ros
/ipv6/firewall/connection/print
```

所有标志和属性的说明请参阅 [`/ip/firewall/connection`](../cli-reference/ip/firewall/connection.md) 和 [`/ipv6/firewall/connection`](../cli-reference/ipv6/firewall/connection.md) 的 CLI 参考。

## 删除连接 {#remove-connections}

要从列表中删除连接，请将 `remove` 与 `find` 一起使用。该命令删除主机 192.168.88.10 已打开的连接：

```ros
/ip/firewall/connection/remove [find src-address=192.168.88.10]
```

`/ip/firewall/connection/remove [find]` 删除所有连接。

删除连接不会停止其流量。当该连接的下一个数据包到达时，路由器会立即为其添加新条目，数据包计数器和字节计数器重新从零开始。要停止某个连接，请先添加一条丢弃其数据包的防火墙规则，然后再删除该连接。

## 连接状态 {#connection-states}

当数据包到达时，连接跟踪会在连接列表中查找其对应的连接，并为该数据包分配以下状态之一。防火墙规则通过 `connection-state` 属性匹配状态。

- **new** - 数据包发起一个连接，或属于仅在单一方向上观察到数据包的连接。对于 TCP，发起连接的数据包是带有 SYN 标志的数据包。对于无连接协议（如 UDP），当连接列表中没有该数据包的条目时，该数据包为 new。
- **established** - 数据包属于连接列表中的某个连接，且该连接已在两个方向上观察到数据包。
- **related** - 数据包不属于列表中的连接，但与某个连接相关。例如 ICMP 错误数据包（如“port unreachable”）以及 FTP 会话的数据连接。
- **invalid** - 数据包不属于任何连接，也无法发起连接，例如路由器未见过某个连接，却收到针对该连接的 TCP 回复。丢弃此类数据包，除非路由器启用了非对称路由。
- **untracked** - 数据包已通过带有 `action=notrack` 的 [RAW](./firewall/raw.md) 规则从连接跟踪中排除。

利用这些状态，防火墙可以接受已允许连接的数据包，丢弃无效数据包，并仅对发起连接的数据包应用详细规则。这还能降低 CPU 负载：

```ros
/ip/firewall/filter
add chain=input action=accept \
    connection-state=established,related,untracked \
    comment="accept established,related,untracked"
add chain=input action=drop connection-state=invalid \
    comment="drop invalid"
```

采用默认配置的路由器已在 `input` 链和 `forward` 链中包含这两条规则：不要再次添加。在自行构建的防火墙中，将它们放在该链的其他规则之前，因为规则的顺序很重要。

要查看防火墙因无效而丢弃了多少数据包，请打印丢弃规则的计数器：

```ros
/ip/firewall/filter/print stats where connection-state~"invalid"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION  BYTES  PACKETS
;;; defconf: drop invalid
0 input    drop       60        1
;;; defconf: drop invalid
1 forward  drop        0        0
```

:::warning
不要在存在非对称路由的路由器上使用这些规则，即一条连接的数据包在两个方向上走不同路径。路由器只能看到每条连接的一部分，会将数据包视为无效并将其丢弃。
:::

### 从中间开始的 TCP 连接 {#tcp-connections-that-start-in-the-middle}

`loose-tcp-tracking` 设置控制当来自 TCP 连接中部的数据包未匹配连接列表中的任何条目时（例如该条目已被删除）会发生什么：

- 当 `loose-tcp-tracking=yes`（默认值）时，路由器会为此类数据包创建条目，连接继续。
- 当 `loose-tcp-tracking=no` 时，此类数据包被视为无效，"drop invalid" 规则会将其丢弃。

在两种模式下，发起新 TCP 连接的数据包仍为 SYN：即使设置了 `loose-tcp-tracking=yes`，没有 SYN 而到达的 SYN-ACK 也是无效的。

```ros
/ip/firewall/connection/tracking/set loose-tcp-tracking=no
```

## 连接在列表中保留多久 {#how-long-a-connection-stays-in-the-list}

每个条目都有一个超时时间，具体取决于协议和连接状态。当超时时间归零时，路由器会删除该条目。这些值在 `/ip/firewall/connection/tracking` 菜单中设置：

- **TCP** - 已建立的连接若处于空闲状态，会保留 `tcp-established-timeout` 的时间，默认一天。在已发送数据尚未被确认期间，该表项使用较短的 `tcp-unacked-timeout`。正在打开或关闭的连接超时时间为几秒，由其 TCP 状态的超时时间设定，例如 `tcp-syn-sent-timeout` 和 `tcp-time-wait-timeout`。
- **UDP** - 表项保留 `udp-timeout` 的时间。单次请求及其响应不会改变这一点。当数据包双向持续传输时，表项会获得 `A`（assured）标志，并保留更长的 `udp-stream-timeout` 时间。
- **ICMP** - 表项保留 `icmp-timeout` 的时间。
- **其他协议** - 对于连接跟踪没有专属超时时间的协议，例如 IPIP，使用 `generic-timeout`。

例如，要将偶尔发送一次 UDP 请求的设备的表项保留一分钟，例如向服务器注册的 VoIP 电话：

```ros
/ip/firewall/connection/tracking/set udp-timeout=1m
```

要在两小时后移除空闲的 TCP 连接：

```ros
/ip/firewall/connection/tracking/set tcp-established-timeout=2h
```

更改后的值适用于新连接，对于现有连接则从其下一个数据包起生效。

## 连接跟踪设置 {#connection-tracking-settings}

连接跟踪的设置和状态位于 `/ip/firewall/connection/tracking` 菜单中：

```ros
/ip/firewall/connection/tracking/print
```

```text
                   enabled: auto  
               active-ipv4: yes   
               active-ipv6: no    
      tcp-syn-sent-timeout: 5s    
  tcp-syn-received-timeout: 5s    
   tcp-established-timeout: 1d    
      tcp-fin-wait-timeout: 10s   
    tcp-close-wait-timeout: 10s   
      tcp-last-ack-timeout: 10s   
     tcp-time-wait-timeout: 10s   
         tcp-close-timeout: 10s   
   tcp-max-retrans-timeout: 5m    
       tcp-unacked-timeout: 5m    
        loose-tcp-tracking: yes   
      liberal-tcp-tracking: no    
               udp-timeout: 30s   
        udp-stream-timeout: 3m    
              icmp-timeout: 10s   
           generic-timeout: 10m   
               max-entries: 100352
             total-entries: 2     
         total-ip4-entries: 2     
         total-ip6-entries: 0     
```

`enabled` 设置有三个值：

- `auto`（默认）- 在路由器具有启用的 filter、mangle 或 NAT 规则之前，连接跟踪处于关闭状态，IPv4 和 IPv6 分别判断。仅 RAW 规则不会启动它。移除最后一条此类规则后，连接跟踪再次停止。`active-ipv4` 和 `active-ipv6` 显示当前是否正在运行。在此输出中，路由器有 IPv4 防火墙规则，没有 IPv6 防火墙规则。
- `yes` - 即使没有防火墙规则，连接跟踪也对 IPv4 和 IPv6 生效。在没有防火墙规则的路由器上，可用它查看连接列表：

  ```ros
  /ip/firewall/connection/tracking/set enabled=yes
  ```

- `no` - 连接跟踪关闭。

:::warning
当 `enabled=no` 时，路由器不保留连接列表，需要连接跟踪的防火墙功能将停止工作。使用这些功能的防火墙规则会被标记 `I` 标志，且不匹配任何数据包。这包括 masquerade 规则，以及默认配置中接受已建立连接并丢弃来自互联网的新连接的规则。此时路由器转发数据包时不进行 NAT，也不执行这些检查：路由器后面的主机失去 NAT，防火墙也不再保护它们。
:::

`max-entries` 是列表可容纳的连接数量。它取决于 RAM 的大小。路由器在启动时不会为所有条目预留内存：只要有可用的空闲 RAM，列表就会按需增长，最多可达 1048576 个条目。`total-entries` 是列表中当前的连接数量。

所有设置均在 [`/ip/firewall/connection/tracking`](../cli-reference/ip/firewall/connection/tracking.md) 的 CLI 参考中说明。

## 需要连接跟踪的功能 {#features-that-need-connection-tracking}

这些防火墙功能仅在连接跟踪处于活动状态时生效：

- NAT。
- 匹配条件 `connection-state`、`connection-nat-state`、`connection-mark`、`connection-type`、`connection-bytes`、`connection-limit`、`connection-rate` 和 `layer7-protocol`。
- 动作 `mark-connection` 和 `tarpit`。

## FastTrack

IPv4 FastTrack 通过一条快速路径转发连接的数据包，该路径绕过路由器的大部分数据包处理流程。它适用于被 `action=fasttrack-connection` 防火墙规则选中的 TCP 和 UDP 连接。FastTrack 支持源 NAT、目的 NAT，或两者同时使用。

默认配置使用一对如下规则，对路由器转发的已建立连接和相关连接启用 FastTrack：

```ros
/ip/firewall/filter
add chain=forward action=fasttrack-connection \
    connection-state=established,related comment="fasttrack"
add chain=forward action=accept \
    connection-state=established,related,untracked \
    comment="accept established,related,untracked"
```

`fasttrack-connection` 操作会选择连接以进行 FastTrack，并将数据包传递给下一条规则。FastTrack 连接并非所有数据包都走快速路径，因此在该规则之后要跟随一条针对已建立和关联数据包的 `accept` 规则。没有它，不走快速路径的数据包会到达链中剩余的规则。

走快速路径的数据包会绕过：

- 防火墙。
- 连接跟踪。
- 简单队列。
- `parent=global` 的队列树。
- IPsec。
- HotSpot 通用客户端。
- VRF 分配。

:::warning
路由器不会对 FastTrack 流量应用队列（附加到接口的队列树除外），也不会应用防火墙过滤规则和 mangle 规则。确保 FastTrack 不会干扰配置的其他部分：将需要这些功能的流量从 `fasttrack-connection` 规则中排除。FastTrack 仅适用于主路由表，因此还要排除使用其他路由表的连接。[RouterOS 中的数据包流程](./packet-flow-in-routeros.md) 页面提供了一个排除单个主机的示例。当 `fasttrack-connection` 规则选中某条连接时，该连接即处于 FastTrack 状态。移除或禁用该规则后，已经建立的连接的数据包会重新走正常路径。
:::

检查防火墙是否有 FastTrack 规则：

```ros
/ip/firewall/filter/print where action=fasttrack-connection
```

要查看哪些连接经过 FastTrack，打印带有 `F` 标志的连接。添加地址可查看单个主机的连接，例如 `where fasttrack and src-address=192.168.88.10`：

```ros
/ip/firewall/connection/print where fasttrack
```

```text
Flags: S - SEEN-REPLY; A - ASSURED; C - CONFIRMED; F - FASTTRACK; s - SRCNAT
Columns: PROTOCOL, SRC-ADDRESS, SRC-PORT, DST-ADDRESS, DST-PORT, TCP-STATE, 
         TIMEOUT
#       PRO  SRC-ADDRESS    SRC-PORT  DST-ADDRESS  DST-  TCP-STATE    TIMEOUT
5 SACFs tcp  192.168.88.10     51638  10.2.0.2     2000  established  4m59s  
```

当路由器存在经过 FastTrack 的连接时，filter、mangle 和 RAW 表会显示一条动态规则，其注释为“special dummy rule to show fasttrack counters”。该规则不处理数据包：其计数器显示有多少流量走快速路径。mangle 表在 `prerouting`、`forward` 和 `postrouting` 链中各有一条这样的规则。

`/ip/settings` 的 `ipv4-fasttrack-active`、`ipv4-fasttrack-packets` 和 `ipv4-fasttrack-bytes` 值显示整个路由器的相同信息。

要检查单个连接的 FastTrack 计数器，使用 `print detail` 打印该连接，并将 `orig-fasttrack-packets` 和 `repl-fasttrack-packets` 与 `orig-packets` 和 `repl-packets` 进行比较。只有走快速路径的数据包才会增加 FastTrack 计数器。由反向数据包创建的连接条目会颠倒其原始侧和应答侧，并且其计数器从零开始。

### 前提条件 {#prerequisites}

当以下所有条件均满足时，IPv4 FastTrack 处于启用状态：

- 数据包嗅探器、Torch、IP 扫描和 MAC 扫描均未运行。这些工具运行时会将 FastTrack 关闭，停止运行后路由器会重新将其开启。
- `/ip/settings` 中允许 FastPath。
- 如果连接经过网桥接口，则已启用网桥 FastPath。

FastPath 和 FastTrack 可以同时启用，但同一时间只有其中一个处于活动状态。

[数据包流程](./packet-flow-in-routeros.md)页面展示了 FastTrack 在数据包流程中的位置。
