---
sidebar_key: "developer-guides/api"
title: "API"
description: "API 页面介绍 RouterOS 的应用程序编程接口（Application Programming Interface），用于与路由器进行安全通信，并详细说明语法规则、语句结构、编码方式以及支持的命令（如用于配置管理的 login 和 cancel）。"
tags:
  - 'api'
  - 'management'
source: https://manual.mikrotik.com/docs/developer-guides/api
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T04:00:30.262Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "llm"
---

**应用程序编程接口（API）** 允许用户创建自定义软件解决方案，以便与 RouterOS 通信，进行信息收集、调整配置和管理路由器。API 的语法与 **命令行接口（CLI）** 高度一致。你可以使用它创建经过转换或自定义的配置工具，从而更轻松地运行和管理 RouterOS 路由器。

尝试建立连接前，必须先启用 API 服务——使用 `/ip/service set api disabled=no` 启用。默认情况下，API 使用 TCP 端口 **8728** 和 **8729**（安全）。

**API-SSL** 服务可在两种模式下运行：配置证书或不配置证书。若未为该服务配置证书，则该服务仅提供匿名 Diffie-Hellman 加密套件，当前 TLS 客户端不接受此类套件，因此连接会因握手错误而失败。若为该服务配置了证书，客户端即可建立常规 TLS 会话。有关服务设置，请参阅 [`ip/service` CLI 参考](/docs/cli-reference/ip/service)。

## Protocol

你通过发送句子并接收一个或多个返回句子来与路由器通信。句子是以零长度单词结尾的单词序列。单词是句子的一部分，采用特定方式编码：先编码长度，后跟数据。当路由器收到完整句子（命令单词、一个或多个属性单词以及零长度单词）时，会解析并执行该句子，然后生成并返回应答。

### API 语句 {#api-sentences}

语句是与 API 通信的主要对象。

- 空语句会被忽略。
- 收到长度为 0 的单词后，才会处理语句。
- 客户端在登录前可发送的语句数量和大小有限制。
- 不要依赖属性单词的顺序，因为 `.proplist` 属性可能会改变顺序和数量。

句子结构如下：

- 第一个词必须包含一个 *命令词*。
- 句子必须包含一个 *零长度词* 才能终止。
- 句子可以包含零个或多个 *属性词*。属性词的顺序无关紧要。
- 句子可以包含零个或多个 *查询词*。查询词的顺序很重要。

:::danger
如果未提供零长度词，路由器将不会开始解析已发送的词，并会将之后的所有输入视为同一句子的一部分。
:::

### API 词语 {#api-words}

- 单词按句子分组。长度为零的单词表示句子结束。
- 每个单词的编码由长度及其后对应数量的字节组成。
- 编码支持最大为 **0xFFFFFFFF** 的长度；五字节形式（`0xF0` + 四个字节）用于编码最大长度。
- **len** 表示的长度值对应的字节按最高有效字节在前的顺序（网络字节序）发送。
- 如果单词的首字节 **>= 0xF8**，则该字节为保留控制字节。收到未知控制字节后，API 客户端无法继续，因为它不知道如何解释后续字节。
- 目前未使用控制字节。

字的长度编码如下：

| 长度值 | 字节数 | 编码 |
| :-- | :-- | :-- |
| <code>0 &lt;= len &lt;= 0x7F</code> | 1 | len，最低字节 |
| <code>0x80 &lt;= len &lt;= 0x3FFF</code> | 2 | len |
| <code>0x4000 &lt;= len &lt;= 0x1FFFFF</code> | 3 | len |
| <code>0x200000 &lt;= len &lt;= 0xFFFFFFF</code> | 4 | len |
| <code>len &gt;= 0x10000000</code> | 5 | 0xF0 和 len（按四个字节表示） |

通常，*字* 可按如下方式描述：`<encoded-word-length><word-content>`。
字的内容可分为五个部分：*[命令字](/docs/developer-guides/api#command-word)*、*[属性字](/docs/developer-guides/api#attribute-word)*、*[API 属性字](/docs/developer-guides/api#api-attribute-word)*、*[查询字](/docs/developer-guides/api#query-word)*和*[回复字](/docs/developer-guides/api#reply-word)*

#### 命令字 {#command-word}

句子中的第一个词必须是命令，后跟属性词以及零长度词或终止词。命令词的名称必须以斜杠（`/`）开头。命令的名称严格遵循 CLI。不支持路径对象之间的空格；必须用斜杠（`/`）替换。

某些命令特定于 API：

- `login` - 用于登录过程以提供登录凭据。
- `cancel` - 用于取消当前正在运行的命令。

命令字结构按以下严格顺序：

- 编码长度
- 内容前缀 */*
- 转换后的 CLI 命令

以下是命令字内容的几个示例：

```ros
/login

```

```ros
/user/active/listen

```

```ros
/interface/vlan/remove

```

```ros
/system/reboot

```

#### 属性字 {#attribute-word}

每个 *命令字* 都有其 *属性字* 列表，具体取决于内容。

*属性字* 结构按以下顺序由五部分组成：

- 编码长度
- 内容以等号（`=`）字符为前缀
- 属性名
- 等号（`=`）字符，用作名称与值的分隔符
- 属性值（如果有）。

一些属性示例（不包括编码长度前缀）：

```ros
=address=10.0.0.1

```

```ros
=disable-running-check=yes

```

值可以包含*等号*（`=`）符号：

```ros
=name=iu=c3Eeg

```

值可以为空：

```ros
=comment=
```

请注意，属性词与 **API** 参数顺序并不重要，不应依赖该顺序。

#### API 属性词 {#api-attribute-word}

API 属性字的结构严格遵循以下顺序：

- 编码长度
- 内容以点（`.`）字符为前缀
- 属性名
- 等号（`=`）字符作为名称与值的分隔符
- 属性值

目前，唯一这样的 API 属性是 [`tag`](/docs/developer-guides/api#tags)。

#### 查询字 {#query-word}

句子可以带有额外的查询参数来限制其范围。详情请参阅[查询章节](/docs/developer-guides/api#queries)。

- 查询词以 `?` 开头。
- 目前，只有 `print` 命令处理查询词。

使用查询词属性的语句示例：

```ros
/interface/print
?type=ether
?type=vlan
?#|!

```

:::info
查询词的顺序很重要
:::

#### 回复字 {#reply-word}

仅由路由器在响应客户端发来的完整语句时发送。

- 回复的第一个字以 `!` 开头。
- 每发送一条语句至少生成一个回复（前提是连接未被终止）。
- 每条语句的最后一个回复是第一个字为 `!done` 的回复。
- 错误和异常情况以 `!trap` 开头。
- 数据回复以 `!re` 开头。
- 没有可回复数据的命令，其回复以 `!empty` 开头。
- 如果需要关闭 **API** 连接，RouterOS 会发送一个带有原因描述的 `!fatal`，然后关闭连接。

## 初始登录 {#initial-login}

`login` 命令支持两种认证方式：明文方式，以及旧版 RouterOS 使用的旧式质询-响应方式。

明文密码：

```ros
/login
=name=admin
=password=
```

认证成功时，路由器回复 `!done`。密码以明文发送。成功登录后，客户端即可开始下发命令。

如果凭据错误或该账户无法使用 API，路由器将回复错误：

```ros
!trap
=message=invalid user name or password (6)

!done
```

旧式质询-响应，供旧版 RouterOS 使用：

当路由器以 `=ret=<challenge>` 而不是普通的 `!done` 应答登录时，表示它期望使用旧版方法。不带密码的登录语句会收到一个质询，例如：

```ros
/login

!done
=ret=93b438ec9b80057c06dd9fe67d56aa9a
```

客户端在第二条消息中回复用户名和质询响应：两个字符 `00`，后跟 `0x00` 字节、密码和所收到质询的 MD5 摘要的小写十六进制值。

```ros
/login
=name=admin
=response=00e134102a9d330dd7b1849fedfea3cb57

!done
```

当前 RouterOS 仍会对不带密码的登录语句返回质询，但会以 `invalid user name or password` 拒绝旧版响应。请使用明文方法。

关闭 TCP 连接即结束 API 会话。

## Tags

**API** 允许同时运行多条命令，而无需等待上一条命令完成。为了区分各条回复，请在命令语句中添加 API 属性词 `.tag=<value>`；随后该语句的每条回复都会携带相同的 `.tag=<value>` 词。

如果省略 `.tag` 词或将其值留空，则该命令的回复不携带任何标签。

注意标签与名为 `tag` 的参数之间的区别：标签是 API 属性词（`.tag=`），而诸如 `/cancel` 的 `=tag=` 之类的命令参数则是常规属性词（`=name=value`）。

## 命令说明 {#command-description}

- `/cancel`
  - 可选参数：`=tag=<tag of command to cancel>`；省略该参数时，将取消所有正在运行的命令。
  - 不会取消自身。
  - 所有被取消的命令都会被中断，并通常会生成 `!trap` 和 `!done` 响应。
  - 注意，`/cancel` 是单独的命令，可拥有自己唯一的 `.tag` 参数，该参数与命令的 `=tag` 参数无关。

- `listen`
  - 凡是 CLI `print` 命令可用的位置，`listen` 命令均可用，但并非在任何位置都能正常工作。
  - 当特定项目列表中的内容发生变化时，会生成 `!re` 语句。
  - 当项目被删除或消失时，`!re` 语句会包含布尔值 `=.dead=true`。
  - 该命令不会自行终止；请使用 `/cancel` 命令将其停止。

- `getall`
  - 只要 CLI 的 `print` 命令可用，`getall` 命令就可用（`getall` 是 `print` 的别名）。
  - 回复中包含 `=.id=<item internal number>` 属性。

- `print`
  - API `print` 命令与 CLI 对应命令在以下方面有所不同：
    - 不支持 `where` 参数；可使用[查询词](/docs/developer-guides/api#queries)筛选条目。
    - `.proplist` 参数是用逗号分隔的属性名称列表，用于指定返回条目中包含的属性。
      - 返回的条目可能包含其他属性。
      - 返回属性的顺序并不重要，且不可依赖。
      - 如果列表包含重复项，则这些重复项的处理方式未定义。
      - 如果某个属性出现在 `.proplist` 中，但某个条目中不存在该属性，则该条目没有该属性值（对于该条目，`?name` 的求值结果为 false）。
      - 如果未指定 `.proplist`，则包含 `print` 命令所请求的所有属性，即使这些属性的访问时间较长（例如文件内容和性能计数器）。因此，建议使用 `.proplist`。如果设置了 `=detail=` 参数，省略 `.proplist` 可能会造成严重的性能损耗。

### JSON 回复 {#json-replies}

回复通常将每个值作为字符串传输，而包含多个值的属性会以单个逗号分隔字符串的形式到达。控制台在写入回复之前会连接这些值，因此该字符串不保留它们之间的边界。两个对象的数组 `[{end:100},{end:40,start:77}]` 会以 `array=end=100;end=40;start=77` 的形式到达，而该字符串中没有任何信息表明一个对象在哪里结束、下一个对象在哪里开始。无法从中恢复该数组。

设置 `.json` 的请求会以 JSON 类型而不是字符串形式接收值，包含多个值的属性会以数组形式到达。

#### 单个属性中的多个值 {#many-values-in-one-property}

用户组的 `policy` 属性包含多个值。不带 `.json` 时，它会以一个逗号分隔的字符串返回。请求包含三个词，回复如下：

```text
/user/group/print
=.proplist=name,policy
?name=read
```

```text
!re
=name=read
=policy=local,telnet,ssh,reboot,read,test,winbox,password,web,sniff,sensitive,api,romon,rest-api,!ftp,!write,!policy
!done
```

要更改回复，请在同一请求中添加第四个词 `=.json=`：

```text
/user/group/print
=.proplist=name,policy
?name=read
=.json=
```

```text
!re
=.json=[{"name":"read","policy":["local","telnet","ssh","reboot","read","test","winbox","password","web","sniff","sensitive","api","romon","rest-api","!ftp","!write","!policy"]}]
!done
```

该属性现在是一个数组，其中的每个值都是独立的。

#### 数字而非字符串 {#numbers-instead-of-strings}

`cpu-count` 和 `total-memory` 属性的值是数字，但回复通常将其写为字符串。`/system/resource/print` 返回的是单条记录而非列表，因此回复是一条 `!re` 语句，每行一个属性：

```text
/system/resource/print
=.proplist=architecture-name,cpu-count,total-memory
```

```text
!re
=architecture-name=x86_64
=cpu-count=2
=total-memory=1073741824
!done
```

在请求中添加 `=.json=`，该记录就会变为一个 JSON 对象，且数字不再带引号：

```text
/system/resource/print
=.proplist=architecture-name,cpu-count,total-memory
=.json=
```

```text
!re
=.json={"architecture-name":"x86_64","cpu-count":2,"total-memory":1073741824}
!done
```

#### 整个结果使用一条语句 {#one-sentence-for-the-whole-result}

使用 `.json` 时，命令的整个结果会在单条 `!re` 语句中返回，而不是每条记录一条语句。包含多条记录的命令也保持这一形式。在测试路由器上，包含 100 条地址列表条目的列表在不使用 `.json` 时返回 100 条 `!re` 语句，而使用后则返回一条 `!re` 语句，其中包含一个含 100 个条目的数组。

记录数不会改变语句数，因此读取 `.json` 的客户端会读取该属性并解析它，而不会预期同一命令还会出现后续的 `!re` 语句。

#### 选项 {#options}

`.json` 不接受值。空字符串、`1`、`true` 和 `yes` 均可启用该选项，`no` 则使其保持关闭。`.json.options` 接受以逗号分隔的选项列表：

| 选项 | 效果 |
|--------|--------|
| `pretty` | 使用四个空格缩进回复 |
| `time-as-duration` | 将原本以日期字符串形式到达的时间写为持续时间：`1d00:00:00`，而非 `1970-01-02 00:00:00` |
| `no-string-conversion` | 将作为字符串保存的值保持为字符串。不使用该选项时，看起来像数字的值会写为数字 |

该属性为 `.json`，带前导点，与 `.proplist` 类似。其选项值不带任何前缀。值为 `pretty`，而不是 `json.pretty`，也不是 `.json.pretty`。这两种写法都会被拒绝，并返回详情 `invalid json options`。

控制台的 `:serialize` 命令对这些选项使用另一种拼写，即 `json.pretty` 和 `json.no-string-conversion`，因此从 `:serialize` 行复制的值在 `.json.options` 中无法使用。这两处的行为不同：

```text
=.json.options=pretty             works
=.json.options=json.pretty        refused, invalid json options
```

```text
:serialize value=$v to=json options=json.pretty     works
:serialize value=$v to=json options=pretty          refused, syntax error
```

在控制台中，不带前缀的名称会作为语法错误失败，因为 CLI 会从一组固定的名称中解析选项列表。通过 API 时，带前缀的名称可以解析，但到达控制台后会被拒绝，并返回 `invalid json options`。

使用 `pretty` 时，同一对象会在该语句内部以带缩进的形式返回：

```text
!re
=.json={
    "architecture-name": "x86_64",
    "cpu-count": 2,
    "total-memory": 1073741824
}
!done
```

`time-as-duration` 会更改控制台按日期形式写入的时间。带有 `ttl=1d` 的 DNS 条目在未使用该选项时以 `"ttl":"1970-01-02 00:00:00"` 返回，在使用该选项时以 `"ttl":"1d00:00:00"` 返回。

`no-string-conversion` 仅对控制台以字符串形式保存、但看起来像数字的属性有影响。VLAN ID 就是一个这样的值：对于 VLAN 100，仅使用 `.json` 会写入 `[100.000000]`，而使用该选项会写入 `["100"]`。小数位数取决于该值。本身已经是数字的属性（例如 `mtu`）无论是否使用该选项都会写为数字。

#### 哪些命令会进行转换 {#which-commands-convert}

`.json` 适用于返回记录或数据的命令：`print`、`getall`、`monitor-traffic` 和 `/tool/ping`。对于将结果放在 `!done` 语句的 `ret` 属性中返回的命令，它不起作用。带 `.json` 的 `/ip/firewall/address-list/add` 仍会应答 `!done`，并带有 `=ret=` 和新条目 ID；带 `count-only` 的 `print` 仍会应答 `=ret=` 和计数。此类命令会接受该属性而不报错，因此客户端不得依赖 `.json`。

返回单条记录而非列表的命令返回一个 JSON 对象而非数组，`/system/resource/print` 即是如此。`monitor-traffic` 同样返回一个对象，而非数组。

[REST API](/docs/developer-guides/rest-api) 访问的是同一个控制台 API，因此相同的属性放在请求体中，返回的类型也相同。

### Queries

`print` 和 `getall` 命令接受查询词，用于限制返回语句的集合。

- 查询词以 `?` 开头。
- 查询词的顺序很重要。查询从第一个词开始求值。
- 查询会对列表中的每个项进行求值。如果查询成功，则处理该项；如果查询失败，则忽略该项。
- 查询使用布尔值栈进行求值。初始时，栈中包含无限个 `true` 值。求值结束时，如果栈中至少有一个 `false` 值，则查询失败。
- 查询词按以下规则运行：

| 查询                            | 说明                                |
|:--|:--|
| `?name`                        | pushes `true` if an item has a value of property `name`, `false` if it does not.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `?-name`                       | pushes `true` if an item does not have a value of property `name`, `false` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `?name=x` | pushes `true` if the property `name` has a value equal to *x*, `false` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `?<name=x`                   | pushes `true` if the property `name` has a value less than *x*, `false` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `?>name=x`                   | pushes `true` if the property `name` has a value greater than *x*, `false` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `?#operations` | 对栈中的值执行操作。<ul><li>操作字符串从左到右求值。</li><li>十进制数字序列后跟任意其他字符或词尾时，会被解释为栈索引。栈顶值的索引为 0。</li><li>索引后跟字符时，压入该索引处值的副本。</li><li>索引后跟词尾时，用该索引处的值替换所有值。</li><li><strong><code>!</code></strong> 字符将栈顶值替换为其相反值。</li><li><strong><code>&amp;</code></strong> 弹出两个值，并压入逻辑 <code>and</code> 运算的结果。</li><li><strong><code>&#124;</code></strong> 弹出两个值，并压入逻辑 <code>or</code> 运算的结果。</li><li><strong><code>.</code></strong> 位于索引后时不执行任何操作。</li><li><strong><code>.</code></strong> 位于其他字符后时，压入栈顶值的副本。</li></ul> |

:::info
API 不支持正则表达式，因此不要尝试发送带有 **`~`** 符号的查询。
:::

Examples:

- 获取所有 ethernet 和 VLAN 接口（等同于 CLI 命令 `/interface/print where type=ether || type=vlan`）：

```ros
/interface/print
?type=ether
?type=vlan
?#|

```

- 获取所有 comment 非空的路由（等同于 CLI 命令 `/ip/route/print where comment`）：

```ros
/ip/route/print
?>comment=

```

- 获取所有不满足 distance 大于 1 且 gateway 等于 172.16.1.1 的路由（等同于 CLI 命令 `/ip/route/print where !(distance>1 && gateway=172.16.1.1)`）：

```ros
/ip/route/print
?>distance=1
?gateway=172.16.1.1
?#&!

```

### OID

`print` 命令可返回 SNMP 中可用属性的 OID 值。

在 CLI 中，运行 `print oid` 命令即可查看 OID 值。在 API 中，具有 OID 的属性会通过名称以 `.oid` 结尾的属性对外提供该 OID；将这些名称添加到 `.proplist` 的值中即可获取。示例：

```ros
/system/resource/print
=.proplist=uptime,cpu-frequency,uptime.oid,cpu-frequency.oid
```

路由器发送回复：

```ros
!re
=uptime=16m44s
=cpu-frequency=864
=uptime.oid=.1.3.6.1.2.1.1.3.0
=cpu-frequency.oid=.1.3.6.1.4.1.14988.1.1.3.14.0

!done
```

并非所有 SNMP 属性都会通过 API 公开。带有 OID 的属性是路由器使用 `print oid` 命令显示的属性；没有 OID 的属性（例如系统资源的 `cpu-load`）没有对应的 `.oid`。

### !trap

当 API 语句执行失败时，路由器会返回一条 trap 语句。该 trap 携带 `message` 属性，其中包含失败的详细信息；部分 trap 还携带 `category` 属性，用于表示错误类别：

- 0 - 缺少条目或命令
- 1 - 参数值错误
- 2 - 命令执行被中断
- 3 - 脚本相关错误
- 4 - 一般错误
- 5 - API 相关错误
- 6 - TTY 相关错误
- 7 - 由 :return 命令生成的值

例如，未知命令会返回一条带有 `=category=0` 的 trap：

```ros
/foobar/print
```

路由器回复：

```ros
!trap
=category=0
=message=no such command or directory (foobar)

!trap
=message=no such command prefix

!done
```

错误的参数值会返回一个仅包含 `message` 的 trap：

```ros
/ip/address/add
=address=192.168.88.1
=interface=asdf
```

路由器回复：

```ros
!trap
=message=input does not match any value of interface

!done
```

## 修改现有条目 {#modify-existing-items}

与 CLI 对应，API 也有一个 `set` 命令，可接受项目的 ID 和要设置的参数。`.id` 属性的值可以是内部编号（例如 `*1`），或者对于有名称的项目，也可以是名称（例如 `ether1`）。
唯一的例外是 API 不能直接通过 `set` 命令接受查询。例如，用于设置所有以太网接口 MTU 的 CLI 命令：

```ros
/interface set [find where type=ether] mtu=1500
```

要通过 API 实现相同操作，首先需要运行 `print` 查询获取 ID，然后才能执行 `set` 命令。

```ros
/interface/print
=.proplist=.id
?type=ether
```

路由器回复：

```bash
!re
=.id=*1

!re
=.id=*2
```

现在需要遍历返回的 ID，并为每个 ID 发送 `set` 命令：

```ros
/interface/set
=.id=*1
=mtu=1500

/interface/set
=.id=*2
=mtu=1500
```

路由器执行成功的 `set` 时只返回一个 `!done`（不含数据），如果未找到该项目则返回 `!trap`。

## 命令示例 {#command-examples}

### 监听通知 {#listen-notifications}

开始监听接口列表中的更改：

```ros
/interface/listen
```

当某个项目出现或发生变化时，路由器会发送 `!re` 语句。当项目被移除时，`!re` 语句会携带布尔值 `=.dead=true`：

```ros
!re
=.id=*1
=name=ether1
=disabled=false
=running=true

!re
=.id=*1
=.dead=true
```

使用 `/cancel` 停止监听。

### /cancel, simultaneous commands

开始监听接口变更（tag 为 2）：

```ros
/interface/listen
.tag=2
```

向接口发送禁用命令（tag 为 3）：

```ros
/interface/set
=disabled=true
=.id=ether1
.tag=3
```

路由器对 `disable` 命令（以 tag 3 执行）回复 `!done`；该变更还会为 `listen` 命令（tag 2）生成一条更新：

```ros
!re
=.id=*1
=disabled=true
=dynamic=false
=running=false
=name=ether1
=mtu=1500
=type=ether
.tag=2

!done
.tag=3
```

启用接口（tag 为 4）：

```ros
/interface/set
=disabled=false
=.id=ether1
.tag=4
```

该变更会为 `listen` 命令生成另一条更新，随后是 `enable` 命令的 `done`：

```ros
!re
=.id=*1
=disabled=false
=dynamic=false
=running=true
=name=ether1
=mtu=1500
=type=ether
.tag=2

!done
.tag=4
```

发送命令以获取接口列表（tag 为 5）：

```ros
/interface/getall
.tag=5
```

客户端接收对 `getall` 命令的回复（以 tag 5 执行）：

```ros
!re
=.id=*1
=disabled=false
=dynamic=false
=running=true
=name=ether1
=mtu=1500
=type=ether
.tag=5

!re
=.id=*2
=disabled=false
=dynamic=false
=running=true
=name=ether2
=mtu=1500
=type=ether
.tag=5

!done
.tag=5
```

停止监听——发出请求以取消 tag 为 2 的命令；`cancel` 本身使用 tag 7：

```ros
/cancel
=tag=2
.tag=7
```

`listen` 命令已中断（tag 2）：

```ros
!trap
=category=2
=message=interrupted
.tag=2
```

`cancel` 命令已完成（tag 7）：

```ros
!done
.tag=7
```

`listen` 命令已完成（tag 2）：

```ros
!done
.tag=2
```

## 示例客户端 {#example-client}

一个简单的 [Python3 API 客户端](/docs/developer-guides/api/python3-example)，支持两种登录方式，并在终端上打印完整的交互过程。
