---
sidebar_key: "cli-reference/interface/wifi/wps-client"
sidebar_position: 29
title: "wps-client"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/wps-client
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T03:18:34.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wifi/wps-client
**类型：** 命令

从启用了 WPS 的 AP 获取认证信息并连接到该 AP。第一个参数为 interface，`duration`（未找到 AP 时的超时时间，默认不限制）和 `interval`（输出更新间隔，默认 1 秒）。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ssid" typ="string">Connect only to APs with this SSID. Default: none.</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">Connect only to the AP with this MAC address (BSSID). Default: none.</ArgTableRow>
<ArgTableRow arg="create-profile" typ="string"></ArgTableRow>
<ArgTableRow arg="dpp-uri" typ="string"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string"></ArgTableRow>
<ArgTableRow arg="ssid" typ="string"></ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="manufacturer" typ="string"></ArgTableRow>
<ArgTableRow arg="model" typ="string"></ArgTableRow>
<ArgTableRow arg="passphrase" typ="string"></ArgTableRow>
<ArgTableRow arg="authentication" typ="string"></ArgTableRow>
<ArgTableRow arg="encryption" typ="string"></ArgTableRow>
</ArgTable>
