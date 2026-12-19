---
sidebar_key: "cli-reference/tool/graphing/interface"
sidebar_position: 1
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/tool/graphing/interface
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T00:52:40.029Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/graphing/interface 
**类型：** 目录

在路由器的 `/graphs/` 网页（`/graphs/iface/<interface>/`）中，规则用于选择要绘制图形的接口，以及可以查看自身流量图的客户端。未添加规则前不会绘制任何图形。可以为单个接口添加多条规则，每条规则各自带有 `allow-address`；只要任意一条规则允许客户端的地址，该客户端即可查看该图形。接口规则不会启用资源图形或队列图形。图形显示 `In` 表示接口接收的流量，`Out` 表示发送的流量，单位为比特每秒。参阅 [Graphing](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled rule: its graphs are not shown.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum { all:0 }">The interface to graph. `all` graphs every interface, also disabled interfaces, the loopback interface `lo` and dynamic interfaces such as PPPoE users while they exist. A rule for one dynamic interface loses it when the interface is created again, for example when a PPPoE user reconnects (the rule then shows an ID such as `*F00000`); graph a static PPPoE server binding instead. The interface of an existing rule cannot be changed (`Can't change interface, please create new config`): remove the rule and add a new one. Default: all.</ArgTableRow>
<ArgTableRow arg="allow-address" typ="alt { ip-prefix: ipPrefix
, ipv6-prefix: ip6Prefix
 }">The IPv4 or IPv6 prefix of the clients that can see this interface's graphs on the router's `/graphs/` web page. The pages need no login. A change applies immediately. To allow several prefixes, add a rule for each. Default: 0.0.0.0/0 (every IPv4 address).</ArgTableRow>
<ArgTableRow arg="store-on-disk" typ="bool">
- `yes` (default) - Keep the collected data in the system storage: the graphs survive a reboot. The data is written every [`store-every`](/docs/cli-reference/tool/graphing/docs/cli-reference/tool/graphing).
- `no` - Keep the data in RAM only: the graphs start empty after a reboot.
</ArgTableRow>
</ArgTable>
