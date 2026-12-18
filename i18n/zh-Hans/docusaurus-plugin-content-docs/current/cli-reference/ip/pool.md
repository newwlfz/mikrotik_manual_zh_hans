---
sidebar_key: "cli-reference/ip/pool"
title: "pool"
source: https://manual.mikrotik.com/docs/cli-reference/ip/pool
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T10:49:45.496Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/pool 
**类型：** 目录

IP 地址池用于定义可供各种 RouterOS 工具使用的 IP 地址范围，例如 DHCP Server、点对点服务器等。IPv4 和 IPv6 分别提供独立的列表。在可能的情况下，会为每个客户端（OWNER/INFO 对）分配相同的 IP 地址。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Name of the pool.</ArgTableRow>
<ArgTableRow arg="ranges" typ="multi { range: ipRange
 }" mandatory="1">IP address list of non-overlapping IP address ranges in the form of: `from1-to1,from2-to2,...,fromN-toN`. For example, `10.0.0.1-10.0.0.27,10.0.0.32-10.0.0.47`.</ArgTableRow>
<ArgTableRow arg="next-pool" typ="enum (none) { none:0 }">When IP address acquisition is performed from a pool that has no free addresses, and the next-pool property is set, then an IP address will be acquired from the next pool.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="total" typ="num"></ArgTableRow>
<ArgTableRow arg="used" typ="num"></ArgTableRow>
<ArgTableRow arg="available" typ="num"></ArgTableRow>
</ArgTable>
