---
sidebar_key: "high-availability-solutions"
title: "高可用性解决方案"
description: "RouterOS 中的高可用性：bonding、多机箱链路聚合（MLAG）、VRRP、WAN 故障转移，以及在多条互联网链路上进行负载均衡，并说明各自适用的场景。"
tags:
  - 'high-availability'
  - 'bonding'
  - 'vrrp'
source: https://manual.mikrotik.com/docs/high-availability-solutions
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "高可用性解决方案"
---

本节介绍如何在一个链路或设备发生故障时保持网络运行，以及如何同时使用多条链路。

| 目标 | 参阅 |
| :-- | :-- |
| 将两台设备之间的多条链路合并为一条 | [绑定](./high-availability-solutions/bonding.md) |
| 使用一个 LACP bond 将设备连接到两台交换机 | [多机箱链路聚合组](./high-availability-solutions/multi-chassis-link-aggregation-group.md) |
| 路由器故障时保持网络的网关地址有效 | [VRRP](./high-availability-solutions/vrrp.md) |
| 第一条互联网链路故障时使用第二条链路 | [故障转移（WAN 备份）](./high-availability-solutions/load-balancing/failover-wan-backup.md) |
| 同时使用两条互联网链路 | [每连接分类器](./high-availability-solutions/load-balancing/per-connection-classifier.md) |

<DocCardList />
