---
sidebar_key: "cli-reference/interface/wifi/radio"
title: "radio"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/radio
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T03:18:34.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wifi/radio 
**类型：** 目录

此路由器（以及 CAPsMAN 上 CAP）的射频及其能力：频段、信道、链、加密方式和限制。应用的国家/地区会改变信道列表。使用 `print detail` 可查看全部内容。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="L" typ="local">local</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="cap" typ="string"></ArgTableRow>
<ArgTableRow arg="radio-mac" typ="macAddr">MAC address of the radio. Provisioning rules and interfaces use it to match the radio.</ArgTableRow>
<ArgTableRow arg="tx-chains" typ="ubit ()">Chains of the radio that can transmit.</ArgTableRow>
<ArgTableRow arg="rx-chains" typ="ubit ()">Chains of the radio that can receive.</ArgTableRow>
<ArgTableRow arg="bands" typ="object { band: composite { band-band: enum ()
, band-widths: ubit (20mhz, 20/40mhz, 20/40/80mhz, 20/40/80/160mhz, 20/40/80+80mhz, 20/40/80/160/320mhz, 1mhz, 1/2mhz, 1/2/4mhz, 1/2/4/8mhz, 1/2/4/8/16mhz, 1080mhz, 2160mhz)
 }
 }">Supported bands, wireless standards and channel widths.</ArgTableRow>
<ArgTableRow arg="ciphers" typ="ubit (tkip, ccmp, gcmp, ccmp-256, gcmp-256, cmac, gmac, cmac-256, gmac-256)">Supported encryption ciphers.</ArgTableRow>
<ArgTableRow arg="min-antenna-gain" typ="num" unset="1">Lowest antenna gain the radio permits.</ArgTableRow>
<ArgTableRow arg="countries" typ="multi { array-id, country: string
 }" unset="1">Regulatory domains the radio supports.</ArgTableRow>
<ArgTableRow arg="2g-channels" typ="multi { array-id, frequency: num
 }" unset="1">Frequencies the radio supports in the 2.4 GHz band.</ArgTableRow>
<ArgTableRow arg="5g-channels" typ="multi { array-id, frequency: num
 }" unset="1">Frequencies the radio supports in the 5 GHz band.</ArgTableRow>
<ArgTableRow arg="6g-channels" typ="multi { array-id, frequency: num
 }" unset="1">Frequencies the radio supports in the 6 GHz band.</ArgTableRow>
<ArgTableRow arg="60g-channels" typ="multi { array-id, frequency: num
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="s1g-channels" typ="multi { array-id, frequency: num
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="max-vlans" typ="num" unset="1">Maximum number of different per-client VLANs.</ArgTableRow>
<ArgTableRow arg="max-interfaces" typ="num" unset="1">Maximum number of interfaces on the radio.</ArgTableRow>
<ArgTableRow arg="max-station-interfaces" typ="num" unset="1">Maximum number of station-mode interfaces on the radio.</ArgTableRow>
<ArgTableRow arg="max-peers" typ="num" unset="1">Maximum number of associated clients.</ArgTableRow>
<ArgTableRow arg="hw-type" typ="string" unset="1">Model of the radio chip.</ArgTableRow>
<ArgTableRow arg="hw-caps" typ="multi { array-id, hw-cap: enum (sniffer | qos-classifier-dscp | spectral | channel-switch | mlo | hw-protection-mode | beacon-protection | mld-station)
 }" unset="1">
Features the radio firmware supports, for example:
- `channel-switch` - Switch the channel without dropping connections.
- `hw-protection-mode` - Use `hw-protection-mode` of the configuration.
- `qos-classifier-dscp` - Use `qos-classifier=dscp-high-3-bits`.
- `sniffer` - Capture 802.11 frames in monitor mode.
- `spectral` - Run `spectral-scan` and `spectral-history`.
</ArgTableRow>
<ArgTableRow arg="ml-group" typ="string" unset="1">Multi-link group of the radio: radios with the same group can be links of one MLD interface.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" unset="1"></ArgTableRow>
<ArgTableRow arg="current-country" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="current-halow-regdom" typ="string" unset="1"></ArgTableRow>
<ArgTableRow arg="current-channels" typ="multi { array-id, channel: string
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="current-gopclasses" typ="multi { array-id, gopclass: num
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="current-max-reg-power" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="afc-deployment" typ="string" unset="1"></ArgTableRow>
</ArgTable>
