---
title: "IP 打包"
description: "IP Packing 可在 RouterOS 的网络链路上实现数据包聚合与压缩，需要启用发现协议并进行对称配置。它支持不同的操作，例如简单聚合，或对报头和有效载荷进行压缩，并提示可能增加延迟。"
tags:
  - 'ip-packing'
  - 'packet-aggregation'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/ip-packing
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "IP 打包"
translated_at: "2026-12-13T22:36:41.953Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

IP Packing 在网络链路上提供数据包封装服务。它支持将简单数据包聚合为更大的数据包，并压缩数据包内容。

## 要求 {#requirements}

数据包打包属于系统软件包的一部分，并且必须在接口上启用发现协议。

### 配置 {#configuration}

**子菜单：** `/ip/packing`

需要在两处进行配置，两台路由器应进行对称配置：

- `/ip/packing`：在接口上启用数据包聚合和/或压缩。
- `/ip/neighbor/discovery-settings`：在接口上启用发现协议。

### Packing 配置 {#packing-configuration}

| 属性 | 描述 |
| :-- | :-- |
| aggregated-size (*20 .. 16384 default:**1500***) | 聚合数据包的大小，packing 会在通过网络发送数据包之前尽量达到该大小 |
| disabled (*yes\|no*) | packing 规则的状态；如果值为 *yes*，该规则将被忽略，不会成为活动配置的一部分 |
| interface (*interface name*) | packing 将尝试聚合并/或压缩来自该接口的数据包 |
| packing (*simple\|compress-all\|compress-headers\|none*) | 数据包离开 packing 规则所配置的接口时应执行的操作：<ul><li><span className="ros-background-accent-green-bolder"><code>simple</code></span> - 仅聚合数据包</li><li><span className="ros-background-accent-green-bolder"><code>compress-all</code></span> - 执行聚合，并尝试压缩数据包的报文头和载荷</li><li><span className="ros-background-accent-green-bolder"><code>compress-headers</code></span> - 执行聚合，尝试压缩报文头，并保持数据包的载荷不变</li><li><span className="ros-background-accent-green-bolder"><code>none</code></span> - 按原样发送数据包</li></ul> |
| unpacking (*simple\|compress-all\|compress-headers\|none*) | 在 packing 规则所配置的接口上接收到数据包时应执行的操作：<ul><li><span className="ros-background-accent-green-bolder"><code>simple</code></span> - 从接口收到的聚合数据包中解包出数据包</li><li><span className="ros-background-accent-green-bolder"><code>compress-all</code></span> - 解包聚合数据包，并解压数据包的报文头和载荷</li><li><code>compress-headers </code>- 解包聚合数据包，并解压数据包的报文头</li><li><span className="ros-background-accent-green-bolder"><code>none</code></span> - 对接收到的数据包不做任何处理</li></ul> |

:::danger
在要启用 packing 的接口上，应将路由器视为对端路由器的邻居。如果邻居列表中没有显示 packing 的条目，则 packing 未生效！

**警告：**Packing 可能增加其所配置链路的延迟。
:::

## 示例 {#example}

Router-A 和 Router-B 通过线缆连接，Router-A 上的接口为 ether1，Router-B 上的接口为 ether3。本示例将聚合来自 Router-A 的数据包，但会保持来自 Router-B 的数据包不变。在 Router-A 上：

确保 discovery 已启用：

```ros
 /ip/neighbor/discovery/set ether1 discover=yes 
```

为接口添加 packing 规则：

```ros
 /ip/packing/add interface=ether1 aggregated-size=1500 packing=simple unpacking=none 
```

在 Router-B 上：

确保已启用发现功能：

```ros
 /ip/neighbor/discovery/set ether3 discover=yes 
```

为接口添加打包规则：

```ros
 /ip/packing/add interface=ether3 aggregated-size=1500 packing=none unpacking=simple
```
