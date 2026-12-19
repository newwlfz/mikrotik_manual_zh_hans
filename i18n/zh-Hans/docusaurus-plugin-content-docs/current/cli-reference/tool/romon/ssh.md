---
sidebar_key: "cli-reference/tool/romon/ssh"
sidebar_position: 4
title: "ssh"
source: https://manual.mikrotik.com/docs/cli-reference/tool/romon/ssh
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:22:55.830Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## tool/romon/ssh
**系统能力：** security
**类型：** 命令

无需任何 IP 连通性，通过 [RoMON](/docs/management-tools) 覆盖网络建立到路由器的 SSH 会话。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="macAddr">RoMON ID (MAC address) of the router to connect to</ArgTableRow>
<ArgTableRow arg="command" typ="string">A command to run on the remote router instead of an interactive session</ArgTableRow>
<ArgTableRow arg="user" typ="string">The user account on the remote router to log in with</ArgTableRow>
<ArgTableRow arg="output-to-file" typ="string">Save the output of `command` to a file on the local router</ArgTableRow>
</ArgTable>
