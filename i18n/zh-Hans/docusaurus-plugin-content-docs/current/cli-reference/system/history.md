---
sidebar_key: "cli-reference/system/history"
sidebar_position: 11
title: "history"
source: https://manual.mikrotik.com/docs/cli-reference/system/history
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T20:21:19.170Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/history 
**类型：** 目录

配置更改列表，可从任意会话（CLI、GUI 或 API）进行。`/undo` 和 `/redo` 会撤销或重新应用上一次更改；每再执行一次 `/undo` 会撤销其之前的那次更改。该列表保留最近 100 次更改，并在路由器重启时清空。安全模式开启时所做的更改会以 `F` 标志保留，如果安全模式会话在没有解除安全模式的情况下结束，这些更改将被撤销。请参阅[配置管理](/docs/getting-started/configuration-management#undo-and-redo-changes)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="U" typ="undoable">The change can be undone with `/undo`.</ArgTableRow>
<ArgTableRow arg="R" typ="redoable">The change was undone and can be applied again with `/redo`.</ArgTableRow>
<ArgTableRow arg="F" typ="floating-undo">The change was made in safe mode. It is undone if the safe mode session ends without releasing safe mode.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="redo" typ="cfg">Command that applies the change again.</ArgTableRow>
<ArgTableRow arg="undo" typ="cfg">Command that takes the change back.</ArgTableRow>
<ArgTableRow arg="action" typ="string">Description of the change, for example `filter rule added`.</ArgTableRow>
<ArgTableRow arg="by" typ="string">User who made the change.</ArgTableRow>
<ArgTableRow arg="policy" typ="multi { array-id, policy: enum
 }">Policies the change needed.</ArgTableRow>
<ArgTableRow arg="time" typ="date">Time of the change.</ArgTableRow>
<ArgTableRow arg="trace" typ="string">Session that made the change, for example `ssh-cmd:admin@192.0.2.10/redo`.</ArgTableRow>
</ArgTable>
