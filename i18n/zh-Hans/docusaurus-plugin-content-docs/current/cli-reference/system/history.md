---
sidebar_key: "cli-reference/system/history"
sidebar_position: 11
title: "history"
source: https://manual.mikrotik.com/docs/cli-reference/system/history
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/history 
**类型：** 目录

配置更改列表，可从任意会话（CLI、GUI 或 API）进行。`/undo` 和 `/redo` 会撤销或重新应用上一次更改；每再执行一次 `/undo` 会撤销其之前的那次更改。该列表保留最近 100 次更改，并在路由器重启时清空。安全模式开启时所做的更改会以 `F` 标志保留，如果安全模式会话在没有解除安全模式的情况下结束，这些更改将被撤销。请参阅[配置管理](../../getting-started/configuration-management.md#undo-and-redo-changes)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="U" typ="undoable">可使用 `/undo` 撤销该更改。</ArgTableRow>
<ArgTableRow arg="R" typ="redoable">该更改已撤销，可使用 `/redo` 再次应用。</ArgTableRow>
<ArgTableRow arg="F" typ="floating-undo">该更改是在安全模式下进行的。如果安全模式会话在未释放安全模式的情况下结束，则该更改会被撤销。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="redo" typ="cfg">再次应用该更改的命令。</ArgTableRow>
<ArgTableRow arg="undo" typ="cfg">用于撤销该更改的命令。</ArgTableRow>
<ArgTableRow arg="action" typ="string">更改的描述，例如 `filter rule added`。</ArgTableRow>
<ArgTableRow arg="by" typ="string">执行该更改的用户。</ArgTableRow>
<ArgTableRow arg="policy" typ="multi { array-id, policy: enum
 }">该更改所需的策略。</ArgTableRow>
<ArgTableRow arg="time" typ="date">更改时间。</ArgTableRow>
<ArgTableRow arg="trace" typ="string">执行更改的会话，例如 `ssh-cmd:admin@192.0.2.10/redo`。</ArgTableRow>
</ArgTable>
