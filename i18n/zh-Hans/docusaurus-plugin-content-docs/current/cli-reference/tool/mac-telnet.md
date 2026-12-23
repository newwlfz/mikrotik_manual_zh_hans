---
sidebar_key: "cli-reference/tool/mac-telnet"
sidebar_position: 13
title: "mac-telnet"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-telnet
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## tool/mac-telnet
**类型：** 命令

通过 MAC 地址，向同一 layer-2 网段上的设备打开 MAC Telnet 会话。客户端会提示输入用户名和密码。当设备无响应或拒绝连接时，命令会直接返回提示符，且不显示错误信息。示例请参阅 [MAC server](./mac-server.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="host" typ="enum ()">要连接的设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" unset="1">用于发送连接尝试的接口或接口列表。使用接口列表时，客户端仅从列表中的接口发送。未指定 `interface` 时，客户端从所有接口发送。`interface=none` 会阻止客户端流量，`interface=all` 则允许所有接口。</ArgTableRow>
</ArgTable>
