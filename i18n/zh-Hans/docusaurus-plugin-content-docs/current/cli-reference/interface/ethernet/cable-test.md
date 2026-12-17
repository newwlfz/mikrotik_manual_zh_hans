---
sidebar_key: "cli-reference/interface/ethernet/cable-test"
sidebar_position: 2
title: "cable-test"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/cable-test
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T21:39:31.834Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/cable-test 
**类型：** 命令

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="status" typ="enum (unknown | link-ok | no-link | initializing | auto-init-failed)"></ArgTableRow>
<ArgTableRow arg="cable-pairs" typ="multi { array-id, array-id, mac-mask: composite { status: enum (normal | shorted | open | unknown | line-driver | mismatch)
, cable-length: enum (?) { ?:0xffffffff }
 }
 }"></ArgTableRow>
</ArgTable>
