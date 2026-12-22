---
title: "zerotier"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/zerotier
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## zerotier
**软件包：** zerotier
**类型：** 目录

[ZeroTier](../virtual-private-networks/zerotier.md) 网络 hypervisor 是一个独立的网络虚拟化引擎，实现以太网虚拟化层。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="online">实例是否在线。</ArgTableRow>
<ArgTableRow arg="F" typ="tcp-fallback">TCP 回退是否处于激活状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">实例名称。</ArgTableRow>
<ArgTableRow arg="disabled" typ="bool">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="port" typ="num">实例监听的端口号。</ArgTableRow>
<ArgTableRow arg="identity" typ="string">实例的 40 位唯一地址。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="multi { array-id, interface: iface_enum
 }">用于通过 ARP 和 IP 类型连接发现 ZeroTier 对等节点的接口列表。</ArgTableRow>
<ArgTableRow arg="route-distance" typ="num">从 planet/moon 服务器获取的路由的路由距离。</ArgTableRow>
<ArgTableRow arg="backup-priorities" typ="multi { array-id, array-id, backup-priority: composite { interface: iface_enum
, priority: num
 }
 }">用于故障转移的备用接口优先级。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="identity.public" typ="string">实例的公共标识。</ArgTableRow>
<ArgTableRow arg="state" typ="string">实例的当前状态。</ArgTableRow>
<ArgTableRow arg="moons" typ="multi { array-id, moon: string
 }">实例已连接的 moon 列表。</ArgTableRow>
</ArgTable>
