---
sidebar_key: "cli-reference/ip/dhcp-server/matcher"
sidebar_position: 4
title: "matcher"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/matcher
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dhcp-server/matcher 
**类型：** Directory

将特定 IP 地址池中的地址分配给请求中包含匹配 DHCP 选项的客户端，例如厂商类标识符或主机名。具有静态租约的客户端即使被匹配器匹配，也仍保留其静态租约。示例请参阅 [DHCP Server](/docs/cli-reference/ip/dhcp-server/docs/network-management/dhcp/server)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">匹配器已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">匹配器名称。</ArgTableRow>
<ArgTableRow arg="server" typ="enum (all)" mandatory="1">匹配器所适用的 DHCP 服务器，或使用 `all` 表示所有服务器。</ArgTableRow>
<ArgTableRow arg="address-pool" typ="enum (static-only)">用于为匹配客户端分配地址的 IP 地址池。</ArgTableRow>
<ArgTableRow arg="option-set" typ="enum (none)">用于发送给匹配客户端的选项集（`/ip/dhcp-server/option/sets`）。</ArgTableRow>
<ArgTableRow arg="code" typ="alt { number: num [1 .. 254]
, option: enum (vendor-specific) { vendor-specific:43 }
 }" mandatory="1">要匹配的 DHCP 选项代码（1-254）。</ArgTableRow>
<ArgTableRow arg="value" typ="string" mandatory="1">要在该选项中查找的值，可以是文本，也可以是带 `0x` 前缀的十六进制值。</ArgTableRow>
<ArgTableRow arg="matching-type" typ="enum (exact | substring)" mandatory="1">
`value` 与选项的比较方式：
- `exact` - 选项必须等于 `value`。
- `substring` - `value` 可以出现在选项中的任意位置。
当两个 substring 匹配器匹配同一选项时，会随机应用其中一个匹配器。
</ArgTableRow>
</ArgTable>
