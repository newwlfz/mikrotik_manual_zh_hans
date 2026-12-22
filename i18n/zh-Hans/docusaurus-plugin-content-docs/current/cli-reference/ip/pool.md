---
sidebar_key: "cli-reference/ip/pool"
title: "pool"
source: https://manual.mikrotik.com/docs/cli-reference/ip/pool
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/pool 
**类型：** 目录

IP 地址池用于定义可供各种 RouterOS 工具使用的 IP 地址范围，例如 DHCP Server、点对点服务器等。IPv4 和 IPv6 分别提供独立的列表。在可能的情况下，会为每个客户端（OWNER/INFO 对）分配相同的 IP 地址。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">地址池名称。</ArgTableRow>
<ArgTableRow arg="ranges" typ="multi { range: ipRange
 }" mandatory="1">以 `from1-to1,from2-to2,...,fromN-toN` 形式表示的不重叠 IP 地址范围列表。例如，`10.0.0.1-10.0.0.27,10.0.0.32-10.0.0.47`。</ArgTableRow>
<ArgTableRow arg="next-pool" typ="enum (none) { none:0 }">当从没有空闲地址的地址池中获取 IP 地址，且已设置 next-pool 属性时，将从下一个地址池中获取 IP 地址。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="total" typ="num"></ArgTableRow>
<ArgTableRow arg="used" typ="num"></ArgTableRow>
<ArgTableRow arg="available" typ="num"></ArgTableRow>
</ArgTable>
