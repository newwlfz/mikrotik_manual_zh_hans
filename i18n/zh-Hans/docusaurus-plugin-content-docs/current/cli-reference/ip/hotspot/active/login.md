---
sidebar_key: "cli-reference/ip/hotspot/active/login"
sidebar_position: 1
title: "login"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/active/login
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/active/login {#iphotspotactivelogin}
**类型：** 命令

`/ip/hotspot/active/login` 命令可在没有登录页面的情况下，为 `/ip/hotspot/host` 中的设备执行登录。例如：`/ip/hotspot/active/login user=anna password=ChangeMe-1 ip=192.168.88.254`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ip" typ="ipAddr">设备的 IP 地址。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="user" typ="string">用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用户的密码。</ArgTableRow>
<ArgTableRow arg="domain" typ="string">用户的域。</ArgTableRow>
</ArgTable>
