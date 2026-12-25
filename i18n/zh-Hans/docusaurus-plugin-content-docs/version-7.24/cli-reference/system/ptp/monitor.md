---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/ptp/monitor
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## system/ptp/monitor 
**Conditions:** !smips
**系统能力：** ptp
**类型：** Command

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="clock-id" typ="string"></ArgTableRow>
<ArgTableRow arg="priority1" typ="num"></ArgTableRow>
<ArgTableRow arg="priority2" typ="num"></ArgTableRow>
<ArgTableRow arg="i-am-gm" typ="bool"></ArgTableRow>
<ArgTableRow arg="gm-clock-id" typ="string"></ArgTableRow>
<ArgTableRow arg="gm-priority1" typ="num"></ArgTableRow>
<ArgTableRow arg="gm-priority2" typ="num"></ArgTableRow>
<ArgTableRow arg="master-clock-id" typ="string"></ArgTableRow>
<ArgTableRow arg="slave-port" typ="iface_enum"></ArgTableRow>
<ArgTableRow arg="freq-drift" typ="num"></ArgTableRow>
<ArgTableRow arg="offset" typ="num"></ArgTableRow>
<ArgTableRow arg="slave-port-delay" typ="num"></ArgTableRow>
</ArgTable>
