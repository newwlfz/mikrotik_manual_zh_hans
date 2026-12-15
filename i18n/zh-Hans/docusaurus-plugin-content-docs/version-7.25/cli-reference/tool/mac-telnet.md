---
title: "mac-telnet"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/mac-telnet
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T23:13:02.196Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## tool/mac-telnet
**类型：** 命令

通过 MAC 地址，向同一 layer-2 网段上的设备打开 MAC Telnet 会话。客户端会提示输入用户名和密码。当设备无响应或拒绝连接时，命令会直接返回提示符，且不显示错误信息。示例请参阅 [MAC server](/docs/management-tools/mac-server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="host" typ="enum ()">MAC address of the device to connect to.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" unset="1">Interface to send the connection attempts out of. Without it, the client sends them out of every interface.</ArgTableRow>
</ArgTable>
