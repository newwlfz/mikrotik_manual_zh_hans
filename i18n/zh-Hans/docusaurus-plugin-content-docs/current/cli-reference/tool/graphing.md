---
sidebar_key: "cli-reference/tool/graphing"
title: "graphing"
source: https://manual.mikrotik.com/docs/cli-reference/tool/graphing
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## tool/graphing 
**类型：** 设置目录

通用绘图设置：收集的数据写入系统存储的频率，以及图表网页的刷新频率。绘制哪些内容、哪些用户可以查看，由 [`interface`](./graphing/interface.md)、[`queue`](./graphing/queue.md) 和 [`resource`](./graphing/resource.md) 中的规则决定；路由器默认没有配置任何规则。详情请参阅 [绘图](./graphing.md)。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="store-every" typ="enum (5min | hour | 24hours) { 5min:1, hour:2, 24hours:3 }">
路由器将 `store-on-disk=yes` 规则所收集的数据写入系统存储的频率。间隔越长，写入存储的频率越低。从 RouterOS 重启后，会保留自上次写入以来收集的数据。
- `5min`（默认）- 每 5 分钟。
- `hour` - 每小时。
- `24hours` - 每天一次。
</ArgTableRow>
<ArgTableRow arg="page-refresh" typ="enum (never) { never:0x0 }">刷新 HTML 页面的频率（以秒为单位）。Web 服务器将该值作为图表页面的 HTTP `refresh` 标头发送，因此浏览器会重新加载这些页面。`never` 表示不发送该标头，页面不会自行重新加载。默认值：300。</ArgTableRow>
</ArgTable>
