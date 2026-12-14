---
title: "Control Word"
description: 'VPLS uses Control Words (CW) for packet fragmentation and reassembly in RouterOS, adding 4-byte overhead to handle L2MTU limitations. CW fields include flags, fragmentation indicators, length, and sequence numbers for packet tracking, with usage controlled by the `use-control-word` parameter.'
tags:
  - 'vpls'
  - 'mpls'
  - 'control-word'
  - 'fragmentation'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/mpls/vpls/control-word
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T23:46:09.377Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

VPLS 通过数据包交换网络（PSN）上的**伪线（PW）**隧道连接各站点，使远程站点共享一个以太网广播域。由于 VPLS 封装会增加额外开销，LSP 中的每个接口都应能够传输足够大的数据包。

每种以太网芯片组在可传输的最大数据包大小方面都有硬件限制。即使现在，仍有一些以太网仅支持一个 VLAN 标签，这意味着不含以太网帧头和校验和的最大数据包大小（L2MTU）为 1504 字节。显然，这不足以在不分片的情况下转发 VPLS 封装的以太网帧（至少需要支持 1526 的 L2MTU）。有关 RouterBOARD 上支持的最大 L2MTU，请参阅 [RouterOS 中的 MTU](/docs/hardware/mtu-in-routeros)。

由于并非所有 RouterBOARD 都支持足够的 L2MTU 来在不分片的情况下传输 VPLS 封装的数据包，RouterOS 依据 RFC 4623，使用 4 字节的 **Control Word（CW）** 添加了对伪线分片与重组（PWE3）的支持。

## Control Word 用法 {#control-word-usage}

在 RouterOS 中，Control Word 用于在 VPLS 隧道内进行数据包分片和重组。这通过使用可选的 **Control Word (CW)** 来实现。CW 添加在 PW 标签（解复用器）与数据包有效载荷之间，并增加 4 字节的额外开销。

:::warning
未实现 OOO 数据包的重排序，乱序分片将被丢弃
:::

CW 的使用由 VPLS 配置中的 `use-control-word` 参数控制。

![](/img/53a24ce6c27ddc30.jpg#gh-light-mode-only)
![](/img/012019abb10aff98.png#gh-dark-mode-only)

可以看到，**Control Word** 分为 5 个字段：

- 0000 - 4-bit identifies that the packet is PW (not IP).
- Flags - 4bits.
- Frag - 2bits value that indicates payload fragmentation.
- Len - 6bits.
- Seq - 16bits sequence number used to detect packet loss / misordering.

According to RFC, generation and processing of sequence numbers are optional.
