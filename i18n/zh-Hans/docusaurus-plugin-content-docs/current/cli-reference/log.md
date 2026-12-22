---
sidebar_key: "cli-reference/log"
sidebar_position: 20
title: "log"
source: https://manual.mikrotik.com/docs/cli-reference/log
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## log
**类型：** 目录

路由器在内存中保留的日志条目包括：默认的 `memory` 缓冲区、其他内存操作的缓冲区和磁盘操作中的最新条目。`/log/print` 列出每个缓冲区的条目；`where buffer=<action name>` 将输出限制为其中一个缓冲区，`follow` 持续打印新条目，`follow-only` 仅打印新条目，`with-extra-info` 追加额外字段，`file=<name>` 将输出保存到 `<name>.txt`。`/log/info`、`/log/warning`、`/log/error` 和 `/log/debug` 命令添加一条主题为 `script` 和对应级别的消息，与脚本中的 `:log` 相同。保留哪些消息由 [`/system/logging`](./system/logging.md) 中的规则决定。参阅 [日志](/docs/cli-reference/docs/diagnostics-monitoring-and-troubleshooting/log)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="buffer" typ="enum">条目所属的缓冲区：默认缓冲区为 `memory`，也可以是其他内存动作或磁盘动作的名称。磁盘动作的最新条目会显示在此处，重启后则显示其活动文件的条目。不带过滤条件的 `/log/print` 会列出所有缓冲区，因此传递给多个动作的消息会按动作各显示一次。</ArgTableRow>
<ArgTableRow arg="time" typ="date">添加该条目的日期和时间。</ArgTableRow>
<ArgTableRow arg="topics" typ="multi { array-id, topic: enum
 }">条目的主题，例如 `system,info,account`。[`/system/logging`](./system/logging.md) 中的规则按这些主题选择消息。</ArgTableRow>
<ArgTableRow arg="message" typ="string">条目的文本；若规则设置了 `prefix`，则文本前会显示该前缀。</ArgTableRow>
<ArgTableRow arg="extra-info" typ="string">某些消息会携带额外 `key=value` 字段，例如一次登录：`app=ssh duser=admin outcome=success src=192.0.2.1`。`print with-extra-info` 会将这些字段追加到消息中，而 `cef` 远程日志格式会将它们发送在 `msg=` 之后。</ArgTableRow>
</ArgTable>
