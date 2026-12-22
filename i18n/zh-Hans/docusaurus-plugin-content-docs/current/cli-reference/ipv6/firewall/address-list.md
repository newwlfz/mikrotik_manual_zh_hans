---
sidebar_key: "cli-reference/ipv6/firewall/address-list"
sidebar_position: 1
title: "address-list"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/firewall/address-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/firewall/address-list 
**类型：** 目录

IPv6 防火墙地址列表是 IPv6 地址和前缀的命名集合，IPv6 filter、NAT、Mangle 和 raw 规则通过 `src-address-list` 和 `dst-address-list` 与该集合匹配。条目可在此处添加，也可通过规则动作 `add-src-to-address-list` 和 `add-dst-to-address-list` 添加，还可由列表中的 DNS 名称添加。这些动作会将数据包传递到下一条规则。IPv6 列表与 [`/ip/firewall/address-list`](./address-list.md) 中的 IPv4 列表相互独立，即使列表名称相同也是如此。参阅 [地址列表](../../../firewall-and-quality-of-service/firewall/address-lists.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">已禁用：条目保留在列表中，但不会匹配。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">动态：该条目带有超时时间，或是通过 `dynamic=yes`、带有时限的防火墙规则、`none-dynamic`、解析后的 DNS 名称或其他功能（DNS、DHCP Server）添加的。动态条目不会保存在配置或导出中，重启后会被清除。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">地址列表的名称。使用新名称会创建列表。规则通过 `src-address-list` 和 `dst-address-list` 匹配该列表。</ArgTableRow>
<ArgTableRow arg="address" typ="alt { address: ip6Prefix
, dns-name: string
 }">一个 IPv6 地址、前缀或 DNS 名称。带有主机位的前缀会以其网络地址存储，不带前缀长度的地址会以 /128 存储。不接受范围（`is not a valid dns name`）。对于 DNS 名称，路由器会为应答中的每条 AAAA 记录添加一个动态条目，并以该名称作为注释，在记录过期时重新解析该名称。列表中已存在的地址会被拒绝，并返回 `already have such entry`。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">路由器移除条目的时间。带超时的条目为动态（`D`）：不会保存在配置或导出中，重启后会清除。最大值为 `35w3d13h13m56s`。未设置超时时，条目会一直保留，直到手动移除。</ArgTableRow>
<ArgTableRow arg="dynamic" typ="bool">设置为 `yes` 时，条目为动态（`D`）且无超时：不会保存在配置中，重启后会清除。默认值：no。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="creation-time" typ="date">条目的创建时间。静态条目在重启后保留此时间；导入的条目则采用导入时的时间。</ArgTableRow>
</ArgTable>
