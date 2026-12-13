---
title: "Torch"
description: "MikroTik Torch 是一款实时流量监控工具，可观察经过接口的网络流量，并支持分析源/目的地址、端口、协议、MAC、VLAN ID 和 DSCP 值，以便进行故障排查。"
tags:
  - 'traffic-monitoring'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/torch
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T06:42:12.400Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MikroTik Torch 是一款实时流量监控工具，用于观察流经特定接口的流量。它是实时排查故障和分析网络负载的必备实用工具。

观看[介绍此功能的视频](https://youtu.be/45E2uwI3xhc)。

:::warning
Torch 捕获的流量是在防火墙过滤之前看到的。这意味着你会看到最终可能被防火墙规则丢弃的数据包。
:::

```ros
/tool/torch interface=ether1 src-address=0.0.0.0/0 dst-address=0.0.0.0/0
```

可以监控按以下方式分类的流量：

- 源地址和目标地址（IPv4 和 IPv6）。
- 端口和协议。
- MAC 协议和 MAC 地址。
- VLAN ID。
- DSCP。

### 使用示例 {#usage-example}

要监控来自特定子网的 `ether1` 上的 HTTP 和 HTTPS 流量（接口可以是不带名称的参数）：

```ros
/tool/torch ether1 port=80,443 src-address=192.168.88.0/24
```

Torch 会显示所选协议，以及所选接口上每个条目的 TX/RX 数据速率。

:::warning
启用 client-to-client forwarding 后，Wireless 客户端之间的单播流量对 Torch 工具不可见。同样，经网桥上的 hardware-offloading 处理的数据包也不可见（不过未知单播、广播和部分组播流量仍然可见）。
:::
