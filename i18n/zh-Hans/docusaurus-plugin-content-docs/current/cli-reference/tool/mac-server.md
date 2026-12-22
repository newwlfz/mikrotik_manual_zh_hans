---
sidebar_key: "cli-reference/tool/mac-server"
title: "mac-server"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## tool/mac-server
**类型：** 设置目录

MAC Telnet 服务器设置。MAC 服务器允许同一 layer-2 网段上的设备无需配置 IP，直接通过其 MAC 地址访问路由器：MAC Telnet（本菜单）、MAC WinBox（[`/tool/mac-server/mac-winbox`](./mac-server/mac-winbox.md)）和 MAC ping（[`/tool/mac-server/ping`](./mac-server/ping.md)）。在 [`/tool/mac-server/sessions`](./mac-server/sessions.md) 中列出已打开的 MAC Telnet 会话。IP 防火墙无法阻止 MAC 访问；使用 `allowed-interface-list` 限制访问。示例请参阅 [MAC 服务器](./mac-server.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="allowed-interface-list" typ="enum">Interface list on which the router accepts MAC Telnet connections. A bridge in the list also allows connections that arrive through its ports; a bridge port alone in the list does not. `none`, or a list without members, turns MAC Telnet off. A change applies to the next connection at once; open sessions stay. The default configuration sets `LAN`. Default: all.</ArgTableRow>
</ArgTable>
