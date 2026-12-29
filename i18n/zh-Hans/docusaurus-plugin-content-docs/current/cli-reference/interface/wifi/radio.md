---
sidebar_key: "cli-reference/interface/wifi/radio"
title: "radio"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/radio
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

-----------

## interface/wifi/radio 
**类型：** 目录

此路由器（以及 CAPsMAN 上 CAP）的射频及其能力：频段、信道、链、加密方式和限制。应用的国家/地区会改变信道列表。使用 `print detail` 可查看全部内容。请参阅 [WiFi](../wireless.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="L" typ="local">local</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="cap" typ="string">在 CAPsMAN 上，无线电所属的 CAP。</ArgTableRow>
<ArgTableRow arg="radio-mac" typ="macAddr">射频的 MAC 地址。Provisioning 规则和接口使用该地址来匹配射频。</ArgTableRow>
<ArgTableRow arg="tx-chains" typ="ubit ()">射频可发送的链。</ArgTableRow>
<ArgTableRow arg="rx-chains" typ="ubit ()">射频可接收的链。</ArgTableRow>
<ArgTableRow arg="bands" typ="object { band: composite { band-band: enum ()
, band-widths: ubit (20mhz, 20/40mhz, 20/40/80mhz, 20/40/80/160mhz, 20/40/80+80mhz, 20/40/80/160/320mhz, 1mhz, 1/2mhz, 1/2/4mhz, 1/2/4/8mhz, 1/2/4/8/16mhz, 1080mhz, 2160mhz)
 }
 }">支持的频段、无线标准和信道宽度。</ArgTableRow>
<ArgTableRow arg="ciphers" typ="ubit (tkip, ccmp, gcmp, ccmp-256, gcmp-256, cmac, gmac, cmac-256, gmac-256)">支持的加密算法。</ArgTableRow>
<ArgTableRow arg="min-antenna-gain" typ="num" unset="1">射频允许的最低天线增益。</ArgTableRow>
<ArgTableRow arg="countries" typ="multi { array-id, country: string
 }" unset="1">射频支持的监管域。</ArgTableRow>
<ArgTableRow arg="2g-channels" typ="multi { array-id, frequency: num
 }" unset="1">射频在 2.4 GHz 频段支持的频率。</ArgTableRow>
<ArgTableRow arg="5g-channels" typ="multi { array-id, frequency: num
 }" unset="1">无线电在 5 GHz 频段支持的频率。</ArgTableRow>
<ArgTableRow arg="6g-channels" typ="multi { array-id, frequency: num
 }" unset="1">无线电在 6 GHz 频段支持的频率。</ArgTableRow>
<ArgTableRow arg="60g-channels" typ="multi { array-id, frequency: num
 }" unset="1">无线电在 60 GHz 频段支持的频率。</ArgTableRow>
<ArgTableRow arg="s1g-channels" typ="multi { array-id, frequency: num
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="max-vlans" typ="num" unset="1">每个客户端不同的 VLAN 的最大数量。</ArgTableRow>
<ArgTableRow arg="max-interfaces" typ="num" unset="1">无线电上接口的最大数量。</ArgTableRow>
<ArgTableRow arg="max-station-interfaces" typ="num" unset="1">射频上 station 模式接口的最大数量。</ArgTableRow>
<ArgTableRow arg="max-peers" typ="num" unset="1">关联客户端的最大数量。</ArgTableRow>
<ArgTableRow arg="hw-type" typ="string" unset="1">射频芯片型号。</ArgTableRow>
<ArgTableRow arg="hw-caps" typ="multi { array-id, hw-cap: enum (sniffer | qos-classifier-dscp | spectral | channel-switch | mlo | hw-protection-mode | beacon-protection | mld-station)
 }" unset="1">
射频固件支持的功能，例如：
- `channel-switch` - 在不中断连接的情况下切换信道。
- `hw-protection-mode` - 使用配置中的 `hw-protection-mode`。
- `qos-classifier-dscp` - 使用 `qos-classifier=dscp-high-3-bits`。
- `sniffer` - 在 monitor 模式下捕获 802.11 帧。
- `spectral` - 运行 `spectral-scan` 和 `spectral-history`。
</ArgTableRow>
<ArgTableRow arg="ml-group" typ="string" unset="1">无线接口的多链路组：组相同的无线接口可作为同一个 MLD 接口的链路。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" unset="1">使用该无线电的 Wi-Fi 接口。</ArgTableRow>
<ArgTableRow arg="current-country" typ="enum" unset="1">正在使用的监管域。</ArgTableRow>
<ArgTableRow arg="current-halow-regdom" typ="string" unset="1"></ArgTableRow>
<ArgTableRow arg="current-channels" typ="multi { array-id, channel: string
 }" unset="1">在当前国家、标准和扩展信道位置下，无线电可使用的信道。</ArgTableRow>
<ArgTableRow arg="current-gopclasses" typ="multi { array-id, gopclass: num
 }" unset="1">当前信道的全局运行类别。</ArgTableRow>
<ArgTableRow arg="current-max-reg-power" typ="num" unset="1">当前国家允许无线电信道使用的最高功率（EIRP），单位 dBm。</ArgTableRow>
<ArgTableRow arg="afc-deployment" typ="string" unset="1"></ArgTableRow>
</ArgTable>
