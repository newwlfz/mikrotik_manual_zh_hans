---
title: "API"
description: 'The API page introduces RouterOS''s Application Programming Interface for secure communication with routers, detailing syntax rules, sentence structure, encoding methods, and supported commands like login and cancel for configuration management.'
tags:
  - 'api'
  - 'management'
source: https://manual.mikrotik.com/docs/7.24/developer-guides/api
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T05:17:48.459Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**应用程序编程接口（API）** 允许用户创建自定义软件解决方案，以便与 RouterOS 通信，进行信息收集、调整配置和管理路由器。API 的语法与 **命令行接口（CLI）** 高度一致。你可以使用它创建经过转换或自定义的配置工具，从而更轻松地运行和管理 RouterOS 路由器。

在尝试建立连接之前，必须先启用 API 服务。默认情况下，API 使用 TCP 端口 **8728** 和 **8729**（安全）。

**API-SSL** 服务可以在两种模式下运行：使用证书或不使用证书。如果 `/ip service` 设置中未提供证书，客户端必须使用匿名 Diffie-Hellman 加密算法来建立连接。如果服务使用证书，客户端可以建立 TLS 会话。

## Protocol

你通过发送句子并接收一个或多个返回句子来与路由器通信。句子是以零长度单词结尾的单词序列。单词是句子的一部分，采用特定方式编码：先编码长度，后跟数据。当路由器收到完整句子（命令单词、一个或多个属性单词以及零长度单词）时，会解析并执行该句子，然后生成并返回应答。

### API 语句 {#api-sentences}

语句是与 API 通信的主要对象。

- 空语句会被忽略。
- 收到长度为 0 的单词后，才会处理语句。
- 客户端在登录前可发送的语句数量和大小有限制。
- 不要依赖属性单词的顺序，因为 `.proplist` 属性可能会改变顺序和数量。

本次消息中没有包含需要翻译的文档内容，因此没有可输出的译文。请将完整的原文块（包括标题、列表、表格以及 MDX/HTML 标签）随下一条消息一并发送。

- The first word must contain a *command word*.
- The sentence must contain a *zero-length word* to terminate it.
- The sentence can contain zero or more *attribute words*. The order of attribute words does not matter.
- The sentence can contain zero or more *query words*. The order of query words is important.

:::danger
如果未提供零长度词，路由器将不会开始解析已发送的词，并会将之后的所有输入视为同一句子的一部分。
:::

### API 词语 {#api-words}

- 词组合成句子。零长度词终止一个句子。
- 每个词编码为长度字段，后跟该长度对应数量的内容字节。
- 该方案允许对最大 **0xFFFFFFFF** 的长度进行编码；仅支持四字节长度。
- **len** 字节按最高有效字节在前发送（网络字节序）。
- 如果词的首字节 **>= 0xF8**，则该字节为保留的控制字节。收到未知的控制字节后，API 客户端无法继续，因为它不知道如何解释后续字节。
- 目前未使用控制字节。

字的长度编码如下：

| 长度值 | 字节数 | 编码 |
| :-- | :-- | :-- |
| <code>0 &lt;= len &lt;= 0x7F</code> | 1 | len，最低字节 |
| <code>0x80 &lt;= len &lt;= 0x3FFF</code> | 2 | len |
| <code>0x4000 &lt;= len &lt;= 0x1FFFFF</code> | 3 | len |
| <code>0x200000 &lt;= len &lt;= 0xFFFFFFF</code> | 4 | len |
| <code>len &gt;= 0x10000000</code> | 5 | 0xF0 和 len（按四个字节表示） |

通常，*字* 可以这样描述：`<encoded-word-length><word-content>`。
字内容可分为五个部分：*[命令字](#command-word)*、*[属性字](#attribute-word)*、*[API 属性字](#api-attribute-word)*、*[查询字](#query-word)* 和 *[应答字](#reply-word)*。

#### 命令字 {#command-word}

The first word in the sentence must be a command, followed by attribute words and a zero-length or terminating word. The name of the command word must begin with a slash (`/`). Names of commands closely follow the CLI. Spaces between path objects are not supported; they must be replaced with slashes (`/`).

Some commands are specific to API:

- `login` - used for login process to provide login credentials.
- `cancel` - used to cancel currently running command.

Command word structure in the strict order:

- encoded length
- content prefix */*
- CLI converted command

A few examples of command word content:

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

#### Attribute word

Each *command word* has its list of *attribute words* depending on content.

The *attribute word* structure consists of five parts in this order:

- encoded length
- content is prefixed with equals (`=`) character
- attribute name
- equals (`=`) character as a name and value separator
- attribute value if there is one.

Some attribute examples (excluding encoded length prefix):

```ros
=address=10.0.0.1

```

```ros
=disable-running-check=yes

```

The value can contain *equal* (`=`) symbols:

```
=name=iu=c3Eeg

```

Value can be empty:

```ros
=comment=
```

Keep in mind that the order of attribute words and **API** parameters is not important and should not be relied on.

#### API attribute word

API attribute word structure is in the strict order:

- encoded length
- content is prefixed with the dot (`.`) character
- attribute name
- equals (`=`) character as a name and value separator
- attribute value

Currently, the only such API attribute is the [`tag`](#tags).

#### Query word

Sentences can have additional query parameters that restrict their scope. See the [query section](#queries) for details.

- Query words begin with `?`.
- Currently, only the `print` command handles query words.

Example of a sentence using query word attributes:

```ros
/interface/print
?type=ether
?type=vlan
?#|!

```

:::info
The order of query words is significant
:::

#### Reply word

It is only sent by the router in response to the full sentence received from the client.

- The first word of reply begins with `!`.
- Each sentence sent generates at least one reply (if a connection does not get terminated).
- The last reply for every sentence is the reply that has the first word `!done`.
- Errors and exceptional conditions begin with `!trap`.
- Data replies begin with `!re`.
- Replies of commands which do not have any data to reply with, begin with `!empty`.
- If the **API** connection must be closed, RouterOS sends a `!fatal` with a reason in a description and then closes the connection.

## Initial login

- The client sends a username and password in the first message. In our example, we use `admin` with an empty password:

  ```ros
  /login
  =name=admin
  =password=
  ```

  The router replies with `!done` if authentication is successful.

- The password is sent in plain text.
- If an error occurs, the reply contains `=message=<error message>`.
- After a successful login, the client can start issuing commands.

## Tags

The **API** allows running several commands simultaneously without waiting for the previous one to complete. If the API client does this and needs to differentiate command responses, it can use the `tag` parameter in the command sentences.

If a sentence contains a `tag`, each reply for that sentence will carry the same tag value.

If you omit the `tag` parameter or leave it empty, responses for the command will not include a tag parameter.

## Command description

- `/cancel`
  - Optional argument: `=tag=<tag of command to cancel>`; without it, all running commands are cancelled.
  - Does not cancel itself.
  - All canceled commands are interrupted and usually generate `!trap` and `!done` responses.
  - Note that `/cancel` is a separate command and can have its own unique `.tag` parameter that is not related to the command's `=tag` argument.

- `listen`
  - The `listen` command is available wherever the CLI `print` command is available, but it may not work everywhere.
  - `!re` sentences are generated when something changes in a particular item list.
  - When an item is deleted or disappears, the `!re` sentence includes the value `=.dead=yes`.
  - This command does not terminate on its own; use the `/cancel` command to stop it.

- `getall`
  - The `getall` command is available wherever the CLI `print` command is available (`getall` is an alias for `print`).
  - Replies contain a `=.id=<item internal number>` property.

- `print`
  - The API `print` command differs from the CLI counterpart in the following ways:
    - The `where` argument is not supported; items can be filtered using [query words](#queries).
    - The `.proplist` argument is a comma-separated list of property names to include in returned items.
      - Returned items may have additional properties.
      - The order of returned properties is not significant and cannot be relied on.
      - If the list contains duplicate entries, handling of those duplicates is undefined.
      - If a property appears in `.proplist` but is absent from an item, that item does not have the property value (`?name` evaluates to false for that item).
      - If `.proplist` is absent, all properties are included as requested by the `print` command, even those with slow access time (such as file contents and performance counters). Therefore, use of `.proplist` is encouraged. Omitting `.proplist` may incur a high performance penalty if the `=detail=` argument is set.

### Queries

The `print` and `getall` commands accept query words that limit the set of returned sentences.

- Query words begin with `?`.
- The order of query words is significant. A query is evaluated starting from the first word.
- A query is evaluated for each item in the list. If the query succeeds, the item is processed, if a query fails, the item is ignored.
- A query is evaluated using a stack of boolean values. Initially, the stack contains an infinite amount of `true` values. At the end of the evaluation, if the stack contains at least one `false` value, the query fails.
- Query words operate according to the following rules:

| Query                            | Description                                |
|:--|:--|
| `?name`                        | pushes `true` if an item has a value of property `name`, `false` if it does not.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `?-name`                       | pushes `true` if an item does not have a value of property `name`, `false` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `?name=x` | pushes `true` if the property `name` has a value equal to *x*, `false` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `?<name=x`                   | pushes `true` if the property `name` has a value less than *x*, `false` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `?>name=x`                   | pushes `true` if the property `name` has a value greater than *x*, `false` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `?#operations` | applies operations to the values in the stack. <ul><li>operation string is evaluated from left to right.</li><li>the sequence of decimal digits followed by any other character or end of the word is interpreted as a stack index. top value has an index 0.</li><li>an index that is followed by a character pushes a copy of the value at that index.</li><li>an index that is followed by the end of the word replaces all values with the value at that index.</li><li><strong><code>!</code></strong>character replaces the top value with the opposite.</li><li><strong><code>&amp;</code></strong> pops two values and pushes the result of logical <code>and</code> operation.</li><li><strong><code>&#124;</code></strong> pops two values and pushes the result of logical <code>or</code> operation.</li><li><strong><code>.</code></strong> after an index does nothing.</li><li><strong><code>.</code></strong> after another character pushes a copy of the top value.</li></ul> |

:::info
Regular expressions are not supported in API, so do not try to send a query with the **`~`** symbol
:::

Examples:

- Get all ethernet and VLAN interfaces (equivalent to CLI command `/interface/print where type=ether || type=vlan`):

```ros
/interface/print
?type=ether
?type=vlan
?#|

```

- Get all routes that have a non-empty comment (equivalent to CLI command `/ip/route/print where comment`):

```ros
/ip/route/print
?>comment=

```

- Get all routes that do not have distance greater than 1 and gateway equal to 172.16.1.1 (equivalent to CLI command `/ip/route/print where !(distance>1 && gateway=172.16.1.1)`):

```ros
/ip/route/print
?>distance=1
?gateway=172.16.1.1
?#&!

```

### OID

The `print` command can return OID values for properties that are available in SNMP.

In the CLI, OID values can be seen by running the `print oid` command. In the API, these properties have names that end with `.oid` and can be retrieved by adding their names to the value of `.proplist`. An example:

```ros
/system/resource/print
=.proplist=uptime,cpu-load,uptime.oid,cpu-load.oid
```

The router sends a reply:

```ros
!re
=uptime=01:22:53
=cpu-load=0
=uptime.oid=.1.3.6.1.2.1.1.3.0
=cpu-load.oid=.1.3.6.1.2.1.25.3.3.1.2.1

!done
```

### !trap

When an API sentence fails for any reason, the router returns a trap accompanied by a:

- A `message` attribute that provides more details about the failure.
- A `category` attribute. If the error is general, the router returns the error category. Possible values for this attribute are:
  - 0 - missing item or command
  - 1 - argument value failure
  - 2 - execution of command interrupted
  - 3 - scripting related failure
  - 4 - a general failure
  - 5 - API related failure
  - 6 - TTY related failure
  - 7 - value generated with :return command

```ros
/ip/address/add
=address=192.168.88.1
=interface=asdf
```

Router reply with:

```bash
!trap
=category=1
=message=input does not match any value of interface
```

## Modify existing items

Like its CLI counterpart, the API has a `set` command that accepts an item's ID and parameters to set.
The only exception is that the API does not accept queries directly with the `set` command. For example, CLI command to set MTU value on all ethernet interfaces:

```ros
/interface set [find where type=ether] mtu=1500
```

To achieve the same with API, you first need to run a `print` query to get IDs, and only then execute the `set` command.

```ros
/interface/print
=.proplist=.id
?type=ether
```

Router reply with:

```bash
!re
=.id=*1

!re
=.id=*2
```

Now you need to loop through returned IDs and send the `set` command for each:

```ros
/interface/set
=.id=*1
=mtu=1500

/interface/set
=.id=*2
=mtu=1500
```

## Command examples

### `/user/active/listen`

```ros
/user/active/listen

!re
=.id=*68
=radius=no
=when=2006-10-24 08:40:42
=name=admin
=address=0.0.0.0
=via=console

!re
=.id=*68
=.dead=yes

... more !re sentences ...
```

### /cancel, simultaneous commands

Start listening for interface changes (tag is 2):

```ros
/interface/listen
.tag=2
```

Send a command to disable interface (tag is 3):

```ros
/interface/set
=disabled=yes
=.id=ether1
.tag=3
```

The router replies with `!done` for the `disable` command (executed with tag 3):

```ros
!done
.tag=3
```

Enable interface (tag is 4):

```ros
/interface/set
=disabled=no
=.id=ether1
.tag=4
```

Client receives from the router an update for the `listen` command generated by a change made by the first `set` command (executed with tag 3):

```ros
!re
=.id=*1
=disabled=yes
=dynamic=no
=running=no
=name=ether1
=mtu=1500
=type=ether
.tag=2
```

Followed by `done` for `enable` command (executed with tag 4):

```ros
!done
.tag=4
```

Send a command to get interface list (tag is 5):

```ros
/interface/getall
.tag=5
```

Client receives updates generated by a change made by the second `set` command (executed with tag 4):

```ros
!re
=.id=*1
=disabled=no
=dynamic=no
=running=yes
=name=ether1
=mtu=1500
=type=ether
.tag=2
```

Client receives replies to `getall` command (executed with tag 5):

```ros
!re
=.id=*1
=disabled=no
=dynamic=no
=running=yes
=name=ether1
=mtu=1500
=type=ether
.tag=5

!re
=.id=*2
=disabled=no
=dynamic=no
=running=yes
=name=ether2
=mtu=1500
=type=ether
.tag=5

!done
.tag=5
```

Stop listening - request to cancel command with tag 2, `cancel` itself uses tag 7:

```ros
/cancel
=tag=2
.tag=7
```

`listen` command is interrupted (tag 2):

```ros
!trap
=category=2
=message=interrupted
.tag=2
```

`cancel` command is finished (tag 7):

```ros
!done
.tag=7
```

`listen` command is finished (tag 2):

```ros
!done
.tag=2
```

## Example client

A simple [API client in Python3](/docs/developer-guides/api/python3-example)

Example output with the old login method:

```bash
debian@localhost:~/api-test$ ./api.py 10.0.0.1 admin ''
<<< /login
<<<
>>> !done
>>> =ret=93b438ec9b80057c06dd9fe67d56aa9a
>>>
<<< /login
<<< =name=admin
<<< =response=00e134102a9d330dd7b1849fedfea3cb57
<<<
>>> !done
>>>
/user/getall

<<< /user/getall
<<<
>>> !re
>>> =.id=*1
>>> =disabled=no
>>> =name=admin
>>> =group=full
>>> =address=0.0.0.0/0
>>> =netmask=0.0.0.0
>>>
>>> !done
>>>
```
