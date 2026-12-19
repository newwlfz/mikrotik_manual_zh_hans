---
sidebar_key: "developer-guides/scripting"
title: "Scripting"
description: 'RouterOS scripting enables automation through user-defined scripts triggered by events like system scheduling or traffic monitoring. Scripts use a command-line syntax with optional prefixes, named parameters, and physical line formatting, supporting both single-line and multi-line execution.'
tags:
  - 'scripting'
  - 'management'
source: https://manual.mikrotik.com/docs/developer-guides/scripting
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

RouterOS 包含强大的脚本语言，可用于自动化维护任务。创建用户自定义脚本，并将其绑定到事件。

脚本可存放在脚本存储库中，也可直接在 CLI 中编写。常见触发器包括 System Scheduler、Traffic Monitoring Tool 和 Netwatch Tool 事件。

如果已熟悉 RouterOS 中的脚本编写，可参阅[提示与技巧](/docs/developer-guides/scripting/scripting-tips-and-tricks)。

## 行结构 {#line-structure}

RouterOS 脚本分为若干命令行。命令行逐条执行，直到脚本结束或出现运行时错误。

### Command-line

RouterOS CLI 使用以下命令语法：

`[prefix] [path] command [uparam] [param=[value]] .. [param=[value]]`

- [prefix] - `:` 或 `/` 字符表示后面的词是[全局命令](/docs/developer-guides/scripting#global-commands)还是路径。从根菜单或相对于被调用路径/命令的菜单调用时，不需要前缀。
- [path] - 目标菜单级别的相对路径。可能不需要。
- command - 指定菜单级别下可用的[命令](/docs/developer-guides/scripting#commands)之一。
- [uparam] - 未命名参数，如果命令需要，则必须指定。
- [params] - 一系列命名参数后跟值（如果参数需要值）。

命令行结束由标记 `;` 或 *NEWLINE* 表示。
用 `()`、`[]` 或 `{}` 括起来的命令不需要任何命令结束字符。命令的结束由整个脚本的内容决定

```ros
:if ( true ) do={ :put "lala" }
```

嵌套在另一条命令行中的每条命令行均以方括号 `[]` 开头和结尾 [（命令连接运算符）](/docs/developer-guides/scripting#other-operators)。

```ros
:put [/ip route get [find gateway=1.1.1.1]];
```

请注意，上面的代码包含三条命令行：

- `:put`
- `/ip route get`
- `find gateway=1.1.1.1`

请注意，菜单专用的 `find` 命令不需要完整路径，因为该路径派生自父命令的路径。

命令行可以按照[行连接规则](/docs/developer-guides/scripting#line-joining)由多个物理行构造而成。

### 物理行 {#physical-line}

物理行是由行尾（**EOL**）序列终止的字符序列。可使用任意标准平台的行终止序列：

- **Unix**：ASCII LF；
- **Windows**：ASCII CR LF；
- **mac**：ASCII CR；

换行符可以使用标准 C 约定（ `\n`、`\r\n` 字符）。

### Comments

以下规则适用于注释：

- 注释以井号字符 `#` 开头，并在物理行末尾结束。
- RouterOS 不支持多行注释。
- 如果 `#` 字符出现在字符串内部，则不会被视为注释。

```ros
# this is a comment
# continued comment in the next line
:global a; # comment describing variable

:global myStr "part of the string # is not a comment"
```

### 行连接 {#line-joining}

可以使用**反斜杠**字符（`\`）将两个或多个物理行合并为逻辑行。
以下规则适用于使用反斜杠进行行合并：

- 以反斜杠结尾的行不能带有注释。
- 反斜杠不会延续注释。
- 除字符串字面量外，反斜杠不会延续 token。
- 在字符串字面量之外，反斜杠在一行中的其他位置均不合法。

```ros
:if ($a = true \
	and $b=false) do={ :put "$a $b"; }
:if ($a = true \ # bad comment (syntax error)
	and $b=false) do={ :put "$a $b"; }
# comment \
	continued is invalid (syntax error)
```

### token 之间的空白 {#whitespace-between-tokens}

空白可用于分隔 token。只有当两个 token 拼接后可能被解释为另一个不同的 token 时，才必须在这两个 token 之间使用空白。示例：

```ros
{  
	:local a true; :local b false;
# whitespace is not required
	:put (a&&b);
# whitespace is required  
	:put (a and b);
}

```

不允许出现空白字符：

- 在 `<parameter>=` 之间。
- 在 `from=`、`to=`、`step=`、`in=`、`do=`、`else=` 之间。

Example:

```ros
#incorrect:
:for i from = 1 to = 2 do = { :put $i }

#correct syntax:
:for i from=1 to=2 do={ :put $i }
:for i from= 1 to= 2 do={ :put $i }

#incorrect
/ip route add gateway = 3.3.3.3

#correct
/ip route add gateway=3.3.3.3
```

### Scopes

变量只能在脚本的特定区域中使用，这些区域称为作用域。作用域决定变量的可见性。在块内声明的局部变量只能在该块及其嵌套块内访问，并且只能在声明点之后访问。全局变量不受其声明所在块的限制。

作用域分为两种：**global** 和 **local**。

#### 全局作用域 {#global-scope}

全局作用域（或称根作用域）是脚本的默认作用域。它会被自动创建，且无法关闭。

由其他脚本设置的全局变量，可以通过在不赋值的情况下声明该变量来访问。

例如，第一个脚本将 myVar 的值设为 3：

```ros
:global myVar 3
```

要从另一个脚本访问此变量：

```ros
:global myVar
:put "myVar=$myVar"
```

Output:

```text
myVar=3
```

#### 局部作用域 {#local-scope}

可以定义分组来限制变量访问范围；这些分组称为局部作用域。每个局部作用域都括在花括号（`{}`）中。

```ros
{  
    :local a 3;
    {  
	:local b 4;  
	:put ($a+$b);
    } #line below will show variable b in light red color since it is not defined in this scope  
    :put ($a+$b);
}

```

变量 `b` 在局部作用域中声明，在右花括号之后无法访问。

在交互式 CLI 中写入的每一行都被视为本地作用域。例如，在某行命令行中定义的本地变量在下一行命令行中不可见，在那里它会被读取为空值（类型 `nothing`）。以下写法不起作用：

```ros
[admin@MikroTik] > :local myVar a;
[admin@MikroTik] > :put $myVar

[admin@MikroTik] > :put [:typeof $myVar]
nothing
```

要在多条命令中使用本地变量，请将它们放在同一行，或用块将它们括起来：

```ros
[admin@MikroTik] > { :local myVar a; :put $myVar }
a
```

全局变量不受块限制。在脚本的顶层声明它，它在此后的每个块中都可见，包括嵌套块：

```ros
:global b 4;
{
    :local a 3;
    {
        :put ($a+$b);
    }
}
```

该代码输出 `7`。

:::tip
在脚本顶层声明**全局**变量。在**局部**作用域（代码块）内声明的全局变量仍是全局变量，且在该代码块结束后仍然可见，但外层代码的读者无法看出它的来源，因此在那里声明会使脚本更难阅读。
:::

## Keywords

以下单词是关键字，不能用作变量名和函数名：

```text
and       or       in

```

## Delimiters

以下标记在语法中用作分隔符：

```text
()  []  {}  :   ;   $   /

```

## 数据类型 {#data-types}

RouterOS 脚本语言支持以下数据类型：

| 类型                 | 说明                                           |
|:--|:--|
| **num（数字）**     | 64 位有符号整数，也接受十六进制输入。 |
| **bool（布尔值）**   | 取值可为 `true` 或 `false`。                     |
| **str（字符串）**     | 字符序列。                                   |
| **ip**               | IP 地址。                                           |
| **ip-prefix**        | IP 前缀。                                            |
| **ip6**              | IPv6 地址。                                         |
| **ip6-prefix**       | IPv6 前缀。                                          |
| **id（内部 ID）** | 以 `*` 字符为前缀的十六进制值。每个菜单项都有一个分配的唯一编号，即内部 ID。 |
| **time**             | 日期和时间值。                                  |
| **array**            | 以数组形式组织的值序列。             |
| **nil**              | 无数据的值，例如 `:nothing` 或失败的转换。`:typeof` 将其报告为 `nil`。已声明但从未赋值的变量则报告为 `nothing`。 |

数字为 64 位有符号整数，算术运算在其边界处回绕：`9223372036854775807 + 1` 的结果为 `-9223372036854775808`。

## 常量转义序列 {#constant-escape-sequences}

以下转义序列可用于在字符串中定义某些特殊字符：

|         |                                                                    |
|:--|:--|
| **\"**  | 插入双引号。                                                       |
| **\\**  | 插入反斜杠。                                                       |
| **\n**  | 插入换行符。                                                       |
| **\r**  | 插入回车符。                                                       |
| **\t**  | 插入水平制表符。                                                   |
| **\$**  | 输出 $ 字符。否则，$ 用于链接变量。                                |
| **\\_** | 空格。                                                             |
| **\a**  | BEL（0x07）。                                                      |
| **\b**  | 退格（0x08）。                                                     |
| **\f**  | 换页符（0x0C）。                                                   |
| **\v**  | 插入垂直制表符。                                                   |
| **\xx** | 由十六进制值表示的打印字符：两位十六进制数字，字母 A–F 为大写。`\4A` 是字母 `J`，而 `\4a` 会产生语法错误。`\` 之后的单字符转义字母（`a`、`b`、`f`、`n`、`r`、`t`、`v`）优先：`\ff` 是换页符（`\f`）后跟字母 `f`。 |

例如：

```ros
:put "\48\45\4C\4C\4F\r\nThis\r\nis\r\na\r\ntest";

```

请提供需要翻译的 RouterOS 文档内容，我会将其翻译为简体中文。

```text
HELLO
This
is
a
test
```

## Operators

### 算术运算符 {#arithmetic-operators}

RouterOS 脚本语言支持常见的算术运算符：

| Operator   | Description           | Example                        |
|:--|:--|:--|
| **`+`**    | binary addition       | `:put (3+4);`                  |
| **`-`**    | binary subtraction    | `:put (1-6);`                  |
| **`*`**    | binary multiplication | `:put (4*5);`                  |
| **`/`**    | binary division       | `:put (10 / 2); :put ((10)/2)` |
| **`%`**    | modulo operation      | `:put (5 % 3);`                |
| **`-`**    | unary negation        | `{ :local a 1; :put (-a); }`   |

请注意，为了让除法正常工作，必须在被除数两侧加上花括号或空格，以免它被误认为 IP 地址。

### 关系运算符 {#relational-operators}

| 运算符   | 说明      | 示例       |
|:--|:--|:--|
| **`<`**    | 小于             | `:put (3<4);` |
| **`>`**    | 大于          | `:put (3>4);` |
| **`=`**    | 等于            | `:put (2=2);` |
| **`<=`**   | 小于或等于    |               |
| **`>=`**   | 大于或等于 |               |
| **`!=`**   | 不等于        |               |

要对表达式取反，可以使用 `<expression>=false`。例如，要打印所有不是“ethernet”的接口，可以像这样对表达式取反：

```ros
/interface/print where (name~"ether")=false
```

或者要执行相反的操作，可使用 `<expression>=true`：

```ros
/interface/print where (name~"ether")=true
```

### 逻辑运算符 {#logical-operators}

| Operator         | Description   | Example                           |
|:--|:--|:--|
| **`!`**          | logical NOT   | `:put (!true);`                   |
| **`&&`, `and`**  | logical AND   | `:put (true&&true)`               |
| **`\|\|`, `or`** | logical OR    | `:put (true\|\|false);`           |
| **`in`**         |               | `:put (1.1.1.1/32 in 1.0.0.0/8);` |

### 按位运算符 {#bitwise-operators}

Bitwise operators work on integer numbers and on IP and IPv6 address [data types](/docs/developer-guides/scripting#data-types). The only exception is the bit inversion operator (`~`), which works only on IP and IPv6 address data types — inverting an integer number produces an error.

| Operator   | Description      | Example                                      |
|:--|:--|:--|
| **`~`**    | Bit inversion.   | `:put (~0.0.0.0)` `:put (~::ffff)`           |
| **`\|`**   | Bitwise OR performs logical OR operation on each pair of corresponding bits. In each pair the result is “1” if one of the bits or both bits is “1”, otherwise the result is “0”. | `:put (192.168.88.0\|0.0.0.255)` `:put (2001::1\|::ffff)` |
| **`^`**    | Bitwise XOR is the same as OR, but the result in each position is “1” if two bits are not equal, and “0” if the bits are equal. | `:put (1.1.1.1^255.255.0.0)` `:put (2001::ffff:1^::ffff:0)` |
| **`&`**    | Bitwise AND result is “1” if the first and second bit is “1”. Otherwise, the result is “0”. | `:put (192.168.88.77&255.255.255.0)` `:put (2001::1111&ffff::)` |
| **`<<`**   | Left shift by a given amount of bits. | `:put (192.168.88.77<<8)` `:put (::1<<8)` |
| **`>>`**   | Right shift by a given amount of bits. | `:put (192.168.88.77>>24)` `:put (::ffff>>4)` |

For example, calculate a subnet address from a given IP and CIDR netmask with the `&` operator:

```ros
{
:local IP 192.168.88.77;
:local CIDRnetmask 255.255.255.0;
:put ($IP&$CIDRnetmask);
}
```

Get the last 8 bits from the given IP addresses:

```ros
 :put (192.168.88.77&0.0.0.255);
```

Use the `|` operator and an inverted CIDR mask to calculate the broadcast address:

```ros
{
:local IP 192.168.88.77;
:local Network 192.168.88.0;
:local CIDRnetmask 255.255.255.0;
:local InvertedCIDR (~$CIDRnetmask);
:put ($Network|$InvertedCIDR)
}
```

### Concatenation Operators

| Operator   | Description          | Example                                  |
|:--|:--|:--|
| **`.`**    | Concatenates two strings.| `:put ("concatenate" . " " . "string");` |
| **`,`**    | Concatenates two arrays or adds an element to the array. | `:put ({1;2;3} , 5 );` |

It is possible to add variable values directly to strings without a concatenation operator:

```ros
:global myVar "world";

# value can be added with concatenation operator
:put ("Hello " . $myVar);
# or without operator
:put "Hello $myVar";
```

Using `$[]` and `$()` you can execute expressions and insert the resulting value into strings:

```ros
:local a 5;
:local b 6;
:put " 5x6 = $($a * $b)";

:put " We have $[ :len [/ip route find] ] routes";
```

### Other Operators

| Operator | Description | Example |
| :-- | :-- | :-- |
| <strong><code>[]</code></strong> | Command substitution can contain only a single command line` \| <code>:put [&nbsp;:len "my test string"; ];</code> \|
| <strong><code>()</code></strong> | Subexpression or grouping operator. | <code>:put ( "value is " . (4+5));</code> |
| <strong><code>$</code></strong> | Substitution operator. | <code>:global a 5;&nbsp;:put $a;</code> |
| <strong><code>~</code></strong> | The binary operator that matches value against POSIX extended regular expression. | Print all routes whose gateway ends with 202: <code>/ip/route/print where gateway~"^[0-9 \\.]*202\$"</code> |
| <strong><code>-&gt;</code></strong> | Get an array element by key. | <br/><code>[admin@x86] &gt;:global aaa &#123;a=1;b=2&#125;</code><br/><code>[admin@x86] &gt;&nbsp;:put ($aaa-&gt;"a")</code><br/><code>1</code><br/><code>[admin@x86] &gt;&nbsp;:put ($aaa-&gt;"b")</code><br/><code>2</code><br/> |

## Variables

The scripting language has two types of variables:

- **global** - Accessible from all scripts created by the current user, defined by [`global`](/docs/developer-guides/scripting#global-scope) keyword.
- **local** - Accessible only within the current [scope](/docs/developer-guides/scripting#local-scope), defined by `local` keyword.

Variables may be undefined. When that happens, the parser looks for built-in variables provided by the application. For example, the DHCP `lease-script` supplies several built-in variables:

```ros
/system script
add name=myLeaseScript policy=\
	ftp,reboot,read,write,policy,test,winbox,password,sniff,sensitive,api \
	source=":log info \$leaseActIP\r\
	\n:log info \$leaseActMAC\r\
	\n:log info \$leaseServerName\r\
	\n:log info \$leaseBound"

/ip dhcp-server set myServer lease-script=myLeaseScript
```

Except for built-in RouterOS variables, declare every variable with the `local` or `global` keyword before you assign a value to it. Assigning a value to an undeclared variable is a syntax error. For example:

```ros
# following code is a syntax error, because myVar is used without declaration
:set myVar "my value";
:put $myVar
```

Correct code:

```ros
:local myVar;
:set myVar "my value";
:put $myVar;
```

Valid characters in variable names are letters and digits. If a variable name contains any character other than letters or digits (including operators), enclose it in double quotes (`""`). Example:

```ros
#valid variable name
:local myVar;
#invalid variable name, a parse error
:local my-var;
#valid because double quoted
:global "my-var";
:put $"my-var";
```

If a variable is defined without a value, its type is `nothing`; otherwise, the scripting engine determines the data type automatically. Sometimes conversion from one data type to another is required. It can be achieved using [data conversion commands](/docs/developer-guides/scripting#global-commands). Example:

```ros
#convert string to array
:local myStr "1,2,3,4,5";
:put [:typeof $myStr];
:local myArr [:toarray $myStr];
:put [:typeof $myArr]
```

Variable names are case-sensitive.

```ros
:local myVar "hello"
# following line will generate error, because variable myVAr is not defined
:put $myVAr
# correct code
:put $myVar
```

The `set` command without a value undefines a variable:

```ros
#remove variable from environment
:global myVar "myValue"
:set myVar;
```

### Reserved variable names

All built-in RouterOS properties are reserved names. A variable named the same as a built-in property can be misinterpreted: inside a `where` expression the name resolves to the property of the currently printed item instead of your variable, and the filter behaves unexpectedly.

For example, the following script prints nothing, even though an interface named `ether1` exists. Inside the `where` expression, `$type` is the `type` property of each item (for example, `ether` or `bridge`), not the local variable:

```ros
{
:local type "ether1";
/interface print where name=$type;
}
```

Using a different variable name works as expected:

```ros
 {
:local customname "ether1";
/interface print where name=$customname;
}
```

## Commands

### Global commands

Every global command should start with the **`:`** token; otherwise it is treated as a variable.

| Command         | Syntax     | Description          | Example                |
|:--|:--|:--|:--|
| **/**           |            | Go to the root menu. |                        |
| **..**          |            | Go back by one menu level. |                  |
| **?**           |            | List all available menu commands and brief descriptions. |  |
| **global**      | `:global <var> [<value>]` | Define a global variable. | `:global myVar "something"; :put $myVar;` |
| **local**       | `:local <var> [<value>]` | Define the local variable. | `{ :local myLocalVar "I am local"; :put $myLocalVar; }` |
| **beep**        | `:beep frequency=[num] length=[num]` | Beep the built-in speaker. |  |
| **convert** | `:convert from=[arg] to=[arg] transform=[arg]` | Converts specified value from one format to another. By default uses an automatically parsed value, if the <code>from</code> format is not specified (for example, "001" becomes "1", "10.1" becomes "10.0.0.1", etc.). <ul><li><strong><code>from</code></strong> - Specifies the format of the value: <em>base32, base64, bit-array-lsb, bit-array-msb, byte-array, hex, num, raw, url</em>. </li><li><strong><code>to</code></strong> - Specifies the format of the output value: <em>base32, base64, bit-array-lsb, bit-array-msb, byte-array, hex, num, raw, url</em>. </li><li><strong><code>transform</code></strong> - Specifies how to transform values: <em>lc (transforms value to be in lowercases), uc (uppercases), lcfirst (first value to lowercase), ucfirst (first value to uppercase), crlf, ed25519-private-to-x25519-private, none, rot13, x25519-private-to-x25519-public, ed25519-private-to-ed25519-public, ed25519-public-to-x25519-public, md5, reverse (reverses text), sha512.</em></li></ul> | <code>:put [:convert 001 to=hex ]</code><br/><code>31</code><br/><code>:put [:convert [/ip dhcp-client/option/get hostname raw-value] from=hex to=raw ]</code><br/><code>MikroTik</code><br/><code>:put [:convert transform=lc "AAA"]</code><br/><code>aaa</code> |
| **delay**       | `:delay <time>` | Do nothing for a given period of time. |  |
| **environment** | `:environment print <start>` | Print initialized variable information. | `:global myVar true; :environment print;` |
| **error**       | `:error <output>` | Generate console error and stop executing the script. |  |
| **execute** | `:execute <expression>` | Execute the script in the background. The result can be written in the file by setting a <code>file</code> parameter or printed to the CLI by setting <code>as-string</code>. <br/> When using the <code>as-string</code> parameter executed script is blocked (not executed in the background). <br/> Executed scripts cannot be larger than&nbsp;64 kB. | `{ :local j [:execute {/interface print follow where [:log info ~Sname~]}]; :delay 10s; :onerror e {/system script job remove $j}}` |
| **find**        | `:find <arg> <arg> <start>` | Return position of a substring or array element. | `:put [:find "abc" "a" -1];` |
| **grep**        | `:grep script=[str] pattern=[expression] after=[num] before=[num] filename=[str]` | Execute provided `script` in the terminal and print the lines matched by a given `pattern`. Parameters `after` and `before` sets how many lines to print additionaly before and after the matched line. Results can be directly saved into a file with `filename` parameter. | `:grep script="/interface print" pattern="ether" after=1 before=1 filename=results.txt` |
| **jobname**     | :jobname   | Return current script name. | **Limit script execution to single instance**  ` :if ([/system script job print count-only as-value where script=[:jobname] ] > 1) do={  :error "script instance already running"  }`|
| **len**         | `:len <expression>` | Return the string length or the array element count. | `:put [:len "length=8"];` |
| **log**         | `:log <topic> <message>` | Write a message to the [system log](/docs/diagnostics-monitoring-and-troubleshooting/log). Available topics are `debug`, `error`, `info` and `warning`. | `:log info "Hello from script";` |
| **onerror** | `:onerror <var_name> in={<command>} do={<expression>}` | Catch errors and get error details. The <strong><code>do=&#123;...&#125;</code></strong> block is executed, when <strong><code>in=&#123;...&#125;</code></strong> block has an error, &nbsp;and error details are written in <code>&lt;var_name&gt;</code> variable.&nbsp; <br/> Parameter order is important. The <code>error</code> parameter must be set before <code>do</code> block, otherwise <code>do</code> block will not see the local variable. <br/><code>:onerror</code> will return <code>false</code> (if there is no error) and <code>true</code> (if there is an error) unless otherwise specified (with commands such as <code>:return</code> or <code>:error</code>), so it can be used in&nbsp;<strong><code>:if</code></strong> condition statement scripts. | `:onerror errorName in={ :error "failure" } do={ :put "Critical $errorName" }` |
| **parse**       | `:parse <expression>` | Parse the string and return parsed console commands. Can be used as a function. | `:global myFunc [:parse ":put hello!"]; $myFunc;` |
| **pick** | `:pick <var> <start> [<end>]` | Return a range of elements or a substring. With three arguments, the element at <code>end</code> is not included, and without <code>end</code> the result is the single element or character at <code>start</code>. <br/><ul><li><code>var</code> - value to pick elements from.</li><li><code>start</code> - element to start picking from (the first element index is 0).</li><li><code>end</code> - terminating index (element at this index is not included).</li></ul> | <code>[admin@MikroTik] &gt; :put [:pick "abcde" 1 3]</code><br/><code>bc</code><br/><code>:put [:pick "abcde" 2]</code><br/><code>c</code> |
| **put**         | `:put <expression>` | Print the supplied argument to the terminal. | `:put "Hello world"` |
| **range**       | `:range <var> <var>` | Creates an array from the specified range. | `:put [:range 2 8] 2;3;4;5;6;7;8` |
| **resolve** | `:resolve <arg> [<domain-name>][<server>][<server-port>][<type>]` | Return the IP address of the given DNS name <br/><ul><li><code>domain-name</code> - DNS name that needs to be resolved.</li><li><code>server</code> - Specific server that will be used to resolve DNS name (returned results will not be cached).</li><li><code>server-port</code> - Server port to connect to.</li><li><code>type</code> - any/any6/ipv4/ipv6:<ul><li><code>any</code> - Try to resolve ipv4, on failure try ipv6.</li><li><code>any6</code> - Try to resolve ipv6, on failure try ipv4.</li><li><code>ipv4</code> - Try to resolve only ipv4.</li><li><code>ipv6</code> - Try to resolve only ipv6.</li></ul></li></ul> | <code>:put [:resolve "www.mikrotik.com"];</code><br/><code>:put [:resolve domain-name="www.mikrotik.com"];</code><br/><code>:put [:resolve domain-name="www.mikrotik.com" server=192.168.88.1 server-port=53];</code><br/><code>:put [:resolve domain-name="www.mikrotik.com" type=ipv6];</code> |
| **retry**       | `:onerror e {:retry command=<expr> delay=[num] max=[num]} do={<expr>}` | Try to execute the given command `max` amount of times with a given `delay` in seconds between tries. On failure, execute the command in the `do={}` block. | `:onerror e {:retry command={abc} delay=1 max=2} do={:put "got error"}` |
| **typeof**      | `:typeof <var>` | Return data type of the given variable. | `:put [:typeof 4];` |
| **rndnum**      | `:rndnum from=[num] to=[num]` | Random number generator. | `:put [:rndnum from=1 to=99];` |
| **rndstr** | `:rndstr from=[str] length=[num]` | Random string generator. <br/><strong><code>from</code></strong> specifies characters to construct the string from and defaults to all ASCII letters and numerals. <br/><strong><code>length</code></strong> specifies the length of the string to create and defaults to 16. | `:put [:rndstr from="abcdef%^&``" length=33];` |
| **set**         | `:set <var> [<value>]` | Assign value to a declared variable. | `:global a; :set a true;` |
| **serialize** | `:serialize [<value>] to=[arg]` | Serialize specified value/array to JSON or dsv (delimiter separated values) format. <br/><strong><code>value</code></strong> specifies which values to process. <br/><strong><code>to</code></strong> specifies the format -&nbsp;<em>json, dsv</em><br/><strong><code>delimiter</code></strong> sets the "separator". <br/><strong><code>order</code></strong> specifies the order for variables. <br/><strong><code>options</code></strong> specifies additional options*:* <br/><ul><li><em>json.pretty</em>&nbsp; - makes the JSON output more visually appealing<em>;</em></li><li><em>json.no-string-conversion</em> - prevents implicit conversions from console string type to json number type;</li><li><em>dsv.wrap-strings</em> - wraps string values inside quotation marks;</li><li><em>dsv.ignore-size -&nbsp;</em>if array values have different sizes, e.g.&nbsp;<code>a=(1,2);b=(3,4);c=(5,6,7)</code>, this option will work around <code>array size mismatch</code> error and set "empty" values in those slots.</li><li><em>dsv.remap</em> - merges array of dictionaries into a single dictionary (useful when working with "<code>print as-value</code>")</li></ul><strong>file-name</strong> enables the option to generate command's output into a file (available for download in the "/files" section). | <code>:put [:serialize value=a,b,c to=json]</code><br/><code>["a","b","c"]</code><br/><br/><code>:local test &#123;a=(1,2,3);b=(4,5,6);c=(7,"text",9)&#125;; :put [ :serialize to=dsv delimiter=";" value=$test order=("c","a","b") ]</code><br/><code>c;a;b</code><br/><code>7;1;4</code><br/><code>text;2;5</code><br/><code>9;3;6</code><br/><br/><code>:global var (&#123; "string"="1234"; "number"=1234 &#125;);:put [ :serialize to=json value=$var ]</code><br/><code>&#123;"number":1234,"string":1234.000000&#125;</code><br/><code>:put [ :serialize to=json value=$var options=json.no-string-conversion ]</code><br/><code>&#123;"number":1234,"string":"1234"&#125;</code><br/><br/><code>:put [:serialize to=dsv options=dsv.remap delimiter="#" [/ip/address/print as-value]]</code><br/><code>.id#address#comment#interface#network</code><br/><code>*1#192.168.88.1/24#defconf#bridge#192.168.88.0</code><br/><code>*2#192.168.69.190/24##ether1#192.168.69.0</code> |
| **deserialize** | `:deserialize [<value>] from=[arg]` | Deserialize specified value/array from JSON or dsv (delimiter separated values) format. <br/><strong><code>from</code></strong> specifies the format -&nbsp;<em>json, dsv</em><br/><strong><code>delimiter</code></strong> sets the "separator". <br/><strong><code>options</code></strong> specifies additional options*:* <br/><ul><li><em>dsv.plain</em> - deserializes every line as an array (input does not have a header or column names);</li><li><em>dsv.array</em> - expects a header (column names) and will return an array of dictionaries, where values are mapped to column names provided in the header.</li><li><em>json.no-string-conversion</em> - prevents implicit conversions from json string type to console values (number, ip, etc.).</li></ul> | <code>:put [:deserialize from=json value="[\"a\",\"b\",\"c\"]"]</code><br/><code>a;b;c</code><br/><br/><code>:put ([ :deserialize from=dsv delimiter=";" value="a;b;c\n1;findme;3" options=dsv.plain ]-&gt;1-&gt;1)</code><br/><code>findme</code><br/><br/><code>:put ([ :deserialize from=dsv delimiter=";" value="a;b;c\n1;findme;3" options=dsv.plain ]-&gt;0-&gt;1) </code><br/><code>b</code><br/><br/><code>:put ([:deserialize from=dsv "a;b;c\n1;2;3\n4;5;6" delimiter=";" options=dsv.array]-&gt;1-&gt;"b") </code><br/><code>5</code><br/><br/><code>:put ([:deserialize from=dsv "a;b;c\n1;2;3\n4;5;6" delimiter=";" options=dsv.array]-&gt;0-&gt;"c") </code><br/><code>3</code><br/><br/><code>:put [typeof ([:deserialize "&#123; \"str\": \"123\" &#125;" from=json options=json.no-string-conversion]-&gt;"str")]</code><br/><code>str</code><br/><br/><code>:deserialize [/file/get file.json contents] from=json</code> |
| **time**        | `:time <expression>` | Return interval of time needed to execute the provided expression. | `:put [:time {:for i from=1 to=10 do={ :delay 100ms }}];` |
| **timestamp** | `:timestamp [use-tz]` | Returns the time since `epoch`, where `epoch` is January 1, 1970 (Thursday), not counting leap seconds. The time is returned in UTC by default. Use the `use-tz` parameter to return the timestamp adjusted for the configured time zone on the router. | <code>[admin@MikroTik] &gt; :put [:timestamp]</code><br/><code>2735w21:41:43.481891543</code><br/>or, on a later day of the week:<br/><code>2735w1d21:41:43.481891543</code> |
| **toarray**     | `:toarray <var>` | Convert a variable to an array. |       |
| **tobool**      | `:tobool <var>` | Convert a variable to a boolean. |       |
| **toid**        | `:toid <var>` | Convert a variable to internal ID. |       |
| **toip**        | `:toip <var>` | Convert a variable to an IP address. |     |
| **toip6**       | `:toip6 <var>` | Convert a variable to an IPv6 address. |  |
| **tonum**       | `:tonum <var>` | Convert a variable to an integer. |       |
| **tostr**       | `:tostr <var>` | Convert a variable to a string. |         |
| **totime**      | `:totime <var>` | Convert a variable to time. |            |
| **tonsec**      | `:tonsec <var>` | Convert a time to a nanoseconds. | `:put [:tonsec value=10:00]                36000000000000` |
| **tocrlf** | `:tocrlf <var>` | Converts line endings to CRLFs. | <code>:put [:tocrlf "AAA\r\nBBB\r\nCCC" ]</code><br/><code>AAA</code><br/><code>BBB</code><br/><code>CCC</code><br/> |
| **tolf** | `:tolf <var>` | Converts line endings to LFs. | <code>:put [:tolf "AAA\nBBB\nCCC" ]</code><br/><code>AAA</code><br/><code>BBB</code><br/><code>CCC</code><br/> |
| **nothing** | `:nothing` | Return a value of nothing (nil). `:put [:nothing]` prints an empty line. In comparisons a nil value sorts below zero: `[:nothing] = 0` and `[:nothing] > 0` return `false`, while `[:nothing] < 0` returns `true`. | <code>:put [:nothing]</code><br/><em>(prints an empty line)</em> |

If a variable type conversion function cannot apply the new format to the provided data, the output will be empty.

For example, if you run the `:tonum <var>` command on a variable with a non-integer value such as "23.8" or "cow&chicken", the result will be empty, and its data type will be shown as `nil`.

### Common commands

The following commands are available from most sub-menus:

| Command     | Syntax                                      | Description      |
|:--|:--|:--|
| **add** | `add <param>=<value>..<param>=<value>` | Add new item. This command usually has all the same arguments as <strong>set</strong>, except the item number argument. It adds a new item with the values you have specified, usually at the end of the item list, in places where the order of items is relevant. There are some required properties that you have to supply, such as the interface for a new address, while other properties are set to defaults unless you explicitly specify them. Returns the internal number of the item it has added.<br/>Common parameters:<ul><li><em>copy-from</em> - Copies an existing item. It takes the default values of a new item's properties from another item. If you do not want to make an exact copy, you can specify new values for some properties. When copying items that have names, you will usually have to give a new name to a copy.</li><li><em>place-before</em> - Places a new item before an existing item with a specified position. Thus, you do not need to use the move command after adding an item to the list.</li><li><em>disabled</em> - Controls the disabled/enabled state of the newly added item(-s).</li><li><em>comment</em> - Holds the description of a newly created item.</li></ul> |
| **remove**  | `remove <id>`                               | Remove selected item. |
| **enable**  | `enable <id>`                               | Enable selected item. |
| **disable** | `disable <id>`                              | Disable selected item.  |
| **set**     | `set <id> <param>=<value>..<param>=<value>` | Change selected items parameter, more than one parameter can be specified at the time. The parameter can be unset by specifying '!' before the parameter.  Example: `/ip firewall filter add chain=blah action=accept protocol=tcp port=123 nth=4,2 print set 0 !port chain=blah2 !nth protocol=udp` |
| **get**     | `get <id> <param>=<value>`                  | Get the selected item's parameter value. Does not display it in the terminal by default. If used in combination with the :put command, it displays the retrieved value in the terminal, for example: `:put [/system/resource/get version]` will show the version of RouterOS installed on the device. |
| **print**   | `print <param><param>=[<value>]`            | Print menu items. Output depends on the [print parameters](/docs/developer-guides/scripting#print-parameters) specified. Shows all information accessible from a particular command level. Thus, `/system/clock/print` shows the system date and time, `/ip/route/print` shows all routes, etc. If there's a list of items in the current level and they are not read-only, the print command also assigns numbers used by all commands that operate with items in this list. |
| **export**  | `export [file=<value>]`                     | Export configuration from the current menu and its sub-menus (if present). If the `file` parameter is specified, then output will be written to the file with the extension '.rsc', otherwise the output will be printed to the terminal. Exported commands can be imported by [import command](/docs/developer-guides/scripting#import). |
| **edit**    | `edit <id> <param>`                         | Edit selected items property in the built-in text editor. Can be used to edit values of properties that contain a large amount of text, such as scripts, but it works with all editable properties. Depending on the capabilities of the terminal, either a fullscreen editor or a single-line editor is launched. The edit field for console scripts is limited to 30 thousand characters. |
| **find**    | `find <expression>`                         | Returns a list of internal numbers for items that are matched by a given expression. Has the same arguments as **set**, plus the flag arguments like *disabled* or *active* that take values *yes* or *no* depending on the value of the respective flag. To see all flags and their names, look at the top of the **print** command's output. |
| **move**    | `move <id> [<id>]`                          | Changes the order of items in the list. The first argument specifies the item(-s) being moved. The second argument specifies the item before which to place all items being moved (placed at the end of the list if the second argument is omitted). |
| **reset**   | `reset <id> [<param>=<value>]`              | Resets parameters to default values. You can also include parameters with arguments in the same command, allowing you to reset and configure settings at the same time. |
| **comment** | `comment <id> <value>`                      | Allows you to comment the selected item. |

#### import

The import command is available from the root menu and is used to import configuration from files created by an [export](/docs/developer-guides/scripting#common-commands) command or written manually by hand.

```ros
[admin@admin] > do { import test.rsc } on-error={ :put "Failure" }
Failure
```

Parameter `onerror` can be used to catch the errors:

```ros
[admin@admin] > onerror e in={ import test.rsc } do={ :put "Failure - $e" }
Failure - Script Error: bad command name this (line 1 column 1)
```

In addition, the *`import`* command has new options in *`verbose`* mode - the *`dry-run`* parameter is designed for debugging and can be used to find errors without changing the configuration.

```ros
[admin@admin] > import test.rsc verbose=yes dry-run
#line 1
this
bad command name this (line 1 column 1)
...
Script Error: found 5 error(s) in import file
```

#### print parameters

Several common parameters are available for `print` command:

| Parameter          | Description          | Example      |
|:--|:--|:--|
| **append**         |                      |              |
| **as-value**       | Print output as an array of parameters and its values. | `:put [/ip address print as-value]`        |
| **brief**          | Brief output is typically is minimalist and is represented as a table of items with most commonly needed parameters. |  |
| **detail**         | Print detailed description, the output is not as readable as brief output but may be useful to view all parameters. |  |
| **count-only**     | Print only count of items in current menu. |  |
| **file**           | Write output to a file. |  |
| **follow**         | Print all current entries and track new entries until <kbd>ctrl</kbd>-<kbd>c</kbd> is pressed. Could be used when viewing, for example, log entries. | `/log print follow` |
| **follow-only**    | Print and track only new entries until <kbd>ctrl</kbd>-<kbd>c</kbd> is pressed. Could be used when, for example, trying to see new log entries. | `/log print follow-only` |
| **from**           | Print parameters only from a specified item. | `/user print from=admin` |
| **interval**       | Continuously print output in a selected time interval, useful to track down changes where `follow` is not acceptable | `/interface print interval=2` |
| **terse**          | Show details in a compact and machine-friendly format. |  |
| **value-list**     | Data is displayed in a table, where parameters are split by lines and available items are split by columns (can be used for parsing purposes). |  |
| **order-by** | Sort output by one or more properties. Prefix the property name with `-` for descending order. Up to three sorting fields can be specified. | <code>/ip/arp/print order-by=address</code><br/><code>/interface/print order-by=-link-downs proplist=name,link-downs</code><br/><code>/interface/ethernet/print stats order-by=-driver-rx-packet where running</code> |
| **without-paging** | If the output does not fit in the console screen then print all information in a single piece without stops. |  |
| **where**          | Expressions followed by `where` parameters can be used to filter outmatched entries. | `/ip route print where interface="ether1"` |
| **about**          | Returns entries that have the `about` parameter, such as "managed by CAPsMAN " information or warnings | `/interface wifi print where about` |
| **!comments**          | Print the entries without their comment banners; the entries themselves are still shown. | `/ip/firewall/filter print !comments` |

More than one parameter can be specified at a time, for example, `/ip route print count-only interval=1 where interface="ether1"`

## Loops and conditional statements

### Loops

| Command       | Syntax   | Description  |
|:--|:--|:--|
| **`do..while`** | `:do { <commands> } while=( <conditions> ); :while ( <conditions> ) do={ <commands> };` | Execute commands until a given condition is met. |
| **`for`**       | `:for <var> from=<int> to=<int> step=<int> do={ <commands> }` | Execute commands over a given number of iterations |
| **`foreach`**   | `:foreach <var> in=<array> do={ <commands> };` | Execute commands for each element in a list. |

### Conditional statement

| Command   | Syntax | Description |
|:--|:--|:--|
| **`if`**    | `:if (<condition>) do={<commands>} else={<commands>}` | If a given condition is `true` then execute commands in the `do` block, otherwise execute commands in the `else` block (if specified). |

Example:

```ros
{  
	:local myBool true;  
	:if ($myBool = false) do={ :put "value is false" } else={ :put "value is true" }
}
```

## Functions

Functions are defined similar to global variables, with `global` keyword followed by `do=` operator after which body is enclosed in curly braces (`{}`).

There are two ways to pass arguments:

- Pass arg with a specific name.
- Pass value without arg name, in such case arg "1", "2" .. "n" is used to reference the value.

```ros
#define function and run it
:global myFunc do={:put "hello from function"}
$myFunc

output:
hello from function

#pass arguments to the function
:global myFunc do={:put "arg a=$a"; :put "arg '1'=$1"}
$myFunc a="this is arg a value" "this is arg1 value"

output:
arg a=this is arg a value
arg '1'=this is arg1 value
```

You can return a function value with the **`:return`** command.

```ros
:global myFunc do={ :return ($a + $b)}
:put [$myFunc a=6 b=2]

output:
8
```

You can even clone an existing script from the script environment and use it as a function.

```ros
#add script
/system script add name=myScript source=":put \"Hello \$myVar !\""

:global myFunc [:parse [/system script get myScript source]]
$myFunc myVar=world

output:
Hello world !
```

Scripting language allows to create functions indirectly as well by using `:parse` command.

If the function contains a defined global variable that names match the name of the passed parameter, then the globally defined variable is ignored, for compatibility with scripts written for older versions. **Avoid using parameters with the same name as global variables.**

For example:

```ros
:global my2 "123"

:global myFunc do={ :global my2; :put $my2; :set my2 "lala"; :put $my2 }
$myFunc my2=1234
:put "global value $my2"
```

The output will be:

```text
1234
lala
global value 123

```

To call one function from another (a nested function), refer to it by name. Declaring its name inside the calling function, as you would a variable, is optional, but it makes the dependency explicit:

```ros
:global funcA do={ :return 5 }
:global funcB do={  
	:global funcA;  
	:return ([$funcA] + 4)
}
:put [$funcB]
```

```text
Output:
9
```

The called function must be defined before the calling function runs: earlier in the same script, or in another script of the same user that has already run. See [Scripting Tips and Tricks](/docs/developer-guides/scripting/scripting-tips-and-tricks).

## Catch run-time errors

RouterOS scripting allows to catch runtime errors, which otherwise would exit script unexpectedly. For example, the `:resolve` command will throw an error and break the script if failed.

```text
[admin@MikroTik] > { :put [:resolve www.example.com]; :put "lala";}
failure: dns name does not exist

```

You can catch this error and proceed with the script:

```ros
:onerror e {:put [:resolve www.example.com]} do={:put "resolver failed"}
:put "print after failure"

output:

resolver failed
print after failure
```

## Operations with Arrays

If a key name in an array contains any character other than a lowercase character, it should be put in quotes.
For example:

```ros
[admin@ce0] > {:local a { "aX"=1; ay=2 }; :put ($a->"aX")}
1
```

`foreach` command can be used to loop through keys and elements:

```ros
[admin@ce0] > :foreach k,v in={2; "aX"=1; y=2; 5} do={:put ("$k=$v")}

0=2
1=5
aX=1
y=2
```

If the `foreach` command is invoked with a single argument, it returns the element value:

```ros
[admin@ce0] > :foreach v in={2; "aX"=1; y=2; 5} do={:put ("$v")}

2
5
1
2
```

If an array element has a key, those elements are sorted alphabetically; elements without keys are placed before keyed elements and retain their order (as illustrated in the previous example).

It is possible to change the value of the single element using key name:

```text
[admin@MikroTik] > :global a {x=1; y=2}
[admin@MikroTik] > :set ($a->"x") 5
[admin@MikroTik] > :environment print
a={x=5; y=2}

```

## Script permissions

Depending on how a script is called, it may:

- Use its own permissions.
- Inherit caller permissions.

For example, consider a user with full permissions and a script with no permissions set:

```text
/user/print
Columns: NAME, GROUP, LAST-LOGGED-IN, INACTIVITY-POLICY
# NAME   GROUP  LAST-LOGGED-IN       INACTIVITY-POLICY
;;; system default user
0 admin  full   2025-07-22 17:09:59  none
```

```ros
/system script
add dont-require-permissions=no name=add-dhcp-no-perms owner=admin policy="" \
source="/ip dhcp-client add interface=ether2; put \"Added DHCP client on ether2!\""

```

Let's see what happens if we run the script with and without the `use-script-permissions` parameter:

```ros
[admin@MikroTik] > system/script/run add-dhcp-no-perms  use-script-permissions
not enough permissions (9)
[admin@MikroTik] > system/script/run add-dhcp-no-perms
Added DHCP client on ether2!
```

The scheduler follows the same rule. A script called by name in `on-event`, or with `/system script run`, runs with the scheduler entry's permissions (its `policy`). Only `use-script-permissions` makes the script run with its own permissions.

To compare, create two scheduler entries that run the same script in different ways:

```ros
/system scheduler
add interval=10s name=run-script-use-script-perms on-event="/system script run add-dhcp-no-perms use-script-permissions" policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon
add interval=10s name=run-script-by-name on-event=add-dhcp-no-perms policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon
```

The log shows that the entry with `use-script-permissions` fails, because the script has no permissions. The entry that calls the script by name adds the DHCP client with the scheduler's permissions:

```ros
/log print
 2026-09-25 17:54:29 script,error executing script add-dhcp-no-perms
 2026-09-25 17:54:29 script,error,debug not enough permissions (9) (/ip/dhcp-client/add; line 1)
 2026-09-25 17:54:29 script,error executing script
 2026-09-25 17:54:29 script,error,debug (scheduler:run-script-use-script-perms) not enough permissions (9) (/ip/dhcp-client/add; line 1)
 2026-09-25 17:54:30 system,info dhcp client added by scheduler:run-script-by-name/script:add-dhcp-no-perms (*2 = /ip dhcp-client add interface=ether2)
```

A caller cannot run a script whose policy includes permissions the caller does not have: a scheduler entry with `policy=read` that calls a script with `policy=read,write` by name fails with `not enough permissions`. The `use-script-permissions` flag does not override this.

## See also

- [Scripting Examples](/docs/developer-guides/scripting/scripting-examples)
- [Scripting Tips and Tricks](/docs/developer-guides/scripting/scripting-tips-and-tricks)
