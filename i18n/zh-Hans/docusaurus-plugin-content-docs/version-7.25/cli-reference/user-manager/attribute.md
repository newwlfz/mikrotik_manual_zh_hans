---
title: "attribute"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user-manager/attribute
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T02:11:50.734Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

-----------

## user-manager/attribute {#user-managerattribute}
**包：** userman-5
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="vendor-id" typ="enum (standard | Cisco | Microsoft | Mikrotik) { standard:0, Cisco:9, Microsoft:311, Mikrotik:14988 }"></ArgTableRow>
<ArgTableRow arg="type-id" typ="num" mandatory="1"></ArgTableRow>
<ArgTableRow arg="value-type" typ="enum (ip-address | string | uint32 | hex | ip6-prefix | macro)" mandatory="1"></ArgTableRow>
<ArgTableRow arg="packet-types" typ="ubit (access-accept, access-challenge)"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string"></ArgTableRow>
<ArgTableRow arg="standard-name" typ="string"></ArgTableRow>
</ArgTable>
