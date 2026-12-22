---
sidebar_key: "cli-reference/system/note"
sidebar_position: 17
title: "note"
source: https://manual.mikrotik.com/docs/cli-reference/system/note
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/note
**类型：** 设置目录

路由器在登录时向管理员显示的文本，例如路由器的用途、联系方式或警告。示例请参阅 [Note](./note.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="show-at-login" typ="bool">登录后显示注释：在 SSH 或 Telnet 等交互式命令行会话中，于横幅之后显示；在 WinBox 中也会显示。通过 SSH 运行但未启用交互式会话的命令不会显示该注释。默认值：yes。</ArgTableRow>
<ArgTableRow arg="show-at-cli-login" typ="bool">同时在 Telnet 登录提示符之前向任何连接者显示该注释，无需身份验证；不受 `show-at-login` 影响。SSH 不会在登录前显示注释，MAC Telnet 则会先要求提供凭据再建立连接。默认值：no。</ArgTableRow>
<ArgTableRow arg="note" typ="string">注释的文本。`\n` 表示换行；`/system/note/edit note` 会使用内置编辑器打开该文本。文件存储根目录中名为 `sys-note.txt` 的文件会在下次启动时替换该注释，随后路由器会删除该文件。默认值：空。</ArgTableRow>
</ArgTable>
