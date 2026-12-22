---
title: "address-list"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ipv6/firewall/address-list
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/firewall/address-list 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">将 IP 地址添加到的地址列表名称。</ArgTableRow>
<ArgTableRow arg="address" typ="alt { address: ip6Prefix
, dns-name: string
 }">要添加到地址列表的单个 IPv6 地址或前缀，或 DNS 名称。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">地址从地址列表中移除前的时间。如果未指定超时时间，该地址将永久保存在地址列表中。</ArgTableRow>
<ArgTableRow arg="dynamic" typ="bool">条目是否为动态创建。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="creation-time" typ="date">创建该条目的时间。</ArgTableRow>
</ArgTable>
