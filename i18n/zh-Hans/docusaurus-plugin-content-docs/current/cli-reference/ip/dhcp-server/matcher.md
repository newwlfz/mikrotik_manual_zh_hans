---
sidebar_key: "cli-reference/ip/dhcp-server/matcher"
sidebar_position: 4
title: "matcher"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/matcher
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T08:18:56.947Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dhcp-server/matcher
**类型：** 目录

将特定 IP 地址池中的地址分配给请求中包含匹配 DHCP 选项的客户端，例如厂商类标识符或主机名。具有静态租约的客户端即使被匹配器匹配，也仍保留其静态租约。示例请参阅 [DHCP Server](/docs/cli-reference/ip/dhcp-server/docs/network-management/dhcp/server)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The matcher is disabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the matcher.</ArgTableRow>
<ArgTableRow arg="server" typ="enum (all)" mandatory="1">DHCP server the matcher applies to, or `all` for every server.</ArgTableRow>
<ArgTableRow arg="address-pool" typ="enum (static-only)">IP pool to give matching clients an address from.</ArgTableRow>
<ArgTableRow arg="option-set" typ="enum (none)">Option set (`/ip/dhcp-server/option/sets`) to send to matching clients.</ArgTableRow>
<ArgTableRow arg="code" typ="alt { number: num [1 .. 254]
, option: enum (vendor-specific) { vendor-specific:43 }
 }" mandatory="1">Code of the DHCP option to match (1-254).</ArgTableRow>
<ArgTableRow arg="value" typ="string" mandatory="1">Value to look for in the option, as text or as hex with the `0x` prefix.</ArgTableRow>
<ArgTableRow arg="matching-type" typ="enum (exact | substring)" mandatory="1">
How `value` is compared with the option:
- `exact` - The option must be equal to `value`.
- `substring` - `value` can appear anywhere in the option.

When two substring matchers match the same option, it is random which one applies.
</ArgTableRow>
</ArgTable>
