---
title: "sessions"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/mac-server/sessions
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T23:13:02.196Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## tool/mac-server/sessions
**类型：** 目录

打开到此路由器的 MAC Telnet 会话。MAC WinBox 连接不在列表中。示例请参阅 [MAC server](/docs/management-tools/mac-server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Interface the session arrived on.</ArgTableRow>
<ArgTableRow arg="src-address" typ="macAddr">MAC address of the client.</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">How long the session has been open.</ArgTableRow>
</ArgTable>
