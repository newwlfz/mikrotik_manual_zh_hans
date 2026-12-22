---
sidebar_key: "cli-reference/tool/mac-server/mac-winbox"
sidebar_position: 1
title: "mac-winbox"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-server/mac-winbox
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## tool/mac-server/mac-winbox 
**类型：** 设置目录

MAC WinBox 服务器设置：指定 WinBox 可通过 MAC 地址连接到路由器的接口。MAC Telnet 在 [`/tool/mac-server`](/docs/cli-reference/tool/mac-server/docs/cli-reference/tool/mac-server) 中有单独的设置。示例请参阅 [MAC 服务器](../../../management-tools.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="allowed-interface-list" typ="enum">Interface list on which the router accepts MAC WinBox connections, set the same way as for MAC Telnet in [`/tool/mac-server`](/docs/cli-reference/tool/mac-server/docs/cli-reference/tool/mac-server): put the bridge in the list, not its ports. `none` turns MAC WinBox off. The default configuration sets `LAN`. Default: all.</ArgTableRow>
</ArgTable>
