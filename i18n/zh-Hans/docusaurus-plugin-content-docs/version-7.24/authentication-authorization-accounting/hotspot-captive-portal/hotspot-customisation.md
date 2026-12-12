---
title: "Hotspot 自定义"
description: "通过覆盖路由器 FTP 服务器上的默认 HTML 文件来自定义 HotSpot 认证页面，并在 HotSpot 配置中通过“html-directory-override”指定自定义目录。可从 login.html、status.html 和 logout.html 等预定义页面中选择，也可使用 $(username) 和 $(password) 等变量创建自定义页面。"
tags:
  - 'hotspot'
  - 'servlet-pages'
  - 'radius'
source: https://manual.mikrotik.com/docs/7.24/authentication-authorization-accounting/hotspot-captive-portal/hotspot-customisation
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "Hotspot 自定义"
translated_at: "2026-12-12T11:49:33.698Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

#### 简介 {#introduction}

You can create a completely different set of servlet pages for each HotSpot server you have, specifying the directory in the "html-directory-override" property of a HotSpot server profile `/ip/hotspot/profile`. The default servlet pages are copied in the "hotspot" directory right after you create the server profile. This directory can be accessed by connecting to the router with an FTP client. You can copy this directory and modify the pages as you like using the information from this section of the manual. Note that it is suggested to edit the files manually, as automated HTML editing tools may corrupt the pages by removing variables or other vital parts. After you are finished with content modification you need to upload this modified content to some custom directory on the hotspot router and point the previously mentioned property "html-directory-override" value as the path to this new custom HTML directory.

**注意：** 如果 “html-directory-override” 值的路径缺失或为空，hotspot 服务器将恢复为默认 HTML 文件。

#### 可用页面 {#available-pages}

向用户显示的主要 HTML servlet 页面：

- **redirect.html** - 将用户重定向到另一个 URL（例如登录页面）。
- **login.html** - 向用户显示的登录页面，用于请求用户名和密码。该页面可以接受以下参数：
  - **username** - 用户名。
  - **password** - 明文密码（使用 PAP 认证时），或 chap-id 变量、密码和 CHAP 质询值的 MD5 哈希（使用 CHAP 认证时）。该值用作试用用户的电子邮件地址。
  - **dst** - 重定向之前请求的原始 URL。登录成功后将打开该 URL。
  - **popup** - 登录成功后是否弹出状态窗口。
  - **radius\<id>** - 以文本字符串形式将 \<id> 标识的属性发送到 RADIUS 服务器（使用 RADIUS 认证时；否则丢弃）。
  - **radius\<id>u** - 以无符号整数形式将 \<id> 标识的属性发送到 RADIUS 服务器（使用 RADIUS 认证时；否则丢弃）。
  - **radius\<id>-\<vnd-id>** - 以文本字符串形式将 \<id> 标识且供应商 ID 为 \<vnd-id> 的属性发送到 RADIUS 服务器（使用 RADIUS 认证时；否则丢弃）。
  - **radius\<id>-\<vnd-id>u** - 以无符号整数形式将 \<id> 标识且供应商 ID 为 \<vnd-id> 的属性发送到 RADIUS 服务器（使用 RADIUS 认证时；否则丢弃）。
- **md5.js** - 用于 MD5 密码哈希的 JavaScript。与 http-chap 登录方法配合使用。
- **alogin.html** - 客户端登录后显示的页面。它会弹出状态页面，并将浏览器重定向到最初请求的页面（即在其被重定向到 HotSpot 登录页面之前请求的页面）。
- **status.html** - 状态页面，显示客户端的统计信息。它还可以自动显示广告。
- **logout.html** - 注销页面，在用户注销后显示。显示已结束会话的最终统计信息。该页面可以接受以下附加参数：
  - **erase-cookie** - 注销时是否从 HotSpot 服务器中清除 cookie（清除后将无法在下次从同一浏览器使用 cookie 登录，在多用户环境中可能有用）。
- **error.html** - 错误页面，仅在发生致命错误时显示。

如果需要更多控制，还可以使用其他一些页面：

- **rlogin.html** - 在访问某个 URL 需要客户端授权时，将客户端从该 URL 重定向到登录页面的页面
- **rstatus.html** - 与 rlogin.html 类似，仅用于客户端已登录且原始 URL 未知的情况
- **radvert.html** - 将客户端重定向到预定的广告链接
- **flogin.html** - 在发生错误（例如用户名或密码无效）时显示，代替 login.html
- **fstatus.html** - 在请求状态页面但客户端未登录时显示，代替 redirect
- **flogout.html** - 在请求注销页面但客户端未登录时显示，代替 redirect

#### 提供 Servlet 页面 {#serving-servlet-pages}

HotSpot servlet 可识别 5 种不同的请求类型：

1. **对远程主机的请求**
   - 如果用户已登录且应显示广告，则显示 radvert.html。此页面会重定向到计划显示的广告页面。
   - 如果用户已登录，且未为该用户安排广告，则提供所请求的页面。
   - 如果用户未登录，但目标主机在 walled garden 允许范围内，则也会处理该请求。
   - 如果用户未登录，且目标主机不在 walled garden 允许范围内，则显示 rlogin.html；如果找不到 rlogin.html，则使用 redirect.html 重定向到登录页面。
2. **对 HotSpot 主机上“/”的请求**
   - 如果用户已登录，则显示 rstatus.html；如果找不到 rstatus.html，则使用 redirect.html 重定向到状态页面。
   - 如果用户未登录，则显示 rlogin.html；如果找不到 rlogin.html，则使用 redirect.html 重定向到登录页面。
3. **对“/login”页面的请求**
   - 如果用户已成功登录（或已处于登录状态），则显示 alogin.html；如果找不到 alogin.html，则使用 redirect.html 重定向到最初请求的页面或状态页面（如果未给出原始目标页面）。
   - 如果用户未登录（未提供用户名，且未出现错误消息），则显示 login.html。
   - 如果登录过程失败（提供了错误消息），则显示 flogin.html；如果找不到 flogin.html，则使用 login.html。
   - 如果出现致命错误，则显示 error.html。
4. **对“/status”页面的请求**
   - 如果用户已登录，则显示 status.html。
   - 如果用户未登录，则显示 fstatus.html；如果找不到 fstatus.html，则使用 redirect.html 重定向到登录页面。
5. **对“/logout”页面的请求**
   - 如果用户已登录，则显示 logout.html。
   - 如果用户未登录，则显示 flogout.html；如果找不到 flogout.html，则使用 redirect.html 重定向到登录页面。

**注意：** 如果无法使用路由器 FTP 服务器上存储的页面来满足请求，则显示 Error 404。

自定义 HotSpot 认证页面的外观有很多种方式：

- 这些页面很容易修改。它们存放在路由器的 FTP 服务器上，位于你为相应 HotSpot 服务器配置（server profile）所选的目录中。
- 通过修改客户端发送给 HotSpot servlet 的变量，可以将关键字数量减少到一个（用户名或密码；例如，可将客户端的 MAC 地址用作另一个值），甚至减少到零（许可协议；可使用对所有用户通用的某些预定义值，或将客户端的 MAC 地址用作用户名和密码）。
- 注册可以在其他服务器上进行（例如，能够在服务器上处理信用卡支付）。可以将客户端的 MAC 地址传递给它，这样就不必手动输入该信息。注册完成后，服务器应修改 RADIUS 数据库，使客户端能够在某段时间内登录。

要在 HTML 文件的某个位置插入变量，可使用 $(var\_name) 语法，其中“var\_name”是变量名（不带引号）。此构造可用于任何通过 '/'、'/login'、'/status' 或 '/logout' 访问的 HotSpot HTML 文件，也可用于存储在 HotSpot 服务器上的任何文本或 HTML（.txt、.htm 或 .html）文件（流量计数器除外，它们仅在状态页面可用；**error**、**error-orig**、**chap-id**、**chap-challenge** 和 **popup** 变量也除外，它们仅在登录页面可用）。例如，要显示指向登录页面的链接，可使用以下构造：

```
login

```

#### Variables

所有 Servlet HTML 页面都使用变量来显示用户特定的值。变量名仅出现在 servlet 页面的 HTML 源代码中，HotSpot Servlet 会自动将其替换为相应的值。对于大多数变量，括号中给出了其可能取值的示例。所描述的所有变量在所有 servlet 页面中都有效，但其中一些在访问时可能为空（例如，用户登录前没有 uptime）。

##### 可用变量列表 {#list-of-available-variables}

**注意：** 部分变量使用硬编码的 http URL，如果使用的是 https，可以通过其他方式构造链接，例如对于 $link-status，可以使用 https://$(hostname)/$(target-dir)status

**Common server variables:**

- **hostname** - HotSpot Servlet 的 DNS 名称或 IP 地址（未提供 DNS 名称时）（“[hotspot.example.net](http://hotspot.example.net)”）。
- **identity** - RouterOS 标识名称（“MikroTik”）。
- **login-by** - 用户使用的认证方式。
- **plain-passwd** - 以“yes/no”表示是否允许 HTTP-PAP 登录方式（“no”）。
- **server-address** - HotSpot 服务器地址（“10.5.50.1:80”）。
- **ssl-login** - 以“yes/no”表示访问该 servlet 页面时是否使用了 HTTPS 方式（“no”）。
- **server-name** - HotSpot 服务器名称（在 `/ip/hotspot` 菜单中设置，即 name 属性）。

**Links:**

- **link-login** - 指向登录页面的链接，包含请求的原始 URL（“[http://10.5.50.1/login?dst=http://www.example.com/](http://10.5.50.1/login?dst=http://www.example.com/)”）
- **link-login-only** - 指向登录页面的链接，不包含请求的原始 URL（“[http://10.5.50.1/login](http://10.5.50.1/login)”）
- **link-logout** - 指向注销页面的链接（“[http://10.5.50.1/logout](http://10.5.50.1/logout)”）
- **link-status** - 指向状态页面的链接（“[http://10.5.50.1/status](http://10.5.50.1/status)”）
- **link-orig** - 请求的原始 URL（“[http://www.example.com/](http://www.example.com/)”）

**General client information:**

- **domain** - 用户的域名（“[example.com](http://example.com)”）。
- **interface-name** - 物理 HotSpot 接口名称（对于网桥接口，将返回实际的网桥端口名称）。
- **ip** - 客户端的 IP 地址（“10.5.50.2”）。
- **logged-in** - 用户已登录时为“yes”，否则为“no”（“yes”）。
- **mac** - 用户的 MAC 地址（“01:23:45:67:89:AB”）。
- **trial** - 以“yes/no”表示用户是否有权使用试用时间。如果用户的试用时间已过期，则值为“no”。
- **username** - 用户的名称（“John”）。
- **host-ip** - 来自 `/ip/hotspot/host` 表的客户端 IP 地址。
- **vlan-id** - 表示客户端所连接的 VLAN 接口的 ID。

**User status information:**

- **idle-timeout** - 空闲超时（"20m"，若无则为 ""）。
- **idle-timeout-secs** - 以秒表示的空闲超时（"88"，若无此类超时则为 "0"）。
- **limit-bytes-in** - 发送字节数限制（"1000000"，若无限制则为 "---"）。
- **limit-bytes-out** - 接收字节数限制（"1000000"，若无限制则为 "---"）。
- **refresh-timeout** - 状态页面刷新超时（"1m30s"，若无则为 ""）。
- **refresh-timeout-secs** - 以秒表示的状态页面刷新超时（"90s"，若无则为 "0"）。
- **session-timeout** - 用户的剩余会话时间（"5h"，若无则为 ""）。
- **session-timeout-secs** - 以秒表示的用户剩余会话时间（"3475"，若无此类超时则为 "0"）。
- **session-time-left** - 用户的剩余会话时间（"5h"，若无则为 ""）。
- **session-time-left-secs** - 以秒表示的用户剩余会话时间（"3475"，若无此类超时则为 "0"）。
- **uptime** - 当前会话的运行时间（"10h2m33s"）。
- **uptime-secs** - 以秒表示的当前会话运行时间（"125"）。

**Traffic counters, which are available only on the status page:**

- **bytes-in** - 从用户接收的字节数（"15423"）。
- **bytes-in-nice** - 从用户接收的字节数的友好显示形式（"15423"）。
- **bytes-out** - 发送给用户的字节数（"11352"）。
- **bytes-out-nice** - 发送给用户的字节数的友好显示形式（"11352"）。
- **packets-in** - 从用户接收的数据包数（"251"）。
- **packets-out** - 发送给用户的数据包数（"211"）。
- **remain-bytes-in** - 距离达到 limit-bytes-in 的剩余字节数（"337465"，若无限制则为 "---"）。
- **remain-bytes-out** - 距离达到 limit-bytes-out 的剩余字节数（"124455"，若无限制则为 "---"）。

**其他变量：**

- **session-id** - 上一次请求中 'session-id' 参数的值。
- **var** - 上一次请求中 'var' 参数的值。
- **error** - 出错时的错误消息（"invalid username or password"）。
- **error-orig** - 出错时的原始错误消息（不含从 errors.txt 获取的翻译；"invalid username or password"）。
- **chap-id** - chap ID 的值（"\371"）。
- **chap-challenge** - chap challenge 的值（"\357\015\330\013\021\234\145\245\303\253\142\246\133\175\375\316"）。
- **popup** - 是否弹出复选框（"true" 或 "false"）。
- **advert-pending** - 是否有待显示的广告（"yes" 或 "no"）。
- **http-status** - 允许设置 HTTP 状态码和消息。
- **http-header** - 允许设置 HTTP 标头。

**RADIUS 相关变量：**

- **radius\<id>** - 以文本字符串形式显示由 \<id> 标识的属性（如果使用了 RADIUS 认证；否则为 ""）
- **radius\<id>u** - 以无符号整数形式显示由 \<id> 标识的属性（如果使用了 RADIUS 认证；否则为 "0"）
- **radius\<id>-\<vnd-id>** - 以文本字符串形式显示由 \<id> 和供应商 ID \<vnd-id> 标识的属性（如果使用了 RADIUS 认证；否则为 ""）
- **radius\<id>-\<vnd-id>u** - 以无符号整数形式显示由 \<id> 和供应商 ID \<vnd-id> 标识的属性（如果使用了 RADIUS 认证；否则为 "0"）

##### 使用变量 {#working-with-variables}

这些页面中可以使用 $(if \<var\_name>) 语句。如果 \<var\_name> 的值不是空字符串，则会包含以下内容。它等效于 $(if \<var\_name> != "")。也可以比较是否相等：$(if \<var\_name> == \<value>)。这些语句会一直生效，直到 $(elif \<var\_name>)、$(else) 或 $(endif)。一般情况下，它如下所示：

```
some content, which will always be displayed
$(if username == john)
Hey, your username is john
$(elif username == dizzy)
Hello, Dizzy! How are you? Your administrator.
$(elif ip == 10.1.2.3)
You are sitting at that old computer, which is so slow...
$(elif mac == 00:01:02:03:04:05)
This is an ethernet card, which was stolen few months ago...
$(else)
I don't know who you are, so lets live in peace.
$(endif)
other content, which will always be displayed

```

只会显示这些表达式中的一个。具体显示哪一个，取决于每个客户端对应的这些变量的值。

##### 重定向和自定义标头 {#redirects-and-custom-headers}

```
	$(if http-status == 302)Hotspot login required$(endif)
	$(if http-header == "Location")$(link-redirect)$(endif)

```

**注意：** 尽管上述内容看起来使用了条件表达式 'if'，但实际上它是在将 'http-status' 设置为 '302'，而不是在测试它。变量 'http-header' 也是如此。再次说明，尽管它使用了 'if'，但实际上它是在将变量设置为 'Location'，后接由变量 'link-redirect' 设置的 URL。

例如，当 $(link-redirect) 求值为“[http://192.168.88.1/login](http://192.168.88.1/login)”时，返回给客户端的 HTTP 响应将变为：

```
HTTP/1.0 302 Hotspot login required
<regular HTTP headers>
Location: http://192.168.88.1/login

```

**http-status 语法**：

```
	$(if http-status == XYZ)HTTP_STATUS_MESSAGE$(endif)

```

- *XYZ* - 希望返回的状态码。应为 3 位十进制数字，且第一位不能为 0。
- *HTTP\_STATUS\_MESSAGE* - 希望返回给客户端的任意文本，它将在 HTTP 响应中跟在上述状态码之后。

在任何 HTTP 响应中，它都会位于第一行，如下所示：

```
HTTP/1.0 XYZ HTTP_STATUS_MESSAGE

```

**http-header 语法：**

```
$(if http-header == HTTP_HEADER_NAME)HTTP_HEADER_VALUE$(endif)

```

- *HTTP\_HEADER\_NAME* - 响应中要发送的 HTTP 标头名称
- *HTTP\_HEADER\_VALUE* - 名称为 HTTP\_HEADER\_NAME 的 HTTP 标头值，将在响应中发送

HTTP 响应如下所示：

```
HTTP_HEADER_NAME: HTTP_HEADER_VALUE

```

HTTP\_HEADER\_VALUE 和 HTTP\_STATUS\_MESSAGE 中的所有变量和条件表达式均按常规处理。

如果添加多个同名标头，则只会使用最后一个（先前的将被丢弃）。这样系统便可覆盖常规 HTTP 标头（例如 Content-Type 和 Cache-Control）。

#### 自定义错误消息 {#customizing-error-messages}

所有错误消息都存储在相应 HotSpot servlet 目录下的 errors.txt 文件中。您可以更改这些消息并将其翻译为您的母语。为此，请编辑 errors.txt 文件。您还可以在消息中使用变量。该文件中提供了所有说明。

#### HotSpot 页面的多个版本 {#multiple-versions-of-hotspot-pages}

支持为同一 HotSpot 服务器使用多个 HotSpot 页面集。这些页面集可由用户选择（用于选择语言），也可由 JavaScript 自动选择（用于选择 PDA/常规版 HTML 页面）。

要使用此功能，请在 HotSpot HTML 目录中创建子目录，并将那些有差异的 HTML 文件放入该子目录。例如，要将所有内容翻译成拉脱维亚语，可创建子目录“lv”，并在其中放置已翻译成拉脱维亚语的 login.html、logout.html、status.html、alogin.html、radvert.html 和 errors.txt 文件。如果在所请求的子目录中找不到所请求的 HTML 页面，则将使用主目录中对应的 HTML 文件。主 login.html 文件将包含指向“/lv/login?dst=$(link-orig-esc)”的链接，该链接随后会显示拉脱维亚语版本的登录页面：Latviski。而拉脱维亚语版本将包含指向英语版本的链接：English

引用目录的另一种方式是指定“target”变量：

```
        Latviski
        English

```

选择首选目录（例如“lv”）后，所有指向本地 HotSpot 页面的链接都将包含该路径（例如，$(link-status) = "[http://hotspot.mt.lv/lv/status](http://hotspot.mt.lv/lv/status)"）。因此，如果所有 HotSpot 页面都使用“$(link-xxx)”变量引用链接，则无需再做其他更改——每个客户端将始终停留在所选目录中。

#### Misc

如需使用 HTTP-CHAP 认证方式，需要在登录表单的 **Submit action** 之前引入 **doLogin()** 函数（该函数引用必须已加载的 **md5.js**）。否则，CHAP 登录将失败。

使用 HTTP-CHAP 方式时，发送给 HotSpot 网关的最终密码由以下内容的拼接结果经 MD5 哈希生成：chap-id、用户密码和 chap-challenge（按此顺序）。

如果要在链接中直接使用变量，则必须对其进行相应的转义。例如，在登录页面中，如果用户名为“123&456=1 2”，则 **link** 将无法按预期工作。此时必须使用其转义版本 $(user-esc) 代替 $(user)：**link**。这样，同一用户名将被转换为“123%26456%3D1+2”，这是“123&456=1 2”在 URL 中的有效表示形式。此技巧适用于任何变量，而不仅限于 $(username)。

注销页面有一个布尔参数“erase-cookie”，可将其设为“on”或“true”，以便在注销时删除用户 cookie（这样用户下次打开浏览器时就不会自动登录）。

#### 示例 {#examples}

具备基本的 HTML 语言知识并参考以下示例，即可轻松实现上文所述的想法：

- 要将预定义值作为用户名提供，请在 login.html 中修改：

```
<input type="text" name="username" value="$(username)">

```

改为以下行：

```
<input type="hidden" name="username" value="hsuser">

```

（其中 hsuser 是您提供的用户名）

- 要将预定义值用作密码，请在 login.html 中修改。

```
<input type="password">

```

修改为以下行：

```
<input type="hidden" name="password" value="hspass">

```

（其中 hspass 是您提供的密码）

- 要将客户端的 MAC 地址以下列形式发送到注册服务器：

[https://www.example.com/register.html?mac=XX:XX:XX:XX:XX:XX](https://www.example.com/register.html?mac=XX:XX:XX:XX:XX:XX)

将 login.html 中 Login 按钮的链接改为：

```
https://www.example.com/register.html?mac=$(mac)

```

（应将链接改为指向您自己的服务器）

- 要在用户登录后显示横幅，请在 alogin.html 中相应位置之后添加。

$(if popup == 'true') 添加以下行：

```
open('http://www.example.com/your-banner-page.html', 'my-banner-name','');

```

（应将链接修正为指向要显示的页面）

- 要选择登录后显示的其他页面，请在 login.html 中修改：

```
<input type="hidden" name="dst" value="$(link-orig)">

```

改为以下行：

```
<input type="hidden" name="dst" value="http://www.example.com">

```

（应将链接更正为指向你自己的服务器）

- 要在注销时清除 cookie，请在包含注销链接的页面（例如 status.html）中修改。

```
open('$(link-logout)', 'hotspot_logout', ...

```

改为：

```
open('$(link-logout)?erase-cookie=on', 'hotspot_logout', ...

```

或者，也可以添加以下行：

```
<input type="hidden" name="erase-cookie" value="on">

```

在前一示例之前：

```
<input type="submit" value="log off">

```

##### 外部认证 {#external-authentication}

另一个示例是让 HotSpot 在远程服务器上进行认证（该服务器例如可以处理信用卡扣费）：

- 在 walled-garden 中允许直接访问外部服务器（基于 HTTP 或基于 IP）。
- 修改 HotSpot servlet 的登录页面，使其重定向到外部认证服务器。外部服务器应按需修改 RADIUS 数据库。

以下是将要放到 HotSpot 路由器上的此类登录页示例（该页面重定向到 [https://auth.example.com/login.php](https://auth.example.com/login.php)，请将其替换为外部认证服务器的实际地址）：

```
<html>
<title>...</title>
<body>
<form name="redirect" action="https://auth.example.com/login.php" method="post">
<input type="hidden" name="mac" value="$(mac)">
<input type="hidden" name="ip" value="$(ip)">
<input type="hidden" name="username" value="$(username)">
<input type="hidden" name="link-login" value="$(link-login)">
<input type="hidden" name="link-orig" value="$(link-orig)">
<input type="hidden" name="error" value="$(error)">
</form>
<script language="JavaScript">
<!--
	document.redirect.submit();
//-->
</script>
</body>
</html>
          

```

- 外部服务器可以通过将 HotSpot 客户端重定向回原始的 HotSpot servlet 登录页，并指定正确的用户名和密码，来使其登录。

以下是此类页面的示例（该页面重定向到 [https://hotspot.example.com/login](https://hotspot.example.com/login)，请将其替换为 HotSpot 路由器的实际地址；此外，该页面在登录成功后会显示 [www.mikrotik.com](http://www.mikrotik.com)，请将其替换为所需内容）：

```
<html>
<title>Hotspot login page</title>
<body>
<form name="login" action="https://hotspot.example.com/login" method="post">
<input type="text" name="username" value="demo">
<input type="password" name="password" value="none">
<input type="hidden" name="domain" value="">
<input type="hidden" name="dst" value="http://www.mikrotik.com/">
<input type="submit" name="login" value="log in">
</form>
</body>
</html>
          

```

- Hotspot 会询问 RADIUS 服务器是否允许登录。如果允许，将显示 alogin.html 页面（可对其进行修改以执行任意操作）。如果不允许，将显示 flogin.html（或 login.html）页面，该页面会将客户端重定向回外部认证服务器。

**注意：** 如上述示例所示，可使用 HTTPS 协议和 POST 方法来保护通信安全。

##### HTTP 头部检测 {#http-header-detection}

Hotspot 登录页面可通过 **$(http-header-name);** 访问 HTTP 头部。

例如，可以检查用户代理（或浏览器），如有需要，将返回其他内容而不是常规登录页面。例如，这可用于禁用手机上的自动弹出窗口。

例如，若要为特定 Firefox 移动版用户输出 "SUCCESS" 而非登录页面，可在热点目录中的 **rlogin.html** 页面顶部添加以下行：

```
$(if user-agent == "Mozilla/5.0 (Android; Mobile; rv:40.0) Gecko/40.0 Firefox/40.0" ) 
<HTML><HEAD><TITLE>Success</TITLE></HEAD><BODY>Success</BODY></HTML> 
$(else)
---- regular content of rlogin.html page  ----
$(endif)

```

这将为 Android Firefox 40 用户禁用登录弹窗。

##### 一键登录 {#one-click-login}

可以为无需用户名或密码的场景创建修改后的强制门户，以实现快速一键登录。

你需要执行以下操作：

- 为此用途创建一个用户。例如，用户名为“notsosecretuser”，密码为“notsosecretpass”。
- 将该用户分配到允许指定数量/不限数量同时在线用户的用户配置文件。
- 复制路由器 file 菜单根目录中已生成的原始 hotspot 目录。
- 修改该副本目录的内容。
  - 为此只需修改一个文件，即“login.html”。

Original:

```

  login
      <input style={{width: '80px'}} name="username" type="text" value="$(username)"/>
  
  password
      <input style={{width: '80px'}} name="password" type="password"/>
  
   
      <input type="submit" value="OK" />
  

```

Modified:

```

  login
    <input style={{width: '80px'}} name="username" type="text" value="notsosecretuser"/>
  
  password
    <input style={{width: '80px'}} name="password" type="password" value="notsosecretpass"/>
  
   
    <input type="submit" value="Proceed to Internet!" />
  

```

更改内容：

- - - User 和 Password 的“”字段已隐藏。
    - User 和 Password 两个字段的值均包含预定义值。
    - 将“OK”按钮的 value(name) 改为更合适的值。

- 现在将这个新的 hotspot 文件夹重新上传到路由器，最好使用不同的名称。
- 在 hotspot 服务器配置文件中更改设置，以使用这个新的 html 目录。

```
/ip/hotspot/profile/set (profile number or name) html-directory-override=(dir path/name)

```

### 防火墙自定义设置 {#firewall-customizations}

#### 摘要 {#summary}

除了 `/ip/hotspot` 子菜单本身中显而易见的动态条目（如主机和活动用户）之外，启用 HotSpot 服务时还会在防火墙表中添加一些额外规则。

#### NAT

通过 **`/ip/firewall/nat/print` dynamic** 命令，可以获得类似以下内容（每条规则后附有注释）：

```
 0 D chain=dstnat action=jump jump-target=hotspot hotspot=from-client

```

将针对来自所有 HotSpot 客户端的数据包的所有 HotSpot 相关任务放入单独的链。

```
 1 I chain=hotspot action=jump jump-target=pre-hotspot

```

任何应在 HotSpot 规则生效之前执行的操作，都应放入 pre-hotspot 链。该链完全由管理员控制，不包含系统设置的任何规则，因此会出现无效的跳转规则（因为该链默认没有任何规则）。

```
 2 D chain=hotspot action=redirect to-ports=64872 dst-port=53 protocol=udp 
 3 D chain=hotspot action=redirect to-ports=64872 dst-port=53 protocol=tcp 

```

将所有 DNS 请求重定向到 HotSpot 服务。64872 端口为所有 HotSpot 用户提供 DNS 服务。如果希望 HotSpot 服务器监听其他端口，请以相同方式在此添加规则，并修改 dst-port 属性。

```
 4 D chain=hotspot action=redirect to-ports=64873 hotspot=local-dst dst-port=80
     protocol=tcp

```

将所有 HTTP 登录请求重定向到 HTTP 登录 servlet。64873 是 HotSpot HTTP servlet 端口。

```
 5 D chain=hotspot action=redirect to-ports=64875 hotspot=local-dst dst-port=443
     protocol=tcp

```

将所有 HTTPS 登录请求重定向到 HTTPS 登录 servlet。64875 是 HotSpot HTTPS servlet 端口。

```
 6 D chain=hotspot action=jump jump-target=hs-unauth hotspot=!auth protocol=tcp

```

除来自未授权客户端的 DNS 和登录请求外，所有其他数据包都应通过 hs-unauth 链。

```
 7 D chain=hotspot action=jump jump-target=hs-auth hotspot=auth protocol=tcp

```

而来自已授权客户端的数据包，则通过 hs-auth 链。

```
 8 D ;;; www.mikrotik.com
     chain=hs-unauth action=return dst-address=66.228.113.26 dst-port=80 protocol=tcp

```

在 **hs-unauth** 链中，首先放入的是 `/ip/hotspot/walled-garden/ip` 子菜单中所有影响 TCP 协议的内容（即协议未设置或设置为 TCP 的所有内容）。此处排除 [www.mikrotik.com](http://www.mikrotik.com)，不将其重定向到登录页面。

```
 9 D chain=hs-unauth action=redirect to-ports=64874 dst-port=80 protocol=tcp

```

所有其他 HTTP 请求都会重定向到监听端口 64874 的 Walled Garden 代理服务器。如果 `/ip/hotspot/walled-garden` 菜单中存在针对某个 HTTP 请求的“allow”条目，则该请求会被转发到目标地址。否则，该请求将自动重定向到 HotSpot 登录 servlet（端口 64873）。

```
10 D chain=hs-unauth action=redirect to-ports=64874 dst-port=3128 protocol=tcp 
11 D chain=hs-unauth action=redirect to-ports=64874 dst-port=8080 protocol=tcp 

```

HotSpot 默认假定只有这些端口可用于 HTTP 代理请求。这两个条目用于“捕获”客户端发往未知代理的请求（可在此处为其他端口添加更多规则），即让代理设置未知的客户端也能使用 HotSpot 系统。此功能称为“Universal Proxy”。如果检测到客户端正在使用某个代理服务器，系统会自动为这些数据包打上 HTTP hotspot 标记，以规避未知代理问题，后文将会看到这一点。请注意，所用端口（64874）与规则 #9 中 HTTP 请求使用的端口相同，因此 HTTP 请求和 HTTP 代理请求均由同一段代码处理。

```
12 D chain=hs-unauth action=redirect to-ports=64875 dst-port=443 protocol=tcp

```

HTTPS 代理监听端口 64875。

```
13 I chain=hs-unauth action=jump jump-target=hs-smtp dst-port=25 protocol=tcp

```

SMTP 协议的重定向也可在 HotSpot 配置中定义。若已定义，则会在 hs-smtp 链中放入一条重定向规则。这样做的目的是：SMTP 配置未知的用户能够通过服务提供商（即您）的 SMTP 服务器发送邮件，而不必连接用户在计算机上配置的 [在其原始网络之外可能不可用] SMTP 服务器。该链默认为空，因此该跳转规则无效。

```
14 D chain=hs-auth action=redirect to-ports=64874 hotspot=http protocol=tcp

```

为已授权用户提供 HTTP 代理服务。已认证用户的请求可能需要接受透明代理处理（即“Universal Proxy”技术和广告功能）。对于发往 HotSpot HTTP 代理（监听端口 64874）所检测到的服务器的 HTTP 代理请求，此 HTTP 标记会自动添加，将其作为未知代理服务器的 HTTP 代理请求处理。这样做的目的是：具有某些代理设置的用户会使用 HotSpot 网关，而不是使用用户在计算机上配置的 [在其原始网络之外可能不可用] 代理服务器。当需要向用户展示广告时，以及对于配置文件设置为对其请求进行透明代理的用户所发出的任何 HTTP 请求，也会应用此标记。

```
15 I chain=hs-auth action=jump jump-target=hs-smtp dst-port=25 protocol=tcp

```

为已授权用户提供 SMTP 代理（与规则 #13 相同）。

#### 数据包过滤 {#packet-filtering}

从 **`/ip/firewall/filter/print` dynamic** 命令中，可以获得类似下面的内容（每条规则后附有注释）：

```
 0 D chain=forward action=jump jump-target=hs-unauth hotspot=from-client,!auth

```

任何来自未授权客户端并经过路由器的数据包都会被发送到 **hs-unauth** 链。hs-unauth 实现基于 IP 的 Walled Garden 过滤。

```
 1 D chain=forward action=jump jump-target=hs-unauth-to hotspot=to-client,!auth

```

所有通过路由器到达客户端的内容都会被重定向到另一个名为 **hs-unauth-to** 的链。该链应拒绝发往客户端的未授权请求。

```
 2 D chain=input action=jump jump-target=hs-input hotspot=from-client

```

所有从客户端发往路由器本身的内容都会进入另一个名为 **hs-input** 的链。

```
 3 I chain=hs-input action=jump jump-target=pre-hs-input

```

在处理 [predefined] 动态规则之前，数据包会进入由管理配置控制的 **pre-hs-input** 链；该链默认为空，因此跳转规则处于无效状态。

```
 4 D chain=hs-input action=accept dst-port=64872 protocol=udp 
 5 D chain=hs-input action=accept dst-port=64872-64875 protocol=tcp 

```

允许客户端访问本地认证和代理服务（如前所述）。

```
 6 D chain=hs-input action=jump jump-target=hs-unauth hotspot=!auth

```

来自未授权客户端、发往路由器自身的所有其他流量，都将按照与经过路由器的流量相同的方式处理。

```
 7 D chain=hs-unauth action=return protocol=icmp
 8 D ;;; www.mikrotik.com
     chain=hs-unauth action=return dst-address=66.228.113.26 dst-port=80 protocol=tcp

```

不同于只添加了与 TCP 协议相关的 Walled Garden 条目的 NAT 表，在数据包过滤器中，**hs-unauth** 链会添加到你在 `/ip/hotspot/walled-garden/ip` 菜单中设置的所有内容上。这就是为什么尽管你在 NAT 表中只看到一个条目，这里却有两条规则。

```
 9 D chain=hs-unauth action=reject reject-with=tcp-reset protocol=tcp
10 D chain=hs-unauth action=reject reject-with=icmp-net-prohibited

```

其余未被 Walled Garden 加入白名单的内容都将被拒绝。请注意，此处使用 TCP Reset 来拒绝 TCP 连接。

```
11 D chain=hs-unauth-to action=return protocol=icmp
12 D ;;; www.mikrotik.com
     chain=hs-unauth-to action=return src-address=66.228.113.26 src-port=80 protocol=tcp

```

对于发往客户端的数据包（链 **hs-unauth-to**）也同样执行规则 #7 和 #8 中的操作。

```
13 D chain=hs-unauth-to action=reject reject-with=icmp-host-prohibited

```

使用 ICMP 拒绝消息拒绝所有发往客户端的数据包。
