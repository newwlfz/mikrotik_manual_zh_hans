---
sidebar_key: "authentication-authorization-accounting/hotspot-captive-portal/hotspot-customisation"
sidebar_position: 1
title: "Hotspot 自定义"
description: "自定义 HotSpot 登录、状态和注销页面：页面文件的位置、如何使用自己的目录、页面可使用的变量和条件、错误消息、翻译，以及一键登录和外部认证等示例。"
tags:
  - 'hotspot'
  - 'servlet-pages'
  - 'radius'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/hotspot-customisation
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T12:44:42.589Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "Hotspot 自定义"
---

[HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal) 向用户显示的页面是路由器上的 HTML 文件。你可以编辑这些页面，也可以为每个 HotSpot 服务器配置文件分别指定一套页面。页面中包含变量，例如 `$(username)`；路由器在提供页面时，会将变量替换为对应的值。

## 页面所在位置 {#where-the-pages-are}

带有 HotSpot 服务器的路由器，其文件中包含 `hotspot` 目录，其中存放默认页面。如果路由器的文件列表中包含 `flash` 文件夹，则该目录为 `flash/hotspot`。在 `/ip/hotspot/profile` 中，服务器配置文件的 `html-directory` 设置指向该目录。

要创建自定义页面：

1. 将路由器文件中的 `hotspot` 目录下载到计算机，例如使用 WinBox、SFTP 或 FTP。
2. 编辑页面。请使用文本编辑器：HTML 编辑器可能会删除变量以及 HotSpot 所需的其他部分。
3. 以其他名称将目录上传到路由器，例如 `hs-custom`。如果路由器的文件列表中有 `flash` 文件夹，请将目录上传到 `flash` 中：该文件夹之外的文件在重启后会丢失。请参阅 [Files](/docs/system-information-and-utilities/files)。
4. 在服务器配置文件中设置该目录：

   ```ros
   /ip/hotspot/profile/set hsprof1 html-directory-override=hs-custom
   ```

   对于位于 `flash` 文件夹中的目录，请在路径中包含该文件夹，即 `html-directory-override=flash/hs-custom`。

打开登录页面 `http://hotspot.lan/login` 以检查结果。如果 `html-directory-override` 中的目录不存在，HotSpot 将使用 `html-directory` 中的页面。

要将默认页面恢复到服务器的 `html-directory` 中（例如在修改导致登录页面损坏之后），请运行：

```ros
/ip/hotspot/reset-html hotspot1
```

## 页面 {#pages}

用户看到的页面：

- **redirect.html** - 将用户重定向到另一个 URL，例如登录页面。
- **login.html** - 登录页面，要求输入用户名和密码。该页面接受以下参数：
  - **username** - 用户名。
  - **password** - 明文密码（`http-pap` 和 `https` 登录），或 chap-id 变量、密码和 CHAP 质询的 MD5 哈希（`http-chap` 登录）。对于试用用户，此值用作电子邮件地址。
  - **dst** - 用户在重定向之前请求的 URL。登录成功后会打开该 URL。
  - **popup** - 登录成功后是否在弹出窗口中打开状态页面。
  - **radius\<id>** - 以文本字符串形式，将带有此 ID 的属性发送到 RADIUS 服务器。仅在使用 RADIUS 认证时。
  - **radius\<id>u** - 同上，作为无符号整数。
  - **radius\<id>-\<vnd-id>** - 以文本字符串形式，将带有此 ID 和厂商 ID 的属性发送到 RADIUS 服务器。
  - **radius\<id>-\<vnd-id>u** - 同上，作为无符号整数。
- **md5.js** - 用于计算密码 MD5 哈希的 JavaScript，供 `http-chap` 登录方式使用。
- **alogin.html** - 登录成功后显示。该页面在弹出窗口中打开状态页面，并将浏览器重定向到用户请求的页面。
- **status.html** - 包含会话统计信息和注销按钮的状态页面。该页面还会打开广告。
- **logout.html** - 注销后显示，包含已结束会话的统计信息。该页面接受以下参数：
  - **erase-cookie** - `on` 或 `true` 会在注销时删除用户的 cookie，这样浏览器下次就不会自动登录。
- **error.html** - 在发生致命错误时显示。
- **errors.txt** - 错误消息的文本。

用于实现更多控制的页面。如果此类页面不存在，HotSpot 会使用其描述中指定的页面：

- **rlogin.html** - 将未登录用户从请求的 URL 重定向到登录页。默认页面返回 HTTP 状态码 302。
- **rstatus.html** - 将请求 HotSpot 地址的已登录用户重定向到状态页。不在默认集合中；使用 `redirect.html`。
- **radvert.html** - 将用户重定向到应展示的广告。
- **flogin.html** - 登录失败后代替 `login.html` 显示。不在默认集合中；使用 `login.html`。
- **fstatus.html** - 未登录用户请求状态页时显示。不在默认集合中；使用 `redirect.html`。
- **flogout.html** - 未登录用户请求注销页时显示。不在默认集合中；使用 `redirect.html`。

`xml` 子目录存放 WISPr 客户端的页面，这些客户端无需浏览器即可登录。

### 显示哪个页面 {#which-page-is-shown}

HotSpot 处理五类请求：

1. **对远程主机的请求**
   - 用户已登录且应显示广告：`radvert.html`，该页面重定向到广告。
   - 用户已登录且无需显示广告：所请求的页面。
   - 用户未登录且主机在 Walled Garden 允许列表中：所请求的页面。
   - 用户未登录且主机不在允许列表中：`rlogin.html`，或使用 `redirect.html` 重定向到登录页面。
2. **对 HotSpot 地址上 `/` 的请求**
   - 用户已登录：`rstatus.html`，或使用 `redirect.html` 重定向到状态页面。
   - 用户未登录：`rlogin.html`，或使用 `redirect.html` 重定向到登录页面。
3. **对 `/login` 的请求**
   - 登录成功，或用户已登录：`alogin.html`，或使用 `redirect.html` 重定向到所请求的页面或状态页面。
   - 未发送用户名：`login.html`。
   - 登录失败：`flogin.html`，或带错误消息的 `login.html`。
   - 致命错误：`error.html`。
4. **对 `/status` 的请求**
   - 用户已登录：`status.html`。
   - 用户未登录：`fstatus.html`，或使用 `redirect.html` 重定向到登录页面。
5. **对 `/logout` 的请求**
   - 用户已登录：`logout.html`。
   - 用户未登录：`flogout.html`，或使用 `redirect.html` 重定向到登录页面。

## Variables

要在页面中插入值，请写入 `$(name)`，其中 `name` 是变量的名称。路由器会替换以 `/`、`/login`、`/status` 和 `/logout` 请求的页面中的变量，以及该目录中其他文本和 HTML 文件（`.txt`、`.htm`、`.html`）中的变量。例如，指向登录页面的链接：

```html
login
```

对于地址为 192.168.88.254、请求了 `http://example.com/` 的客户端，在 DNS 名称为 `hotspot.lan` 的 HotSpot 上，页面的这一行：

```text
ip=$(ip) mac=$(mac) link-login=$(link-login)
```

将作为以下内容提供：

```text
ip=192.168.88.254 mac=52:54:09:80:02:01 link-login=http://hotspot.lan/login?dst=http%3A%2F%2Fexample.com%2F
```

每个变量也都有带 `-esc` 后缀的形式，例如 `$(mac-esc)`。该形式会转义以便在 URL 中使用：`52:54:09:80:02:01` 变为 `52%3A54%3A09%3A80%3A02%3A01`。将变量放入链接时请使用该形式。例如，当用户名为 `123&456=1 2` 时，`` 会失效；使用 `$(mac-esc)` 和 `$(username-esc)` 后，用户名会以 `123%26456%3D1+2` 发送。

部分链接使用 `http://` URL。如需使用 HTTPS，请自行构建链接，例如使用 `https://$(hostname)/$(target-dir)status` 而不是 `$(link-status)`。

### Server

- **hostname** - HotSpot 的 DNS 名称；若未设置 DNS 名称，则为其 IP 地址（`hotspot.lan`）。
- **identity** - 路由器的 identity（`MikroTik`）。
- **login-by** - 用户使用的登录方式。
- **plain-passwd** - 若启用了 `http-pap` 登录方式则为 `yes`，否则为 `no`。
- **server-address** - HotSpot 服务器的地址和端口（`192.168.88.1:80`）。
- **ssl-login** - 若页面通过 HTTPS 请求则为 `yes`，否则为 `no`。
- **server-name** - `/ip/hotspot` 中 HotSpot 服务器的名称（`hotspot1`）。

### 链接 {#links}

- **link-login** - 登录页面，包含请求的 URL（`http://hotspot.lan/login?dst=http%3A%2F%2Fexample.com%2F`）。
- **link-login-only** - 登录页面，不包含请求的 URL（`http://hotspot.lan/login`）。
- **link-logout** - 注销页面（`http://hotspot.lan/logout`）。
- **link-status** - 状态页面（`http://hotspot.lan/status`）。
- **link-orig** - 用户请求的 URL（`http://example.com/`）。
- **link-redirect** - 页面将用户重定向到的 URL。
- **link-advert** - 应展示的广告。

### 客户端 {#client}

- **domain** - 用户的域名（`example.com`）。
- **interface-name** - HotSpot 接口的名称（`bridge`）。
- **ip** - 客户端的 IP 地址（`192.168.88.254`）。
- **logged-in** - 若用户已登录则为 `yes`，否则为 `no`。
- **mac** - 客户端的 MAC 地址（`52:54:09:80:02:01`）。
- **trial** - 若用户可使用试用访问则为 `yes`，否则为 `no`。
- **username** - 用户的名称（`anna`）。
- **host-ip** - 客户端在 `/ip/hotspot/host` 中的 IP 地址。
- **vlan-id** - 客户端所连接的 VLAN 接口的 ID。

### 会话 {#session}

- **idle-timeout** - 空闲超时（`20m`，若无则为空）。
- **idle-timeout-secs** - 以秒表示的空闲超时（`88`，若无则为 `0`）。
- **limit-bytes-in** - 用户可发送的字节数上限（`1000000`，若无则为 `---`）。
- **limit-bytes-out** - 用户可接收的字节数上限（`1000000`，若无则为 `---`）。
- **refresh-timeout** - 状态页面的刷新间隔（`1m30s`，若无则为空）。
- **refresh-timeout-secs** - 以秒表示的状态页面刷新间隔（`90`，若无则为 `0`）。
- **session-timeout**、**session-time-left** - 剩余会话时间（`5h`，若无则为空）。
- **session-timeout-secs**、**session-time-left-secs** - 以秒表示的剩余会话时间（`3475`，若无则为 `0`）。
- **uptime** - 自登录以来的时间（`10h2m33s`）。
- **uptime-secs** - 以秒表示的自登录以来的时间（`125`）。

### 流量计数器 {#traffic-counters}

这些变量仅在状态页面和注销页面上有值：

- **bytes-in** - 从用户接收的字节数（`15423`）。
- **bytes-in-nice** - 同上，以可读形式表示。
- **bytes-out** - 发送给用户的字节数（`11352`）。
- **bytes-out-nice** - 同上，以可读形式表示。
- **packets-in** - 从用户接收的数据包数（`251`）。
- **packets-out** - 发送给用户的数据包数（`211`）。
- **remain-bytes-in** - 达到 `limit-bytes-in` 前剩余的字节数（`337465`，无限制时为 `---`）。
- **remain-bytes-out** - 达到 `limit-bytes-out` 前剩余的字节数（`124455`，无限制时为 `---`）。
- **remain-bytes-total** - 达到 `limit-bytes-total` 前剩余的字节数。

### Other

- **session-id** - 上一次请求的 `session-id` 参数值。
- **var** - 上一次请求的 `var` 参数值。
- **error** - 错误消息，发生失败时显示（`invalid username or password`）。仅出现在登录页面。
- **error-orig** - 原始错误消息，即被 `errors.txt` 中的文本替换前的消息。仅出现在登录页面。
- **chap-id** - CHAP ID（`\371`）。仅出现在登录页面。
- **chap-challenge** - CHAP 质询值（`\357\015\330\013\021\234\145\245\303\253\142\246\133\175\375\316`）。仅出现在登录页面。
- **popup** - `true` 或 `false`：是否打开状态弹出窗口。仅出现在登录页面。
- **advert-pending** - 如果应显示广告则为 `yes`，否则为 `no`。
- **http-status** - 设置 HTTP 状态码和消息，如 HTTP 状态和标头部分所述。
- **http-header** - 设置 HTTP 标头。

### RADIUS

- **radius\<id>** - 以文本字符串形式表示此 ID 的属性。未使用 RADIUS 认证时为空。
- **radius\<id>u** - 以无符号整数形式表示此 ID 的属性。未使用 RADIUS 认证时为 `0`。
- **radius\<id>-\<vnd-id>** - 以文本字符串形式表示此 ID 和供应商 ID 的属性。
- **radius\<id>-\<vnd-id>u** - 以无符号整数形式表示此 ID 和供应商 ID 的属性。

### 请求头 {#request-headers}

页面可以通过 `$(header-name)` 读取请求的 HTTP 头。例如，`$(user-agent)` 是用户的浏览器。本页最后一个示例使用了它。

## Conditions

只有当条件为真时，页面才会显示其部分内容：

- `$(if name)` - 如果变量不为空，则为真。
- `$(if name == value)` 和 `$(if name != value)` - 将变量与值进行比较。
- `$(elif name == value)`、`$(else)` 和 `$(endif)` 用于继续和结束条件。

```html
some content, which is always displayed
$(if username == john)
Hey, your username is john
$(elif username == dizzy)
Hello, Dizzy! How are you? Your administrator.
$(elif ip == 10.1.2.3)
You are sitting at that old computer, which is so slow...
$(elif mac == 00:01:02:03:04:05)
This is an ethernet card, which was stolen few months ago...
$(else)
I don't know who you are, so let's live in peace.
$(endif)
other content, which is always displayed
```

仅显示其中一个部分：即条件为真的第一个部分。

## HTTP 状态和响应头 {#http-status-and-headers}

有两个变量虽然写成条件，但实际是用于设置，而不是进行测试。`http-status` 设置 HTTP 响应的状态行，`http-header` 添加一个响应头。默认的 `rlogin.html` 以以下行开头：

```html
$(if http-status == 302)Hotspot login required$(endif)
$(if http-header == "Location")$(link-redirect)$(endif)
```

如果 `$(link-redirect)` 为 `http://192.168.88.1/login`，则返回给客户端的响应以以下内容开头：

```text
HTTP/1.0 302 Hotspot login required
<regular HTTP headers>
Location: http://192.168.88.1/login
```

语法：

```html
$(if http-status == XYZ)HTTP_STATUS_MESSAGE$(endif)
$(if http-header == HTTP_HEADER_NAME)HTTP_HEADER_VALUE$(endif)
```

- `XYZ` - 状态码：三位数字，第一位不为 0。
- `HTTP_STATUS_MESSAGE` - 状态码之后的文本。
- `HTTP_HEADER_NAME` 和 `HTTP_HEADER_VALUE` - 标头的名称和值。

消息和标头值中的变量与条件按常规方式处理。如果多次添加相同的标头，则使用最后一个。这样页面就可以替换常规标头，例如 `Content-Type` 或 `Cache-Control`。

## 错误消息 {#error-messages}

错误消息的文本位于该目录的 `errors.txt` 文件中。编辑该文件即可更改或翻译这些文本。该文件对每条消息进行说明，并且消息中可以使用变量。例如，以下行：

```text
invalid-username = wrong name or password for $(username) from $(ip)
```

在登录失败后，登录页面上会显示“wrong name or password for anna from 192.168.88.253”。

## 页面的多个版本 {#several-versions-of-the-pages}

一个 HotSpot 服务器可以有多套页面，例如每种语言对应一套。在 HTML 目录中创建子目录，并将有差异的页面放入其中。对于拉脱维亚语版本，创建 `lv` 子目录，并在其中放入翻译后的 `login.html`、`logout.html`、`status.html`、`alogin.html`、`radvert.html` 和 `errors.txt`。不在子目录中的页面将从主目录中获取。

用户通过链接选择版本。在主 `login.html` 中：

```html
Latviski
```

以及在拉脱维亚语 `login.html` 中：

```html
English
```

`target` 参数也会选择子目录：

```html
Latviski
English
```

用户选择版本后，链接变量会包含其路径，例如 `$(link-status)` 为 `http://hotspot.lan/lv/status`。如果页面中的所有链接都使用 `$(link-...)` 变量，用户就会保持在所选版本中。

## 示例 {#examples}

这些示例会更改默认页面。它们引用的行来自默认的 `login.html`：

```html
<form name="login" action="$(link-login-only)" method="post" $(if chap-id) onSubmit="return doLogin()" $(endif)>
    <input type="hidden" name="dst" value="$(link-orig)" />
    <input type="hidden" name="popup" value="true" />
    ...
    <input name="username" type="text" value="$(username)" placeholder="Username" />
    ...
    <input name="password" type="password" placeholder="Password" />
    ...
    <input type="submit" value="Connect" />
</form>
```

使用 `http-chap` 登录方式时，表单会调用 `doLogin()` 函数，该函数使用 `md5.js` 对密码以及 `$(chap-id)` 和 `$(chap-challenge)` 进行哈希。请在你自己的登录页面中保留该函数和 `onSubmit` 属性，否则 CHAP 登录会失败。

### 更改颜色 {#change-the-colours}

默认页面有三套颜色。要选择另一套，请将页面的 `<body>` 标签更改为以下之一：

```html
<body class="lite">
<body class="dark">
```

### 使用固定的用户名或密码 {#use-a-fixed-user-name-or-password}

要让每个用户都使用同一用户名登录，请将用户名字段替换为隐藏字段：

```html
<input name="username" type="hidden" value="hsuser" />
```

要使用固定密码，请对密码字段执行相同操作：

```html
<input name="password" type="hidden" value="hspass" />
```

### One-click login

当用户名和密码都固定时，登录页面只需一个按钮：

1. 为此用途创建一个用户，并创建一个用户配置文件，将 `shared-users` 设置为可同时登录的设备数量：

   ```ros
   /ip/hotspot/user/profile/add name=open shared-users=unlimited
   /ip/hotspot/user/add name=guest password=guest profile=open
   ```

2. 在 `login.html` 的副本中，将用户名和密码字段连同其 `<label>` 元素替换为隐藏字段，并更改按钮文本：

   ```html
   <input name="username" type="hidden" value="guest" />
   <input name="password" type="hidden" value="guest" />
   <input type="submit" value="Proceed to Internet!" />
   ```

3. 将存放更改后页面的目录设置为服务器配置文件的 `html-directory-override`。

### 在每个 HotSpot 服务器上显示不同的文本 {#show-a-different-text-on-each-hotspot-server}

同一套页面可为多个 HotSpot 服务器提供服务。请在条件中使用服务器名称：

```html
$(if server-name == hotspot1)
Welcome to the lobby network
$(else)
Welcome to the conference network
$(endif)
```

### 向用户显示会话值 {#show-the-session-values-to-the-user}

状态页面可显示任意会话变量。默认 `status.html` 中的以下表格行仅向设有时间限制的用户显示剩余时间：

```html
$(if session-time-left)
    Connected / left$(uptime) / $(session-time-left)
$(else)
    Connected$(uptime)
$(endif)
```

### 登录后打开另一页面 {#open-another-page-after-login}

登录后，浏览器会打开 `dst` 字段中的 URL，也就是用户请求的页面。若要改为打开你自己的页面，请修改 `login.html` 中的以下行：

```html
<input type="hidden" name="dst" value="$(link-orig)" />
```

to:

```html
<input type="hidden" name="dst" value="http://www.example.com" />
```

### 登录后显示横幅 {#show-a-banner-after-login}

在 `alogin.html` 中，在 `$(if popup == 'true')` 这一行之后添加：

```html
open('http://www.example.com/your-banner-page.html', 'my-banner-name','');
```

### 将 MAC 地址发送到注册服务器 {#send-the-mac-address-to-a-registration-server}

要将用户连同其设备的 MAC 地址一起引导至注册页面，请添加指向 `login.html` 的链接：

```html
Register
```

在 walled garden 中放行注册服务器，以便用户在登录前打开它。

### 注销时删除 Cookie {#remove-the-cookie-on-logout}

状态页面通过以下行打开注销页面：

```html
open('$(link-logout)', 'hotspot_logout', ...
```

要在用户注销时删除其 cookie，请将其改为：

```html
open('$(link-logout)?erase-cookie=on', 'hotspot_logout', ...
```

或将此字段添加到页面的注销表单中：

```html
<input type="hidden" name="erase-cookie" value="on">
```

### 外部认证 {#external-authentication}

登录页面可以位于另一台服务器上，例如放在一台先完成支付再授予访问权限的服务器上：

1. 允许访问围墙花园（walled garden）中的外部服务器。
2. 更改 HotSpot 的登录页面，使其重定向到外部服务器。外部服务器会按需修改 RADIUS 数据库。
3. 外部服务器把浏览器送回 HotSpot 的登录页面，并携带用户名和密码，以此完成用户登录。

HotSpot 路由器上的这个登录页面会重定向到 `https://auth.example.com/login.php`。请将其替换为你的服务器地址：

```html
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

外部服务器上的这个页面会把用户送回 HotSpot。请将 `https://hotspot.example.com/login` 替换为你的 HotSpot 路由器地址，并将 `http://www.mikrotik.com/` 替换为登录后要打开的页面：

```html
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

HotSpot 会向 RADIUS 服务器询问是否允许登录。如果允许登录，则显示 `alogin.html`。如果不允许，则显示 `flogin.html` 或 `login.html`，这两个页面会把用户送回外部服务器。

外部页面会按原样发送密码，因此服务器配置需要使用 `https` 或 `http-pap` 登录方式。否则，登录会失败，并提示消息“web browser did not send challenge response”。如这些示例所示，请使用 HTTPS 和 POST 方法保护密码。

### 对单个浏览器返回不同响应 {#answer-differently-to-one-browser}

页面可以检查请求头，并返回其他内容而不是常规页面。例如，`rlogin.html` 顶部的以下几行会向某个浏览器返回“Success”，而不是将其重定向到登录页面：

```html
$(if user-agent == "Mozilla/5.0 (Android; Mobile; rv:40.0) Gecko/40.0 Firefox/40.0" )
<HTML><HEAD><TITLE>Success</TITLE></HEAD><BODY>Success</BODY></HTML>
$(else)
---- regular content of rlogin.html page  ----
$(endif)
```

该浏览器不再自行打开登录页面。
