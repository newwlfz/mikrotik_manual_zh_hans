---
title: "logging"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/logging
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/logging 
**类型：** 目录

决定保留哪些日志消息以及将消息发送至何处的规则。每条规则按主题选择消息，并可选择性地按正则表达式选择，然后将消息传递给 [`/system/logging/action`](./logging/action.md) 中的一个动作。默认规则将 `info`、`error` 和 `warning` 消息传递给 `memory` 动作，将 `critical` 消息传递给 `echo`；其他消息，例如 `debug`，只有在规则要求时才会被记录。详情请参阅 [日志](../../diagnostics-monitoring-and-troubleshooting/log.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该规则已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">该规则无效。</ArgTableRow>
<ArgTableRow arg="*" typ="default">四个默认规则之一：`info`、`error` 和 `warning` 发往 `memory`，`critical` 发往 `echo`。</ArgTableRow>
<ArgTableRow arg="Y" typ="managed"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="topics" typ="multi { array-id, array-id, topic: super { !
, topic: enum
 }
 }">
Topics a message must carry to match. A message matches only when it has every topic listed: `topics=dhcp,debug` matches DHCP debug messages, not all DHCP messages and all debug messages. To log several topics, add one rule per topic. A rule without topics matches every message, debug messages included.

`!` before a topic excludes the messages that carry it, for example `topics=ntp,debug,!packet` logs NTP debug messages without the packet dumps. The topics are described on the [日志](../../diagnostics-monitoring-and-troubleshooting/log.md#topics) page. The router accepts: `account`, `acme-client`, `amt`, `async`, `backup`, `bfd`, `bgp`, `bridge`, `calc`, `caps`, `certificate`, `clock`, `container`, `critical`, `ddns`, `debug`, `dhcp`, `discover`, `disk`, `dns`, `dot1x`, `dude`, `e-mail`, `error`, `event`, `evpn`, `fetch`, `firewall`, `gps`, `gsm`, `health`, `hotspot`, `igmp-proxy`, `info`, `interface`, `ipsec`, `iscsi`, `isdn`, `isis`, `kvm`, `l2tp`, `ldp`, `lora`, `lte`, `manager`, `mme`, `mpls`, `mqtt`, `mvrp`, `natpmp`, `netinstall`, `netwatch`, `ntp`, `ospf`, `ovpn`, `packet`, `pim`, `poe-in`, `poe-out`, `pon`, `ppp`, `pppoe`, `pptp`, `ptp`, `queue`, `radius`, `radvd`, `raw`, `read`, `rip`, `route`, `rpki`, `rproxy`, `rsvp`, `script`, `sertcp`, `simulator`, `smb`, `snmp`, `socksify`, `ssh`, `ssld`, `sstp`, `state`, `store`, `stp`, `system`, `telephony`, `tftp`, `timer`, `tr069`, `update`, `upnp`, `ups`, `vpls`, `vrrp`, `warning`, `watchdog`, `web-proxy`, `wiliot`, `wireguard`, `wireless`, `write`, `zerotier`.
</ArgTableRow>
<ArgTableRow arg="prefix" typ="string">添加在每条通过该规则的消息前面的文本，形式为 `<prefix>: <message>`。该前缀是已存储消息和已发送消息的一部分。</ArgTableRow>
<ArgTableRow arg="regex" typ="string">对消息文本以及随后的消息额外字段进行匹配的正则表达式。若不匹配，即使主题匹配，规则也不会传递该消息。</ArgTableRow>
<ArgTableRow arg="action" typ="enum">来自 [`/system/logging/action`](./logging/action.md)、用于接收匹配消息的操作。每条匹配的规则都会将消息传递给其各自的操作；当两条规则将同一消息传递给同一个操作时，该操作只接收一次。默认值：memory。</ArgTableRow>
</ArgTable>
