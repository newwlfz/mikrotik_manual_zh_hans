---
sidebar_key: "cli-reference/ip/firewall/service-port"
sidebar_position: 9
title: "service-port"
source: https://manual.mikrotik.com/docs/cli-reference/ip/firewall/service-port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/firewall/service-port 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ports" typ="multi { port: num [0 .. 65535]
 }">服务使用的端口号。</ArgTableRow>
<ArgTableRow arg="sip-direct-media" typ="bool">是否启用 SIP 直连媒体。</ArgTableRow>
<ArgTableRow arg="sip-timeout" typ="time">SIP 超时值。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">服务名称。</ArgTableRow>
</ArgTable>
