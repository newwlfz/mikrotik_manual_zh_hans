---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/bonding/monitor
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/bonding/monitor
**类型：** 命令

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="mode" typ="enum (balance-rr | active-backup | balance-xor | broadcast | 802.3ad | balance-tlb | balance-alb) { balance-rr:0, active-backup:1, balance-xor:2, broadcast:3, 802.3ad:4, balance-tlb:5, balance-alb:6 }"></ArgTableRow>
<ArgTableRow arg="active-ports" typ="multi { array-id, port: iface_enum
 }"></ArgTableRow>
<ArgTableRow arg="inactive-ports" typ="multi { array-id, port: iface_enum
 }"></ArgTableRow>
<ArgTableRow arg="lacp-system-id" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="lacp-system-priority" typ="num"></ArgTableRow>
<ArgTableRow arg="lacp-partner-system-id" typ="macAddr"></ArgTableRow>
</ArgTable>
