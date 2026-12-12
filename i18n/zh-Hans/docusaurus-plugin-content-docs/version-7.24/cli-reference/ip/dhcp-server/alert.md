---
title: "alert"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/dhcp-server/alert
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T21:04:52.066Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/dhcp-server/alert 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="valid-server" typ="multi { mac-address: macAddr
 }"></ArgTableRow>
<ArgTableRow arg="on-alert" typ="alt { script: string
 }"></ArgTableRow>
<ArgTableRow arg="alert-timeout" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="unknown-server" typ="multi { mac-address: macAddr
 }"></ArgTableRow>
</ArgTable>
