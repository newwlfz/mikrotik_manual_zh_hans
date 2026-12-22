---
sidebar_key: "cli-reference/ip/traffic-flow/target"
sidebar_position: 3
title: "target"
source: https://manual.mikrotik.com/docs/cli-reference/ip/traffic-flow/target
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/traffic-flow/target
**类型：** Directory
导出目标：通过 UDP 接收 traffic-flow 数据的收集器主机（例如 NetFlow 分析器主机）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="alt { ip: ipAddr
, ipv6: ip6Addr
 }">导出数据包的源地址。`0.0.0.0` 表示自动检测：路由器使用出站接口的源地址</ArgTableRow>
<ArgTableRow arg="dst-address" typ="alt { ip: ipAddr
, ipv6: ip6Addr
 }" mandatory="1">接收流数据的主机的 IP 地址</ArgTableRow>
<ArgTableRow arg="port" typ="num">发送流数据的目标 UDP 端口。默认：2055</ArgTableRow>
<ArgTableRow arg="version" typ="enum (1 | 5 | 9 | ipfix) { 1:1, 5:5, 9:9, ipfix:10 }">导出数据包的 NetFlow 格式：`1`、`5`、`9` 或 `ipfix`</ArgTableRow>
<ArgTableRow arg="v9-template-refresh" typ="num">重新发送 FlowSet 模板前需导出的数据包数量（仅版本 9 和 IPFIX）。默认值：20</ArgTableRow>
<ArgTableRow arg="v9-template-timeout" typ="time">如果届时尚未发送 FlowSet 模板，则在该间隔后发送（仅版本 9 和 IPFIX）</ArgTableRow>
</ArgTable>
