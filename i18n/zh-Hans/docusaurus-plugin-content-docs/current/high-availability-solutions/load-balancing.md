---
sidebar_key: "high-availability-solutions/load-balancing"
title: "负载均衡"
description: "RouterOS 中的负载均衡：同时使用两条或更多链路，逐连接均衡与逐数据包均衡的区别，各方法分别适用于什么场景，以及一个简单的故障转移示例。"
tags:
  - 'load-balancing'
  - 'firewall-mangle'
  - 'bonding'
source: https://manual.mikrotik.com/docs/high-availability-solutions/load-balancing
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T07:16:23.503Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "负载均衡"
---

负载均衡将流量分摊到两条或多条链路上。具有两条互联网链路的路由器可以同时使用这两条链路，并在其中一条发生故障时继续工作。

有两种负载均衡方式：

- **按连接。** 一条连接的所有数据包使用同一条链路。当您只控制一端时，这是唯一可行的方式，例如具有两个互联网服务提供商的家庭或办公路由器：另一端看到的每条连接都来自同一个公有地址。
- **按数据包。** 一条连接的数据包可以使用不同的链路。只有在您控制链路两端时，这种方式才能可靠工作，尤其是对于 TCP 和加密连接。

| Method |  | Per-connection | Per-packet |
| :-- | :-- | :-- | :-- |
| <br/> Firewall Mangle | Nth | **Yes** | **Yes** |
|  | PCC (Per Connection Classifier) | **Yes** | No |
|  | Other matchers | **Yes** | **Yes** |
| ECMP (Equal Cost Multi-Path) |  | **Yes** | No |
| Bonding | balance-rr | **Yes** | **Yes** |
|  | Other modes | **Yes** | No |
| OSPF |  | **Yes** | No |
| BGP |  | **Yes** | No |

| 您要 | 参阅 |
| :-- | :-- |
| 仅当第一条互联网链路发生故障时才使用第二条互联网链路 | [故障转移（WAN 备份）](/docs/high-availability-solutions/load-balancing/failover-wan-backup) |
| 同时使用两条互联网链路 | [按连接分类器](/docs/high-availability-solutions/load-balancing/per-connection-classifier) |
| 在您自己的两台设备之间聚合多条链路 | [Bonding](/docs/high-availability-solutions/bonding) |
| 检查递归路由如何选择下一跳 | [路由决策](/docs/user-guides/routing-and-networking-protocols/routing-decision) |
| 在路由协议的等价路由上进行均衡 | [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) |
| 为自定义均衡规则标记数据包和连接 | [Mangle](/docs/firewall-and-quality-of-service/firewall/mangle) |

## 简单故障切换 {#simple-failover}

仅使用两个网关的最简单设置是：先使用一个网关，当第一个网关发生故障时切换到另一个网关。为第二条路由设置较大的 `distance`，并为路由添加 `check-gateway`：

```ros
/ip/route/add gateway=192.168.1.1 distance=1 check-gateway=ping
/ip/route/add gateway=192.168.2.1 distance=2 check-gateway=ping
```

路由器会 Ping 每条路由的网关。当第一个网关不应答时，其路由变为非活动状态，第二条路由随即接管。当第一个网关再次应答时，其路由重新变为活动状态，第二条路由则作为备用。[故障切换（WAN Backup）](/docs/high-availability-solutions/load-balancing/failover-wan-backup) 提供完整设置，以及检查网关后路径是否可达的方法。

## 本节内容 {#in-this-section}

<DocCardList />
