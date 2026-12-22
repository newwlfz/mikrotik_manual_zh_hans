---
sidebar_key: "cli-reference/tool/mac-server/sessions"
sidebar_position: 3
title: "sessions"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-server/sessions
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## tool/mac-server/sessions
**类型：** 目录

打开到此路由器的 MAC Telnet 会话。MAC WinBox 连接不在列表中。示例请参阅 [MAC server](../../../management-tools.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Interface the session arrived on.</ArgTableRow>
<ArgTableRow arg="src-address" typ="macAddr">MAC address of the client.</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">How long the session has been open.</ArgTableRow>
</ArgTable>
