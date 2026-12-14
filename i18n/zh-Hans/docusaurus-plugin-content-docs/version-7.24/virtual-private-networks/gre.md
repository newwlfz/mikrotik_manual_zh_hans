---
title: "GRE"
description: "通用路由封装（GRE）是一种隧道协议，用于在 IP 之上封装各种网络协议；在 RouterOS 中它以虚拟接口的形式实现，支持可选的 keepalive，并提供 MTU、MSS clamping 和 DSCP 设置等属性，以确保流量可靠转发。"
tags:
  - 'gre'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/gre
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T02:22:59.878Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Generic Routing Encapsulation（GRE）是一种隧道协议，最初由 Cisco 开发，用于在 IP 网络上封装多种网络层协议。它在隧道端点之间创建虚拟点对点链路，使不同协议的流量能够跨路由基础设施传输。

GRE 作为无状态隧道运行，其行为类似于 IPIP 和 EoIP。由于端点之间不维护会话状态，即使远程端点变得不可达，流量仍可能继续被转发到该端点，从而可能使流量进入黑洞，直到路由重新收敛或隧道状态发生变化。

在 RouterOS 中，GRE 接口以虚拟接口的形式实现，可根据所需拓扑用于路由式和网桥式网络设计。

为了改进故障检测，RouterOS 为 GRE 隧道提供了可选的 keepalive 机制。keepalive 会监控远程端点的可达性，并可在对端停止响应时自动禁用隧道接口，从而降低流量被发送到非活动隧道的风险。

:::tip
GRE 隧道会增加 24 字节开销（4 字节 GRE 头 + 20 字节 IP 头）。GRE 隧道只能转发 IP 和 IPv6 数据包（以太网类型 800 和 86dd）。当 GRE 隧道用作路由网关时，不要使用 “Check gateway” 选项的 “arp”。
:::
**子菜单：** `/interface/gre`

## 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **allow-fast-path** (*yes \| no*；默认：**yes**) | 是否允许 FastPath 处理。使用 IPsec 隧道时必须禁用。 |
| **clamp-tcp-mss** (*yes \| no*；默认：**yes**) | 控制是否更改接收到的 TCP SYN 数据包的 MSS 大小。启用后，如果当前 MSS 大小超过隧道接口 MTU（考虑 TCP/IP 开销），路由器将更改接收到的 TCP SYN 数据包的 MSS 大小。接收到的封装数据包仍包含原始 MSS，只有在解封装后才会更改 MSS。 |
| **comment** (*string*；默认：) | 隧道的简短描述。 |
| **disabled** (*yes \| no*；默认：**no**) | 启用或禁用隧道。 |
| **dont-fragment** (*inherit \| no*；默认：**no**) | 是否在相关数据包中包含 DF 位：<br/><em>no</em> - 如有需要则分片，<em>inherit</em> - 使用原始数据包的 Don't Fragment 标志。<br/>（不使用 Don't Fragment：inherit - 数据包可能被分片）。 |
| **dscp** (*inherit \| integer [0-63]*；默认：) | 将 Gre 头中的 dscp 值设置为固定值，或继承取自隧道流量的 dscp 值 |
| **ipsec-secret** (*string*；默认：) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 指定密钥后，路由器会使用预共享密钥和策略，向 remote-address 添加动态 IPsec 对等体（默认情况下，phase2 使用 sha1/aes128cbc）。 |
| **keepalive** (*integer[/time],integer 0..4294967295*；默认：**10s,10**) | 隧道 keepalive 参数设置隧道运行标志保持的时间间隔，即使隧道远端失效。如果配置的时间和重试次数失败，则移除接口运行标志。参数按以下格式书写：`KeepaliveInterval,KeepaliveRetries`，其中 KeepaliveInterval 是时间间隔，KeepaliveRetries 是重试次数。默认情况下，keepalive 设置为 10 秒和 10 次重试。 |
| **l2mtu** (*integer [0..65536]*；默认：**65535**) | 二层最大传输单元。 |
| **local-address** (*IP*；默认：**0.0.0.0**) | 用于本地隧道端的 IP 地址。如果设置为 0.0.0.0，则使用出接口的 IP 地址。 |
| **mtu** (*integer [0..65536]*；默认：**1476**) | 三层最大传输单元。 |
| **name** (*string*；默认：) | 隧道名称。 |
| **remote-address** (*IP*；默认：) | 远程隧道端的 IP 地址。 |

## 配置示例 {#setup-example}

本示例的目标是通过互联网在两个远程站点之间建立三层连通性。

![](/img/6412953c9c3ec94f.webp)

有两个站点：**Site1** 的本地网络范围为 10.1.101.0/24，**Site2** 的本地网络范围为 10.1.202.0/24。

第一步是创建 GRE 隧道。站点 1 的路由器：

```ros
/interface/gre/add name=myGre remote-address=192.168.90.1 local-address=192.168.80.1
```

站点 2 的路由器：

```ros
/interface/gre/add name=myGre remote-address=192.168.80.1 local-address=192.168.90.1
```

可以看到，隧道配置非常简单。

:::warning
本示例中未配置 keepalive，因此即使远端隧道端点不可达，隧道接口仍会带有 **running** 标志。
:::

现在只需配置隧道地址和正确的路由。站点 1 的路由器：

```ros
/ip/address/add address=172.16.1.1/30 interface=myGre
/ip/route/add dst-address=10.1.202.0/24 gateway=172.16.1.2
```

站点 2 的路由器：

```ros
/ip/address/add address=172.16.1.2/30 interface=myGre
/ip/route/add dst-address=10.1.101.0/24 gateway=172.16.1.1
```

此时，两个站点已通过 GRE 隧道实现三层连通性。
