---
sidebar_key: "firewall-and-quality-of-service/user-guides/connection-rate"
sidebar_position: 3
title: "连接速率"
description: "Connection Rate 是 MikroTik RouterOS 的一项防火墙功能，它根据连接速度监控并过滤流量，使用 ''connection-bytes'' 和 ''connection-rate'' 检测高速连接，以便进行优先级处理或限速。"
tags:
  - 'firewall'
  - 'traffic-management'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/user-guides/connection-rate
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "连接速率"
---

连接速率（connection rate）是一种防火墙匹配器，根据连接当前的速率选择数据包。配合 `connection-bytes` 匹配器，可以找出以高速率传输大量数据的连接，例如为其分配较低的优先级。

## 工作原理 {#how-it-works}

[连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking)表中的每条记录表示双向通信。每当数据包与某条记录关联时，该数据包的大小（包括 IP 头部）会被累加到该记录的字节计数器中。`connection-bytes` 匹配器比较的就是这个计数器，因此它包含上传和下载两个方向。

`connection-rate` 匹配器比较连接当前的速率，单位为比特每秒。它是两个方向合计的速率。连接表在 `/ip/firewall/connection/print detail` 中分别以 `orig-rate` 和 `repl-rate` 显示每个方向的速率。

两个匹配器都接受一个范围：

- `connection-rate=From-To`，例如 `connection-rate=0-100k`。取值范围为 0 到 4294967295，接受 `k` 和 `M` 后缀。在范围前加上 `!` 可反转匹配结果。
- `connection-bytes=From-To`，例如 `connection-bytes=500000-0`。

在这两个匹配器中，第二个值为 `0` 表示不设上限。

### 规则示例 {#rule-example}

这些规则统计经过路由器、且属于速率低于 100 kbit/s 连接的 TCP 和 UDP 数据包：

```ros
/ip/firewall/mangle
add chain=forward action=passthrough protocol=tcp \
    connection-rate=0-100k comment="slow TCP"
add chain=forward action=passthrough protocol=udp \
    connection-rate=0-100k comment="slow UDP"
```

`/ip/firewall/mangle/print stats` 显示规则的计数器。

## 应用示例：流量优先级 {#application-example-traffic-prioritization}

连接速率的一个常见用途是检测高负载连接并为其分配较低的优先级。高负载连接会长时间保持高速率，例如下载。其他所有流量（通常包括 VoIP、网页浏览和在线游戏）则获得优先处理。

这个示例的方法可以与其他检测流量并划分优先级的方式配合使用。仅凭 `connection-rate` 也会匹配短暂的峰值，因此本示例需要一个余量来识别大流量连接。如果普通网页浏览连接短于 500 kB（4 Mb），且 VoIP 所需带宽不超过 200 kbit/s，那么任何在传输前 500 kB 之后仍保持超过 200 kbit/s 的连接，都可视为大流量连接。

你的网络可能为网页浏览设置了其他 `connection-bytes` 值，并为 VoIP 设置了其他 `connection-rate` 值。使用本示例前请先测量这些值。

本示例假设到 ISP 的上传和下载连接均为 6 Mbit/s。对于其他连接，请将 `upload` 和 `download` 队列的 `max-limit` 设置为该速率，并确保每个方向的两个 `limit-at` 值之和不超过 `max-limit`。这些规则标记 IPv4 流量。与默认配置一样，`ether1` 是 WAN 接口，`bridge` 是 LAN 接口。

:::warning
本示例的队列通过数据包标记（packet marks）选择流量。Mangle 规则不处理经 FastTrack 处理的数据包，而默认配置会对已建立的连接启用 FastTrack。本示例会标记每个转发的连接，因此请先禁用 FastTrack 规则，参见[开始之前：FastTrack](/docs/firewall-and-quality-of-service/queues/simple-queue#before-you-start-fasttrack)。
:::

### 标记连接和数据包 {#mark-the-connections-and-packets}

Mangle 规则将所有连接分为两组，然后标记每组的数据包。这里的流量是客户端流量，因此规则位于 forward 链中。

当大流量连接的优先级较低且队列达到其 `max-limit` 时，该连接会减速，其连接速率随之下降。此时，仅根据速率判断的规则会把该连接重新移回较高优先级，该连接会在短时间内获得更多流量，速率上升，于是优先级再次改变。为避免这种情况，被判定为大流量的连接会保留其标记。

```ros
/ip/firewall/mangle
add chain=forward action=mark-connection \
    new-connection-mark=all_conn connection-mark=no-mark
add chain=forward action=mark-connection protocol=tcp \
    new-connection-mark=heavy_traffic_conn connection-mark=all_conn \
    connection-bytes=500000-0 connection-rate=200k-0
add chain=forward action=mark-connection protocol=udp \
    new-connection-mark=heavy_traffic_conn connection-mark=all_conn \
    connection-bytes=500000-0 connection-rate=200k-0
add chain=forward action=mark-packet new-packet-mark=heavy_traffic \
    connection-mark=heavy_traffic_conn passthrough=no
add chain=forward action=mark-packet new-packet-mark=other_traffic \
    connection-mark=all_conn passthrough=no
```

- 第一条规则为所有尚无连接标记的连接标记 `all_conn`。被标记为大流量的连接会保留其标记，因为该规则仅匹配 `no-mark`。
- 第二条和第三条规则标记大流量的 TCP 和 UDP 连接：即带有 `all_conn` 标记、已传输超过 500 kB 且速率高于 200 kbit/s 的连接。其他协议的连接仍留在 `all_conn` 组中。
- 最后两条规则标记这两组的数据包。

### 对流量进行队列调度 {#queue-the-traffic}

队列树附加到接口上。`other` 队列具有更高的优先级，保证速率为 4 Mbit/s；`heavy` 队列的保证速率为 2 Mbit/s。有关 `limit-at`、`max-limit` 和 `priority` 的说明，请参阅 [HTB](/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket)。

```ros
/queue/tree
add name=upload parent=ether1 max-limit=6M
add name=other_upload parent=upload packet-mark=other_traffic \
    limit-at=4M max-limit=6M priority=1
add name=heavy_upload parent=upload packet-mark=heavy_traffic \
    limit-at=2M max-limit=6M priority=8
add name=download parent=bridge max-limit=6M
add name=other_download parent=download packet-mark=other_traffic \
    limit-at=4M max-limit=6M priority=1
add name=heavy_download parent=download packet-mark=heavy_traffic \
    limit-at=2M max-limit=6M priority=8
```

如果路由器有多个 WAN 接口或多个 LAN 接口，请为上传和下载流量设置不同的数据包标记，并将队列附加到 `parent=global`，详情请参阅 [Queue tree](/docs/firewall-and-quality-of-service/queues/queue-tree)。

### 检查是否正常工作 {#check-that-it-works}

从 LAN 设备发起大文件上传。在其传输前 500 kB 后，该连接会带上 `heavy_traffic_conn` 标记：

```ros
[admin@MikroTik] > /ip/firewall/connection/print where connection-mark=heavy_traffic_conn
Flags: S - SEEN-REPLY; A - ASSURED; C - CONFIRMED; s - SRCNAT
Columns: PROTOCOL, SRC-ADDRESS, SRC-PORT, DST-ADDRESS, DST-PORT, TCP-STATE, 
         TIMEOUT, ORIG-RATE
#      PRO  SRC-ADDRESS     SRC-P  DST-ADDR  DST-  TCP-STATE    TIMEO  ORIG-RA
0 SACs tcp  192.168.88.101  46326  11.0.0.2  2000  established  4m59s  5.8Mbps
```

队列统计信息显示各队列的 `rate`，单位为 bit/s。上传流量经过 `heavy_upload`。其他流量（此输出中为 100 kbit/s 的流）经过 `other_upload`：

```ros
[admin@MikroTik] > /queue/tree/print stats proplist=name,rate,dropped
0  name="upload" rate=5629904 dropped=0

1  name="other_upload" rate=101072 dropped=1403

2  name="heavy_upload" rate=5528832 dropped=1922

3  name="download" rate=34576 dropped=0

4  name="other_download" rate=1152 dropped=1354

5  name="heavy_download" rate=36552 dropped=608
```
