---
sidebar_key: "cli-reference/tool/mac-server"
title: "mac-server"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-server
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T00:52:40.029Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/mac-server
**类型：** 设置目录

MAC Telnet 服务器设置。MAC 服务器允许同一 layer-2 网段上的设备无需配置 IP，直接通过其 MAC 地址访问路由器：MAC Telnet（本菜单）、MAC WinBox（[`/tool/mac-server/mac-winbox`](/docs/cli-reference/tool/mac-server/mac-winbox)）和 MAC ping（[`/tool/mac-server/ping`](/docs/cli-reference/tool/mac-server/ping)）。在 [`/tool/mac-server/sessions`](/docs/cli-reference/tool/mac-server/sessions) 中列出已打开的 MAC Telnet 会话。IP 防火墙无法阻止 MAC 访问；使用 `allowed-interface-list` 限制访问。示例请参阅 [MAC 服务器](/docs/cli-reference/tool/mac-server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="allowed-interface-list" typ="enum">Interface list on which the router accepts MAC Telnet connections. A bridge in the list also allows connections that arrive through its ports; a bridge port alone in the list does not. `none`, or a list without members, turns MAC Telnet off. A change applies to the next connection at once; open sessions stay. The default configuration sets `LAN`. Default: all.</ArgTableRow>
</ArgTable>
