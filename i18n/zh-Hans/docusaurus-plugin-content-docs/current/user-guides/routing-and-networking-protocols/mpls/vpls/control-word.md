---
sidebar_key: "user-guides/routing-and-networking-protocols/mpls/vpls/control-word"
sidebar_position: 1
title: "Control word"
description: "RouterOS 中的 VPLS Control Word：一个 4 字节的头部，使伪线能够分片并重组超出路径 MPLS MTU 的以太网帧；其中介绍其字段、`pw-control-word` 设置，以及一个 MPLS MTU 为 1500 字节的示例。"
tags:
  - 'vpls'
  - 'mpls'
  - 'control-word'
  - 'fragmentation'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/mpls/vpls/control-word
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T04:52:41.242Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

VPLS 通过分组交换网络（PSN）上的伪线（PW）将远程站点连接成一个以太网广播域。VPLS 封装会增加开销，因此标签交换路径上的每个接口都必须能够承载比客户发送的数据包更大的数据包。

每种以太网芯片组都有其可发送最大数据包的硬件限制。部分以太网接口仅支持一个 VLAN 标签：其不含以太网帧头和校验和的最大数据包大小（L2MTU）为 1504 字节。这不足以承载经过 VPLS 封装的全尺寸以太网帧：1500 字节有效载荷、14 字节以太网帧头、4 字节 Control Word 以及两个标签的 8 字节，合计 1526 字节。RouterBOARD 设备的 L2MTU 请参阅 [RouterOS 中的 MTU](/docs/hardware/mtu-in-routeros)。

并非所有 RouterBOARD 设备都支持足够大的 L2MTU，以便在不进行分片的情况下承载封装后的数据包。针对这些情况，RouterOS 支持使用 4 字节 Control Word（CW）的伪线分片和重组（[RFC 4623](https://www.rfc-editor.org/rfc/rfc4623)）。

## Control Word 的工作原理 {#how-the-control-word-works}

RouterOS 使用 Control Word 对 VPLS 隧道内的数据包进行分片和重组。Control Word 位于伪线标签与载荷之间，会增加 4 字节开销。当封装后的帧超出出接口的 MPLS MTU 时，发送方路由器会将其拆分成多个分片，远端路由器再将其重组。

:::warning
RouterOS 不会对乱序到达的分片重新排序。乱序到达的分片会被丢弃。
:::

[`/interface/vpls`](/docs/user-guides/routing-and-networking-protocols/mpls/vpls/docs/cli-reference/interface/vpls) 和 [`/routing/bgp/vpls`](/docs/user-guides/routing-and-networking-protocols/unicast/bgp) 的 `pw-control-word` 参数用于控制 Control Word：

- `default`：LDP 信令和 BGP 信令的 VPLS 使用 Control Word。Cisco 风格的 VPLS（`cisco-static-id`）不使用。
- `enabled`：始终使用。
- `disabled`：从不使用。

在两端设置相同的值。如果只有一端为 `disabled`，伪线仍可运行，但该端发送帧时不带 Control Word，也不对其进行分片。

![VPLS packet without and with the control word: MPLS label, PW label, control word and encapsulated Ethernet frame. The control word has the fields 0000, Flags, Frag, Length and Sequence Number.](/img/53a24ce6c27ddc30.jpg#gh-light-mode-only)
![VPLS packet without and with the control word: MPLS label, PW label, control word and encapsulated Ethernet frame. The control word has the fields 0000, Flags, Frag, Length and Sequence Number.](/img/012019abb10aff98.png#gh-dark-mode-only)

Control Word 包含五个字段：

- 0000：4 位，始终为 0。IPv4 数据包以 4 开头，IPv6 数据包以 6 开头，因此，若路由器越过标签栈查看后续内容（例如为了均衡 ECMP 流量），不会将伪线载荷当作 IP 数据包（[RFC 4385](https://www.rfc-editor.org/rfc/rfc4385)）。
- Flags：4 位。
- Frag：2 位，指示载荷是完整帧、首个分片、中间分片还是最后一个分片。
- Len：6 位，当载荷和 Control Word 的总长度小于 64 字节时，表示该长度，以便接收路由器移除短数据包的以太网填充。否则为 0。
- Seq：16 位，序列号，用于检测丢失或乱序的数据包。值为 0 表示该数据包没有序列号。

RFC 将序列号的生成和处理设为可选。RouterOS 会为伪线的数据包编号。

## 示例：MPLS MTU 为 1500 字节的路径上的 VPLS {#example-vpls-over-a-path-with-a-1500-byte-mpls-mtu}

该示例延续 [VPLS 示例](/docs/user-guides/routing-and-networking-protocols/mpls/vpls/control-word) 中 LDP 信令部分，不包含其 BGP 信令部分：该示例使用客户 A 在 R2 和 R4 之间的伪线（R2 上为 `a-r4`，R4 上为 `a-r2`），测试地址为 R2 上的 192.168.10.2 和 R4 上的 192.168.10.4。从 R2 到 R4 的路径经过 R3。

将 R2 和 R4 上行链路的 MPLS MTU 设置为 1500 字节，与 L2MTU 不允许更大值的链路相同。在 R2 上：

```ros
/mpls/interface
add interface=ether3 mpls-mtu=1500
```

在 R4 上：

```ros
/mpls/interface
add interface=ether2 mpls-mtu=1500
```

使用 Control Word（默认）时，带有“不分片”标志的 1500 字节数据包仍会穿过伪线：路由器会对封装后的帧进行分片和重组。在 R4 上：

```text
[admin@MikroTik] > /ping 192.168.10.2 size=1500 do-not-fragment count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.10.2                             1500  64 886us
    1 192.168.10.2                             1500  64 900us
    2 192.168.10.2                             1500  64 822us
    sent=3 received=3 packet-loss=0% min-rtt=822us avg-rtt=869us
   max-rtt=900us
```

在伪线两端禁用 Control Word。在 R4 上：

```ros
/interface/vpls/set a-r2 pw-control-word=disabled
```

在 R2 上：

```ros
/interface/vpls/set a-r4 pw-control-word=disabled
```

此时 1500 字节的数据包会丢失：

```text
[admin@MikroTik] > /ping 192.168.10.2 size=1500 do-not-fragment count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.10.2                                                 timeout
    1 192.168.10.2                                                 timeout
    2 192.168.10.2                                                 timeout
    sent=3 received=0 packet-loss=100%
```

仍能通过的最大 IP 数据包为 1478 字节：加上 14 字节的以太网帧头和两个标签的 8 字节，正好填满 1500 字节的 MPLS MTU。

```text
[admin@MikroTik] > /ping 192.168.10.2 size=1478 do-not-fragment count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.10.2                             1478  64 772us
    1 192.168.10.2                             1478  64 1ms83us
    2 192.168.10.2                             1478  64 789us
    sent=3 received=3 packet-loss=0% min-rtt=772us avg-rtt=881us
   max-rtt=1ms83us
```

在两端设置 `pw-control-word=default` 以重新启用 Control Word。
