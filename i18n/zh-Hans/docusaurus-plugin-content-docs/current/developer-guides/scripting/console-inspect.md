---
sidebar_key: "developer-guides/scripting/console-inspect"
sidebar_position: 1
title: "Console inspect"
description: 'Use /console/inspect to discover RouterOS menus, commands and arguments, read command help, get tab-completion candidates and syntax highlighting, and check command lines from the console, scripts and the REST API.'
tags:
  - 'console'
  - 'scripting'
  - 'cli'
  - 'api'
source: https://manual.mikrotik.com/docs/developer-guides/scripting/console-inspect
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

`/console/inspect` 命令返回控制台用于命令补全、语法高亮和内置帮助的数据。脚本和外部工具使用该命令来发现菜单、命令、参数和值类型，或在运行前检查命令行。同样的数据也可通过 REST API 在 `/rest/console/inspect` 获取。

## 请求 {#requests}

`request` 参数是一组标志。用逗号组合多个值，例如 `request=child,completion`。返回的每一行都有一个 `type` 字段，用于指明产生该行的请求。

| 请求 | 返回内容 |
| :-- | :-- |
| `self` | 所寻址的节点及其子节点。 |
| `child` | 与 `self` 相同的行。用于遍历命令树。 |
| `completion` | `input` 的 Tab 补全候选项。 |
| `syntax` | 路径的内置帮助，或适用于 `input` 末尾的语法。 |
| `highlight` | `input` 每个字符对应的一个样式。 |

## 路径和输入 {#paths-and-input}

- `path` 通过逗号分隔的名称列表选择菜单或命令，例如 `ip,address,add`。在根菜单中可省略该参数。
- 不要在 `path` 中使用斜杠或前导斜杠。名称区分大小写。
- `input` 是要分析的命令行。它可以是绝对路径（如 `/ip/address/print`），也可以是相对于 `path` 的路径。
- 带 `path` 的 `self`、`child` 和 `syntax` 读取 `path`。带 `input` 的 `completion`、`highlight` 和 `syntax` 读取 `input`。
- 在 REST 请求体中，将 `path` 作为字符串传入，例如 `"path":"ip,address,add"`。不接受 JSON 数组。

## 发现菜单和参数 {#discover-menus-and-arguments}

使用 `child` 列出某个路径下的条目。省略 `path` 时，将列出根菜单。

```ros
/console/inspect request=child path=console,inspect
```

```text
Columns: TYPE, NAME, NODE-TYPE
TYPE   NAME            NODE-TYPE
self   inspect         cmd
child  as-value        arg
child  input           arg
child  path            arg
child  proplist        arg
child  request         arg
child  without-paging  arg
```

第一行是所访问的节点，其 `type` 为 `self`。其余行是其子节点，`type` 为 `child`。`node-type` 字段说明每一行是什么：

- `path` — 顶层菜单路径，例如 `ip` 或 `system`。
- `dir` — 菜单目录，例如 `ip,address` 或 `console,settings`。
- `cmd` — 命令，例如 `add` 或 `print`。
- `arg` — 命令参数，例如 `address` 或 `interface`。

要遍历整个命令树，可从根节点开始使用 `request=child`，然后将每个 `dir` 或 `path` 行的名称作为下一个 `path` 值。

## 阅读内置帮助 {#read-built-in-help}

`syntax` 返回内置帮助的文本。与 `path` 一起使用时，它描述该路径下的条目。结果是扁平表：第一行仅为收集容器，之后每一行是一个条目及其帮助文本。读取 `Symbol` 和 `Text` 列；其他列描述帮助树的结构。

```ros
/console/inspect request=syntax path=ip,address,add
```

| Type | Symbol | Symbol type | Nested | Nonorm | Text |
| :-- | :-- | :-- | :-- | :-- | :-- |
| syntax |  | collection | 0 | true |  |
| syntax | `address` | explanation | 1 | false | 本地 IP 地址 |
| syntax | `broadcast` | explanation | 1 | false | 广播地址 |
| syntax | `comment` | explanation | 1 | false | 条目的简短描述 |
| syntax | `copy-from` | explanation | 1 | false | 条目编号 |
| syntax | `disabled` | explanation | 1 | false | 定义条目是被忽略还是被使用 |
| syntax | `interface` | explanation | 1 | false | 接口名称 |
| syntax | `netmask` | explanation | 1 | false | 网络掩码 |
| syntax | `network` | explanation | 1 | false | 网络前缀 |

对于每个参数行，`symbol-type` 字段均为 `explanation`。第一行的 `symbol-type` 为 `collection`，`symbol` 为空，`nested` 为 `0`；它只是该列表的容器。`nested` 字段是帮助树中的深度，`nonorm` 是控制台内部标志，可忽略。

与 `input` 一起使用时，`syntax` 描述命令末尾适用的语法。当行以参数后跟 `=` 结束时，结果是该参数的类型树。

```ros
/console/inspect request=syntax input="/ip/address/add address="
```

| Type | Symbol | Symbol type | Nested | Nonorm | Text |
| :-- | :-- | :-- | :-- | :-- | :-- |
| syntax | `Address` | definition | 0 | false | Address[/Netmask] |
| syntax | `Address` | definition | 1 | false | A.B.C.D（IP 地址） |
| syntax | `Netmask` | definition | 1 | false | IpNetmask \| Num |
| syntax | `IpNetmask` | definition | 2 | false | A.B.C.D |
| syntax | `Num` | definition | 2 | false | 0..32（整数） |

上表是类型树，而非命令条目列表。它表明 `address` 需要 `Address[/Netmask]`。`Address` 是 IP 地址，而 `Netmask` 可以是 `IpNetmask`（`A.B.C.D`）或 `0` 到 `32` 的 `Num`。`nested` 列表示树中的深度：`0` 表示参数类型，`1` 表示其备选项，`2` 表示备选项的组成部分。

## 获取补全候选 {#get-completion-candidates}

`completion` 返回 `input` 中文本对应的候选。补全假定光标位于字符串末尾。在末尾添加一个空格可获取命令的参数。

```ros
/console/inspect request=completion input="/ip/addr"
```

| 类型 | 补全 | 样式 | 偏移量 | 优先级 | 显示 | 文本 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| completion | `address` | dir | 4 | 96 | true | 地址管理 |
| completion | `/` | dir | 8 | 95 | true | 命令层级顶部 |
| completion | ` ` | none | 8 | -1 | false | 空白 |
| completion | `{` | syntax-meta | 8 | 40 | false | 命令块开始 |
| completion | `;` | syntax-meta | 8 | 40 | false | 命令结束 |

这些字段的含义如下：

- `completion` — 要插入的文本。
- `offset` — 候选适用的 `input` 中从零开始的字符位置。
- `preference` — 排序权重。值越高，提供顺序越靠前。
- `show` — 候选是否显示在交互式 Tab 列表中。
- `style` — 候选的样式类。
- `text` — 候选的描述。

使用 `path` 为不以绝对路径开头的输入设置菜单。例如，`path=ip,address input="pr"` 返回 `print` 命令。

## 使用高亮检查语法 {#check-syntax-with-highlighting}

`highlight` 返回一行。`highlight` 字段按相同顺序为 `input` 的每个字符保存一个样式。

```bash
curl -k -u monitoring -X POST \
    https://192.168.88.1/rest/console/inspect \
    -H "Content-Type: application/json" \
    --data '{"request":"highlight","input":"/badcmd"}'
```

```json
[{"highlight":"dir,obj-inactive,obj-inactive,obj-inactive,obj-inactive,obj-inactive,obj-inactive","type":"highlight"}]
```

第一个字符 `/` 是有效的目录分隔符，具有 `dir` 样式。输入的其余部分是未知命令，具有 `obj-inactive` 样式。常见样式值为 `dir`、`cmd`、`arg`、`none` 和 `syntax-meta`。`error`、`obj-inactive` 和 `syntax-obsolete` 这些值标记控制台无法使用的输入。

要在命令行中找出第一个无效字符，请在脚本中检查样式：

```ros
:local line "/badcmd"
:local result [/console/inspect request=highlight input=$line as-value]
:local styles ($result->"highlight")
:foreach index,style in=$styles do={
    :if (($style="error") or ($style="obj-inactive") or ($style="syntax-obsolete")) do={
        :put "Invalid input at character $index ($style)"
    }
}
```

## 响应字段 {#response-fields}

每个请求仅填写其所需的字段。每个值都是字符串。

| 字段 | 请求 | 说明 |
| :-- | :-- | :-- |
| `type` | 所有 | 生成该行的请求：`self`、`child`、`completion`、`highlight` 或 `syntax`。 |
| `name` | `self`、`child` | 菜单、命令或参数的名称。 |
| `node-type` | `self`、`child` | 节点类型：`path`、`dir`、`cmd` 或 `arg`。 |
| `completion` | `completion` | 要插入的文本。 |
| `style` | `completion`、`highlight` | 候选项或字符的样式类。 |
| `offset` | `completion` | `input` 中从零开始的字符位置。 |
| `preference` | `completion` | 候选项的排序权重。 |
| `show` | `completion` | 候选项是否显示在 Tab 列表中。 |
| `text` | `completion`、`syntax` | 描述、帮助文本或值类型说明。 |
| `symbol` | `syntax` | 所描述符号的名称。 |
| `symbol-type` | `syntax` | `collection`、`explanation` 或 `definition`。 |
| `nested` | `syntax` | 嵌套层级。集合行为 `0`，其条目从 `1` 开始。 |
| `nonorm` | `syntax` | 控制台内部标志。集合行将其设置为 `true`。 |
| `highlight` | `highlight` | `input` 中每个字符按顺序的样式。 |

## 通过 REST API 使用 {#use-over-the-rest-api}

向 `/rest/console/inspect` 发送 POST 请求，并在 JSON 请求体中包含相同的参数：

```bash
curl -k -u monitoring -X POST \
    https://192.168.88.1/rest/console/inspect \
    -H "Content-Type: application/json" \
    --data '{"request":"completion","input":"/ip/addr"}'
```

```json
[{"completion":"address","offset":"4","preference":"96","show":"true","style":"dir","text":"Address management","type":"completion"},{"completion":"/","offset":"8","preference":"95","show":"true","style":"dir","text":"top of command hierarchy","type":"completion"},{"completion":" ","offset":"8","preference":"-1","show":"false","style":"none","text":"whitespace","type":"completion"},{"completion":"{","offset":"8","preference":"40","show":"false","style":"syntax-meta","text":"start of command block","type":"completion"},{"completion":";","offset":"8","preference":"40","show":"false","style":"syntax-meta","text":"end of command","type":"completion"}]
```

使用 `.proplist` 限制返回的字段：

```bash
curl -k -u monitoring -X POST \
    https://192.168.88.1/rest/console/inspect \
    -H "Content-Type: application/json" \
    --data '{"request":"child","path":"ip,address,add",".proplist":"name,node-type"}'
```

该命令需要对所检查的菜单和命令具有读取权限。它不会更改配置。

## 另请参阅 {#see-also}

- [CLI reference: console/inspect](/docs/cli-reference/console/inspect)
- [Console](/docs/management-tools/console)
- [REST API](/docs/developer-guides/rest-api)
