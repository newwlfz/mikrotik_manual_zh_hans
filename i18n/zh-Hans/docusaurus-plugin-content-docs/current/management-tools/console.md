---
sidebar_key: "management-tools/console"
sidebar_position: 5
title: "控制台"
description: "控制台通过文本终端以文本方式访问 MikroTik RouterOS 的配置和管理功能：既可远程使用串口、telnet、SSH 或 WinBox 中的控制台窗口，也可直接使用显示器和键盘。内容涵盖在层级菜单中执行命令、登录选项、终端自定义、banner 消息、快速输入、安全模式以及脚本。"
tags:
  - 'cli'
  - 'console'
  - 'scripting'
  - 'menu-hierarchy'
  - 'terminal'
source: https://manual.mikrotik.com/docs/management-tools/console
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "控制台"
---

## 概述 {#overview}

控制台用于通过文本终端访问 MikroTik 路由器的配置与管理功能，既可远程使用串口、telnet、SSH 或 [WinBox](/docs/management-tools/winbox) 中的控制台终端，也可直接使用显示器和键盘访问。控制台同样用于编写脚本。本手册介绍控制台的一般操作原理。有关部分高级控制台命令以及如何编写脚本，请参阅[脚本手册](/docs/developer-guides/scripting)。

## 登录选项 {#login-options}

控制台登录选项可启用或禁用各种控制台功能，例如颜色、终端检测以及许多其他功能。

可以在登录名后通过“+”号附加额外的登录参数。

```text
    login_name ::= user_name [ '+' parameters ]
    parameters ::= parameter [ parameters ]
    parameter ::= [ number ] 'a'..'z'
    number ::= '0'..'9' [ number ]
```

如果未提供参数，则使用默认值。如果未提供数字，则使用该参数的隐式值。

示例：`admin+ct80w`——禁用控制台颜色，禁用自动检测，然后将终端宽度设置为 80。
使用 SSH 客户端时，将扩展名称作为用户名，例如
`ssh admin+ct@192.168.88.1`。

| 参数 | 默认值 | 隐式值 | 说明 |
| :-- | :-- | :-- | :-- |
| **"w"** | auto | auto | 设置终端宽度 |
| **"h"** | auto | auto | 设置终端高度 |
| **"c"** | on | off | 禁用/启用控制台颜色 |
| **"t"** | off | on | 禁用终端能力自动检测 |
| **"e"** | on | off | 启用“哑”终端模式 |

## 横幅和消息 {#banner-and-messages}

登录过程在验证用户名和密码后会显示 MikroTik 横幅和简短帮助信息。

```text
  MMM      MMM       KKK                          TTTTTTTTTTT      KKK
  MMMM    MMMM       KKK                          TTTTTTTTTTT      KKK
  MMM MMMM MMM  III  KKK  KKK  RRRRRR     OOOOOO      TTT     III  KKK  KKK
  MMM  MM  MMM  III  KKKKK     RRR  RRR  OOO  OOO     TTT     III  KKKKK
  MMM      MMM  III  KKK KKK   RRRRRR    OOO  OOO     TTT     III  KKK KKK
  MMM      MMM  III  KKK  KKK  RRR  RRR   OOOOOO      TTT     III  KKK  KKK

  MikroTik RouterOS 7.25.2 (c) 1999-2026       https://www.mikrotik.com/

Press F1 for help
```

After the banner, the router can print other information: the
[`/system/note`](/docs/cli-reference/system/note) when it is set to show at login, the most recent
critical log messages, for example `system,error,critical login failure for user admin from
<address> via ssh`, and, on a router with the default configuration, its description. On the
first login after an installation or a configuration reset, the router asks whether to show the
software license and asks for a new password if the account has none.

## 命令提示符 {#command-prompt}

成功登录流程结束时，登录进程会打印一个显示命令提示符的横幅，并将控制权交给用户。

默认命令提示符由用户名、系统标识和当前命令路径组成。

例如，将当前路径从根路径切换到 interface，然后再返回根路径：

```text
[admin@MikroTik] > interface
[admin@MikroTik] /interface> /
[admin@MikroTik] >
```

使用 <kbd>↑</kbd> 可从命令历史中调出之前的命令（添加过密码等敏感数据的命令不会保留在历史中）。如果调出的是多行命令，按 <kbd>F8</kbd> 展开。使用 <kbd>Tab</kbd> 可自动补全命令并查看可用选项 —— 连按两次 <kbd>Tab</kbd> 会显示所有可能的补全项。按 <kbd>Enter</kbd> 执行命令，按 <kbd>Control</kbd>+<kbd>C</kbd> 中断当前正在运行的命令并返回提示符，按 <kbd>F1</kbd> 显示内置帮助。

退出控制台最简单的方法是在命令行内容为空时，于命令提示符处按 <kbd>Control</kbd>+<kbd>D</kbd>（可用 **Control-C** 取消当前命令并得到空行，因此在多数情况下，先按 **Control-C** 再按 <kbd>Control</kbd>+<kbd>D</kbd> 即可退出登录）。

可以编写由多行组成的命令。当输入的行不是完整命令且还需要更多输入时，控制台会显示续行提示符，其中列出所有未闭合的圆括号、花括号、方括号和引号；如果上一行以**反斜杠**加空白结尾，还会显示一个结尾反斜杠。

```text
[admin@MikroTik] > {
{... :put (\
{(\... 1+2)}
3
```

编辑此类多行输入时，提示符显示的是当前行数和总行数，而不是通常的用户名和系统名称。

```text
line 2 of 3> :put (\
```

有时命令会要求用户提供额外输入。例如，命令 `/password` 会要求输入旧密码和新密码。在这种情况下，提示符会显示所请求值的名称，后跟一个冒号和一个空格：

```text
[admin@MikroTik] > /password
old-password:
```

## Hierarchy

控制台允许使用文本命令配置路由器的设置。由于可用命令众多，这些命令被划分为若干组，并按层级菜单结构组织。菜单层级的名称反映了相应部分中可访问的配置信息。

例如，可以在任意菜单层级执行 `/ip/route/print` 命令。无需在每条命令前输入 `/ip/route` 路径，只需输入一次该路径即可进入菜单层级中的这一分支，随后在其中运行命令：

```text
[admin@MikroTik] > /ip/route
[admin@MikroTik] /ip/route> print
```

路径中的每个单词可用**空格**或 `/` 分隔。

请注意，提示符会随您在菜单层级中的位置而变化。要再次返回顶层，请键入 `/`。

```text
[admin@MikroTik] /ip> /
[admin@MikroTik] >
```

要上移一个命令层级，请输入 `..`。

```text
[admin@MikroTik] /ip/route> ..
[admin@MikroTik] /ip>
```

也可以使用 `/` 和 `..` 从其他菜单层级运行命令，而无需更改当前层级，例如在任意层级运行 `/ping 192.0.2.1`，或从 NAT 菜单访问服务端口：

```text
[admin@MikroTik] /ip/firewall/nat> ../service-port/print
Flags: X - DISABLED, I - INVALID
Columns: NAME, PORTS
#   NAME     PORTS
0   ftp         21
1   tftp        69
2 X irc       6667
3   h323
4   sip       5060
              5061
5   pptp
6 X rtsp       554
7   udplite
8   dccp
9   sctp
[admin@MikroTik] /ip/firewall/nat>
```

## 条目名称和编号 {#item-names-and-numbers}

许多命令级别使用条目数组进行操作：接口、路由、用户等。这类数组显示为外观相似的列表。列表中的所有条目都带有条目编号，编号之后是标志和参数值。

要修改条目的属性，必须使用 **set** 命令并指定条目的名称或编号。

### 条目名称 {#item-names}

某些列表中的条目带有各自指定的名称，例如 `/interface` 或 `/user` 层级。在这些层级中，可以使用条目名称代替条目编号。

无需先使用 **print** 命令即可按名称访问项目；与编号不同，名称并非由控制台内部指派，而是项目自身的属性。因此，它们不会自行变化。不过，当多个用户同时更改路由器配置时，可能出现各种不常见的情况。通常，项目名称比编号更“稳定”，也更具说明性，因此在编写控制台脚本时应优先使用名称而非编号。

### 项目编号 {#item-numbers}

条目编号由 print 命令分配，且并非固定不变：连续执行两次 print 命令时，条目的排序可能不同。不过，最近几次 print 命令的结果会被记住，因此编号一旦分配，即使在执行 **add**、**remove** 和 **move** 操作之后也仍然可以使用。条目编号按会话分配；在你退出控制台或执行下一条 print 命令之前，它们保持不变。此外，每个条目列表的编号都是独立分配的，例如 `/ip/address/print` 不会改变 `/interface` 列表的编号。

即使不运行 **print** 命令，也可以使用条目编号。编号的分配方式与执行了 **print** 命令时完全相同。

某些命令可以将多个项目指定为目标。几乎在任何可以填写项目编号的地方，也可以填写编号或名称的列表，例如 `/interface/vlan/set vlan10,vlan20 mtu=1400`。

```text
[admin@MikroTik] > /interface/vlan/print
Flags: R - RUNNING
Columns: NAME, MTU, ARP, VLAN-ID, INTERFACE, MAC-ADDRESS
#   NAME     MTU  ARP      VLAN-ID  INTERFACE  MAC-ADDRESS
0 R vlan10  1500  enabled       10  ether1     52:54:00:12:34:56
1 R vlan20  1500  enabled       20  ether1     52:54:00:12:34:56
2 R vlan30  1500  enabled       30  ether1     52:54:00:12:34:56
[admin@MikroTik] > /interface/vlan/set 0,1 mtu=1400
[admin@MikroTik] > /interface/vlan/print
Flags: R - RUNNING
Columns: NAME, MTU, ARP, VLAN-ID, INTERFACE, MAC-ADDRESS
#   NAME     MTU  ARP      VLAN-ID  INTERFACE  MAC-ADDRESS
0 R vlan10  1400  enabled       10  ether1     52:54:00:12:34:56
1 R vlan20  1400  enabled       20  ether1     52:54:00:12:34:56
2 R vlan30  1500  enabled       30  ether1     52:54:00:12:34:56
```

:::warning
不要在脚本中使用项目编号。在 **scheduler**、**scripts** 等中编辑项目时，这种方式并不可靠。请改用 **find** 命令。详情请参阅[脚本编写文档](/docs/developer-guides/scripting)。另请参阅[脚本示例](/docs/developer-guides/scripting/scripting-examples)。
:::

## 通用命令 {#general-commands}

有些命令几乎在所有菜单层级中都通用，即：**add**、**edit**、**find**、**move**、**print**、**remove**、**set**、**reset**、**export**、**get**、**enable**、**disable** 和 **comment**。这些命令在不同菜单层级中的行为类似。有关详细说明和参数，请参阅[脚本命令](/docs/developer-guides/scripting#commands)参考。

:::info
可以组合命令。以下是通过查找注释来添加新防火墙过滤条目的同一命令的两种写法：

```routeros
/ip/firewall/filter/add chain=forward \
    place-before=[find where comment=CommentX]
/ip/firewall/filter/add chain=forward place-before="CommentX"
```
:::

## 编辑模式 {#edit-modes}

控制台行编辑器可以在多行模式或单行模式下工作。

在多行模式下，行编辑器会显示完整的输入行，即使它超过单个终端行的长度。它还使用全屏编辑器来编辑大型文本值，例如脚本。

在单行模式下，行编辑只使用一个终端行，长行会在光标附近截断显示。该模式下不使用全屏编辑器。

模式的选择取决于检测到的终端能力。

## 输入模式 {#input-modes}

可以在多种输入模式之间切换：

- **普通模式** - 由普通命令提示符指示。
- **安全模式** - 由命令提示符后的 SAFE 字样指示。
- **热锁定模式** - 由提示符中额外的 `>` 指示。自动补全命令。

### 安全模式 {#safe-mode}

安全模式会撤销开启期间所做的每一项配置更改，包括来自其他会话的更改；如果持有安全模式的会话在未释放它的情况下结束，也会发生撤销，例如某项更改切断了你与路由器的连接。按 <kbd>Control</kbd>+<kbd>X</kbd>（或 <kbd>F4</kbd>）启用安全模式。路由器会返回 `Taking Safe Mode session... Success!`，并且提示符显示 `<SAFE>`：

```text
[admin@MikroTik] <SAFE>
```

再次按 <kbd>Control</kbd>+<kbd>X</kbd> 可释放安全模式并保留更改。按 <kbd>Control</kbd>+<kbd>D</kbd>，或执行 `/quit` 并回答 `y`，会结束会话并撤销这些更改；回答 `n` 则会让会话继续处于安全模式。安全模式最多记住 100 项更改：更改超过 100 项时，会话会退出安全模式，并且不会撤销任何更改，因此请分小步更改配置。关于连接丢失时以及另一个会话请求安全模式时会发生什么，请参阅 [安全地使用安全模式](/docs/getting-started/configuration-management#work-safely-with-safe-mode)。

:::warning
由于“Safe Mode”在用户会话中运行并保存配置更改，因此对于需要重启的命令（例如重置配置或从备份恢复），它会被忽略。
:::

### HotLock Mode

启用 HotLock 模式后，命令会自动补全。

按 <kbd>F7</kbd> 进入或退出 HotLock 模式。

```text
[admin@MikroTik] >>
```

两个 `>>` 表示已启用 HotLock 模式。例如，输入 `/i` 会补全为
`/interface/`，接着输入 `e` 会补全为 `/interface/ethernet/`：

```text
[admin@MikroTik] >> /interface/ethernet/
```

### 锁定模式 {#lock-mode}

`:lock` 命令用于锁定会话：路由器会清空屏幕，并显示版本信息行、`Session is locked (Ctrl-D to Quit)` 以及密码提示。输入已登录用户的密码即可继续会话，或按 <kbd>Control</kbd>+<kbd>D</kbd> 注销：

```text
Session is locked       (Ctrl-D to Quit)
 password for admin:
```

## 快速输入 {#quick-typing}

控制台中有两项功能可让命令输入更快、更轻松：<kbd>Tab</kbd> 键补全和命令名称缩写。补全的工作方式与 UNIX 中的 bash shell 类似。在输入单词的一部分后按 <kbd>Tab</kbd> 键，控制台会在当前上下文中查找以该单词开头的命令。如果只有一个匹配项，它会自动补全该命令，并追加一个空格：

`/inte` <kbd>Tab</kbd> becomes `/interface/`

如果有多个匹配项，但它们都有一个共同的起始部分，且该部分比你已输入的内容更长，则单词会补全到这一共同部分，且不追加空格：

`/interface/set e` <kbd>Tab</kbd> 变为 `/interface/set ether`

如果只输入了公共部分，按一次 <kbd>Tab</kbd> 不会有任何效果。不过，第二次按下时会以紧凑形式显示所有可能的补全项：

```text
[admin@MikroTik] > /interface/set e[Tab]_
[admin@MikroTik] > /interface/set ether[Tab]_
[admin@MikroTik] > /interface/set ether[Tab]_
ether1 ether5
[admin@MikroTik] > /interface/set ether_
```

<kbd>Tab</kbd> 键几乎可用于控制台可能知道可能值的任何上下文——命令名、参数名、只有几个可能值的参数（例如某些列表中的条目名称，或防火墙和 NAT 规则中的协议名称）。无法补全数字、IP 地址和类似值。

输入时减少按键次数的另一种方法是缩写命令名和参数名。只需输入命令名的开头部分，若无歧义，控制台会将其视为完整名称。因此，输入：

```routeros
pin 10.1 c 3 si 100
```

equals:

```routeros
ping 10.0.0.1 count 3 size 100
```

（`10.1` 是地址 `10.0.0.1` 的简写形式。）

不仅可以补全名称的开头，还可以补全名称中任何有辨识度的子串：如果没有精确匹配，控制台会开始查找两类词语，一类是以待补全字符串作为多词名称各词首字母的词语，另一类是仅按相同顺序包含该字符串中字母的词语。如果只找到这样一个词，就会在光标位置补全它。例如，`/interface/mt` <kbd>Tab</kbd> 会变为 `/interface/monitor-traffic`。

## 控制台搜索 {#console-search}

控制台搜索支持在 RouterOS 菜单列表和历史记录中执行关键字搜索。按 <kbd>Control</kbd>+<kbd>R</kbd>：提示符变为 `[admin@MikroTik] []>`，在方括号中输入文本即可筛选出匹配的先前命令。

## 内部聊天系统 {#internal-chat-system}

RouterOS 控制台内置内部聊天系统，可用于远程位置的管理员直接在 RouterOS CLI 中相互交谈。要发起会话，请在命令提示符下输入消息，并在前面加上 # 符号。当时处于打开状态的其他控制台会话都能看到该消息。在脚本中，# 用于开始注释。

```text
[admin@MikroTik] > # ready to upgrade?
```

同一用户的另一个控制台会话显示：

```text
[admin@MikroTik] > admin: ready to upgrade?
```

## 设置 {#settings}

在 [`/console/settings`](/docs/cli-reference/console/settings) 菜单中：

- `sanitize-names` 将文件与脚本名称中的保留字符（`\ / : * ? |`）替换为下划线。默认：`no`。
- `log-script-errors` 将后台运行的脚本错误写入日志。默认：`yes`。
- `tab-width` 设置全屏编辑器中的制表符宽度。默认：`4`。

## Built-in Help

控制台提供内置帮助。一般规则是：帮助会显示在按下 <kbd>F1</kbd> 的位置可输入的内容（类似于按两次 <kbd>Tab</kbd> 键，但采用详细形式并附带说明）。例如，在 `/ip/address/` 后按 <kbd>F1</kbd> 会列出该菜单的命令及简短说明，并以 `Press F1 for general console usage help` 结束。

脚本和外部工具可通过 [Console inspect](/docs/developer-guides/scripting/console-inspect) 获取相同的数据。

## 按键列表 {#list-of-keys}

| 按键 | 说明 |
| :-- | :-- |
| <kbd>F1</kbd> | 显示上下文相关帮助 |
| <kbd>F3</kbd> or <kbd>Control</kbd>+<kbd>R</kbd> | 搜索命令历史记录 |
| <kbd>F4</kbd> or <kbd>Control</kbd>+<kbd>X</kbd> | 切换安全模式 |
| <kbd>F5</kbd> or <kbd>Control</kbd>+<kbd>L</kbd> | 重置终端并重绘屏幕 |
| <kbd>F7</kbd> | 切换热锁模式 |
| <kbd>F8</kbd> | 打印完整的多行输入 |
| <kbd>Tab</kbd> | 执行行补全。再次按下时，显示可能的补全项。 |
| <kbd>Control</kbd>+<kbd>C</kbd> | 中断当前操作 |
| <kbd>Control</kbd>+<kbd>D</kbd> | 终止会话（在空提示符下） |
| <kbd>Control</kbd>+<kbd>K</kbd> | 删除到行尾 |
| <kbd>Control</kbd>+<kbd>U</kbd> | 删除到行首 |
| <kbd>Control</kbd>+<kbd>T</kbd> | 切换到后台任务 |
| <kbd>Control</kbd>+<kbd>\\</kbd> | 在光标处拆分行。在光标位置插入换行符。 |
| <kbd>Control</kbd>+<kbd>B</kbd> or <kbd>←</kbd> | 光标向后移动一个字符 |
| <kbd>Control</kbd>+<kbd>F</kbd> or <kbd>→</kbd> | 光标向前移动一个字符 |
| <kbd>Control</kbd>+<kbd>P</kbd> or <kbd>↑</kbd> | 转到上一行。如果这是输入的第一行，则从历史记录中调出上一条输入。 |
| <kbd>Control</kbd>+<kbd>N</kbd> or <kbd>↓</kbd> | 转到下一行。如果这是输入的最后一行，则从历史记录中调出下一条输入。 |
| <kbd>Control</kbd>+<kbd>A</kbd> or <kbd>Home</kbd> | 将光标移到行首。如果光标已在行首，则转到当前输入第一行的开头。 |
| <kbd>Control</kbd>+<kbd>E</kbd> or <kbd>End</kbd> | 将光标移到行尾。如果光标已在行尾，则将其移到当前输入最后一行的末尾。 |
| <kbd>Delete</kbd> | 删除光标处的字符 |
| <kbd>Control</kbd>+<kbd>H</kbd> or <kbd>Backspace</kbd> | 删除光标前的字符并将光标后退一个位置 |
| <kbd>#</kbd> | 向内部聊天系统发送消息 |
| **/** | 上移到基础层级 |
| **..** | 上移一级 |
| **/command** | 在基础层级使用命令 |

<kbd>Up</kbd>, <kbd>Down</kbd> and split keys leave the cursor at the end of the line.
