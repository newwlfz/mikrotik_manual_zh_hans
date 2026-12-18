---
sidebar_key: "cli-reference/interface/wifi/aaa"
sidebar_position: 1
title: "aaa"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/aaa
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T02:19:01.268Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wifi/aaa 
**类型：** 目录

AAA 配置文件：接入点如何为 MAC 地址认证和计费与 RADIUS 服务器通信。在接口或配置上通过 `aaa=` 指定配置文件，也可以内联方式设置其参数，如 `aaa.<parameter>`。在格式参数中，`a` 和 `A` 分别表示客户端 MAC 地址的一位十六进制数字（小写和大写），`i` 和 `I` 表示 AP 接口 MAC 地址的一位十六进制数字，`N` 表示接口名称，`S` 表示 SSID。其他所有字符均按原样使用。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The profile is disabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the profile.</ArgTableRow>
<ArgTableRow arg="username-format" typ="string" unset="1">Format of the User-Name attribute that the AP sends to the RADIUS server for MAC address authentication. Default: `AA:AA:AA:AA:AA:AA`.</ArgTableRow>
<ArgTableRow arg="password-format" typ="string" unset="1">Format of the value from which the AP calculates the User-Password attribute for MAC address authentication. Default: empty.</ArgTableRow>
<ArgTableRow arg="called-format" typ="string" unset="1">Format of the Called-Station-Id attribute in the AP's messages to RADIUS servers. Default: `II-II-II-II-II-II:S`.</ArgTableRow>
<ArgTableRow arg="calling-format" typ="string" unset="1">Format of the Calling-Station-Id attribute in the AP's messages to RADIUS servers. Default: `AA:AA:AA:AA:AA:AA`.</ArgTableRow>
<ArgTableRow arg="mac-caching" typ="alt { mac-caching-disable: enum (disabled) { disabled:0 }
, mac-caching-time: time
 }" unset="1">How long the AP caches RADIUS server replies for MAC address authentication: `disabled` or a time. Caching prevents client authentication from timing out when the RADIUS server replies slowly. Default: disabled.</ArgTableRow>
<ArgTableRow arg="interim-update" typ="alt { interim-update-disable: enum (disabled) { disabled:0 }
, interim-update-time: time [1 .. ]
 }" unset="1">Interval of interim accounting updates to the RADIUS server: `disabled` or a time of 1s or longer. Default: 5m.</ArgTableRow>
<ArgTableRow arg="nas-identifier" typ="string" unset="1">Value of the NAS-Identifier attribute in the AP's messages to RADIUS servers. Default: the router identity (`/system/identity`).</ArgTableRow>
</ArgTable>
