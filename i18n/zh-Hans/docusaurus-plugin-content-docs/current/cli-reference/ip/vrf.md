---
sidebar_key: "cli-reference/ip/vrf"
sidebar_position: 29
title: "vrf"
source: https://manual.mikrotik.com/docs/cli-reference/ip/vrf
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## ip/vrf
**类型：** 目录

虚拟路由转发实例。每个 VRF 都有一个动态路由表，以及一个类型为 `vrf`、名称与 VRF 相同的虚拟接口。其接口的直连路由会进入该路由表。接口归属于自上而下第一个列出它的条目。新条目添加在顶部，内置的 `main` 条目始终位于最后。请参阅 [VRF](./vrf.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The VRF is disabled. Its routing table is removed, and its interfaces belong to the next entry that lists them.</ArgTableRow>
<ArgTableRow arg="*" typ="builtin">The built-in `main` VRF, with `interfaces=all`. It cannot be moved.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the VRF. It is also the name of the VRF's routing table and of its `vrf` interface, and the name used after `@` in gateways and addresses (`192.168.1.1@cust-a`).</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" mandatory="1">Interfaces of the VRF. When several entries list the same interface, the upper entry gets it. A firewall filter rule cannot use a member port in `in-interface` or `out-interface` (the rule is invalid): use the VRF interface there. Interface lists (`in-interface-list`) do match the member port.</ArgTableRow>
</ArgTable>
