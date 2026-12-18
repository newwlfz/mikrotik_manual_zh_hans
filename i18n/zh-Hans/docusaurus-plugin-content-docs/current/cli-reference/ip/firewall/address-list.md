---
sidebar_key: "cli-reference/ip/firewall/address-list"
sidebar_position: 1
title: "address-list"
source: https://manual.mikrotik.com/docs/cli-reference/ip/firewall/address-list
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T08:49:42.565Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/firewall/address-list 
**类型：** 目录

防火墙地址列表是 IPv4 地址、前缀和范围的命名集合，filter、NAT、Mangle 和 raw 规则通过 `src-address-list` 和 `dst-address-list` 与之匹配。在此添加条目，也可使用 `add-src-to-address-list` 和 `add-dst-to-address-list` 规则动作添加，或从列表中的 DNS 名称添加。这些动作将数据包传递到下一条规则。IPv6 地址位于 [`/ipv6/firewall/address-list`](/docs/cli-reference/ip/firewall/address-list) 中。参阅 [地址列表](/docs/firewall-and-quality-of-service/firewall/address-lists)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled: the entry stays in the list but does not match.</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Dynamic: the entry has a timeout or was added with `dynamic=yes`, by a firewall rule with a time or `none-dynamic`, from a resolved DNS name or by another feature (DNS, DHCP server). Dynamic entries are not saved in the configuration or in exports, and a reboot clears them.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">Name of the address list. A new name creates the list. Rules match the list with `src-address-list` and `dst-address-list`.</ArgTableRow>
<ArgTableRow arg="address" typ="alt { address: ipRange
, dns-name: string
 }">An IP address, a prefix, a range or a DNS name. A prefix with host bits is stored as its network (`203.0.113.77/24` becomes `203.0.113.0/24`). A range that is exactly one prefix is stored as that prefix (`198.51.100.0-198.51.100.255` becomes `198.51.100.0/24`); other ranges stay ranges. Text that is not a valid address is stored as a DNS name without an error, so a short range such as `203.0.113.1-254` matches nothing; write ranges in full. For a DNS name, the router adds one dynamic entry for each A record in the answer, with the name as the comment, and resolves the name again when the record expires. An address that is already in the list is refused with `already have such entry`; overlapping entries are accepted.</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">Time after which the router removes the entry. An entry with a timeout is dynamic (`D`): it is not saved in the configuration or in exports, and a reboot clears it. The maximum is `35w3d13h13m56s`. Without a timeout, the entry stays until you remove it.</ArgTableRow>
<ArgTableRow arg="dynamic" typ="bool">With `yes`, the entry is dynamic (`D`) and has no timeout: it is not saved in the configuration and a reboot clears it. Default: no.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="creation-time" typ="date">When the entry was created. A static entry keeps this time after a reboot; an imported entry gets the time of the import.</ArgTableRow>
</ArgTable>
