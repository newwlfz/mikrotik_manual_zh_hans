---
title: "常见问题"
description: "常见问题。"
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/unicast/ospf/faq
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "常见问题"
---

## 邻居停留在 Init 状态或频繁抖动 {#neighbors-stuck-in-init-state-or-frequently-flapping}

最常见的配置错误原因：

- [`router-id`](../../../../cli-reference/routing/ospf/instance.md#router-id) 不唯一。
- 防火墙阻止了 OSPF 协议或 OSPF 使用的组播地址。
- 配置了 NAT，且 NAT 正在修改 OSPF 数据包。

最常见的网络问题：

- 邻居通过会阻断或修改组播数据包的 L2 设备相连。
- 邻居通过无线链路相连，而无线链路无法可靠地传送组播数据包。
这两种情况的解决方法都是配置 NBMA。
