---
sidebar_key: "cli-reference/interface/wifi/scan"
sidebar_position: 23
title: "scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/scan
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T03:18:34.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wifi/scan
**类型：** 命令

扫描接入点并列出找到的接入点，同时显示 SSID、信道、安全性和信号。其参数与 `frequency-scan` 相同：接口、`duration` 和 `freeze-frame-interval`。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="A" typ="active">Beacons from the AP arrived in the last 30 seconds.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="rounds" typ="num">Number of passes over the scanned frequencies before the command exits.</ArgTableRow>
<ArgTableRow arg="save-file" typ="string">Name of a file to save the output to.</ArgTableRow>
<ArgTableRow arg="frequency" typ="object" unset="1">Frequencies to scan, in the same format as `frequency` of the [channel profile](/docs/cli-reference/interface/wifi/channel). Default: all supported frequencies.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="macAddr">MAC address (BSSID) of the AP.</ArgTableRow>
<ArgTableRow arg="ssid" typ="string">SSID of the AP.</ArgTableRow>
<ArgTableRow arg="channel" typ="string">Control channel frequency of the AP, its wireless standards and its control and extension channel layout.</ArgTableRow>
<ArgTableRow arg="security" typ="multi { array-id, auth-type: enum (wpa2-eap | wpa2-psk | ft-eap | ft-wpa2-psk | wpa3-eap | wpa2-psk-sha2 | wpa3-psk | wpa3-psk-gd | ft-wpa3-psk | ft-wpa3-psk-gd | wpa3-eap-192 | ft-wpa3-eap-192 | owe | wpa-eap | wpa-psk | dpp)
 }">Authentication types the AP offers.</ArgTableRow>
<ArgTableRow arg="signal" typ="num">Signal strength of the AP's beacons in dBm.</ArgTableRow>
<ArgTableRow arg="nf" typ="num"></ArgTableRow>
<ArgTableRow arg="sta-count" typ="num">Number of clients associated with the AP. Shown only when the AP includes it in its beacons.</ArgTableRow>
</ArgTable>
