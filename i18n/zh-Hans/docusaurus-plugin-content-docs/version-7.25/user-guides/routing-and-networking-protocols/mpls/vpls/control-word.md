---
title: "Control Word"
description: "VPLS 在 RouterOS 中使用 Control Word（CW）进行数据包分片和重组，会增加 4 字节开销以应对 L2MTU 限制。CW 字段包括标志、分片指示符、长度和用于跟踪数据包的序列号，其使用由 `use-control-word` 参数控制。"
tags:
  - 'vpls'
  - 'mpls'
  - 'control-word'
  - 'fragmentation'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/mpls/vpls/control-word
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "memory"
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

- 0000 - 4 位，用于标识该数据包为 PW（而非 IP）。
- Flags - 4 位。
- Frag - 2 位，表示载荷分片。
- Len - 6 位。
- Seq - 16 位序列号，用于检测数据包丢失 / 乱序。

根据 RFC，序列号的生成与处理均为可选。
