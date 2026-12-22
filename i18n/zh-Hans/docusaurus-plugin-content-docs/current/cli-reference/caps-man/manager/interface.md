---
sidebar_key: "cli-reference/caps-man/manager/interface"
sidebar_position: 1
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/manager/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## caps-man/manager/interface 
**软件包：** wireless-rep
**类型：** 目录

CAPsMAN 接受 CAP 连接的接口。默认条目 `all` 适用于所有接口；若对其设置 `forbid=yes`，则仅允许具有自身条目的接口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">默认条目（`all`）。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">条目是否已禁用。新建条目默认处于禁用状态；请设置 `disabled=no`。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum { all }" mandatory="1">接口、接口列表或 `all`。</ArgTableRow>
<ArgTableRow arg="forbid" typ="bool">CAPsMAN 是否拒绝该接口上的 CAP 连接。默认：否。</ArgTableRow>
</ArgTable>
