---
title: "负载均衡"
description: "MikroTik RouterOS 中的网络负载均衡无需动态路由，即可在多条链路上分配流量，并支持按连接或按数据包的方式。文档中包含故障转移配置等设置示例，以及使用防火墙 Mangle、bonding、OSPF 和 ECMP 对负载均衡技术进行比较的内容。"
tags:
  - 'load-balancing'
  - 'firewall-mangle'
  - 'bonding'
source: https://manual.mikrotik.com/docs/7.24/high-availability-solutions/load-balancing
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "负载均衡"
translated_at: "2026-12-13T16:30:16.705Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

- [Failover (WAN Backup)](/docs/high-availability-solutions/load-balancing/failover-wan-backup)
- [Firewall Marking](/docs/firewall-and-quality-of-service/firewall/mangle)
- [Bonding Load Balancing](/docs/high-availability-solutions/bonding)
- [OSPF Load Balancing](/docs/user-guides/routing-and-networking-protocols/unicast/ospf)
- [Per connection classifier](/docs/high-availability-solutions/load-balancing/per-connection-classifier)

## 简介 {#introduction}

网络负载均衡是指将流量分摊到两条或多条链路上的能力。

There are two types of balancing methods:

- per-packet - 单个流的每个数据包都可以通过不同链路转发。只有在能够同时控制负载均衡两端时，该方法才能在 TCP 和安全连接上可靠工作。
- per-connection - 同一连接（流）的所有数据包始终通过同一条链路发送。在仅能控制负载均衡一端的部署中，必须使用该方法，例如带有多条 WAN 连接的家庭路由器。

| 方法 |  | Per-connection | Per-packet |
| :-- | :-- | :-- | :-- |
| <br/> Firewall Mangle | Nth | **是** | **是** |
|  | PCC (Per Connection Classifier) | **是** | 否 |
|  | 其他匹配器 | **是** | **是** |
| ECMP (Equal Cost Multi-Path) |  | **是** | **否** |
| Bonding |  | 否 | **是** |
| OSPF |  | **是** | 否 |
| BGP |  | **是** | 否 |

## 简单的故障转移示例 {#simple-failover-example}

最简单的故障转移方案是使用多个网关：一个网关处于活动状态，另一个网关在第一个网关失效时接管。

要实现这一点，请为备用网关配置较大的 **distance** 值，并为第一个网关配置 **check-gateway**：

```ros
/ip/route/add gateway=192.168.1.1 distance=1 check-gateway=ping
/ip/route/add gateway=192.168.2.1 distance=2
```

*check-gateway* 用于确保只有在实际流量能够到达网关时，网关才处于 up 状态。当 Ping 失败时，第一个网关将变为非活动状态，第二个网关随即接管；而当第一个网关恢复后，它会重新变为活动状态，并让第二个网关重新作为备份工作。

## 相关主题 {#related-topics}

<DocCardList />
