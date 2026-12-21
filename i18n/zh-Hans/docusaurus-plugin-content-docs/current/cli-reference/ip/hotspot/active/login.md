---
sidebar_key: "cli-reference/ip/hotspot/active/login"
sidebar_position: 1
title: "login"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/active/login
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## ip/hotspot/active/login {#iphotspotactivelogin}
**类型：** 命令

`/ip/hotspot/active/login` 命令可在没有登录页面的情况下，为 `/ip/hotspot/host` 中的设备执行登录。例如：`/ip/hotspot/active/login user=anna password=ChangeMe-1 ip=192.168.88.254`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ip" typ="ipAddr">IP address of the device.</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">MAC address of the device.</ArgTableRow>
<ArgTableRow arg="user" typ="string">User name.</ArgTableRow>
<ArgTableRow arg="password" typ="string">Password of the user.</ArgTableRow>
<ArgTableRow arg="domain" typ="string">Domain of the user.</ArgTableRow>
</ArgTable>
