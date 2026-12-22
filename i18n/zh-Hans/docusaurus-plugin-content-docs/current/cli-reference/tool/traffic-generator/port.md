---
sidebar_key: "cli-reference/tool/traffic-generator/port"
sidebar_position: 4
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/traffic-generator/port
**类型：** 目录
端口将接口绑定到流量生成器，用于发送和接收生成的数据包。请参阅[流量生成器](../../../diagnostics-monitoring-and-troubleshooting.md)指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">端口的描述性名称。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">与该端口关联的接口名称。必填。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="first-header" typ="enum (mac | vlan | ip | udp | raw | ipv6 | tcp) { mac:1, vlan:2, ip:3, udp:4, raw:5, ipv6:6, tcp:7 }">从该接口发出的数据包的建议首个报头。可用于创建数据包模板。</ArgTableRow>
</ArgTable>
