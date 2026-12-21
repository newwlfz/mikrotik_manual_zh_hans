---
sidebar_key: "bridging-and-switching/user-guides"
title: "网桥与交换案例研究"
description: "本页提供 RouterOS 网桥与交换的实用案例研究，涵盖 VLAN 配置、IGMP/MLD snooping、Spanning Tree Protocol、环路防护以及交换芯片行为，以助于二层部署与故障排查。"
tags:
  - 'bridging'
  - 'switching'
  - 'vlan'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "网桥与交换案例研究"
---

以下案例展示常见的 RouterOS 网桥和交换设计。可将这些案例作为二层部署和故障排查的实用示例：

- VLAN：
  - [基础 VLAN 交换](./user-guides/basic-vlan-switching.md)：一个 trunk 端口、两个 access 端口和一个管理 VLAN，使用 bridge VLAN filtering 或 switch chip 菜单配置。
  - [网桥 VLAN 表](./user-guides/bridge-vlan-table.md)：tagged 和 untagged 端口、PVID、ingress filtering 以及基于 IEEE 802.1ad 的 VLAN 隧道。
  - [无线 VLAN Trunk](./user-guides/wireless-vlan-trunk.md)：通过无线点对点链路转发选定的 VLAN。
  - [WMM 和 VLAN 优先级](./user-guides/wmm-and-vlan-priority.md)：WMM 访问类别和 VLAN 优先级如何协同工作。
- 组播：[Bridge IGMP/MLD snooping](./user-guides/bridge-igmp-mld-snooping.md) 仅将每个组播流转发到有订阅接收者的端口。
- 环路：
  - [Spanning Tree Protocol](./user-guides/spanning-tree-protocol.md)：STP、RSTP 和 MSTP 如何选举根桥并分配端口角色，附经过测试的多网桥示例。
  - [Loop Protect](./user-guides/loop-protect.md)：检测二层环路，并禁用收到路由器自身数据包的接口。
- 故障排查：[Layer 2 misconfiguration](./user-guides/layer2-misconfiguration.md) 列出已知错误配置、其症状以及正确的配置。
- 交换芯片：[CRS1xx/2xx 系列交换机示例](./user-guides/crs1xx-2xx-series-switches-examples.md) 展示 CRS1xx 和 CRS2xx 交换机上的端口交换和管理访问。
- [NVIDIA DGX Spark 集群](./user-guides/nvidia-dgx-spark.md)：使用 MikroTik 交换机规划 DGX Spark 集群。
  - [面向小型团队的 DeepSeek V4.1 Flash](./user-guides/nvidia-dgx-spark/deepseek-v4-1-flash.md)：在四台设备上运行该模型作为编码助手。
  - [更快的 DeepSeek V4.1 Flash，搭配 spark-ds41f](./user-guides/nvidia-dgx-spark/spark-ds41f.md)：同一模型搭配开源 spark-ds41f 模型服务器。

<DocCardList />
