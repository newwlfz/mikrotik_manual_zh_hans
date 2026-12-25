---
title: "组管理协议"
description: "Group Management Protocol 使接口无需专用客户端即可接收组播流，并支持 IGMP 和 MLD 协议。它可通过发送成员报告和响应查询来测试组播路由，禁用时还会自动清理。"
tags:
  - 'igmp'
  - 'mld'
  - 'multicast'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/multicast/group-management-protocol
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "组管理协议"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

Group Management Protocol 允许任一接口成为组播流的接收者。它允许在不使用专用 IGMP 或 MLD 客户端的情况下测试组播路由与交换配置。该选项自 RouterOS v7.4 起可用，并支持 IGMP v1、v2、v3 和 MLD v1、v2 协议。

接口默认使用 IGMP v3 和 MLD v2。如果收到 IGMP v1、v2 或 MLD v1 查询，接口将回退到相应版本。在接口上创建 Group Management Protocol 后，接口将发送主动成员关系报告（加入）数据包，并响应查询消息。如果删除或禁用该配置，接口将发送离开消息。

## 示例 {#examples}

---

本示例演示如何在接口上配置一个简单的组播监听器。

首先，在接口上添加 IP 地址：

```ros
/ip/address
add address=192.168.10.10/24 interface=ether1 network=192.168.10.0
```

然后，在同一接口上配置 Group Management Protocol：

```ros
/routing/gmp
add groups=229.1.1.1 interfaces=ether1
```

现在可以检查组播网络，确认路由器或交换机是否已创建相应的组播转发表项，以及接口是否正在接收组播数据（请参阅接口统计信息，或使用 [数据包嗅探器](../../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md) 和 [Torch](../../../diagnostics-monitoring-and-troubleshooting/torch.md)）。
