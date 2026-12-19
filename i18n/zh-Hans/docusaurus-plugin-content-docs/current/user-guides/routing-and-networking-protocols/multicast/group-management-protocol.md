---
sidebar_key: "user-guides/routing-and-networking-protocols/multicast/group-management-protocol"
sidebar_position: 1
title: "组管理协议"
description: "使用 `/routing/gmp` 将 RouterOS 接口配置为组播接收方：路由器通过 IGMP 加入 IPv4 组，通过 MLD 加入 IPv6 组，因此无需单独的客户端即可测试组播路由以及 IGMP 或 MLD snooping。"
tags:
  - 'igmp'
  - 'mld'
  - 'multicast'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/multicast/group-management-protocol
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "组管理协议"
---

组管理协议（GMP）菜单 `/routing/gmp` 可使 RouterOS 接口成为组播接收端。对于每个已配置的组，路由器会像主机一样通过该接口发送成员报告：IPv4 组发送 IGMP 报告，IPv6 组发送组播侦听者发现（MLD）报告。它会响应网络上组播路由器的查询，并在禁用或删除条目时离开该组。

无需专用 IGMP 或 MLD 客户端，即可用它测试组播路由（[PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) 或 [IGMP Proxy](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy)）和 [IGMP/MLD 侦听](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)。GMP 支持 IGMP 版本 1、2 和 3，以及 MLD 版本 1 和 2。

## 加入组播组 {#join-a-multicast-group}

本示例将 RouterOS 设备的 `ether2` 设为网络 192.168.10.0/24 中组 239.1.1.1 的接收端。同一网络中的组播路由器（192.168.10.1）运行 PIM-SM 并启用 IGMP 查询器。

在接口和组中添加 IP 地址：

```ros
/ip/address
add address=192.168.10.10/24 interface=ether2
/routing/gmp
add groups=239.1.1.1 interfaces=ether2
```

创建条目后，设备会立即发送 IGMP 成员报告。在组播路由器上，该组会出现在 PIM-SM 组列表中：

```ros
[admin@MikroTik] > /routing/pimsm/uib-g/print
Columns: INSTANCE, GROUP
# INSTANCE          GROUP
0 pimsm-instance-1  239.1.1.1
```

以相同方式在路径上的其他组播路由器和交换机中检查该组。要查看组播数据是否到达接口，请使用接口统计信息、[Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch) 或 [Packet Sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)。

## 从特定源加入组 {#join-a-group-from-specific-sources}

使用 IGMPv3 和 MLDv2 时，接收方可以仅从选定的源请求某个组。在 `sources` 中设置源地址。该接收方请求源特定组播（SSM）通道 192.0.2.10、232.1.1.1：

```ros
/routing/gmp
add groups=232.1.1.1 sources=192.0.2.10 interfaces=ether2
```

组播路由器会为该通道创建源特定 (S,G) 条目：

```ros
[admin@MikroTik] > /routing/pimsm/uib-sg/print
Columns: INSTANCE, GROUP, SOURCE
# INSTANCE          GROUP      SOURCE
0 pimsm-instance-1  232.1.1.1  192.0.2.10
```

使用 `exclude` 时，接收方请求该组的所有源，但 `sources` 中的源除外。未设置 `sources` 时，接收方请求该组的所有源。

## 加入 IPv6 组 {#join-an-ipv6-group}

将 IPv6 组地址添加到 `groups`，设备便会通过 MLD 加入该组。接口只需配置其 IPv6
链路本地地址：

```ros
/routing/gmp
add groups=ff0e::1:1 interfaces=ether2
```

组播路由器（此处为使用 `afi=ipv6` 的 PIM-SM 实例，且网络中有 MLD 查询器）会列出该组：

```ros
[admin@MikroTik] > /routing/pimsm/uib-g/print
Columns: INSTANCE, GROUP
# INSTANCE          GROUP
0 pimsm-instance-2  ff0e::1:1
1 pimsm-instance-1  232.1.1.1
2 pimsm-instance-1  239.1.1.1
```

`interfaces` 属性也接受接口列表，`groups` 可接受多个组地址。列出接收方：

```ros
[admin@MikroTik] > /routing/gmp/print
0  interfaces=ether2 groups=239.1.1.1

1  interfaces=ether2 groups=232.1.1.1 sources=192.0.2.10

2  interfaces=ether2 groups=ff0e::1:1
```

## GMP 的工作方式 {#how-gmp-behaves}

- 版本：接口为 IPv4 组发送 IGMPv3 报告，为 IPv6 组发送 MLDv2 报告。当收到 IGMPv1、IGMPv2 或 MLDv1 查询时，接口会回退到该版本并以该版本应答。例如，在发送 IGMPv2 查询的 RouterOS [IGMP Proxy](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy) 后端，接口以 IGMPv2 报告应答。
- 加入：创建或启用条目时，接口为其各组发送两个主动成员关系报告。
- 查询：接口用每个组的报告来应答组播路由器的通用查询。
- 离开：禁用或删除条目时，接口离开其各组。对于没有 `sources` 的条目，IGMPv3 离开是将会组更改为无源的包含模式的报告。

有关所有属性，请参阅 CLI 参考中的 [`/routing/gmp`](/docs/cli-reference/routing/gmp)。
