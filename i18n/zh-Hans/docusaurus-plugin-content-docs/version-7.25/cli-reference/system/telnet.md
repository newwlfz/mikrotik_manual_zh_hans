---
title: "telnet"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/telnet
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T22:13:56.282Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

-----------

## system/telnet
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { ip-address: ipAddr
, ipv6-address: composite { addr: ip6Addr
, interface: [ iface_enum]
 }
 }"></ArgTableRow>
<ArgTableRow arg="port" typ="num"></ArgTableRow>
<ArgTableRow arg="vrf" typ="enum"></ArgTableRow>
</ArgTable>
