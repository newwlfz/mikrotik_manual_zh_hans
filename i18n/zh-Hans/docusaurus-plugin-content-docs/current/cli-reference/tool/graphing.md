---
sidebar_key: "cli-reference/tool/graphing"
title: "graphing"
source: https://manual.mikrotik.com/docs/cli-reference/tool/graphing
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T00:52:40.029Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/graphing 
**类型：** 设置目录

通用绘图设置：收集的数据写入系统存储的频率，以及图表网页的刷新频率。绘制哪些内容、哪些用户可以查看，由 [`interface`](/docs/cli-reference/tool/graphing/interface)、[`queue`](/docs/cli-reference/tool/graphing/queue) 和 [`resource`](/docs/cli-reference/tool/graphing/resource) 中的规则决定；路由器默认没有配置任何规则。详情请参阅 [绘图](/docs/cli-reference/tool/graphing)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="store-every" typ="enum (5min | hour | 24hours) { 5min:1, hour:2, 24hours:3 }">
How often the router writes the collected data of the rules with `store-on-disk=yes` to the system storage. A longer interval writes to the storage less often. A reboot from RouterOS keeps the data collected since the last write.
- `5min` (default) - Every 5 minutes.
- `hour` - Every hour.
- `24hours` - Once a day.
</ArgTableRow>
<ArgTableRow arg="page-refresh" typ="enum (never) { never:0x0 }">How often to refresh HTML pages (in seconds). The web server sends the value as the HTTP `refresh` header of the graph pages, so the browser reloads them. `never` leaves the header out, and the pages do not reload by themselves. Default: 300.</ArgTableRow>
</ArgTable>
