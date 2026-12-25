---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/ethernet/switch/l3hw-settings/monitor
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/ethernet/switch/l3hw-settings/monitor 
**系统能力：** rbswitch 和 crs_prestera
**类型：** Command

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="state" typ="enum (ok | stopping | starting | fib-failure | net-failure | switch-failure | fasttrack-failure | out-of-memory) { ok:0, stopping:1, starting:2, fib-failure:3, net-failure:4, switch-failure:5, fasttrack-failure:6, out-of-memory:0xFFFFFFF4 }"></ArgTableRow>
<ArgTableRow arg="ipv4-routes-total" typ="num"></ArgTableRow>
<ArgTableRow arg="ipv4-routes-hw" typ="num"></ArgTableRow>
<ArgTableRow arg="ipv4-routes-cpu" typ="num"></ArgTableRow>
<ArgTableRow arg="ipv4-shortest-hw-prefix" typ="num"></ArgTableRow>
<ArgTableRow arg="ipv4-hosts" typ="num"></ArgTableRow>
<ArgTableRow arg="ipv6-routes-total" typ="num"></ArgTableRow>
<ArgTableRow arg="ipv6-routes-hw" typ="num"></ArgTableRow>
<ArgTableRow arg="ipv6-routes-cpu" typ="num"></ArgTableRow>
<ArgTableRow arg="ipv6-shortest-hw-prefix" typ="num"></ArgTableRow>
<ArgTableRow arg="ipv6-hosts" typ="num"></ArgTableRow>
<ArgTableRow arg="route-queue-size" typ="num" syscap="!prestera-cpss"></ArgTableRow>
<ArgTableRow arg="nexthop-cap" typ="num"></ArgTableRow>
<ArgTableRow arg="nexthop-usage" typ="num"></ArgTableRow>
<ArgTableRow arg="vxlan-mtu-packet-drop" typ="num" syscap="prestera-bc2"></ArgTableRow>
<ArgTableRow arg="fasttrack-ipv4-conns" typ="num" syscap="prestera-bc2"></ArgTableRow>
<ArgTableRow arg="fasttrack-hw-min-speed" typ="num" syscap="prestera-bc2"></ArgTableRow>
</ArgTable>
