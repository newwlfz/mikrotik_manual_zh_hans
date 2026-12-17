---
sidebar_key: "cli-reference/caps-man/manager/interface"
sidebar_position: 1
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/manager/interface
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T16:41:35.670Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## caps-man/manager/interface 
**软件包：** wireless-rep
**类型：** 目录

CAPsMAN 接受 CAP 连接的接口。默认条目 `all` 适用于所有接口；若对其设置 `forbid=yes`，则仅允许具有自身条目的接口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">The default entry (`all`).</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">Whether the entry is disabled. A new entry is created disabled; set `disabled=no`.</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum { all }" mandatory="1">Interface, interface list or `all`.</ArgTableRow>
<ArgTableRow arg="forbid" typ="bool">Whether CAPsMAN refuses CAP connections on the interface. Default: no.</ArgTableRow>
</ArgTable>
