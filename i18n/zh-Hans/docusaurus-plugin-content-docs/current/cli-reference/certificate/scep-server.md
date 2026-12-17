---
sidebar_key: "cli-reference/certificate/scep-server"
title: "scep-server"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/scep-server
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T17:41:13.860Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## certificate/scep-server
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ca-cert" typ="enum" mandatory="1">Authority certificate that signs the requests.</ArgTableRow>
<ArgTableRow arg="next-ca-cert" typ="enum (none) { none:0 }"></ArgTableRow>
<ArgTableRow arg="path" typ="string" mandatory="1">Path of the server in the URL, for example `/scep/example`.</ArgTableRow>
<ArgTableRow arg="days-valid" typ="num"></ArgTableRow>
<ArgTableRow arg="request-lifetime" typ="time"></ArgTableRow>
</ArgTable>
