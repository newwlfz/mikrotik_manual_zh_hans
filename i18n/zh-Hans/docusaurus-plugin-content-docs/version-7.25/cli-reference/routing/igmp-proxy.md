---
title: "igmp-proxy"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/igmp-proxy
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/igmp-proxy 
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="robustness" typ="num">IGMP Proxy 的 robustness 值，用作查询的重传次数和丢失数据包的容忍度。未单独设置 robustness 的接口将继承该值。</ArgTableRow>
<ArgTableRow arg="query-interval" typ="time">通过下游接口发送 IGMP Query 报文的频率。</ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time">等待 IGMP Query 报文响应的时间长度。</ArgTableRow>
<ArgTableRow arg="last-member-query-interval" typ="time">发送到特定组的查询超时时间，用于在收到 Leave 报文后验证是否已无组成员存在。</ArgTableRow>
</ArgTable>
