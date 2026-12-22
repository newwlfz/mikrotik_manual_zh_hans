---
sidebar_key: "cli-reference/caps-man/registration-table"
sidebar_position: 12
title: "registration-table"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/registration-table
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## caps-man/registration-table
**软件包：** wireless-rep
**类型：** 目录

连接到 CAPs 的客户端。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">客户端的 CAP 接口。</ArgTableRow>
<ArgTableRow arg="ssid" typ="string">客户端所连接的 SSID。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">客户端的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="radio-name" typ="string"></ArgTableRow>
<ArgTableRow arg="tx-rate" typ="string"></ArgTableRow>
<ArgTableRow arg="rx-rate" typ="string"></ArgTableRow>
<ArgTableRow arg="tx-signal" typ="num"></ArgTableRow>
<ArgTableRow arg="rx-signal" typ="num">客户端信号，即接入点接收到的信号。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">自客户端连接起经过的时间。</ArgTableRow>
<ArgTableRow arg="packets" typ="composite { tx: num
, rx: num
 }"></ArgTableRow>
<ArgTableRow arg="bytes" typ="composite { tx: num
, rx: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-rate-set" typ="string"></ArgTableRow>
<ArgTableRow arg="eap-identity" typ="string">客户端的 EAP 身份标识。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">客户端的 VLAN。</ArgTableRow>
<ArgTableRow arg="last-ip" typ="ipAddr"></ArgTableRow>
</ArgTable>
