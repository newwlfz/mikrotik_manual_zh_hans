---
sidebar_key: "cli-reference/ip/dhcp-server/option"
title: "option"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/option
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dhcp-server/option 
**类型：** Directory

DHCP Server 可发送的附加选项。使用 `dhcp-option` 将其分配给网络、服务器或租约，或将其分组为选项集。当同一选项在多个级别设置时，租约优先于服务器，服务器优先于网络。示例请参阅 [DHCP Server](/docs/cli-reference/ip/dhcp-server/docs/network-management/dhcp/server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">选项的名称，在分配选项时使用。</ArgTableRow>
<ArgTableRow arg="code" typ="alt { number: num [1 .. 254]
, option: enum (vendor-specific) { vendor-specific:43 }
 }" mandatory="1">DHCP 选项代码（1-254）。</ArgTableRow>
<ArgTableRow arg="value" typ="string">
选项的值。该值根据书写方式转换：
- `'test'` - 引号中的文本以文本形式发送（`74657374`）。
- `'10.10.10.10'` - 引号中的 IP 地址以四个字节发送（`0a0a0a0a`）。
- `s'10.10.10.10'` - 使用 `s` 前缀时，该值始终以文本形式发送（`31302e31302e31302e3130`）。
- `'10'` - 引号中的数字以一个字节发送（`0a`）。
- `0x0a0a` - 十六进制值按原样发送。
各部分可以组合，例如 `0x01'vards'$(HOSTNAME)`。可以使用以下变量：
- `$(HOSTNAME)` - 路由器的标识。
- `$(NETWORK_GATEWAY)` - 匹配网络的第一个网关（`/ip/dhcp-server/network`），在发送选项时填入。
- `$(RADIUS_MT_STR1)`、`$(RADIUS_MT_STR2)` - MikroTik RADIUS 属性 24 和 25。
- `$(REMOTE_ID)` - 中继代理信息（选项 82）的 Remote ID。
</ArgTableRow>

<ArgTableRow arg="force" typ="bool">是否在客户端未于参数请求列表（option 55）中请求该选项时仍发送该选项。不启用时，仅向请求该选项的客户端发送。默认值：no。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string">发送时的选项值，以十六进制表示。依赖客户端或网络的变量仅在发送该选项时填入。</ArgTableRow>
</ArgTable>
