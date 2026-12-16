---
title: "Traceroute"
description: "RouterOS traceroute 工具：列出通往主机的路径上的路由器，读取每跳丢包和往返统计信息，定位路径中断、形成环路或被过滤的位置，并从 VRF 或指定的源地址进行跟踪。"
tags:
  - 'traceroute'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/traceroute
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T04:34:40.398Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

Traceroute 列出数据包在前往远程主机途中经过的路由器，并显示每个路由器响应的探测次数和响应时间。使用该工具可查找连接故障或变慢的位置，包括自身网络、ISP 网关或更远处。若仅需测试单台主机是否响应，使用 [ping](/docs/diagnostics-monitoring-and-troubleshooting/ping)。

Traceroute 利用 IP 头中的生存时间（TTL）字段防止路由环路：每个路由器转发数据包时，都将数据包的 TTL 减 1；当 TTL 归零时，路由器丢弃该数据包，并向发送方返回 ICMP time exceeded 消息。Traceroute 以 TTL 1 发送第一个探测，因此路径上的第一个路由器会响应；下一个探测的 TTL 为 2，可到达第二个路由器，依此类推，直至探测到达目的地，由目的地直接响应探测。

RouterOS 以 ICMP 回显请求作为探测，最远探测 30 跳。一轮完成后，它开始下一轮，每秒最多启动一轮，并像 `mtr` 工具一样为每一跳保留统计，直到使用 <kbd>Control</kbd>+<kbd>C</kbd> 停止该工具，或已经完成 `count` 轮，或运行时间达到 `duration`。其他系统也有类似工具：Unix-like 系统上的 `traceroute` 或 `tracepath`，以及 Windows 上的 `tracert`。

## 追踪到主机的路径 {#trace-the-path-to-a-host}

跟踪到服务器的路径，共进行三轮探测：

```ros
/tool/traceroute 198.51.100.10 count=3
```

```text
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV
#  ADDRESS        LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV
0  203.0.113.1    0%       3  0.3ms  0.4  0.3   0.4          0
1  203.0.113.6    0%       3  0.4ms  0.4  0.4   0.4          0
2  198.51.100.10  0%       3  0.5ms  0.5  0.5   0.5          0
```

数据包经过 203.0.113.1 和 203.0.113.6 两台路由器后到达服务器。`#` 列从 0 开始，因此第 0 行是第一跳。每轮探测后，表格原位更新。各列说明如下：

- `ADDRESS` - 响应此跳的路由器地址：路由器发送响应时使用的地址，通常为其面向源端的接口地址。
- `LOSS` - 此跳探测中未获得响应的探测占比。
- `SENT` - 向此跳发送的探测数量。
- `LAST`, `AVG`, `BEST`, `WORST` - 最后一次响应的往返时间，以及往返时间的平均值、最短值和最长值，单位为毫秒。当最后一次探测未获得响应时，`LAST` 显示 `timeout`。
- `STD-DEV` - 往返时间的标准差，单位为毫秒：表示各轮次之间的变化幅度。
- `STATUS` - 当某一跳以错误响应而非时间过期响应时显示此列，例如防火墙拒绝流量时。

## 显示主机名 {#show-host-names}

使用 `use-dns=yes` 时，traceroute 显示每一跳的主机名，而不是其地址。路由器通过其自身的 [DNS 解析器](/docs/network-management/dns) 发送反向 DNS 查询来查找名称，因此没有反向 DNS 记录的跳仍保留其地址。目标也可以是主机名：

```ros
/tool/traceroute server.example.com count=3 use-dns=yes
```

```text
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV
#  ADDRESS                 LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV
0  edge1.isp.example.net.  0%       3  0.4ms  0.5  0.4   0.5    0
1  core1.isp.example.net.  0%       3  0.4ms  0.5  0.4   0.6    0.1
2  server.example.com.     0%       3  0.6ms  0.6  0.5   0.7    0.1
```

名称可以显示路由器所属的网络或位置。

## 查找路径中断的位置 {#find-where-the-path-breaks}

当主机不响应时，traceroute 显示数据包到达的距离。以下每个输出都显示一种典型结果。

### 跳点停止响应 {#hops-stop-answering}

```ros
/tool/traceroute 198.51.100.10 count=1 max-hops=4
```

```text
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV
#  ADDRESS      LOSS  SENT  LAST     AVG  BEST  WORST  STD-DEV
0  203.0.113.1  0%       1  0.4ms    0.4  0.4   0.4          0
1               100%     1  timeout
2               100%     1  timeout
3               100%     1  timeout
```

第一台路由器有响应，但其后无任何响应。问题位于最后一个有响应的跳点之后：链路中断、缺少路由、缺少返回您地址的路由（例如，跟踪时将 `src-address` 设置为远程网络不回程路由的 LAN 地址），或防火墙丢弃数据包且不回复。检查路由器 203.0.113.1：查看其到目的地的路由及其到下一跳的链路。未设置 `max-hops` 时，跟踪会持续显示超时，直至 30 跳为止。

当路径中每台路由器均有响应，但目的地本身丢弃 ICMP echo 请求时，也会出现相同输出：最后一个路由器之后的行均为空。对目的地执行 [Ping](/docs/diagnostics-monitoring-and-troubleshooting/ping)，或在其位于直连子网时使用 [ARP ping](/docs/diagnostics-monitoring-and-troubleshooting/ping#find-a-host-that-does-not-answer-ping)。

### 路由器拒绝流量 {#a-router-rejects-the-traffic}

```ros
/tool/traceroute 198.51.100.10 count=1
```

```text
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV, STATUS
#  ADDRESS      LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV  STATUS
0  203.0.113.1  0%       1  0.4ms  0.4  0.4   0.4          0
1  203.0.113.1  0%       1  0.3ms  0.3  0.3   0.3          0  host unreachable from 203.0.113.1
2               0%       0  0ms
```

路由器 203.0.113.1 对第二个探测返回错误响应，而不是转发数据包，跟踪至此结束；其后的空行表示探测未到达的跳数。`host unreachable from 203.0.113.1` 表示路由器无法将数据包投递到主机；防火墙规则以 `reject-with=icmp-host-unreachable` 拒绝数据包时返回相同响应。`network unreachable from 203.0.113.1` 表示路由器没有到目标网络的路由，或防火墙规则以默认 `reject` 动作拒绝数据包。`packet filtered from 203.0.113.1` 表示路由器上的防火墙以“管理禁止”方式拒绝数据包（`reject-with=icmp-admin-prohibited`）；[ping](/docs/diagnostics-monitoring-and-troubleshooting/ping) 显示相同响应 `admin prohibited`。

### 同一路由器重复出现 {#the-same-routers-repeat}

```ros
/tool/traceroute 198.51.100.10 count=1 max-hops=8
```

```text
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV
#  ADDRESS      LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV
0  203.0.113.1  0%       1  0.4ms  0.4  0.4   0.4          0
1  203.0.113.6  0%       1  0.4ms  0.4  0.4   0.4          0
2  203.0.113.1  0%       1  0.4ms  0.4  0.4   0.4          0
3  203.0.113.6  0%       1  0.6ms  0.6  0.6   0.6          0
4  203.0.113.1  0%       1  0.5ms  0.5  0.5   0.5          0
5  203.0.113.6  0%       1  0.6ms  0.6  0.6   0.6          0
6  203.0.113.1  0%       1  0.7ms  0.7  0.7   0.7          0
7  203.0.113.6  0%       1  0.8ms  0.8  0.8   0.8          0
```

两台路由器交替转发，形成路由环路。每台路由器都将目标路由指向另一台路由器，数据包来回转发，直至 TTL 耗尽。检查两台路由器上到目标的路由。向目标执行 [ping](/docs/diagnostics-monitoring-and-troubleshooting/ping) 时，返回其中一台路由器发出的 `TTL exceeded`，而不是回复。

路由器 203.0.113.1 从 203.0.113.6 接收环路数据包的接口，与接收你的探测的接口不同，但每次都从自身地址向你返回响应。

### 某一跳显示丢包，后续各跳未丢包 {#one-hop-shows-loss-later-hops-do-not}

```ros
/tool/traceroute 198.51.100.10 count=10
```

```text
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV
#  ADDRESS        LOSS  SENT  LAST     AVG  BEST  WORST  STD-DEV
0  203.0.113.1    0%      10  0.2ms    0.2  0.2   0.4    0.1
1  203.0.113.6    90%     10  timeout  0.4  0.4   0.4    0
2  198.51.100.10  0%      10  0.8ms    0.8  0.5   0.8    0.1
```

路由器 203.0.113.6 在 10 个探测请求中仅响应 1 个，但发送到服务器的每个探测请求（路径经同一路由器）均收到响应。许多路由器限制发送超时消息的频率，或为其设置较低优先级，因此，未持续到后续各跳的丢包并非路径中的数据包丢失。真实的数据包丢失从某一跳开始，并出现在其后的每一跳。从不发送超时消息的路由器显示为丢包率 100% 的一跳，其前后有响应的跳之间没有地址。

### 往返时延增大 {#round-trip-times-grow}

某一跳的往返时延包含从该路由器返回的路径时延。若时延在某一跳升高，并在后续每一跳均保持较高水平，则表明该跳之前的链路速度慢、距离长或存在拥塞。若仅某一跳的时延较高或 `STD-DEV` 较大，且其后时延正常，则表明该路由器响应较慢，并非经过该路由器的流量较慢。

## 查找 MTU 较小的一跳 {#find-the-hop-with-the-smaller-mtu}

当设置 `do-not-fragment` 且 `size` 较大时，探测数据包无法分片；需经 MTU 较小的链路转发这些数据包的路由器将返回错误：

```ros
/tool/traceroute 198.51.100.10 size=1500 do-not-fragment count=1
```

```text
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV, STATUS
#  ADDRESS      LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV  STATUS
0  203.0.113.1  0%       1  0.5ms  0.5  0.5   0.5          0
1  203.0.113.6  0%       1  0.6ms  0.6  0.6   0.6          0
2  203.0.113.6  0%       1  0.6ms  0.6  0.6   0.6          0  fragmentation needed from 203.0.113.6
3               0%       0  0ms
```

路由器 203.0.113.6 的链路 MTU 较小。查找路径的 MTU，请参阅 ping 页面中的 [查找路径 MTU](/docs/diagnostics-monitoring-and-troubleshooting/ping#find-the-path-mtu)。

## 从 VRF 或指定源地址跟踪 {#trace-from-a-vrf-or-a-specific-source}

默认情况下，Traceroute 通过主路由表，从出口接口的地址发送探测包。在运营商路由器上，客户网络通常位于 [VRF](/docs/user-guides/routing-and-networking-protocols/vrf) 中；`vrf` 可跟踪客户流量的路径：

```ros
/tool/traceroute 198.51.100.10 vrf=customer1
```

`vrf` 仅接受 VRF。为策略路由创建的路由表不是 VRF，该命令会拒绝该路由表。

若要跟踪特定网络流量所看到的路径，例如从 LAN 地址而非 WAN 地址发送，请设置探测包的源地址。与源地址匹配的[路由规则](/docs/user-guides/routing-and-networking-protocols/policy-routing)同样适用于探测包，因此 `src-address` 也可跟踪策略路由表的路径：

```ros
/tool/traceroute 198.51.100.10 src-address=192.168.88.1
```

`interface` 通过某个接口发送探测包。当不存在经该接口到达目标的路由时，路由器将目标视为该接口上的直连目标，并为该目标发送 ARP 请求，因此跟踪只会超时。

## 技术细节 {#technical-details}

### Probes

- The probes are ICMP echo requests. `size` is the size of the whole IP packet: the default of 28 bytes is an IPv4 header and an ICMP header without any payload.
- The first probe of a round has TTL 1, and each next probe one more. A probe waits up to `timeout`, 1 second by default, for its answer; the next probe is sent as soon as the answer arrives or the timeout expires.
- A round ends when the destination answers, when a router answers with a destination unreachable message, or after `max-hops` probes, 30 by default. The next round starts when the round is done, at the earliest one second after the previous round started.
- With `protocol=udp`, the probes are UDP datagrams to `port`, 33434 by default. The destination port is the same for every probe; the source port changes from hop to hop. The destination answers with an ICMP port unreachable message instead of an echo reply.

### WinBox 和 WebFig 中的主机名 {#host-names-in-winbox-and-webfig}

在 WinBox 4 或 WebFig 的 Tools > Traceroute 中输入主机名时，路由器使用自身的 [DNS 解析器](/docs/network-management/dns) 解析该名称。WinBox 3 在运行所在计算机上解析该名称。

有关所有参数，请参阅 CLI 参考中的 [`/tool/traceroute`](/docs/cli-reference/tool/traceroute)。
