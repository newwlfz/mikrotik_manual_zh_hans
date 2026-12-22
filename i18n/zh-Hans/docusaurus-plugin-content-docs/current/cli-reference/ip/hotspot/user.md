---
sidebar_key: "cli-reference/ip/hotspot/user"
title: "user"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/user
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/user
**类型：** 目录

`/ip/hotspot/user` 菜单列出由路由器自身的 HotSpot 进行认证的用户，并显示其限制和计数器。请参阅 [HotSpot](../../../authentication-authorization-accounting/hotspot-captive-portal.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">默认条目 `default-trial`。该条目保存试用用户的计数器和限制。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该用户已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">用户为动态用户，例如试用用户。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="server" typ="enum (all) { all:0 }">用户可登录的 HotSpot 服务器。默认值：`all`。</ArgTableRow>
<ArgTableRow arg="name" typ="string" mandatory="1">用户名。对于 `mac` 登录方式，为设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用户的密码。</ArgTableRow>
<ArgTableRow arg="otp-secret" typ="string">用户基于时间的一次性密码的密钥。</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">用户的设备通过 HotSpot 地址转换获取的 IP 地址。用户仍可从任意地址登录。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">允许用户登录的 MAC 地址。`00:00:00:00:00:00` 表示任意 MAC 地址。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">来自 `/ip/hotspot/user/profile` 的用户配置文件。默认：`default`。</ArgTableRow>
<ArgTableRow arg="routes" typ="string">用户登录期间添加的路由，格式为 `dst-address gateway metric`，例如 `192.168.1.0/24 192.168.0.1 1`。</ArgTableRow>
<ArgTableRow arg="email" typ="string">用户的电子邮件地址。仅作信息展示。</ArgTableRow>
<ArgTableRow arg="limit-uptime" typ="time">用户在所有会话中可登录的总时长。达到该时长后，用户将被注销且无法再登录。`0s` 表示无限制。</ArgTableRow>
<ArgTableRow arg="limit-bytes-in" typ="num">用户在所有会话中可发送的总字节数。达到该值后，用户将被注销且无法再登录。`0` 表示无限制。</ArgTableRow>
<ArgTableRow arg="limit-bytes-out" typ="num">用户在所有会话中可接收的字节数。达到该值时，用户会被注销且无法登录。`0` 表示无限制。</ArgTableRow>
<ArgTableRow arg="limit-bytes-total" typ="num">用户在所有会话中可发送和接收的总字节数。达到该值时，用户会被注销且无法登录。`0` 表示无限制。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="uptime" typ="time">用户在所有会话中的已登录时长。</ArgTableRow>
<ArgTableRow arg="bytes-in" typ="num">从用户处接收的字节数，统计所有会话。</ArgTableRow>
<ArgTableRow arg="bytes-out" typ="num">发送给用户的字节数，所有会话总计。</ArgTableRow>
<ArgTableRow arg="packets-in" typ="num">从用户接收的数据包数，所有会话总计。</ArgTableRow>
<ArgTableRow arg="packets-out" typ="num">发送给用户的数据包数，所有会话总计。</ArgTableRow>
</ArgTable>
