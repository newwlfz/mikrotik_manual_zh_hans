---
sidebar_key: "cli-reference/interface/wifi/registration-table"
sidebar_position: 20
title: "registration-table"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/registration-table
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

-----------

## interface/wifi/registration-table 
**类型：** 目录

与 Wi-Fi 接口关联的客户端，包含信号、速率和计数器。删除条目会解除该客户端的认证，随后客户端会重新关联。请参阅 [WiFi](../wireless.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="A" typ="authorized">客户端已成功通过认证。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="interface" typ="iface_enum">客户端关联的接口。</ArgTableRow>
<ArgTableRow arg="ssid" typ="string">客户端所连接的 SSID。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">客户端的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="dhcp-address" typ="address">客户端从 DHCP 获取的 IP 地址。</ArgTableRow>
<ArgTableRow arg="dhcp-hostname" typ="string">客户端在 DHCP 请求中发送的主机名。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">自关联以来经过的时间。</ArgTableRow>
<ArgTableRow arg="last-activity" typ="time">接口向客户端发送或从客户端接收最后一份数据以来经过的时间。</ArgTableRow>
<ArgTableRow arg="signal" typ="num">从客户端接收到的信号强度（dBm）。</ArgTableRow>
<ArgTableRow arg="signal-per-link" typ="multi { array-id, signal-l: num
 }">每条链路的信号强度（dBm）。仅适用于使用多链路操作（MLO）的客户端。</ArgTableRow>
<ArgTableRow arg="auth-type" typ="enum (wpa2-eap | wpa2-psk | ft-eap | ft-wpa2-psk | wpa3-eap | wpa2-psk-sha2 | wpa3-psk | wpa3-psk-gd | ft-wpa3-psk | ft-wpa3-psk-gd | wpa3-eap-192 | ft-wpa3-eap-192 | owe | wpa-eap | wpa-psk | dpp)">客户端使用的认证类型。</ArgTableRow>
<ArgTableRow arg="mfp" typ="bool">连接是否使用管理帧保护。</ArgTableRow>
<ArgTableRow arg="band" typ="multi { array-id, band: enum ()
 }">客户端各链路的频段，例如三个频段上的 Multi-Link Operation 客户端为 `6ghz-be,2ghz-be,5ghz-be`。</ArgTableRow>
<ArgTableRow arg="mld-interfaces" typ="multi { array-id, iface: iface_enum
 }">Multi-Link Operation 客户端各链路的无线接口；此时其 `interface` 为 MLD 接口。</ArgTableRow>
<ArgTableRow arg="mld-link-addresses" typ="multi { array-id, addr: macAddr
 }">Multi-Link Operation 客户端在各链路上的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="tx-rate" typ="num">向客户端发送的比特率。</ArgTableRow>
<ArgTableRow arg="rx-rate" typ="num">从客户端接收的传输比特率。</ArgTableRow>
<ArgTableRow arg="tx-rate-per-link" typ="multi { array-id, tx-l-rate: num
 }">每个链路向客户端传输的比特率。仅适用于使用多链路操作（MLO）的客户端。</ArgTableRow>
<ArgTableRow arg="rx-rate-per-link" typ="multi { array-id, rx-l-rate: num
 }">每个链路从客户端接收的传输比特率。仅适用于使用多链路操作（MLO）的客户端。</ArgTableRow>
<ArgTableRow arg="packets" typ="composite { tx: num
, rx: num
 }">发送到客户端及从客户端接收的数据包。</ArgTableRow>
<ArgTableRow arg="tx-packets-per-link" typ="multi { array-id, tx-l-packets: num
 }">每个链路向客户端传输的数据包。仅适用于使用多链路操作（MLO）的客户端。</ArgTableRow>
<ArgTableRow arg="rx-packets-per-link" typ="multi { array-id, rx-l-packets: num
 }">每个链路从客户端接收的数据包。仅适用于使用多链路操作（MLO）的客户端。</ArgTableRow>
<ArgTableRow arg="bytes" typ="composite { tx: num
, rx: num
 }">发送到客户端及从客户端接收的字节。</ArgTableRow>
<ArgTableRow arg="tx-bytes-per-link" typ="multi { array-id, tx-l-bytes: num
 }">每个链路向客户端传输的字节数。仅适用于使用多链路操作（MLO）的客户端。</ArgTableRow>
<ArgTableRow arg="rx-bytes-per-link" typ="multi { array-id, rx-l-bytes: num
 }">每个链路从客户端接收的字节数。仅适用于使用多链路操作（MLO）的客户端。</ArgTableRow>
<ArgTableRow arg="tx-bits-per-second" typ="num">当前向客户端发送数据的速率。</ArgTableRow>
<ArgTableRow arg="rx-bits-per-second" typ="num">从客户端接收数据的当前速率。</ArgTableRow>
<ArgTableRow arg="tx-bits-per-second-per-link" typ="multi { array-id, tx-l-bps: num
 }">每个链路向客户端发送数据的当前速率。仅适用于使用多链路操作（MLO）的客户端。</ArgTableRow>
<ArgTableRow arg="rx-bits-per-second-per-link" typ="multi { array-id, rx-l-bps: num
 }">每个链路从客户端接收数据的当前速率。仅适用于使用多链路操作（MLO）的客户端。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">客户端流量的 VLAN，由 AP 或 RADIUS 分配。</ArgTableRow>
<ArgTableRow arg="eap-identity" typ="string">客户端的 EAP 身份标识。</ArgTableRow>
<ArgTableRow arg="eap-username" typ="string"></ArgTableRow>
</ArgTable>
