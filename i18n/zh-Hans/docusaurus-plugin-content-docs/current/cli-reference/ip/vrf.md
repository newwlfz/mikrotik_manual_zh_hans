---
sidebar_key: "cli-reference/ip/vrf"
sidebar_position: 29
title: "vrf"
source: https://manual.mikrotik.com/docs/cli-reference/ip/vrf
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## ip/vrf
**类型：** 目录

虚拟路由转发实例。每个 VRF 都有一个动态路由表，以及一个类型为 `vrf`、名称与 VRF 相同的虚拟接口。其接口的直连路由会进入该路由表。接口归属于自上而下第一个列出它的条目。新条目添加在顶部，内置的 `main` 条目始终位于最后。请参阅 [VRF](./vrf.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">VRF 已禁用。其路由表被移除，其接口归属于下一个列出这些接口的条目。</ArgTableRow>
<ArgTableRow arg="*" typ="builtin">内置的 `main` VRF，`interfaces=all`。无法移动。</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string" mandatory="1">VRF 的名称。它同时也是该 VRF 路由表的名称、其 `vrf` 接口的名称，以及在网关和地址中 `@` 之后使用的名称（`192.168.1.1@cust-a`）。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" mandatory="1">VRF 的接口。当多个条目列出同一接口时，由靠上的条目获得该接口。防火墙过滤规则不能在 `in-interface` 或 `out-interface` 中使用成员端口（该规则无效）：请在这些参数中改用 VRF 接口。接口列表（`in-interface-list`）会匹配成员端口。</ArgTableRow>
</ArgTable>
