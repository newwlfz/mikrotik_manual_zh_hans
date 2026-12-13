---
title: "防火墙"
description: "MikroTik RouterOS 防火墙提供有状态和无状态数据包过滤、NAT 和高级流量分类，以保障网络数据流安全并防止未经授权的访问。它包括 filter/raw、mangle 和 nat 模块，并带有预定义链，以便高效管理规则。"
tags:
  - 'firewall'
  - 'packet-flow'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/firewall
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "防火墙"
translated_at: "2026-12-13T13:08:05.039Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

![Firewall fundamentals](/img/f4625aee0e2b1d17.webp)

防火墙实现有状态（利用连接跟踪）和无状态数据包过滤，从而提供用于管理发往、来自以及经过路由器的数据流的安全功能。它还与网络地址转换（NAT）配合，作为防止未经授权访问直连网络和路由器本身的工具，同时可作为出站流量的过滤器。

网络防火墙可防止外部威胁接触网络内部的敏感数据。只要不同网络连接在一起，就始终存在有人从你的网络外部闯入你的 LAN 的威胁。此类入侵可能导致私有数据被窃取并散布、有价值的数据被篡改或销毁，甚至整个硬盘被擦除。防火墙用于防止或尽量降低连接其他网络时固有的安全风险。正确配置的防火墙在高效、安全的网络基础设施部署中起着关键作用。

MikroTik RouterOS 的防火墙实现非常强大，功能包括：

- 无状态数据包检测。
- 有状态数据包检测。
- 第 7 层协议检测。
- 点对点协议过滤。
- 流量分类依据：
  - 源 MAC 地址。
  - IP 地址（网络或列表）和地址类型（广播、本地、组播、单播）。
  - 端口或端口范围。
  - IP 协议。
  - 协议选项（ICMP 类型和代码字段、TCP 标志、IP 选项和 MSS）。
  - 数据包到达或离开的接口。
  - 内部流标记和连接标记。
  - DSCP 字节。
  - 数据包内容。
  - 数据包到达速率和序列号。
  - 数据包大小。
  - 数据包到达时间。

以及更多内容！

防火墙分为三个主要模块：

- **filter/raw** - 用于根据已配置的策略拒绝流量。在 RAW 表中进行过滤可在不需要连接跟踪时节省资源。
- **mangle** - 用于标记特定连接、数据包、流，设置优先级以及执行其他任务。
- **nat** - 用于设置地址转换规则、重定向和端口转发。

## Chains

防火墙过滤规则按链分组。这样，数据包可在一条链中按某个共同条件进行匹配，然后传递到另一条链，按其他共同条件进行处理。

例如，数据包应匹配 IP 地址:端口对。当然，可以在 forward 链中添加所需数量的、按 IP 地址:端口匹配的规则来实现，但更好的方法可能是添加一条匹配来自特定 IP 地址流量的规则。然后，可将针对各个端口执行匹配的规则添加到“**mychain**”链中，而无需指定 IP 地址。

```ros
/ip/firewall/filter 
add chain=mychain protocol=tcp dst-port=22 action=accept
add chain=mychain protocol=tcp dst-port=23 action=accept

add action=jump chain=input src-address=1.1.1.2/32 jump-target="mychain"
```

处理链时，规则按从上到下的列出顺序从链中取出。如果数据包匹配规则的条件，则对其执行指定的操作，并且不再处理该链中的其他规则（例外是 **passthrough** 操作和某些 [Mangle](/docs/firewall-and-quality-of-service/firewall/mangle) 操作）。

如果数据包未匹配该链中的任何规则，则接受该数据包。

每个防火墙模块都有自己预定义的链：

- **raw**：
  - prerouting（预路由）
  - output（输出）
- **filter**：
  - input（输入）
  - forward（转发）
  - output（输出）
- **mangle**：
  - prerouting（预路由）
  - input（输入）
  - forward（转发）
  - output（输出）
  - postrouting（后路由）
- **nat**：
  - srcnat（源地址转换）
  - dstnat（目的地址转换）
  - input（输入）
  - output（输出）

RouterOS 中更详细的数据包处理过程请参见 [RouterOS 中的数据包流](/docs/firewall-and-quality-of-service/packet-flow-in-routeros) 示意图。
