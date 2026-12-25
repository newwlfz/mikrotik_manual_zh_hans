---
sidebar_key: "cli-reference/interface/ethernet/switch/trunk"
sidebar_position: 25
title: "trunk"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/trunk
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/ethernet/switch/trunk 
**系统能力：** musicswitch
**类型：** 目录

Cloud Router Switch 中的 Trunking 提供静态链路聚合组，并具备硬件自动故障转移和负载均衡能力。不支持与 IEEE802.3ad 和 IEEE802.1ax 兼容的链路聚合控制协议。最多支持 8 个 Trunk 组，每个 Trunk 组最多支持 8 个 Trunk 成员端口。CRS 端口 Trunking 根据以下全部参数计算发送哈希：L2 源-目的 MAC + L3 源-目的 IP + L4 源-目的端口。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">Trunk 组的名称。</ArgTableRow>
<ArgTableRow arg="member-ports" typ="multi { array-id, port: enum
 }" mandatory="1">Trunk 组的成员端口。</ArgTableRow>
</ArgTable>
