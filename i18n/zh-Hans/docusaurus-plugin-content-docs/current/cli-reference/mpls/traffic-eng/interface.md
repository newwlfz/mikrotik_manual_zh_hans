---
sidebar_key: "cli-reference/mpls/traffic-eng/interface"
sidebar_position: 2
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/traffic-eng/interface
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T14:18:08.401Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## mpls/traffic-eng/interface 
**条件：** !smips
**类型：** 目录

运行 RSVP-TE 的接口，以及隧道可预留的带宽和 TE 度量值。OSPF 会在 TE 区域内泛洪这两项信息。请参阅[流量工程](/docs/user-guides/routing-and-networking-protocols)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled.</ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">Interface the entry applies to.</ArgTableRow>
<ArgTableRow arg="bandwidth" typ="num" unset="1">Bandwidth that TE tunnels can reserve on the interface, in bits per second.</ArgTableRow>
<ArgTableRow arg="k-factor" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="resource-class" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="refresh-time" typ="time" unset="1"></ArgTableRow>
<ArgTableRow arg="use-udp" typ="bool" unset="1"></ArgTableRow>
<ArgTableRow arg="blockade-k-factor" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="te-metric" typ="num" unset="1">TE metric of the link in the direction of this router, flooded by OSPF and used by CSPF. If not set, the link has TE metric 1, also when its OSPF cost is higher.</ArgTableRow>
<ArgTableRow arg="igp-flood-period" typ="time" unset="1"></ArgTableRow>
<ArgTableRow arg="up-flood-thresholds" typ="multi { array-id, up-flood-threshold: num [0 .. 100]
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="down-flood-thresholds" typ="multi { array-id, down-flood-threshold: num [0 .. 100]
 }" unset="1"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="remaining-bw" typ="num">Bandwidth that is not reserved by tunnels.</ArgTableRow>
<ArgTableRow arg="remaining-bw-prios" typ="multi { array-id, remaining-bw-prio: num
 }"></ArgTableRow>
<ArgTableRow arg="lih" typ="num"></ArgTableRow>
<ArgTableRow arg="local-address-ip" typ="address (flags=46)"></ArgTableRow>
<ArgTableRow arg="local-address-ip6" typ="address (flags=46)"></ArgTableRow>
</ArgTable>
