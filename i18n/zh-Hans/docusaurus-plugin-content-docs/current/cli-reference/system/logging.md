---
sidebar_key: "cli-reference/system/logging"
title: "logging"
source: https://manual.mikrotik.com/docs/cli-reference/system/logging
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/logging 
**类型：** 目录

决定保留哪些日志消息以及将消息发送至何处的规则。每条规则按主题选择消息，并可选择性地按正则表达式选择，然后将消息传递给 [`/system/logging/action`](./logging/action.md) 中的一个动作。默认规则将 `info`、`error` 和 `warning` 消息传递给 `memory` 动作，将 `critical` 消息传递给 `echo`；其他消息，例如 `debug`，只有在规则要求时才会被记录。详情请参阅 [Log](/docs/cli-reference/system/docs/diagnostics-monitoring-and-troubleshooting/log)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该规则已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">该规则无效。</ArgTableRow>
<ArgTableRow arg="*" typ="default">四条默认规则之一：`info`、`error` 和 `warning` 输出到 `memory`，`critical` 输出到 `echo`。</ArgTableRow>
<ArgTableRow arg="Y" typ="managed"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="topics" typ="multi { array-id, array-id, topic: super { !
, topic: enum
 }
 }">消息必须携带才能匹配的主题。仅当消息包含所列的每个主题时才匹配：`topics=dhcp,debug` 匹配 DHCP 调试消息，而不是所有 DHCP 消息和所有调试消息。要记录多个主题，请为每个主题各添加一条规则。不含主题的规则会匹配所有消息，包括调试消息。
在主题前添加 `!` 可排除携带该主题的消息，例如 `topics=ntp,debug,!packet` 记录不包含数据包转储的 NTP 调试消息。主题说明见 [日志](/docs/cli-reference/system/docs/diagnostics-monitoring-and-troubleshooting/log#topics) 页面。路由器接受：`account`, `acme-client`, `amt`, `async`, `backup`, `bfd`, `bgp`, `bridge`, `calc`, `caps`, `certificate`, `clock`, `container`, `critical`, `ddns`, `debug`, `dhcp`, `discover`, `disk`, `dns`, `dot1x`, `dude`, `e-mail`, `error`, `event`, `evpn`, `fetch`, `firewall`, `gps`, `gsm`, `health`, `hotspot`, `igmp-proxy`, `info`, `interface`, `ipsec`, `iscsi`, `isdn`, `isis`, `kvm`, `l2tp`, `ldp`, `lora`, `lte`, `manager`, `mme`, `mpls`, `mqtt`, `mvrp`, `natpmp`, `netinstall`, `netwatch`, `ntp`, `ospf`, `ovpn`, `packet`, `pim`, `poe-in`, `poe-out`, `pon`, `ppp`, `pppoe`, `pptp`, `ptp`, `queue`, `radius`, `radvd`, `raw`, `read`, `rip`, `route`, `rpki`, `rproxy`, `rsvp`, `script`, `sertcp`, `simulator`, `smb`, `snmp`, `socksify`, `ssh`, `ssld`, `sstp`, `state`, `store`, `stp`, `system`, `telephony`, `tftp`, `timer`, `tr069`, `update`, `upnp`, `ups`, `vpls`, `vrrp`, `warning`, `watchdog`, `web-proxy`, `wiliot`, `wireguard`, `wireless`, `write`, `zerotier`.</ArgTableRow>
<ArgTableRow arg="prefix" typ="string">在规则放行的每条消息前添加的文本，格式为 `<prefix>: <message>`。前缀是已存储消息和已发送消息的一部分。</ArgTableRow>
<ArgTableRow arg="regex" typ="super { !
, regex: string
 }">与消息文本匹配的正则表达式，后面紧跟消息的附加字段。当它不匹配时，即使主题匹配，规则也不会通过该消息。</ArgTableRow>
<ArgTableRow arg="action" typ="enum">来自 [`/system/logging/action`](./logging/action.md)、用于接收匹配消息的操作。每条匹配的规则都会将消息传递给它自己的操作；当两条规则将同一条消息传递给同一个操作时，该操作只接收一次。默认值：memory。</ArgTableRow>
</ArgTable>
