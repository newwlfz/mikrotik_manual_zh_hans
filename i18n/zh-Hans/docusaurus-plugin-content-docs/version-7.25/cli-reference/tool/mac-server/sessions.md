---
title: "sessions"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/mac-server/sessions
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/mac-server/sessions
**类型：** 目录

打开到此路由器的 MAC Telnet 会话。MAC WinBox 连接不在列表中。示例请参阅 [MAC 服务器](../../../management-tools/mac-server.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">会话到达时所经过的接口。</ArgTableRow>
<ArgTableRow arg="src-address" typ="macAddr">客户端的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">会话已打开的时长。</ArgTableRow>
</ArgTable>
