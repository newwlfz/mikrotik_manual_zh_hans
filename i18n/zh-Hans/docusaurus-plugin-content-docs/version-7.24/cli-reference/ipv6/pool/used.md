---
title: "used"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ipv6/pool/used
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T23:00:21.465Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ipv6/pool/used 
**类型：** 目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="pool" typ="enum">Name of the pool the prefix is reserved from.</ArgTableRow>
<ArgTableRow arg="prefix" typ="ip6Prefix">IPv6 prefix that is assigned to the client from the pool.</ArgTableRow>
<ArgTableRow arg="owner" typ="string">What reserved the prefix ("DHCP", etc.)</ArgTableRow>
<ArgTableRow arg="info" typ="string">Shows DUID related information received from the client (value in hex). Can contain also a raw timestamp in hex.</ArgTableRow>
</ArgTable>
