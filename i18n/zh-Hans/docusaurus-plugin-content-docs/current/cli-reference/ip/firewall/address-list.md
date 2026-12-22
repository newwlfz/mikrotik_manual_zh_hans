---
sidebar_key: "cli-reference/ip/firewall/address-list"
sidebar_position: 1
title: "address-list"
source: https://manual.mikrotik.com/docs/cli-reference/ip/firewall/address-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/firewall/address-list 
**类型：** 目录

防火墙地址列表是 IPv4 地址、前缀和范围的命名集合，filter、NAT、Mangle 和 raw 规则通过 `src-address-list` 和 `dst-address-list` 与之匹配。在此添加条目，也可使用 `add-src-to-address-list` 和 `add-dst-to-address-list` 规则动作添加，或从列表中的 DNS 名称添加。这些动作将数据包传递到下一条规则。IPv6 地址位于 [`/ipv6/firewall/address-list`](./address-list.md) 中。参阅 [地址列表](../../../firewall-and-quality-of-service/firewall/address-lists.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">禁用：条目保留在列表中，但不参与匹配。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">动态：条目具有超时时间，或者通过 `dynamic=yes`、带时间限制或 `none-dynamic` 的防火墙规则、解析后的 DNS 名称或其他功能（DNS、DHCP server）添加。动态条目不会保存在配置或导出中，重启会将其清除。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">地址列表的名称。使用新名称会创建列表。规则通过 `src-address-list` 和 `dst-address-list` 匹配该列表。</ArgTableRow>
<ArgTableRow arg="address" typ="alt { address: ipRange
, dns-name: string
 }">IP 地址、前缀、范围或 DNS 名称。带有主机位的前缀会以其网络形式存储（`203.0.113.77/24` 变为 `203.0.113.0/24`）。恰好为一个前缀的范围会存储为该前缀（`198.51.100.0-198.51.100.255` 变为 `198.51.100.0/24`）；其他范围保持为范围。不是有效地址的文本会在不报错的情况下存储为 DNS 名称，因此像 `203.0.113.1-254` 这样的短范围不会匹配任何内容；请写出完整范围。对于 DNS 名称，路由器会为应答中的每条 A 记录添加一个动态条目，并将该名称作为注释，并在记录过期时重新解析该名称。列表中已存在的地址会被拒绝，并提示 `already have such entry`；重叠条目会被接受。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">达到该时间后，路由器会删除条目。带超时的条目为动态（`D`）：不会保存到配置或导出结果中，重启后会被清除。最大值为 `35w3d13h13m56s`。未设置超时时，条目会一直保留，直到将其删除。</ArgTableRow>
<ArgTableRow arg="dynamic" typ="bool">设置为 `yes` 时，条目为动态（`D`）且没有超时：不会保存到配置中，重启后会被清除。默认值：no。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="creation-time" typ="date">条目创建的时间。静态条目在重启后仍保留此时间；导入的条目则使用导入时的时间。</ArgTableRow>
</ArgTable>
