---
sidebar_key: "cli-reference/ip/dhcp-client/option"
sidebar_position: 1
title: "option"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-client/option
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dhcp-client/option 
**类型：** Directory

DHCP Client 可向 DHCP Server 发送的选项。客户端发送其 `dhcp-options` 属性中列出的选项。详情请参阅 [DHCP Client](/docs/cli-reference/ip/dhcp-client/docs/network-management/dhcp/client)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">预定义选项。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">选项名称，用于客户端的 `dhcp-options` 属性。</ArgTableRow>
<ArgTableRow arg="code" typ="alt { number: num [1 .. 254]
, option: enum (hostname | vendor-specific | vendor-class-id | client-id) { hostname:12, vendor-specific:43, vendor-class-id:60, client-id:61 }
 }" mandatory="1">DHCP 选项代码（1-254），或以下名称之一：`hostname`（12）、`vendor-specific`（43）、`vendor-class-id`（60）或 `client-id`（61）。</ArgTableRow>
<ArgTableRow arg="value" typ="string">
该选项的值，语法与 DHCP 服务器选项值相同。值可包含以下变量：
- `$(HOSTNAME)`：路由器的标识。
- `$(CLIENT_MAC)`：客户端接口的 MAC 地址。
- `$(CLIENT_DUID)`：路由器的 DUID，与 DHCPv6 客户端使用的 DUID 相同。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string">该选项值按发送时的原样，以十六进制表示。</ArgTableRow>
</ArgTable>
