---
sidebar_key: "cli-reference/tool/mac-server/sessions"
sidebar_position: 3
title: "sessions"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-server/sessions
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T00:52:40.029Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/mac-server/sessions
**类型：** 目录

打开到此路由器的 MAC Telnet 会话。MAC WinBox 连接不在列表中。示例请参阅 [MAC server](/docs/management-tools)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Interface the session arrived on.</ArgTableRow>
<ArgTableRow arg="src-address" typ="macAddr">MAC address of the client.</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">How long the session has been open.</ArgTableRow>
</ArgTable>
