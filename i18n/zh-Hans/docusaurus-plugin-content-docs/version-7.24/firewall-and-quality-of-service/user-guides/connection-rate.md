---
title: "连接速率"
description: "Connection Rate 是 MikroTik RouterOS 的一项防火墙功能，它根据连接速度监控并过滤流量，使用 ''connection-bytes'' 和 ''connection-rate'' 检测高速连接，以便进行优先级处理或限速。"
tags:
  - 'firewall'
  - 'traffic-management'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/user-guides/connection-rate
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "连接速率"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

Connection Rate 是一种防火墙匹配器，可根据连接的当前速度捕获流量。

## Theory

连接跟踪表中的每个条目都代表双向通信。每当数据包与某个条目关联时，数据包大小值（包括 IP 头）就会累加到该条目的 "connection-bytes" 值中。（换言之，"connection-bytes" 同时包含上传和下载。）

Connection Rate 根据 "connection-bytes" 的变化计算连接速度。连接速度每秒重新计算一次，不进行任何平均。

"connection-bytes" 和 "connection-rate" 两个选项仅对 TCP 和 UDP 流量有效。（需要指定协议才能启用这些选项。）在 "connection-rate" 选项中，可以指定想要捕获的速度范围：

```ros
ConnectionRate ::= [!]From-To
  From,To ::= 0..4294967295    (integer number)
```

### 规则示例 {#rule-example}

当连接速率低于 100kbps 时，以下规则会捕获经过路由器的 TCP/UDP 流量：

```ros
/ip/firewall/filter
add action=accept chain=forward connection-rate=0-100k protocol=tcp
add action=accept chain=forward connection-rate=0-100k protocol=udp
```

## 应用示例 - 流量优先级 {#application-example---traffic-prioritization}

Connection-rate 可用于多种场景（这些场景仍有待实现），但最常见的配置是检测“高负载连接”（长时间保持高速率的连接，例如 P2P、HTTP、FTP 下载）并为其设置较低的优先级。这样便可以提高其他所有流量的优先级，这些流量通常包括 VoIP、HTTP 浏览和在线游戏。

本示例所述方法可与其他流量检测和优先级排序方式配合使用。由于 connection-rate 选项没有平均值，因此需要确定用于识别“重负载连接”的阈值。若假设普通 HTTP 浏览连接小于 500kB（4Mb），且 VoIP 所需速率不超过 200kbps，则任何在前 500kB 之后速率仍高于 200kbps 的连接均可视为“重负载”。

（您的网络中 HTTP 浏览的 connection-bytes 和 VoIP 的 connection-rate 可能有所不同，因此应用本示例前请自行调研。）

本示例假设到 ISP 的上传和下载连接均为 6Mbps。

### 急性子快速入门 {#quick-start-for-impatient}

```ros
/ip/firewall/mangle
add chain=forward action=mark-connection connection-mark=!heavy_traffic_conn new-connection-mark=all_conn
add chain=forward action=mark-connection connection-bytes=500000-0 connection-mark=all_conn connection-rate=200k-100M new-connection-mark=heavy_traffic_conn protocol=tcp
add chain=forward action=mark-connection connection-bytes=500000-0 connection-mark=all_conn connection-rate=200k-100M new-connection-mark=heavy_traffic_conn protocol=udp
add chain=forward action=mark-packet connection-mark=heavy_traffic_conn new-packet-mark=heavy_traffic passthrough=no
add chain=forward action=mark-packet connection-mark=all_conn new-packet-mark=other_traffic passthrough=no

/queue/tree
add name=upload parent=public max-limit=6M
add name=other_upload parent=upload limit-at=4M max-limit=6M packet-mark=other_traffic priority=1
add name=heavy_upload parent=upload limit-at=2M max-limit=6M packet-mark=heavy_traffic priority=8
add name=download parent=local max-limit=6M
add name=other_download parent=download limit-at=4M max-limit=6M packet-mark=other_traffic priority=1
add name=heavy_download parent=download limit-at=2M max-limit=6M packet-mark=heavy_traffic priority=8
```

#### Explanation

在 Mangle 中，需要将所有连接分为两组，然后对来自这两个组的数据包进行标记。由于讨论的是客户端流量，最合理的标记位置是 Mangle 的 forward 链。

请注意，一旦“重”连接的优先级较低且队列达到 max-limit，“重”连接就会降速，connection-rate 也会降低。这将导致其优先级变为更高，该连接在短时间内能够获得更多流量；当 connection-rate 再次升高时，又会再次导致优先级变为更低。为避免这种情况，必须确保“重”连接一经检测到，就始终标记为“重”连接。

#### IP 防火墙 mangle {#ip-firewall-mangle}

该规则将确保“重”连接保持为“重”连接，并对其余连接使用默认连接标记：

```ros
/ip/firewall/mangle
add chain=forward action=mark-connection connection-mark=!heavy_traffic_conn new-connection-mark=all_conn
```

这两条规则将按照我们的标准标记所有高负载连接：任何连接在前 500kB 之后速度仍高于 200kbps，即可视为“高负载”：

```ros
add chain=forward action=mark-connection connection-bytes=500000-0 \
    connection-mark=all_conn connection-rate=200k-100M new-connection-mark=heavy_traffic_conn protocol=tcp
add chain=forward action=mark-connection connection-bytes=500000-0 \
    connection-mark=all_conn connection-rate=200k-100M new-connection-mark=heavy_traffic_conn protocol=udp
```

Mangle 中的最后两条规则将仅标记来自相应连接的所有流量：

```ros
add chain=forward action=mark-packet connection-mark=heavy_traffic_conn new-packet-mark=heavy_traffic passthrough=no
add chain=forward action=mark-packet connection-mark=all_conn new-packet-mark=other_traffic passthrough=no
```

#### Queue

这是一个简单的队列树，放置在 Interface HTB 上——“public”是 ISP 连接到的接口，“local”是客户端所在的接口。如果有超过 1 个“public”或超过 1 个“local”，则需要分别对上传和下载进行 Mangle，并将队列树放在 global-out 中：

```ros
/queue/tree
add name=upload parent=public max-limit=6M
add name=other_upload parent=upload limit-at=4M max-limit=6M packet-mark=other_traffic priority=1
add name=heavy_upload parent=upload limit-at=2M max-limit=6M packet-mark=heavy_traffic priority=8
add name=download parent=local max-limit=6M
add name=other_download parent=download limit-at=4M max-limit=6M packet-mark=other_traffic priority=1
add name=heavy_download parent=download limit-at=2M max-limit=6M packet-mark=heavy_traffic priority=8
```
