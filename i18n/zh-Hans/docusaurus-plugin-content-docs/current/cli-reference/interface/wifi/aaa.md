---
sidebar_key: "cli-reference/interface/wifi/aaa"
sidebar_position: 1
title: "aaa"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/aaa
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wifi/aaa 
**类型：** 目录

AAA 配置文件：接入点如何为 MAC 地址认证和计费与 RADIUS 服务器通信。在接口或配置上通过 `aaa=` 指定配置文件，也可以内联方式设置其参数，如 `aaa.<parameter>`。在格式参数中，`a` 和 `A` 分别表示客户端 MAC 地址的一位十六进制数字（小写和大写），`i` 和 `I` 表示 AP 接口 MAC 地址的一位十六进制数字，`N` 表示接口名称，`S` 表示 SSID。其他所有字符均按原样使用。请参阅 [WiFi](../wireless.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">配置文件已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="username-format" typ="string" unset="1">AP 在 MAC 地址认证中发送给 RADIUS 服务器的 User-Name 属性格式。默认：`AA:AA:AA:AA:AA:AA`。</ArgTableRow>
<ArgTableRow arg="password-format" typ="string" unset="1">AP 计算 MAC 地址认证的 User-Password 属性时所用值的格式。默认：空。</ArgTableRow>
<ArgTableRow arg="called-format" typ="string" unset="1">AP 发往 RADIUS 服务器的消息中 Called-Station-Id 属性的格式。默认：`II-II-II-II-II-II:S`。</ArgTableRow>
<ArgTableRow arg="calling-format" typ="string" unset="1">AP 发往 RADIUS 服务器的消息中 Calling-Station-Id 属性的格式。默认：`AA:AA:AA:AA:AA:AA`。</ArgTableRow>
<ArgTableRow arg="mac-caching" typ="alt { mac-caching-disable: enum (disabled) { disabled:0 }
, mac-caching-time: time
 }" unset="1">AP 缓存 RADIUS 服务器针对 MAC 地址认证的响应时长：`disabled` 或一个时间值。缓存可防止 RADIUS 服务器响应缓慢时客户端认证超时。默认值：disabled。</ArgTableRow>
<ArgTableRow arg="interim-update" typ="alt { interim-update-disable: enum (disabled) { disabled:0 }
, interim-update-time: time [1 .. ]
 }" unset="1">向 RADIUS 服务器发送的 interim accounting 更新间隔：`disabled` 或 1s 或更长的时间值。默认值：5m。</ArgTableRow>
<ArgTableRow arg="nas-identifier" typ="string" unset="1">AP 发往 RADIUS 服务器的消息中 NAS-Identifier 属性的值。默认值：路由器标识（`/system/identity`）。</ArgTableRow>
</ArgTable>
