---
sidebar_key: "cli-reference/ip/hotspot/user/profile"
sidebar_position: 1
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/user/profile
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/user/profile 
**类型：** 目录

`/ip/hotspot/user/profile` 菜单列出用户配置文件。配置文件包含用户共享的设置：速率限制、超时时间、设备数量、地址列表以及登录和注销脚本。请参阅 [HotSpot](../../../../authentication-authorization-accounting/hotspot-captive-portal.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">默认配置文件。无法删除。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">配置文件名称。</ArgTableRow>
<ArgTableRow arg="address-pool" typ="enum (none) { none:0 }">HotSpot 地址转换中，该配置文件的用户获取地址所使用的 IP 地址池。默认：`none`。</ArgTableRow>
<ArgTableRow arg="session-timeout" typ="time">用户被注销前的时间。用户可再次登录。`0s` - 无限制。</ArgTableRow>
<ArgTableRow arg="idle-timeout" typ="super { idle-timeout: alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }
 }">已登录用户无流量持续的时间，超过该时间后用户被注销。默认：`none`。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="super { keepalive-timeout: alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }
 }">已登录用户的设备可处于不可达状态的时间，超过该时间后用户被注销。默认：`2m`。</ArgTableRow>
<ArgTableRow arg="status-autorefresh" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }">状态页面的刷新间隔。默认值：`1m`。</ArgTableRow>
<ArgTableRow arg="shared-users" typ="enum (unlimited) { unlimited:0 }">允许使用同一用户名同时登录的设备数量。默认值：`1`。</ArgTableRow>
<ArgTableRow arg="add-mac-cookie" typ="bool">是否为该配置文件的用户创建 MAC cookie，用于 `mac-cookie` 登录方式。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="mac-cookie-timeout" typ="time">MAC cookie 的有效期。默认值：`3d`。</ArgTableRow>
<ArgTableRow arg="rate-limit" typ="string">速率限制的格式为 `rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority] [rx-rate-min[/tx-rate-min]]]]]`。`rx` 是路由器从用户接收的速率（上传），`tx` 是路由器向用户发送的速率（下载）。例如，`512k/2M` 将上传限制为 512 kbps，下载限制为 2 Mbps。路由器会为每个已登录用户创建一条带有此限制的动态简单队列。</ArgTableRow>
<ArgTableRow arg="insert-queue-before" typ="super { queue: enum (bottom | first) { bottom:0xffffffff, first:0 }
 }">用户动态简单队列在队列列表中的位置：`first`、`bottom`，或某个队列的名称（该队列将位于其后）。</ArgTableRow>
<ArgTableRow arg="parent-queue" typ="super { queue: enum (none) { none:0 }
 }">用户动态简单队列的父级。默认：`none`。</ArgTableRow>
<ArgTableRow arg="queue-type" typ="super { queue: enum
 }">用户动态简单队列的队列类型。</ArgTableRow>
<ArgTableRow arg="address-list" typ="multi { address-list: string
 }">防火墙地址列表，每个已登录用户的地址都会添加到此列表。</ArgTableRow>
<ArgTableRow arg="incoming-filter" typ="string">该 profile 用户的出站数据包所使用的防火墙过滤链。添加一条从 `hotspot` 链跳转到此链的规则。</ArgTableRow>
<ArgTableRow arg="outgoing-filter" typ="string">发往该 profile 用户的防火墙过滤链。添加一条从 `hotspot` 链跳转到此链的规则。</ArgTableRow>
<ArgTableRow arg="incoming-packet-mark" typ="string">该 profile 用户的数据包标记。</ArgTableRow>
<ArgTableRow arg="outgoing-packet-mark" typ="string">用于发往该配置文件用户的数据包的数据包标记。</ArgTableRow>
<ArgTableRow arg="on-login" typ="alt { script: string
 }">当该配置文件的用户登录时运行的脚本。可以使用变量 `$user`、`$username`、`$address`、`$"mac-address"` 和 `$interface`。</ArgTableRow>
<ArgTableRow arg="on-logout" typ="alt { script: string
 }">当该配置文件的用户登出时运行的脚本。除 `on-login` 变量外，还可以使用 `$cause`、`$"uptime-secs"`、`$"bytes-in"`、`$"bytes-out"`、`$"bytes-total"`、`$"packets-in"`、`$"packets-out"` 和 `$"packets-total"`。</ArgTableRow>
<ArgTableRow arg="transparent-proxy" typ="bool">是否通过 HotSpot 代理发送该配置文件中已登录用户的 HTTP 请求。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="open-status-page" typ="enum (http-login | always)">登录后何时打开状态页面：`always` - 使用 `mac` 登录后也打开；`http-login` - 仅在登录页面完成登录后打开。</ArgTableRow>
<ArgTableRow arg="advertise" typ="bool">是否向该配置文件的用户显示广告页面。默认：`no`。</ArgTableRow>
<ArgTableRow arg="advertise-url" typ="multi { url: string
 }">广告页面的 URL。显示完最后一个后，列表重新开始。</ArgTableRow>
<ArgTableRow arg="advertise-interval" typ="multi { time-interval: time
 }">广告之间的间隔时间。列表结束后，使用最后一个值。</ArgTableRow>
<ArgTableRow arg="advertise-timeout" typ="alt { symbolic-names: enum (immediately | never) { immediately:0, never:0xffffffff }
, time-interval: time
 }">用户网络访问被阻止前等待广告展示的时间：一个时间值、`immediately` 或 `never`。</ArgTableRow>
</ArgTable>
