---
sidebar_key: "cli-reference/mpls/traffic-eng/tunnel"
title: "tunnel"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/traffic-eng/tunnel
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/traffic-eng/tunnel 
**条件：** !smips
**类型：** 目录

头端路由器上的 TE 隧道。发往隧道 `to-address` 的 VPLS 伪线将使用该隧道。请参阅[流量工程](../../../user-guides/routing-and-networking-protocols.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="F" typ="forwarding">隧道转发流量。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">隧道名称。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="from-address" typ="address (flags=46)" unset="1">隧道源地址，通常为头端设备的环回地址。</ArgTableRow>
<ArgTableRow arg="to-address" typ="address (flags=46)" mandatory="1">尾端路由器的地址，通常为其环回地址。</ArgTableRow>
<ArgTableRow arg="bandwidth" typ="num" unset="1">隧道沿路径预留的带宽，单位为 bit/s。</ArgTableRow>
<ArgTableRow arg="primary-path" typ="enum" unset="1">隧道优先使用的路径名称，该路径来自 `/mpls/traffic-eng/path`。</ArgTableRow>
<ArgTableRow arg="secondary-paths" typ="multi { array-id, primary-path: enum
 }" unset="1">除 `primary-path` 之外，为隧道在 `/mpls/traffic-eng/path` 中配置的其他路径。</ArgTableRow>
<ArgTableRow arg="primary-retry-interval" typ="time" unset="1"></ArgTableRow>
<ArgTableRow arg="secondary-standby" typ="bool" unset="1"></ArgTableRow>
<ArgTableRow arg="bandwidth-limit" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="auto-bandwidth-range" typ="composite { min: num [1 .. ]
, max: num [1 .. ]
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="auto-bandwidth-reserve" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="auto-bandwidth-avg-interval" typ="time" unset="1"></ArgTableRow>
<ArgTableRow arg="auto-bandwidth-update-interval" typ="time" unset="1"></ArgTableRow>
<ArgTableRow arg="setup-priority" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="holding-priority" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="record-route" typ="bool" unset="1"></ArgTableRow>
<ArgTableRow arg="affinity-include-all" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="affinity-include-any" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="affinity-exclude" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="reoptimize-interval" typ="time" unset="1"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="session" typ="string">隧道的 RSVP 会话：目的地址、隧道 ID 和源地址。</ArgTableRow>
<ArgTableRow arg="forwarding-on" typ="string">正在使用的路径、出接口、下一跳和标签。</ArgTableRow>
<ArgTableRow arg="primary" typ="string">主路径的状态：路径名称、预留带宽（字节/秒）、信令显式路由以及记录了每一跳标签的记录路由。</ArgTableRow>
<ArgTableRow arg="primary-pending" typ="string"></ArgTableRow>
<ArgTableRow arg="secondary" typ="string"></ArgTableRow>
<ArgTableRow arg="secondary-pending" typ="string"></ArgTableRow>
</ArgTable>
