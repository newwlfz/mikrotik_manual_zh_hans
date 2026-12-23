---
sidebar_key: "cli-reference/ip/hotspot/profile"
sidebar_position: 5
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/profile
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/hotspot/profile 
**类型：** Directory

`/ip/hotspot/profile` 菜单列出服务器配置文件。配置文件保存 HotSpot 服务器共享的设置：登录页面的地址和 DNS 名称、登录方式、HTML 目录以及 RADIUS 设置。请参阅 [HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">默认配置文件。无法删除。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">配置文件名称。</ArgTableRow>
<ArgTableRow arg="hotspot-address" typ="ipAddr">HotSpot 服务的 IP 地址，即登录页面的地址。</ArgTableRow>
<ArgTableRow arg="dns-name" typ="string">登录页面的 DNS 名称。路由器会将该名称解析为 HotSpot 地址并提供给客户端。留空时，登录页面使用 IP 地址。</ArgTableRow>
<ArgTableRow arg="html-directory" typ="file">存放 HotSpot 页面的目录。默认值：`hotspot`；如果路由器的文件列表中有 `flash` 文件夹，则为 `flash/hotspot`。</ArgTableRow>
<ArgTableRow arg="html-directory-override" typ="file">存放自定义 HotSpot 页面的目录。如果已设置该目录且目录存在，则使用该目录而不使用 `html-directory`。在文件列表中有 `flash` 文件夹的路由器上，请将目录放在 `flash` 中，并在路径中包含该文件夹，例如 `flash/hs-custom`：`flash` 之外的文件在重启后会丢失。</ArgTableRow>
<ArgTableRow arg="install-hotspot-queue" typ="bool">是否为此配置文件的每个服务器的 HotSpot 接口创建动态简单队列。该队列使用 `hotspot-default` 队列类型。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="rate-limit" typ="string">速率限制格式为 `rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority] [rx-rate-min[/tx-rate-min]]]]]`。`rx` 是路由器从用户接收的速率（上传），`tx` 是路由器向用户发送的速率（下载）。例如，`512k/2M` 将上传限制为 512 kbps，下载限制为 2 Mbps。该限制适用于使用此配置文件的所有服务器的全部用户。</ArgTableRow>
<ArgTableRow arg="http-proxy" typ="composite { address: ipAddr
, port: num [0 .. 65535]
 }">用于客户端 HTTP 请求的代理服务器的地址和端口。`0.0.0.0:0` 表示不使用代理。</ArgTableRow>
<ArgTableRow arg="smtp-server" typ="ipAddr">客户端的 SMTP 连接（TCP 端口 25）重定向到的服务器。`0.0.0.0` 表示不重定向。</ArgTableRow>
<ArgTableRow arg="login-by" typ="ubit (mac, cookie, http-chap, https, http-pap, trial, mac-cookie)">
使用此配置文件接受的服务器所支持的登录方式。默认值：`cookie,http-chap`。
- `http-chap` - 在登录页面上输入用户名和密码；密码以带质询的 MD5 哈希形式发送
- `http-pap` - 在登录页面上输入用户名和密码；密码以明文形式发送
- `https` - 通过 HTTPS 在登录页面上输入用户名和密码；需要 `ssl-certificate`
- `cookie` - 使用先前登录产生的浏览器 cookie 自动登录
- `mac` - 当存在以设备 MAC 地址为名称的用户时自动登录
- `mac-cookie` - 根据先前登录过的设备的 MAC 地址自动登录
- `trial` - 无需账号即可在限定时间内登录
</ArgTableRow>
<ArgTableRow arg="mac-auth-mode" typ="enum (mac-as-username | mac-as-username-and-password) { mac-as-username:0, mac-as-username-and-password:1 }">`mac` 登录所发送的内容：`mac-as-username` - 将 MAC 地址作为用户名，密码为 `mac-auth-password`；`mac-as-username-and-password` - MAC 地址同时用作用户名和密码。</ArgTableRow>
<ArgTableRow arg="mac-auth-password" typ="string">`mac` 登录所用的密码。当 RADIUS 服务器拒绝密码为空的用户时使用。</ArgTableRow>
<ArgTableRow arg="http-cookie-lifetime" typ="time">`cookie` 登录方式的 cookie 有效期。默认值：`3d`。</ArgTableRow>
<ArgTableRow arg="ssl-certificate" typ="enum (none) { none:0 }">`https` 登录方法使用的证书。该证书必须对配置文件的 `dns-name` 有效。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="split-user-domain" typ="bool">是否将以 `user@domain` 或 `domain\user` 形式给出的用户名拆分为用户名和域。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="trial-uptime-limit" typ="time">试用用户可以访问的时长。默认值：`30m`。</ArgTableRow>
<ArgTableRow arg="trial-uptime-reset" typ="time">设备可以再次使用试用功能所需等待的时间。默认值：`1d`。</ArgTableRow>
<ArgTableRow arg="trial-user-profile" typ="enum ()">用于试用用户的 `/ip/hotspot/user/profile` 用户配置。默认：`default`。</ArgTableRow>
<ArgTableRow arg="use-radius" typ="bool">是否对不在 `/ip/hotspot/user` 中的用户在 RADIUS 服务器上进行认证。服务器在 `/radius` 中设置，`service=hotspot`。默认：`no`。</ArgTableRow>
<ArgTableRow arg="radius-accounting" typ="bool">是否将会话的计费记录发送到 RADIUS 服务器。默认：`yes`。</ArgTableRow>
<ArgTableRow arg="radius-interim-update" typ="alt { symbolic-names: enum (received) { received:0 }
, time-interval: time
 }">计费更新的间隔。`received` - 使用 RADIUS 服务器发送的间隔。</ArgTableRow>
<ArgTableRow arg="nas-port-type" typ="enum (ethernet | cable | wireless-802.11) { ethernet:15, cable:17, wireless-802.11:19 }">发送到 RADIUS 服务器的 NAS-Port-Type 属性值。默认：`wireless-802.11`。</ArgTableRow>
<ArgTableRow arg="radius-default-domain" typ="string">此配置文件的 RADIUS 请求所使用的域。将其设置为与 `/radius` 中服务器的 `domain` 相同的值，以便为该配置文件使用单独的 RADIUS 服务器。该配置文件的所有登录都会发送到该服务器，即使名称属于其他域也是如此。名称按用户输入的原样发送，域则包含在 MS-CHAP-Domain 和 Mikrotik-Realm 属性中。</ArgTableRow>
<ArgTableRow arg="radius-location-id" typ="string">发送到 RADIUS 服务器的 WISPr-Location-ID 属性值。</ArgTableRow>
<ArgTableRow arg="radius-location-name" typ="string">发送到 RADIUS 服务器的 WISPr-Location-Name 属性值。</ArgTableRow>
<ArgTableRow arg="radius-mac-format" typ="enum (XX:XX:XX:XX:XX:XX | XXXX:XXXX:XXXX | XXXXXX:XXXXXX | XX-XX-XX-XX-XX-XX | XXXXXX-XXXXXX | XXXXXXXXXXXX | XX XX XX XX XX XX) { XX:XX:XX:XX:XX:XX:0, XXXX:XXXX:XXXX:1, XXXXXX:XXXXXX:2, XX-XX-XX-XX-XX-XX:3, XXXXXX-XXXXXX:4, XXXXXXXXXXXX:5, XX XX XX XX XX XX:6 }">RADIUS 请求中客户端 MAC 地址的格式。默认值：`XX:XX:XX:XX:XX:XX`。</ArgTableRow>
</ArgTable>
