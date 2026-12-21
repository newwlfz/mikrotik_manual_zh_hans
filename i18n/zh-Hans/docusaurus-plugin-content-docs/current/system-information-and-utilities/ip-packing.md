---
sidebar_key: "system-information-and-utilities/ip-packing"
sidebar_position: 7
title: "IP 打包"
description: "IP Packing 将链路上的出站数据包聚合成更大的数据包，并可对其进行压缩；对端路由器负责解包。两台路由器都需要在该链路上启用邻居发现。"
tags:
  - 'ip-packing'
  - 'packet-aggregation'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/ip-packing
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T04:52:41.242Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "IP 打包"
---

IP Packing 会将接口的出站数据包收集为更大的数据包（聚合），还可以对其进行压缩。链路另一端的路由器会将这些数据包重新解包。两端路由器都运行 RouterOS；打包功能是 system 软件包的一部分。在大量小数据包的开销高于少量大数据包的链路上使用该功能。

:::warning
路由器自身通过打包链路建立的 TCP 连接会失败，例如 Fetch 或 bandwidth test。承载数据的解包 TCP 段会以错误的校验和到达并被丢弃，因此这些连接始终无法完成。Ping 可以正常工作。在生产链路上启用打包之前，请先在测试链路上测试所需的流量。
:::

## 前提条件 {#prerequisites}

- [邻居发现](/docs/system-information-and-utilities/neighbor-discovery) 在两端路由器的接口上运行：[`/ip/neighbor/discovery-settings`](/docs/cli-reference/ip/neighbor/discovery-settings) 中的 `discover-interface-list` 包含该接口。默认配置仅在 `LAN` 接口列表上执行发现，因此隧道或 WAN 接口需要一个包含它的列表。`LAN` 列表还决定默认防火墙信任哪些内容，因此请为发现使用单独的列表，而不要将此类接口添加到 `LAN`。例如，一个同时包含 `LAN` 列表和 `ether1` 的列表：

  ```ros
  /interface/list/add name=discover include=LAN
  /interface/list/member/add list=discover interface=ether1
  /ip/neighbor/discovery-settings/set discover-interface-list=discover
  ```

- 两台路由器共享一条二层链路：网线、桥接的无线链路或 EoIP 隧道。打包后的数据包在以太网帧中传输，而邻居发现工作在二层。
- 两台路由器采用对称配置：一台路由器打包的内容，由另一台解包。只有当邻居声明自己会解包时，路由器才会向该邻居打包。

## 配置打包 {#configure-packing}

Router-A 与 Router-B 通过网线相连，分别接在 Router-A 的 `ether1` 和 Router-B 的 `ether3` 上。本示例聚合 Router-A 发送的数据包，而 Router-B 发出的数据包保持不变。

在 Router-A 上：

```ros
/ip/packing/add interface=ether1 packing=simple unpacking=none
```

在 Router-B 上：

```ros
/ip/packing/add interface=ether3 packing=none unpacking=simple
```

要双向启用打包，请在两台路由器上都设置 `packing=simple unpacking=simple`。

`aggregated-size` 的默认值为 1500 字节，这是打包在发送数据包之前尝试达到的大小。

在 WinBox 中，打开 **IP > Packing** 并选择 **New**：

1. 在 **Interface** 中选择链路接口，例如 Router-A 上的 `ether1`。
2. 将 **Packing**、**Unpacking** 和 **Aggregated Size** 设置为与流量方向及另一台路由器上的设置相匹配。对于示例中的 Router-A，请使用 `simple`、`none` 和 `1500`，然后选择 **OK**。

![WinBox IP Packing rule on ether1 with Packing simple, Unpacking none and Aggregated Size 1500](/img/08f1866bf254c741.webp)

## 检查打包是否正常工作 {#check-that-packing-works}

每台路由器都通过邻居发现通告自己的解包设置。在 Router-A 上运行 `/ip/neighbor/print detail where interface=ether1`：Router-B 的条目显示 `unpack=simple`，因为 Router-B 会解包。在 Router-B 上，Router-A 的条目显示 `unpack=none`。值 `none`、`simple`、`uncompress-headers` 和 `uncompress-all` 分别对应 `unpacking` 设置中的 `none`、`simple`、`compress-headers` 和 `compress-all`。

当远端路由器在该接口上没有邻居条目，或其条目显示 `unpack=none` 时，路由器不会对其打包，而是按原样发送数据包。

在数据包捕获中，打包后的帧的 EtherType 为 0x9000。

## Latency

Packing 会将数据包短暂保留以便合并，因此会增加延迟。在高速链路上，Ping 往返时间可能从不足 1 毫秒升至数十毫秒。对于语音和其他实时流量，请将此因素考虑在内。

有关所有参数，请参阅 [`/ip/packing`](/docs/cli-reference/ip/packing) 和 [`/ip/neighbor/discovery-settings`](/docs/cli-reference/ip/neighbor/discovery-settings) 的 CLI 参考。
