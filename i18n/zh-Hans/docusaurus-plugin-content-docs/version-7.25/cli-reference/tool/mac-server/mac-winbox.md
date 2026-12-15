---
title: "mac-winbox"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/mac-server/mac-winbox
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T23:13:02.196Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## tool/mac-server/mac-winbox 
**类型：** 设置目录

MAC WinBox 服务器设置：指定 WinBox 可通过 MAC 地址连接到路由器的接口。MAC Telnet 在 [`/tool/mac-server`](/docs/cli-reference/tool) 中有单独的设置。示例请参阅 [MAC 服务器](/docs/management-tools/mac-server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="allowed-interface-list" typ="enum">Interface list on which the router accepts MAC WinBox connections, set the same way as for MAC Telnet in [`/tool/mac-server`](/docs/cli-reference/tool): put the bridge in the list, not its ports. `none` turns MAC WinBox off. The default configuration sets `LAN`. Default: all.</ArgTableRow>
</ArgTable>
