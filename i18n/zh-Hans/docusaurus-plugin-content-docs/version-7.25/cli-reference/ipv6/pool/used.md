---
title: "used"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ipv6/pool/used
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/pool/used 
**类型：** 目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="pool" typ="enum">从中保留前缀的地址池名称。</ArgTableRow>
<ArgTableRow arg="prefix" typ="ip6Prefix">从地址池中分配给客户端的 IPv6 前缀。</ArgTableRow>
<ArgTableRow arg="owner" typ="string">保留该前缀的对象（“DHCP”等）。</ArgTableRow>
<ArgTableRow arg="info" typ="string">显示从客户端收到的 DUID 相关信息（十六进制值）。也可能包含十六进制格式的原始时间戳。</ArgTableRow>
</ArgTable>
