---
sidebar_key: "cli-reference/tool/mac-telnet"
sidebar_position: 13
title: "mac-telnet"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-telnet
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## tool/mac-telnet
**类型：** 命令

通过 MAC 地址，向同一 layer-2 网段上的设备打开 MAC Telnet 会话。客户端会提示输入用户名和密码。当设备无响应或拒绝连接时，命令会直接返回提示符，且不显示错误信息。示例请参阅 [MAC server](./mac-server.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="host" typ="enum ()">要连接的设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" unset="1">用于发送连接尝试的接口。未指定时，客户端会从所有接口发送连接尝试。</ArgTableRow>
</ArgTable>
