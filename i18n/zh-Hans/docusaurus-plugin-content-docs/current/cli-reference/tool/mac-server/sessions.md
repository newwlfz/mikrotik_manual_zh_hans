---
sidebar_key: "cli-reference/tool/mac-server/sessions"
sidebar_position: 3
title: "sessions"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-server/sessions
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## tool/mac-server/sessions
**类型：** 目录

打开到此路由器的 MAC Telnet 会话。MAC WinBox 连接不在列表中。示例请参阅 [MAC server](../../../management-tools.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">会话到达时所经过的接口。</ArgTableRow>
<ArgTableRow arg="src-address" typ="macAddr">客户端的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">会话已打开的时长。</ArgTableRow>
</ArgTable>
