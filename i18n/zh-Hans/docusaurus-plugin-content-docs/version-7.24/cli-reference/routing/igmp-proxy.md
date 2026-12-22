---
title: "igmp-proxy"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/igmp-proxy
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/igmp-proxy 
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="quick-leave" typ="bool">指定收到 IGMP Leave 报文时的操作。若启用 quick-leave，则一旦从下游接口上的第一个客户端收到离开报文，就立即向上游发送 IGMP Leave 报文。仅当代理后面只有一个订阅者时，才使用 `yes`。</ArgTableRow>
<ArgTableRow arg="query-interval" typ="time">通过下游接口发送 IGMP Query 报文的频率。</ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time">等待 IGMP Query 报文响应的时长。</ArgTableRow>
</ArgTable>
