---
title: "host"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/bridge/host
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/bridge/host
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="L" typ="local">local</ArgTableRow>
<ArgTableRow arg="E" typ="external">external</ArgTableRow>
<ArgTableRow arg="A" typ="aged">aged</ArgTableRow>
<ArgTableRow arg="a" typ="aged-peer">aged-peer</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="mac-address" typ="macAddr" mandatory="1"></ArgTableRow>
<ArgTableRow arg="vid" typ="num"></ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" mandatory="1"></ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="on-interface" typ="iface_enum"></ArgTableRow>
<ArgTableRow arg="remote-ip" typ="alt { ipv4: ipAddr
, ipv6: ip6Addr
 }"></ArgTableRow>
<ArgTableRow arg="dhcpv4-ip" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="dhcpv4-server-id" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="dhcpv4-status" typ="enum (bound | requesting | searching | renewing | rebinding | expired | relay-agent)"></ArgTableRow>
<ArgTableRow arg="dhcpv4-expires-after" typ="time"></ArgTableRow>
</ArgTable>
