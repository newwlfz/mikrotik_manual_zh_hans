---
title: "openflow"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/openflow
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## openflow
**软件包：** openflow
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="datapath-id" typ="super { number: num [0 .. 65535]
, [mac-address] /macAddr
 }"></ArgTableRow>
<ArgTableRow arg="version" typ="enum (default | 1 | 1.3)"></ArgTableRow>
<ArgTableRow arg="passive-port" typ="num"></ArgTableRow>
<ArgTableRow arg="controllers" typ="object { contr: super { controler-protocol: enum (tcp | tls)
, [controller-address] /ip6Addr
, [controller-port] /num [1 .. 65535]
 }
 }"></ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)" unset="1"></ArgTableRow>
<ArgTableRow arg="verify-peer" typ="enum (required | none | if-cert-present)" unset="1"></ArgTableRow>
<ArgTableRow arg="isolate-controllers" typ="bool" unset="1"></ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="openflow-fast-path-packets" typ="num"></ArgTableRow>
<ArgTableRow arg="openflow-fast-path-bytes" typ="num"></ArgTableRow>
</ArgTable>
