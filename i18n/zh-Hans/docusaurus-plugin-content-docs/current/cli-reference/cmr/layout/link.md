---
sidebar_key: "cli-reference/cmr/layout/link"
sidebar_position: 2
title: "link"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/layout/link
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T18:09:18.188Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## cmr/layout/link 
**包：** cmr
**类型：** 目录

拓扑中特定链路的配置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="layout" typ="enum" mandatory="1">Name of the layout where the link will be displayed.</ArgTableRow>
<ArgTableRow arg="node1" typ="enum" mandatory="1">Name of the first node in a link.</ArgTableRow>
<ArgTableRow arg="node2" typ="enum" mandatory="1">Name of the second node in a link.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="links" typ="multi { array-id, array-id, link: super { port1: object
, [port2] --object
 }
 }">Detailed information about the link state, such as PoE status, interface names, and traffic information. A `*` before a port name marks a direct, physical link. Example: `ether1(,tx=85.9KiB,rx=10.8KiB)--ether23(poe=powered-on,tx=10.9KiB,rx=86.8KiB)`</ArgTableRow>
</ArgTable>
