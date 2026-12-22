---
sidebar_key: "cli-reference/cmr/layout/link"
sidebar_position: 2
title: "link"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/layout/link
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/layout/link 
**包：** cmr
**类型：** 目录

拓扑中特定链路的配置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="layout" typ="enum" mandatory="1">用于显示该链接的布局名称。</ArgTableRow>
<ArgTableRow arg="node1" typ="enum" mandatory="1">链接中第一个节点的名称。</ArgTableRow>
<ArgTableRow arg="node2" typ="enum" mandatory="1">链接中第二个节点的名称。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="links" typ="multi { array-id, array-id, link: super { port1: object
, [port2] --object
 }
 }">链接状态的详细信息，例如 PoE 状态、接口名称和流量信息。端口名称前的 `*` 表示直接物理链接。示例：`ether1(,tx=85.9KiB,rx=10.8KiB)--ether23(poe=powered-on,tx=10.9KiB,rx=86.8KiB)`</ArgTableRow>
</ArgTable>
