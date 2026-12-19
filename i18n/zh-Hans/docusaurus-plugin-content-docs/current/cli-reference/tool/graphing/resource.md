---
sidebar_key: "cli-reference/tool/graphing/resource"
sidebar_position: 3
title: "resource"
source: https://manual.mikrotik.com/docs/cli-reference/tool/graphing/resource
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T00:52:40.029Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/graphing/resource 
**类型：** 目录

CPU、内存和磁盘使用率图表（`/graphs/cpu/`、`/graphs/ram/` 和 `/graphs/hdd/`，位于路由器的 Web 页面上）的规则，以及哪些客户端可查看这些图表。添加规则前，不会绘制任何图表。可以添加多个规则，每条规则都有其自己的 `allow-address`；当任意规则允许客户端的地址时，该客户端即可查看这些图表。资源规则不会开放接口或队列图表。参阅 [图表绘制](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled rule: its graphs are not shown.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="allow-address" typ="alt { ip-prefix: ipPrefix
, ipv6-prefix: ip6Prefix
 }">The IPv4 or IPv6 prefix of the clients that can see the CPU, memory and disk graphs on the router's `/graphs/` web page. The pages need no login. A change applies immediately. To allow several prefixes, add a rule for each. Default: 0.0.0.0/0 (every IPv4 address).</ArgTableRow>
<ArgTableRow arg="store-on-disk" typ="bool">
- `yes` (default) - Keep the collected data in the system storage: the graphs survive a reboot. The data is written every [`store-every`](/docs/cli-reference/tool/graphing/docs/cli-reference/tool/graphing).
- `no` - Keep the data in RAM only: the graphs start empty after a reboot.
</ArgTableRow>
</ArgTable>
