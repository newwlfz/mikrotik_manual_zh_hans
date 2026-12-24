---
sidebar_key: "cli-reference/caps-man/manager/interface"
sidebar_position: 1
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/manager/interface
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## caps-man/manager/interface 
**软件包：** wireless-rep
**类型：** 目录

CAPsMAN 接受 CAP 连接的接口。默认条目 `all` 适用于所有接口；若对其设置 `forbid=yes`，则仅允许具有自身条目的接口。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="*" typ="default">默认条目（`all`）。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">条目是否已禁用。新建条目默认处于禁用状态；请设置 `disabled=no`。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="interface" typ="iface_enum { all }" mandatory="1">接口、接口列表或 `all`。</ArgTableRow>
<ArgTableRow arg="forbid" typ="bool">CAPsMAN 是否拒绝该接口上的 CAP 连接。默认：否。</ArgTableRow>
</ArgTable>
