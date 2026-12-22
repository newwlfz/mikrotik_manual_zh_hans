---
sidebar_key: "cli-reference/zerotier"
title: "zerotier"
source: https://manual.mikrotik.com/docs/cli-reference/zerotier
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## zerotier
**软件包：** zerotier
**类型：** 目录

[ZeroTier](./zerotier.md) 网络虚拟机是一种独立的网络虚拟化引擎，在对等网络之上实现以太网虚拟化层。要托管自己的网络，请参阅[在 hAP ax³ 上自托管 ZeroTier 控制器](../virtual-private-networks/zerotier-controller.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="online">实例是否在线。</ArgTableRow>
<ArgTableRow arg="F" typ="tcp-fallback">TCP 回退是否处于激活状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">实例名称。</ArgTableRow>
<ArgTableRow arg="disabled" typ="bool">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="port" typ="num">实例监听的端口号。</ArgTableRow>
<ArgTableRow arg="identity" typ="string">实例的身份：其 ZeroTier 地址（前十个字符）、公钥和私钥。`/export` 不包含该信息，`/export show-sensitive` 则会包含。`identity.public` 显示不含私钥的身份信息。</ArgTableRow>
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
