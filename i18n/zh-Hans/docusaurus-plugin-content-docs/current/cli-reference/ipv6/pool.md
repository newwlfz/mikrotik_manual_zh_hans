---
sidebar_key: "cli-reference/ipv6/pool"
title: "pool"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/pool
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## ipv6/pool
**类型：** 目录

IP 地址池用于定义可供各种 RouterOS 工具使用的 IPv6 前缀，例如 DHCP server、Point-to-Point servers 等。在可能的情况下，每个客户端（OWNER/INFO 对）都会分配到相同的 IPv6 前缀。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string" mandatory="1">地址池名称。</ArgTableRow>
<ArgTableRow arg="prefix" typ="ip6Prefix"></ArgTableRow>
<ArgTableRow arg="from-pool" typ="enum">用于动态获取前缀的另一个地址池的名称。</ArgTableRow>
<ArgTableRow arg="prefix-length" typ="num" mandatory="1">该选项表示将分配给客户端的前缀大小。</ArgTableRow>
<ArgTableRow arg="address-lists" typ="multi { array-id, address-list: string
 }">将向其中添加地址池前缀的地址列表（如果设置了 from-pool，则仅在获取到地址池时才添加前缀）</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="actual-prefix" typ="ip6Prefix"></ArgTableRow>
<ArgTableRow arg="valid-lifetime" typ="time"></ArgTableRow>
<ArgTableRow arg="preferred-lifetime" typ="time"></ArgTableRow>
</ArgTable>
