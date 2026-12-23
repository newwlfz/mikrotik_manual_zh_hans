---
sidebar_key: "cli-reference/ipv6/nd/prefix/default"
sidebar_position: 1
title: "default"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/nd/prefix/default
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## ipv6/nd/prefix/default
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="autonomous" typ="bool">动态前缀是否设置自治地址配置标志。默认：yes。</ArgTableRow>
<ArgTableRow arg="dhcp6-pd-preferred" typ="bool">动态前缀是否根据 [RFC 9762](https://datatracker.ietf.org/doc/rfc9762/) 设置 DHCPv6 Prefix Delegation 首选标志。默认：no。</ArgTableRow>
<ArgTableRow arg="valid-lifetime" typ="alt { special: enum (infinity) { infinity:0xffffffff }
, value: time
 }">动态前缀的有效生存期。默认：4w2d。</ArgTableRow>
<ArgTableRow arg="preferred-lifetime" typ="alt { special: enum (infinity) { infinity:0xffffffff }
, value: time
 }">动态前缀的首选生存期。默认：1w。</ArgTableRow>
</ArgTable>
