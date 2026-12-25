---
title: "流量流"
description: "MikroTik Traffic-Flow 通过收集经过路由器的数据包统计信息来提供网络监控和计费，支持 NetFlow 版本 1、5、9 和 IPFIX，以便灵活进行流分析。它允许配置接口、缓存条目、超时时间、数据包采样以及用于传输流数据的目标主机。"
tags:
  - 'traffic-flow'
  - 'netflow'
  - 'ipfix'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/traffic-flow
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "流量统计"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

MikroTik Traffic-Flow 是一个提供经过路由器的数据包统计信息的系统。除了网络监控和计费之外，系统管理员还可以识别网络中可能出现的各种问题。借助 Traffic-Flow，可以分析并优化整体网络性能。由于 Traffic-Flow 与 Cisco NetFlow 兼容，因此可与各种专为 Cisco NetFlow 设计的工具配合使用。

Traffic Flow 只能处理由路由器 CPU 处理的流量，因此硬件卸载的流量不会出现在 Traffic Flow 的流中（例如，硬件卸载的桥接流量）。

Traffic-Flow 支持以下 NetFlow 格式：

- **version 1**：这是 NetFlow 使用的原始格式。它提供有关流经路由器的 IP 数据包的基本信息，但不支持高级功能，例如不同类型的协议和 Type of Service（ToS）。
- **version 5**：这是对 version 1 的增强，此格式支持 Type of Service（ToS）、TCP 标志和自治系统号等附加功能。除 version 1 外，version 5 还可包含 BGP AS 和流序列号信息。目前，RouterOS 不包含 BGP AS 号。
- **version 9**：此版本引入了基于模板的导出格式，从而实现了可扩展性，并支持先前版本无法处理的新记录类型。它可以根据已定义的模板导出数据，并且能够导出 IPv4 和 IPv6 流信息。
- **IPFIX**：该协议由 IETF 标准化，基于 NetFlow Version 9。它进一步扩展了功能，支持更可定制、更灵活的流记录。IPFIX 支持 NetFlow 未涵盖的新技术，例如组播。

## 常规 {#general}

**子菜单：** `/ip/traffic-flow`

本节列出 Traffic-Flow 的配置属性。

| 属性 | 说明 |
| :-- | :-- |
| **interfaces**（*string \| all*；默认值：**all**） | 这些接口的名称将用于收集 traffic-flow 的统计数据。若要指定多个接口，请用逗号分隔。 |
| **cache-entries**（*128k \| 16k \| 1k \| 256k \| 2k \| ...*；默认值：**4k**） | 可同时存在于路由器内存中的流数量。 |
| **active-flow-timeout**（*time*；默认值：**30m**） | 流的最大生存时间。 |
| **inactive-flow-timeout**（*time*；默认值：**15s**） | 流处于空闲状态时保持活动的时间。如果连接在此超时时间内没有收到任何数据包，traffic-flow 会将该数据包作为新流发送。若该超时值过小，可能产生大量流并导致缓冲区溢出。 |
| **packet-sampling**（*no \| yes*；默认值：**no**） | 启用或禁用数据包采样功能。 |
| **sampling-interval**（*integer*；默认值：**0**） | 连续采样的数据包数量。 |
| **sampling-space**（*integer*；默认值：**0**） | 连续跳过的数据包数量。<br/> |

:::warning
info

RouterOS **v7** 支持数据包采样。
:::

在以下示例中：

```ros
/ip/traffic-flow/set packet-sampling=yes sampling-interval=2222 sampling-space=1111
```

将采样 2222 个连续数据包，然后省略 1111 个。随后按此方式重复采样周期。

## Targets

**子菜单：** `/ip/traffic-flow/target`

使用 Traffic-Flow 目标可以指定将从路由器收集 Traffic-Flow 信息的主机。

| 属性 | 说明 |
| :-- | :-- |
| **src-address** *(IP；默认：)* | 发送 Traffic-Flow 统计信息时用作源地址的 IP 地址 |
| **dst-address** (*IP*；默认：) | 接收路由器发出的 Traffic-Flow 统计数据包的主机的 IP 地址。 |
| **port** *(Port；默认：2055)* | 接收路由器发出的 Traffic-Flow 统计数据包的主机的端口（UDP）。 |
| **v9-template-refresh** (*integer*；默认：**20**) | 发送多少个数据包后，将模板发送到接收主机（仅适用于 NetFlow 版本 9 和 IPFIX） |
| **v9-template-timeout** (*time*；默认：) | 如果模板尚未发送，经过多长时间后发送该模板。（仅适用于 NetFlow 版本 9 和 IPFIX） |
| **version** (*1 \| 5 \| 9 \| IPFIX*；默认：) | 要使用的 NetFlow 版本格式 |

## IPFIX

**子菜单：** `/ip/traffic-flow/ipfix`

允许自定义流记录

| 属性 | 说明 |
| :-- | :-- |
| **bytes** | 该流中已处理的字节总数。 |
| **ip-total-length** | IP 数据包的长度，以字节为单位。 |
| **src-address** | 该流的源 IP 地址。 |
| **dst-address** | 该流的目的 IP 地址。 |
| **ipv6-flow-label** | IPv6 头中的标签字段，用于对流进行分类。 |
| **src-address-mask** | 源地址的网络掩码，可用于汇总数据。 |
| **dst-address-mask** | 目的地址的网络掩码。 |
| **is-multicast** | 指示该流是否为组播流。 |
| **src-mac-address** | 源 MAC 地址。 |
| **dst-mac-address** | 目的 MAC 地址。 |
| **last-forwarded** | 流中最后一个被转发数据包的时间戳。 |
| **src-port** | 源端口号。 |
| **dst-port** | 目的端口号。 |
| **nat-dst-address** | 经 NAT 转换后的目的 IP 地址。 |
| **sys-init-time** | 系统初始化时间，可用于时序分析。 |
| **first-forwarded** | 流中第一个被转发数据包的时间戳。 |
| **nat-dst-port** | 经 NAT 转换后的目的端口号。 |
| **tcp-ack-num** | TCP 连接中的确认号。 |
| **gateway** | 该流所经网关的 IP 地址。 |
| **nat-events** | 与该流网络地址转换相关的事件。 |
| **tcp-flags** | TCP 头中的标志位（如 SYN、ACK）。 |
| **icmp-code** | 用于错误消息和运行信息的 ICMP 代码。 |
| **nat-src-address** | 经 NAT 转换后的源 IP 地址。 |
| **icmp-type** | ICMP 消息类型，对诊断消息很重要。 |
| **nat-src-port** | 经 NAT 转换后的源端口号。 |
| **tcp-seq-num** | TCP 连接中的序列号。 |
| **tcp-window-size** | TCP 连接中的窗口大小，表示接收数据缓冲的规模。 |
| **igmp-type** | Internet Group Management Protocol 的操作类型。 |
| **out-interface** | 该流的数据包发出的接口。 |
| **in-interface** | 该流的数据包接收的接口。 |
| **packets** | 该流中已处理的数据包数。 |
| **ip-header-length** | IP 头的长度。 |
| **protocol** | 协议号（如 TCP、UDP、ICMP）。 |
| **tos** | IP 头中的 Type of Service 字段，指示数据包的优先级和处理方式。 |
| **ttl** | 数据包的 Time To Live，每经过一个路由器递减，以防止无限循环。 |
| **udp-length** | UDP 载荷的长度。 |

## 备注 {#notes}

查看[数据包流程图](../firewall-and-quality-of-service/packet-flow-in-routeros.md)可以看到，Traffic Flow 位于 input、forward 和 output 链栈的末端。这意味着 Traffic Flow 只统计到达这些链之一的流量。

例如，在交换机上设置镜像端口，将镜像端口连接到路由器，并设置 Traffic Flow 统计镜像数据包。遗憾的是，这种配置不会生效，因为镜像数据包在到达 input 链之前就会被丢弃。

如果流量经过其他接口和监控接口，这些接口也会出现在报告中。

## 示例 {#examples}

本示例演示如何在路由器上配置 Traffic-Flow。

在路由器上启用 Traffic-Flow：

```ros
[admin@MikroTik] /ip/traffic-flow> set enabled=yes
[admin@MikroTik] /ip/traffic-flow> print
                enabled: yes
             interfaces: all
          cache-entries: 4k
    active-flow-timeout: 30m
  inactive-flow-timeout: 15s
[admin@MikroTik] /ip/traffic-flow>
```

指定将接收 Traffic-Flow 数据包的主机的 IP 地址和端口：

```ros
[admin@MikroTik] /ip/traffic-flow/target> add dst-address=192.168.0.2 port=2055 version=9
[admin@MikroTik] /ip/traffic-flow/target> print
Flags: X - disabled 
 #   SRC-ADDRESS       DST-ADDRESS        PORT     VERSION
 0   0.0.0.0           192.168.0.2        2055     9  
[admin@MikroTik] /ip/traffic-flow/target>
```

现在，路由器开始发送带有 Traffic-Flow 信息的数据包。

:::info
要将 ntop-ng 与 MikroTik 配合使用，需要使用 Nprobe，后者是付费软件。
:::

### 查看更多 {#see-more}

- [NetFlow Fundamentals](https://etutorials.org/Networking/network+management/Part+II+Implementations+on+the+Cisco+Devices/Chapter+7.+NetFlow/Fundamentals+of+NetFlow/)
- [Traffic flow with Ntop on MikroTik](https://github.com/ntop/ntopng/issues/1575)

## 相关主题 {#related-topics}

<DocCardList />
