---
title: "IP Packing"
description: 'IP Packing collects outgoing packets on a link into larger packets and can compress them; the other router unpacks them. Both routers need neighbor discovery on the link.'
tags:
  - 'ip-packing'
  - 'packet-aggregation'
source: https://manual.mikrotik.com/docs/7.25/system-information-and-utilities/ip-packing
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:43:47.904Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

On Router-A:

```ros
/ip/packing/add interface=ether1 packing=simple unpacking=none
```

On Router-B:

```ros
/ip/packing/add interface=ether3 packing=none unpacking=simple
```

To pack in both directions, set `packing=simple unpacking=simple` on both routers.

The default `aggregated-size` of 1500 bytes is the size that packing tries to reach before it sends a packet.

In WinBox, open **IP > Packing** and select **New**:

1. Choose the link interface in **Interface**, such as `ether1` on Router-A. The screenshot shows a new rule before the interface is selected.
2. Set **Packing**, **Unpacking**, and **Aggregated Size** to match the traffic direction and the settings on the other router. For Router-A in the example, use `simple`, `none`, and `1500`, then select **OK**.

![WinBox new IP Packing rule](/img/6a0182a999b77dc7.webp)

## Check that packing works

Each router announces its unpacking setting through neighbor discovery. Run `/ip/neighbor/print detail where interface=ether1` on Router-A: the entry for Router-B shows `unpack=simple`, because Router-B unpacks. On Router-B, the entry for Router-A shows `unpack=none`. The values `none`, `simple`, `uncompress-headers` and `uncompress-all` correspond to the `unpacking` settings `none`, `simple`, `compress-headers` and `compress-all`.

When the remote router has no neighbor entry on the interface, or its entry shows `unpack=none`, the router does not pack toward it and sends the packets as they are.

In a packet capture, packed frames have the EtherType 0x9000.

## Latency

Packing holds packets back for a short time to combine them, so it adds delay. On a fast link, the ping round-trip time can rise from under a millisecond to tens of milliseconds. Take this into account for voice and other real-time traffic.

For all parameters, see the CLI reference for [`/ip/packing`](/docs/cli-reference/ip/packing) and [`/ip/neighbor/discovery-settings`](/docs/cli-reference/ip/neighbor/discovery-settings).
