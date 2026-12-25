---
title: "hotspot"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/hotspot
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## ip/hotspot
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
<ArgTableRow arg="S" typ="HTTPS">HTTPS</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="interface" typ="alt { interface: iface_enum
, interface: iface_enum
 }" mandatory="1"></ArgTableRow>
<ArgTableRow arg="address-pool" typ="enum (none) { none:0 }"></ArgTableRow>
<ArgTableRow arg="profile" typ="enum"></ArgTableRow>
<ArgTableRow arg="idle-timeout" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }"></ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }"></ArgTableRow>
<ArgTableRow arg="login-timeout" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }"></ArgTableRow>
<ArgTableRow arg="addresses-per-mac" typ="enum (unlimited) { unlimited:0 }"></ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="ip-of-dns-name" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="proxy-status" typ="string"></ArgTableRow>
</ArgTable>
