---
title: "remote-cap"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/caps-man/remote-cap
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T15:42:38.565Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## caps-man/remote-cap
**软件包：** wireless-rep
**类型：** 目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="string"></ArgTableRow>
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="radios" typ="num"></ArgTableRow>
<ArgTableRow arg="address" typ="super { address: alt { ip-address: ip6Addr
, mac-address: macAddr
 }
, [port] /num
 }"></ArgTableRow>
<ArgTableRow arg="board" typ="string"></ArgTableRow>
<ArgTableRow arg="serial" typ="string"></ArgTableRow>
<ArgTableRow arg="base-mac" typ="string"></ArgTableRow>
<ArgTableRow arg="version" typ="string"></ArgTableRow>
<ArgTableRow arg="identity" typ="string"></ArgTableRow>
</ArgTable>
