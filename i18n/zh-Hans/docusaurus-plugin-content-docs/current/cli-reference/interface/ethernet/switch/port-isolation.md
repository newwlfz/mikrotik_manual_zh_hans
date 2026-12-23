---
sidebar_key: "cli-reference/interface/ethernet/switch/port-isolation"
sidebar_position: 15
title: "port-isolation"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/port-isolation
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/port-isolation 
**系统能力：** musicswitch
**类型：** Directory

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
<ArgTableRow arg="ports" typ="multi { array-id }">隔离/泄漏端口。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (src | dst) { src:0, dst:1 }">
隔离/泄漏条目的查找类型：
- src - 该条目适用于这些端口的入站数据包。
- dst - 该条目适用于这些端口的出站数据包。
</ArgTableRow>
<ArgTableRow arg="forwarding-type" typ="ubit (bridged, routed)">Cloud Router Switch 上的匹配流量转发类型。</ArgTableRow>
<ArgTableRow arg="traffic-type" typ="ubit (unicast, multicast, broadcast)">匹配流量类型。</ArgTableRow>
<ArgTableRow arg="registration-status" typ="ubit (known, unknown)">匹配数据包的注册状态。已知数据包存在于 UFDB 和 MFDB 中，未知数据包则不存在。</ArgTableRow>
<ArgTableRow arg="protocol-type" typ="ubit (arp, nd, dhcpv4, dhcpv6, ripv1)">隔离/泄漏包含的协议。</ArgTableRow>
<ArgTableRow arg="flow-id" typ="num">隔离/泄漏条目的 Flow ID。</ArgTableRow>
<ArgTableRow arg="mac-profile" typ="enum (promiscuous | isolated | community1 | community2) { promiscuous:0, isolated:1, community1:2, community2:3 }">匹配的 MAC 隔离/泄漏配置文件。</ArgTableRow>
<ArgTableRow arg="port-profile" typ="num">匹配的端口隔离/泄漏配置文件。</ArgTableRow>
<ArgTableRow arg="vlan-profile" typ="enum (promiscuous | isolated | community1 | community2) { promiscuous:0, isolated:1, community1:2, community2:3 }">匹配 VLAN 隔离/泄漏配置文件。</ArgTableRow>
</ArgTable>

## interface/ethernet/switch/port-isolation 
**系统能力：** rbswitch
**类型：** Directory

端口隔离：限制端口进入的流量可以转发到的交换机端口。隔离仅在同一交换机芯片的端口之间生效。请参阅 [Switch chip features](/docs/bridging-and-switching/switch-chip-features) 的端口隔离章节。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="invalid">无效：交换芯片不使用该设置。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="forwarding-override" typ="multi { array-id, port: alt { port: enum
, interface-list: enum
 }
 }">入站流量转发到的交换端口。交换端口名称和接口列表可以组合使用：所有指定接口列表中的端口都会添加到显式列出的端口。接口列表只会添加端口，无法从解析后的集合中排除端口。该设置仅影响入站流量：未设置 `forwarding-override` 的端口可以向所有交换端口发送数据包。在 Marvell Prestera 交换芯片上，空值（`forwarding-override=""`）不转发到任何端口，使用 `unset` 可移除隔离。硬件卸载的 bonding 接口不会在此菜单中列出，请在每个 bond 成员端口上设置该属性。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">交换端口名称。</ArgTableRow>
<ArgTableRow arg="switch" typ="enum">端口所属的交换组。</ArgTableRow>
<ArgTableRow arg="current-forwarding-override" typ="multi { array-id, port: enum
 }">已解析为所配置的 `forwarding-override` 的交换机端口。</ArgTableRow>
</ArgTable>
