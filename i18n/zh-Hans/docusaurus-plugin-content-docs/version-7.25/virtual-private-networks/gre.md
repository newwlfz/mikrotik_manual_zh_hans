---
title: "GRE"
description: "通用路由封装（GRE）是一种隧道协议，用于在 IP 之上封装各种网络协议；在 RouterOS 中它以虚拟接口的形式实现，支持可选的 keepalive，并提供 MTU、MSS clamping 和 DSCP 设置等属性，以确保流量可靠转发。"
tags:
  - 'gre'
source: https://manual.mikrotik.com/docs/7.25/virtual-private-networks/gre
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Generic Routing Encapsulation（GRE）是一种隧道协议，最初由 Cisco 开发，用于在 IP 网络上封装多种网络层协议。它在隧道端点之间创建虚拟点对点链路，使不同协议的流量能够跨路由基础设施传输。

GRE 以无状态隧道的方式运行，其行为与 IPIP 和 EoIP 类似。由于端点之间不维护会话状态，因此即使远程端点不可达，流量仍会继续向该端点转发。这可能导致流量进入黑洞，直到路由重新收敛或隧道状态发生变化。

在 RouterOS 中，GRE 接口以虚拟接口的形式实现，可根据所需拓扑用于路由式和网桥式网络设计。

为了改进故障检测，RouterOS 为 GRE 隧道提供了可选的 keepalive 机制。keepalive 会监控远程端点的可达性，并可在对端停止响应时自动禁用隧道接口，从而降低流量被发送到非活动隧道的风险。

:::tip
GRE 隧道会增加 24 字节开销（4 字节 GRE 头 + 20 字节 IP 头）。GRE 隧道只能转发 IP 和 IPv6 数据包（EtherType 0x0800 和 0x86DD）。当 GRE 隧道用作路由网关时，请勿使用“Check gateway”选项的“arp”。
:::

GRE 在 [`/interface/gre`](/docs/cli-reference/interface/gre) 和 [`/interface/gre6`](/docs/cli-reference/interface/gre6) 菜单中配置。

## 配置示例 {#setup-example}

本示例的目标是通过互联网在两个远程站点之间实现三层连通性。

![](/img/6412953c9c3ec94f.webp)

本示例使用两个站点：**Site1** 的本地网段为 10.1.101.0/24，**Site2** 的本地网段为 10.1.202.0/24。

第一步是创建 GRE 隧道。站点 1 的路由器：

```ros
/interface/gre/add name=myGre remote-address=192.168.90.1 local-address=192.168.80.1
```

站点 2 的路由器：

```ros
/interface/gre/add name=myGre remote-address=192.168.80.1 local-address=192.168.90.1
```

:::warning
在此示例中未配置 keepalive，因此即使远端隧道端点不可达，隧道接口也会带有 **running** 标志。
:::

接下来，配置隧道地址和正确的路由。站点 1 上的路由器：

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
