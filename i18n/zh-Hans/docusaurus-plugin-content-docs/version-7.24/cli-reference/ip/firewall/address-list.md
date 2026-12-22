---
title: "address-list"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/firewall/address-list
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/firewall/address-list 
**类型：** 目录

防火墙地址列表允许用户创建按同一名称分组的 IP 地址列表。随后，防火墙过滤、Mangle 和 NAT 功能可以使用这些地址列表来匹配数据包。

地址列表记录也可以通过 NAT、Mangle 和 Filter 功能中的 `action=add-src-to-address-list` 或 `action=add-dst-to-address-list` 项动态更新。

动作为 `add-src-to-address-list` 或 `add-dst-to-address-list` 的防火墙规则在 passthrough 模式下运行，这意味着匹配的数据包将传递给后续防火墙规则。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">要添加 IP 地址的地址列表名称。</ArgTableRow>
<ArgTableRow arg="address" typ="alt { address: ipRange
, dns-name: string
 }">要添加到地址列表的单个 IP 地址或 IP 范围，也可以是 DNS 名称。例如，可以输入 `192.168.0.0-192.168.1.255`，保存时会自动将输入的条目修改为 192.168.0.0/23。IP-IP 范围仅支持 IPv4 地址。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">地址从地址列表中移除之前的时间。如果未指定超时时间，该地址将永久存储在地址列表中；否则，该地址将存储在 RAM 中，并在系统重启后移除。</ArgTableRow>
<ArgTableRow arg="dynamic" typ="bool">该条目是否为动态创建。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="creation-time" typ="date">条目创建的时间。</ArgTableRow>
</ArgTable>
