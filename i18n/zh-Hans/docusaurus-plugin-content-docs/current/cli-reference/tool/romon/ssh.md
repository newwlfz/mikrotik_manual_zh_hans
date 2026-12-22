---
sidebar_key: "cli-reference/tool/romon/ssh"
sidebar_position: 4
title: "ssh"
source: https://manual.mikrotik.com/docs/cli-reference/tool/romon/ssh
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/romon/ssh
**系统能力：** security
**类型：** 命令

无需任何 IP 连通性，通过 [RoMON](../../../management-tools.md) 覆盖网络建立到路由器的 SSH 会话。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="macAddr">要连接的路由器的 RoMON ID（MAC 地址）</ArgTableRow>
<ArgTableRow arg="command" typ="string">在远程路由器上运行的命令，而不是交互式会话</ArgTableRow>
<ArgTableRow arg="user" typ="string">用于登录远程路由器的用户账户</ArgTableRow>
<ArgTableRow arg="output-to-file" typ="string">将 `command` 的输出保存到本地路由器上的文件</ArgTableRow>
</ArgTable>
