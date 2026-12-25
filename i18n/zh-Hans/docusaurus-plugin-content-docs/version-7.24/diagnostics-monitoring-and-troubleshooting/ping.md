---
title: "Ping"
description: "本页介绍 MikroTik RouterOS Ping 工具，该工具使用 ICMP Echo 消息测试主机连通性并测量往返延迟。文中说明了 TTL、interval、count 等参数，并支持 IPv4/IPv6 地址和 DNS 名称。还简要提及了 MAC Ping 在多播发现场景中的用法。"
tags:
  - 'icmp'
  - 'ping'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/ping
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T04:00:30.262Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

[*Ping CLI Reference*](/docs/cli-reference/tool/ping)

Ping 使用 Internet Control Message Protocol (ICMP) Echo 消息判断远程主机是活动还是非活动，并确定与其通信时的往返延迟。Ping 工具向主机发送 ICMP（类型 8）消息，并等待 ICMP echo-reply（类型 0）。这两个事件之间的间隔称为往返时间（round trip）。如果在间隔结束时仍未收到响应（即 pong），则视为已超时。报告的第二个重要参数是 TTL（Time to Live，生存时间）。数据包每经过一台处理它的机器，TTL 就递减一次。只有当 TTL 大于源与目标之间的路由器数量时，数据包才能到达目的地。

### 快速示例 {#quick-example}

RouterOS Ping 工具允许配置各种附加参数，例如：

- arp-ping
- address
- src-address
- count
- dscp
- interface
- interval
- routing-table
- size
- ttl

先来看一个非常简单的示例：

```ros
[admin@MikroTik] > /tool/ping address=10.155.126.252 count=5 interval=200ms  
  SEQ HOST                                     SIZE TTL TIME  STATUS                                                                                                                                                                              
    0 10.155.126.252                             56  64 0ms  
    1 10.155.126.252                             56  64 0ms  
    2 10.155.126.252                             56  64 0ms  
    3 10.155.126.252                             56  64 0ms  
    4 10.155.126.252                             56  64 0ms  
    sent=5 received=5 packet-loss=0% min-rtt=0ms avg-rtt=0ms max-rtt=0ms 
```

使用更短的 CLI 命令也能实现相同效果：

```ros
[admin@MikroTik] > /ping 10.155.126.252 count=5 interval=50ms               
  SEQ HOST                                     SIZE TTL TIME  STATUS                                                                                                                                                                              
    0 10.155.126.252                             56  64 0ms  
    1 10.155.126.252                             56  64 0ms  
    2 10.155.126.252                             56  64 0ms  
    3 10.155.126.252                             56  64 0ms  
    4 10.155.126.252                             56  64 0ms  
    sent=5 received=5 packet-loss=0% min-rtt=0ms avg-rtt=0ms max-rtt=0ms
```

也可以 Ping 组播地址，以发现属于同一组播组的所有主机：

```ros
[admin@MikroTik] > /ping ff02::1
HOST                                    SIZE  TTL TIME  STATUS                                         
fe80::20c:42ff:fe49:fceb                56    64  1ms   echo reply                                     
fe80::20c:42ff:fe72:a1b0                56    64  1ms   echo reply                                     
fe80::20c:42ff:fe28:7945                56    64  1ms   echo reply                                     
fe80::21a:4dff:fe5d:8e56                56    64  3ms   echo reply                                     
    sent=1 received=4 packet-loss=-300% min-rtt=1ms avg-rtt=1ms max-rtt=3ms 
```

按 DNS 名称 Ping：

```ros
[admin@MikroTik]  > /ping www.google.com count=5 interval=50ms
  SEQ HOST                                     SIZE TTL TIME  STATUS                                                                                                                                                                              
    0 216.58.207.228                             56  51 14ms 
    1 216.58.207.228                             56  51 13ms 
    2 216.58.207.228                             56  51 13ms 
    3 216.58.207.228                             56  51 13ms 
    4 216.58.207.228                             56  51 13ms 
    sent=5 received=5 packet-loss=0% min-rtt=13ms avg-rtt=13ms max-rtt=14ms
```

:::info
使用域名和 CLI 进行 Ping 时，路由器将使用 [DNS](/docs/network-management/dns) 解析地址。使用 [WinBox](/docs/management-tools/winbox) 的 Tools/Ping 时，将使用计算机的 DNS 解析给定地址。
:::

### MAC Ping

此子菜单用于启用 [MAC Ping 服务器](/docs/management-tools/mac-server)。

启用 MAC Ping 后，同一广播域中的其他主机可以使用 ping 工具 Ping 某个 MAC 地址：

```ros
[admin@MikroTik]  > /tool/mac-server/ping/set enabled=yes 
```

Ping MAC 地址：

```ros
[admin@MikroTik]  > /ping 00:0C:42:72:A1:B0
HOST                                    SIZE  TTL TIME  STATUS                                         
00:0C:42:72:A1:B0                       56        0ms  
00:0C:42:72:A1:B0                       56        0ms  
    sent=2 received=2 packet-loss=0% min-rtt=0ms avg-rtt=0ms max-rtt=0ms 
```

:::info
默认情况下，MAC ping 会尝试通过所有活动接口到达目标。如果目标可通过多个接口到达，则可能产生不必要的流量和重复的回复。要将 MAC ping 限制到特定接口，请使用接口选择器（在 MAC 地址后附加 `%`，再接接口名称）。例如：`/ping 00:11:22:33:44:55%ether1`
:::
