---
sidebar_key: "cli-reference/interface/l2tp-ether/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/l2tp-ether/monitor
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T23:36:00.825Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/l2tp-ether/monitor 
**类型：** 命令

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">Current connection status.</ArgTableRow>
<ArgTableRow arg="circuit-id" typ="string">L2TPv3 circuit identifier.</ArgTableRow>
<ArgTableRow arg="cookie-length" typ="num">L2TPv3 cookie length.</ArgTableRow>
<ArgTableRow arg="header-format" typ="string">L2TPv3 header format.</ArgTableRow>
<ArgTableRow arg="l2-sublayer" typ="bool">Whether L2 sublayer is enabled.</ArgTableRow>
<ArgTableRow arg="remote-sess-id" typ="num">Remote session ID.</ArgTableRow>
<ArgTableRow arg="local-sess-id" typ="num">Local session ID.</ArgTableRow>
<ArgTableRow arg="control-conn-id" typ="num">Control connection ID.</ArgTableRow>
<ArgTableRow arg="peer-address" typ="string">IP address of the connected peer.</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">Encryption encoding used.</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">Connection uptime.</ArgTableRow>
</ArgTable>
