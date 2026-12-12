---
title: "check"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/route/check
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T22:31:49.507Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/route/check 
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-ip" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="dst-ip" typ="ipAddr"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string"></ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum"></ArgTableRow>
<ArgTableRow arg="nexthop" typ="ipAddr"></ArgTableRow>
</ArgTable>
