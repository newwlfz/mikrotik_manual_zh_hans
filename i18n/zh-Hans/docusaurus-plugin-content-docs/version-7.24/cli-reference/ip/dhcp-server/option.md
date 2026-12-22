---
title: "option"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/dhcp-server/option
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/dhcp-server/option 
**类型：** 目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="code" typ="alt { number: num [1 .. 254]
, option: enum (vendor-specific) { vendor-specific:43 }
 }" mandatory="1"></ArgTableRow>
<ArgTableRow arg="value" typ="string">0x - 精确的十六进制值，'' - 字符串或 IP 地址值</ArgTableRow>
<ArgTableRow arg="force" typ="bool">在回复中始终包含该选项</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string"></ArgTableRow>
</ArgTable>
