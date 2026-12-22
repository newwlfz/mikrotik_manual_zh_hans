---
sidebar_key: "cli-reference/ipv6/pool/used"
sidebar_position: 1
title: "used"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/pool/used
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ipv6/pool/used 
**类型：** 目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="pool" typ="enum">为前缀预留地址池的名称。</ArgTableRow>
<ArgTableRow arg="prefix" typ="ip6Prefix">从地址池分配给客户端的 IPv6 前缀。</ArgTableRow>
<ArgTableRow arg="owner" typ="string">预留该前缀的服务（“DHCP”等）。</ArgTableRow>
<ArgTableRow arg="info" typ="string">显示从客户端收到的 DUID 相关信息（十六进制值）。还可能包含十六进制格式的原始时间戳。</ArgTableRow>
</ArgTable>
