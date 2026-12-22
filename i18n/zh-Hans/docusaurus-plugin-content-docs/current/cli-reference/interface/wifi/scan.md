---
sidebar_key: "cli-reference/interface/wifi/scan"
sidebar_position: 23
title: "scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/scan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wifi/scan
**类型：** 命令

扫描接入点并列出找到的接入点，同时显示 SSID、信道、安全性和信号。其参数与 `frequency-scan` 相同：接口、`duration` 和 `freeze-frame-interval`。请参阅 [WiFi](../wireless.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="A" typ="active">过去 30 秒内收到的来自 AP 的信标。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="rounds" typ="num">命令退出前对已扫描频率进行遍历的次数。</ArgTableRow>
<ArgTableRow arg="save-file" typ="string">用于保存输出结果的文件名。</ArgTableRow>
<ArgTableRow arg="frequency" typ="object" unset="1">要扫描的频率，格式与 [channel profile](./channel.md) 中的 `frequency` 相同。默认值：所有受支持的频率。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="macAddr">AP 的 MAC 地址（BSSID）。</ArgTableRow>
<ArgTableRow arg="ssid" typ="string">AP 的 SSID。</ArgTableRow>
<ArgTableRow arg="channel" typ="string">AP 的控制信道频率、其无线标准以及控制信道和扩展信道的布局。</ArgTableRow>
<ArgTableRow arg="security" typ="multi { array-id, auth-type: enum (wpa2-eap | wpa2-psk | ft-eap | ft-wpa2-psk | wpa3-eap | wpa2-psk-sha2 | wpa3-psk | wpa3-psk-gd | ft-wpa3-psk | ft-wpa3-psk-gd | wpa3-eap-192 | ft-wpa3-eap-192 | owe | wpa-eap | wpa-psk | dpp)
 }">AP 提供的认证类型。</ArgTableRow>
<ArgTableRow arg="signal" typ="num">AP 信标的信号强度，单位为 dBm。</ArgTableRow>
<ArgTableRow arg="nf" typ="num"></ArgTableRow>
<ArgTableRow arg="sta-count" typ="num">与 AP 关联的客户端数量。仅当 AP 在其信标中包含此信息时才显示。</ArgTableRow>
</ArgTable>
