---
sidebar_key: "cli-reference/ip/neighbor/discovery-settings"
sidebar_position: 1
title: "discovery-settings"
source: https://manual.mikrotik.com/docs/cli-reference/ip/neighbor/discovery-settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/neighbor/discovery-settings
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="discover-interface-list" typ="super { !
, discover-interface-list: enum
 }">发现协议将在其成员上运行的接口列表。默认：static。</ArgTableRow>
<ArgTableRow arg="discover-interval" typ="time">传输邻居发现数据包的频率。同时使用公式 (discover-interval * 4) + 1 调整 CDP 和 LLDP 数据包的 TTL TLV 值。范围：5s..9h6m8s。默认：30s。</ArgTableRow>
<ArgTableRow arg="cdp-version" typ="enum (auto | 1 | 2)">要发送的 CDP 版本。使用 `auto` 时，路由器发送 CDPv2，并在有邻居报告 CDPv1 或没有邻居报告 CDPv2 时添加 CDPv1。选择 `1` 或 `2` 则仅发送该版本。默认值：auto。</ArgTableRow>
<ArgTableRow arg="lldp-med" typ="bool">是否通告 LLDP-MED Media Capabilities TLV。使用 lldp-med-net-policy-vlan 时必须启用。默认：yes。</ArgTableRow>
<ArgTableRow arg="lldp-med-net-policy-vlan" typ="alt { constant: enum (disabled)
, vlan-id: num [ .. 4094]
 }">用于 LLDP-MED Network Policy TLV 的通告 VLAN ID。允许为支持 LLDP-MED 的设备（如 VoIP 电话）分配 VLAN ID。仅当发现支持 LLDP-MED 的设备且启用 lldp-med 时，才会将该 TLV 添加到相应接口。其他 TLV 值（Application Type、VLAN Type、L2 Priority、DSCP Priority）均为预定义。应通过协议设置排除 CDP，以避免 LLDP-MED 配置错误。默认：disabled。</ArgTableRow>
<ArgTableRow arg="lldp-mac-phy-config" typ="bool">是否在 LLDP 中发送 MAC/PHY Configuration/Status TLV，用于指示接口能力、双工状态、比特率和自动协商。仅适用于以太网接口。发送 LLDP-MED 时自动包含。默认：否。</ArgTableRow>
<ArgTableRow arg="lldp-max-frame-size" typ="bool">是否在 LLDP 中发送 Maximum Frame Size TLV，用于以字节为单位指示接口的最大帧大小能力（l2mtu + 18）。仅适用于以太网接口。默认：否。</ArgTableRow>
<ArgTableRow arg="lldp-vlan-info" typ="bool">是否在 LLDP 中发送与 VLAN 相关的 IEEE 802.1 Organizationally Specific TLV。启用后通告三个 TLV：Port VLAN ID（网桥端口 pvid）、Port And Protocol VLAN ID（不支持）和 VLAN Name（来自网桥 VLAN 表的最多 10 个活动 VLAN）。与启用 vlan-filtering 的网桥上的接口相关。默认：否。</ArgTableRow>
<ArgTableRow arg="lldp-poe-power" typ="bool" syscap="poe">是否在 LLDP 消息中传输 IEEE 802.3 Organizationally Specific Power Via MDI TLV。取代 PoE-out 端口的 poe-lldp-enabled 设置。仅与支持 PoE-Out 的以太网接口相关。默认：是。</ArgTableRow>
<ArgTableRow arg="lldp-poe-in-power" typ="bool" syscap="poe-in">是否在 LLDP 消息中发送 PoE 输入功率 TLV。</ArgTableRow>
<ArgTableRow arg="lldp-dcbx" typ="bool" syscap="crs_prestera">是否发送数据中心桥接能力交换协议（DCBX）TLV，通过 LLDP 与相邻设备交换交换机 QoS 设置和能力。仅适用于配备 Marvell Prestera 交换芯片的设备（如 CRS3xx）。包含 ETS 配置、优先级分配、带宽分配和 TSA 表。默认值：yes。</ArgTableRow>
<ArgTableRow arg="protocol" typ="ubit (cdp, lldp, mndp)">要使用的发现协议列表。默认：cdp,lldp,mndp。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (tx-and-rx | tx-only | rx-only)">邻居发现数据包的发送和接收模式。默认：tx-and-rx。</ArgTableRow>
<ArgTableRow arg="dying-gasp" typ="bool">是否在优雅重启、关机或升级之前发送 TTL=0 的邻居发现数据包。断电或内核崩溃时不发送。在接收端，TTL=0 的数据包会立即移除相应的邻居条目。默认值：否。</ArgTableRow>
<ArgTableRow arg="add-dns-entries" typ="bool">是否根据发现的邻居创建动态 DNS 条目，并使用其身份作为域名。每个身份和记录类型各创建一个条目。如果多个邻居共用同一身份，则仅创建第一个条目。后续添加将被跳过，并记录到 `discover,debug` 主题中。</ArgTableRow>
<ArgTableRow arg="add-dns-entries-suffix" typ="string">为每个邻居创建的动态 DNS 条目所添加的后缀。</ArgTableRow>
</ArgTable>
