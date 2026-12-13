---
title: "Traceroute"
description: "Traceroute 通过分析 TTL 值和 ICMP “Time Exceeded” 报文，显示数据包到达远程主机所经过的路径，有助于识别多跳网络中的路由问题或瓶颈。"
tags:
  - 'traceroute'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/traceroute
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T06:42:12.400Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**子菜单：** `/tool/traceroute`

**Traceroute** 显示数据包到达远程主机所经过的路由器列表。**traceroute** 或 **tracepath** 工具几乎可在所有类 Unix 操作系统上使用，而 **tracert** 则可用于 Microsoft Windows 操作系统。

Traceroute 的工作原理基于 TTL 值和 ICMP “Time Exceeded” 消息。请记住，IP 报头中的 TTL 值用于避免路由环路。每一跳都会将 TTL 值递减 1。如果 TTL 达到零，数据包会被丢弃；发生这种情况时，会向发送方发回一条 ICMP Time Exceeded 消息。

最初，traceroute 会将 TTL 值设置为 1；当下一个路由器发现 TTL = 1 的数据包时，会将 TTL 值设置为零，并向源端回复一条 ICMP “time exceeded” 消息。该消息使源端得知，数据包经过该特定路由器，即构成一跳。下一次，TTL 值递增 1，依此类推。通常，通往目的地的路径上的每个路由器都会将 TTL 字段递减一个单位，直到 TTL 达到零。

使用此命令，您可以查看数据包如何在网络中传输，以及可能在何处失败或变慢。借助这些信息，您可以确定可能是哪台计算机、路由器、交换机或其他网络设备导致了网络问题或故障。

## 快速示例 {#quick-example}

通过跟踪到远程目的地的路由，可以判断连通性问题出在本地网络、ISP 网关，还是更上游的位置。

```ros
[admin@MikroTik] > tool traceroute 10.255.255.1
     ADDRESS                                    STATUS
   1       10.0.1.17 2ms 1ms 1ms 
   2    10.255.255.1 5ms 1ms 1ms
```

在此场景中，输出确认了经由本地网关 `10.0.1.17` 到达目标主机 `10.255.255.1` 的路径是通的。当排查多跳 VPN 隧道或复杂的路由表（流量可能从意料之外的出口接口发出）时，该工具尤为有用。监控每一跳的毫秒级响应时间，有助于精确定位网络基础设施中的具体瓶颈或抖动。
