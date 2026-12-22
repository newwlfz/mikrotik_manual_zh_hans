---
sidebar_key: "cli-reference/console/inspect"
sidebar_position: 1
title: "inspect"
source: https://manual.mikrotik.com/docs/cli-reference/console/inspect
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## console/inspect
**类型：** 命令
返回控制台所使用的命令树、内置帮助、Tab 补全候选和语法高亮数据。脚本和工具可用它来发现菜单、命令、参数和值类型，或在运行前检查命令行。有关请求详情和示例，请参阅 [Console 检查](../../developer-guides/scripting/console-inspect.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="request" typ="ubit (self, child, completion, highlight, syntax)">要执行的请求。用逗号组合多个值，例如 `child,completion`。每个返回的行都有一个 `type` 字段，指明产生该行的请求。</ArgTableRow>
<ArgTableRow arg="path" typ="multi { name: string
 }">菜单或命令路径以逗号分隔的名称列表表示，例如 `ip,address,add`。根菜单省略该项。不要使用斜杠或前导斜杠。</ArgTableRow>
<ArgTableRow arg="input" typ="string">要分析的命令行，用于 `completion`、`highlight` 和 `syntax` 请求。使用绝对路径（例如 `/ip/address/print`），或相对于 `path` 的路径。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="enum (self | child | completion | highlight | syntax)">产生该行的请求：`self`、`child`、`completion`、`highlight`、`syntax` 或 `error`。</ArgTableRow>
<ArgTableRow arg="name" typ="string">菜单、命令或参数的名称。对 `self` 和 `child` 行返回。</ArgTableRow>
<ArgTableRow arg="node-type" typ="enum (path | dir | cmd | arg)">节点类型：`path` 表示顶级菜单路径，`dir` 表示菜单目录，`cmd` 表示命令，`arg` 表示参数。</ArgTableRow>
<ArgTableRow arg="completion" typ="string">为补全候选项插入的文本。</ArgTableRow>
<ArgTableRow arg="style" typ="enum (none | syntax-meta | syntax-nonterminal | syntax-value | syntax-obsolete | error | ambiguous | comment | escaped | variable | variable-undefined | variable-global | variable-local | variable-auto | variable-parameter | dir | cmd | arg | arg-scope | arg-dot | obj-disabled | obj-inactive | obj-dynamic | obj-running | obj-wildcard | obj-decode-error | about | prompt-nosafe | prompt-safe | prompt-user | prompt-host | prompt-path | prompt-hotlock | line-more | line-number | hud-key | flag-title | flag-hints | flag | brief-header | detail-arg-name | detail-arg-equals | gradient-0 | gradient-1 | gradient-2 | gradient-3 | gradient-4 | gradient-5 | gradient-6 | gradient-7)">补全候选项或高亮字符的样式类。常见值为 `dir`、`cmd`、`arg`、`none` 和 `syntax-meta`。值 `error`、`obj-inactive` 和 `syntax-obsolete` 用于标记控制台无法使用的输入。</ArgTableRow>
<ArgTableRow arg="offset" typ="num">补全适用位置或高亮字符起始位置在 `input` 中的字符位置（从 0 开始计数）。</ArgTableRow>
<ArgTableRow arg="preference" typ="num">补全候选的排序权重。值越高越优先提供。</ArgTableRow>
<ArgTableRow arg="show" typ="bool">补全候选是否出现在交互式 Tab 列表中。</ArgTableRow>
<ArgTableRow arg="highlight" typ="multi { style: enum (none | syntax-meta | syntax-nonterminal | syntax-value | syntax-obsolete | error | ambiguous | comment | escaped | variable | variable-undefined | variable-global | variable-local | variable-auto | variable-parameter | dir | cmd | arg | arg-scope | arg-dot | obj-disabled | obj-inactive | obj-dynamic | obj-running | obj-wildcard | obj-decode-error | about | prompt-nosafe | prompt-safe | prompt-user | prompt-host | prompt-path | prompt-hotlock | line-more | line-number | hud-key | flag-title | flag-hints | flag | brief-header | detail-arg-name | detail-arg-equals | gradient-0 | gradient-1 | gradient-2 | gradient-3 | gradient-4 | gradient-5 | gradient-6 | gradient-7)
 }">`input` 中每个字符的样式，按顺序排列。由 `highlight` 请求返回。</ArgTableRow>
<ArgTableRow arg="symbol" typ="string">`syntax` 行所描述符号的名称，例如参数名或值类型。</ArgTableRow>
<ArgTableRow arg="symbol-type" typ="enum (collection | explanation | definition) { collection:0, explanation:1, definition:2 }">该符号在 `syntax` 输出中的角色：`collection` 表示包含列表，`explanation` 表示菜单、命令和参数帮助，`definition` 表示值类型。</ArgTableRow>
<ArgTableRow arg="nested" typ="num">`syntax` 行的嵌套层级。集合行为 `0`，其条目从 `1` 开始。</ArgTableRow>
<ArgTableRow arg="nonorm" typ="bool">控制台内部标志。集合行将其设置为 `true`。</ArgTableRow>
<ArgTableRow arg="text" typ="string">描述、帮助文本或值类型描述。</ArgTableRow>
</ArgTable>
