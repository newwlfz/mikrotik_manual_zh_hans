---
title: "monitor-slaves"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/bonding/monitor-slaves
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/bonding/monitor-slaves
**类型：** 命令

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="A" typ="active">active</ArgTableRow>
<ArgTableRow arg="P" typ="partner">partner</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="bond" typ="iface_enum"></ArgTableRow>
<ArgTableRow arg="once" typ="bool"></ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="port" typ="iface_enum"></ArgTableRow>
<ArgTableRow arg="key" typ="num"></ArgTableRow>
<ArgTableRow arg="flags" typ="string"></ArgTableRow>
<ArgTableRow arg="partner-sys-id" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="partner-sys-priority" typ="num"></ArgTableRow>
<ArgTableRow arg="partner-key" typ="num"></ArgTableRow>
<ArgTableRow arg="partner-flags" typ="string"></ArgTableRow>
</ArgTable>
