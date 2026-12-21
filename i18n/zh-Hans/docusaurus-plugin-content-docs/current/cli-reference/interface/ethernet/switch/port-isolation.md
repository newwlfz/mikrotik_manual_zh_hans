---
sidebar_key: "cli-reference/interface/ethernet/switch/port-isolation"
sidebar_position: 15
title: "port-isolation"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/port-isolation
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/port-isolation 
**系统能力：** musicswitch
**类型：** 目录

CRS 交换机支持灵活的多级隔离功能，可用于用户访问控制、流量工程以及高级安全和网络管理。这些隔离功能提供有序的交换架构，使用户能够按端口、MAC 地址、VLAN、协议、流和帧类型轻松配置并控制访问。支持以下隔离和泄漏功能：

- 端口级隔离
- MAC 级隔离
- VLAN 级隔离
- 协议级隔离
- 流级隔离
- 上述功能的自由组合

端口级隔离支持在源端口和目标端口上使用不同的控制方案。每个条目均可配置为对源端口或目标端口进行访问控制。

- 当条目配置为源端口访问控制时，该条目为。

应用于入站数据包。

- 当条目配置了目的端口访问控制时，该条目

将应用于出站数据包。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ports" typ="multi { array-id }">Isolated/leaked ports.</ArgTableRow>
<ArgTableRow arg="type" typ="enum (src | dst) { src:0, dst:1 }">
Lookup type of the isolation/leakage entry:
- src - Entry applies to ingress packets of the ports.
- dst - Entry applies to egress packets of the ports.
</ArgTableRow>
<ArgTableRow arg="forwarding-type" typ="ubit (bridged, routed)">Matching traffic forwarding type on Cloud Router Switch.</ArgTableRow>
<ArgTableRow arg="traffic-type" typ="ubit (unicast, multicast, broadcast)">Matching traffic type.</ArgTableRow>
<ArgTableRow arg="registration-status" typ="ubit (known, unknown)">Registration status for matching packets. Known ones are present in UFDB and MFDB, and unknown ones are not.</ArgTableRow>
<ArgTableRow arg="protocol-type" typ="ubit (arp, nd, dhcpv4, dhcpv6, ripv1)">Included protocols for isolation/leakage.</ArgTableRow>
<ArgTableRow arg="flow-id" typ="num">Flow ID of the isolation/leakage entry.</ArgTableRow>
<ArgTableRow arg="mac-profile" typ="enum (promiscuous | isolated | community1 | community2) { promiscuous:0, isolated:1, community1:2, community2:3 }">Matching MAC isolation/leakage profile.</ArgTableRow>
<ArgTableRow arg="port-profile" typ="num">Matching Port isolation/leakage profile.</ArgTableRow>
<ArgTableRow arg="vlan-profile" typ="enum (promiscuous | isolated | community1 | community2) { promiscuous:0, isolated:1, community1:2, community2:3 }">Matching VLAN isolation/leakage profile.</ArgTableRow>
</ArgTable>

## interface/ethernet/switch/port-isolation 
**系统能力：** rbswitch
**类型：** 目录

端口隔离：限制某个端口的入站流量可以转发到的交换机端口。隔离仅在同一个交换机芯片的端口之间生效。详情请参阅[交换芯片功能](../../../../bridging-and-switching/switch-chip-features.md)中的端口隔离部分。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="invalid">Invalid: the setting is not used by the switch chip.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="forwarding-override" typ="multi { array-id, port: alt { port: enum
, interface-list: enum
 }
 }">Switch ports that ingress traffic is forwarded to. Switch port names and interface lists can be combined: the ports from all specified interface lists are added to the explicitly listed ports. Interface lists only add ports, a port cannot be excluded from the resolved set. The setting affects ingress traffic only: ports without `forwarding-override` can send packets to all switch ports. On Marvell Prestera switch chips, an empty value (`forwarding-override=""`) forwards to no port, use `unset` to remove the isolation. Hardware-offloaded bonding interfaces are not listed in this menu, set the property on each bond member port.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Switch port name.</ArgTableRow>
<ArgTableRow arg="switch" typ="enum">Switch group the port belongs to.</ArgTableRow>
<ArgTableRow arg="current-forwarding-override" typ="multi { array-id, port: enum
 }">Switch ports that the configured `forwarding-override` resolves to.</ArgTableRow>
</ArgTable>
