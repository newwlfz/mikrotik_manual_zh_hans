---
title: "pool"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ipv6/pool
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T23:00:21.465Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ipv6/pool
**类型：** 目录

IP 地址池用于定义可供各种 RouterOS 工具使用的 IPv6 前缀，例如 DHCP server、Point-to-Point servers 等。在可能的情况下，每个客户端（OWNER/INFO 对）都会分配到相同的 IPv6 前缀。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the pool.</ArgTableRow>
<ArgTableRow arg="prefix" typ="ip6Prefix"></ArgTableRow>
<ArgTableRow arg="from-pool" typ="enum">Name of another pool from which to acquire prefix dynamically.</ArgTableRow>
<ArgTableRow arg="prefix-length" typ="num" mandatory="1">The option represents the prefix size that will be given out to the client.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-prefix" typ="ip6Prefix"></ArgTableRow>
<ArgTableRow arg="valid-lifetime" typ="time"></ArgTableRow>
<ArgTableRow arg="preferred-lifetime" typ="time"></ArgTableRow>
</ArgTable>
