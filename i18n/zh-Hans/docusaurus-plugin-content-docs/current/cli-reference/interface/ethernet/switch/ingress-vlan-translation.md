---
sidebar_key: "cli-reference/interface/ethernet/switch/ingress-vlan-translation"
sidebar_position: 8
title: "ingress-vlan-translation"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/ingress-vlan-translation
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/ingress-vlan-translation 
**系统能力：** musicswitch
**类型：** Directory

入方向 VLAN 转换表最多支持每个端口 15 个条目。可以从数据包头部选择一个或多个字段，用于在入方向 VLAN 转换表中查找。第一个匹配条目中配置的 S-VLAN 或 C-VLAN（或两者）将分配给该数据包。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="protocol" typ="alt { protocol-name: enum (length | llc-bpdu) { length:1, llc-bpdu:0x4242 }
, protocol-number: num [ .. 65535]
 }">匹配以太网协议。（仅适用于 Ingress VLAN Translation）</ArgTableRow>
<ArgTableRow arg="sa-learning" typ="bool">启用或禁用 VLAN 转换后的源 MAC 地址学习。（仅适用于 Ingress VLAN Translation）</ArgTableRow>
<ArgTableRow arg="ports" typ="multi { array-id }" mandatory="1">VLAN 转换规则匹配的交换机端口。</ArgTableRow>
<ArgTableRow arg="service-vlan-format" typ="enum (untagged-or-tagged | priority-tagged-or-tagged | tagged | any) { untagged-or-tagged:0, priority-tagged-or-tagged:1, tagged:2, any:3 }">VLAN 转换规则适用的带服务标签的帧类型。</ArgTableRow>
<ArgTableRow arg="service-vid" typ="num">与服务标签的 VLAN ID 匹配。</ArgTableRow>
<ArgTableRow arg="service-pcp" typ="num">与服务标签的 PCP 匹配。</ArgTableRow>
<ArgTableRow arg="service-dei" typ="num">与服务标签的 DEI 匹配。</ArgTableRow>
<ArgTableRow arg="customer-vlan-format" typ="enum (untagged-or-tagged | priority-tagged-or-tagged | tagged | any) { untagged-or-tagged:0, priority-tagged-or-tagged:1, tagged:2, any:3 }">VLAN 转换规则适用的带客户标签的帧类型。</ArgTableRow>
<ArgTableRow arg="customer-vid" typ="num">匹配客户标签的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="customer-pcp" typ="num">匹配客户标签的 PCP。</ArgTableRow>
<ArgTableRow arg="customer-dei" typ="num">匹配客户标签的 DEI。</ArgTableRow>
<ArgTableRow arg="new-service-vid" typ="alt { special-vid: enum (customer-vid) { customer-vid:4096 }
, vid: num [ .. 4095]
 }">新的服务 VLAN ID 替换匹配的服务 VLAN ID。</ArgTableRow>
<ArgTableRow arg="new-customer-vid" typ="alt { special-vid: enum (service-vid) { service-vid:4096 }
, vid: num [ .. 4095]
 }">新的客户 VLAN ID 会替换匹配的客户 VLAN ID。如果设置为 4095 且使用入口 VLAN 转换，则流量将被丢弃。</ArgTableRow>
<ArgTableRow arg="pcp-propagation" typ="bool">
启用或禁用 PCP 传播。
- 如果端口类型为 Edge，则客户 PCP 从服务 PCP 复制。
- 如果端口类型为 Network，则服务 PCP 从客户 PCP 复制。
</ArgTableRow>
<ArgTableRow arg="swap-vids" typ="enum (no | assign-cvid-to-svid) { no:0, assign-cvid-to-svid:0 }"></ArgTableRow>
</ArgTable>
下表列出了会触发已设置特定 VLAN 格式的规则的流量；请注意，带有 VLAN ID 0 标签的流量属于特殊情况，也会被纳入考虑。

| Property | Description |
| :-- | :-- |
| **any** | Accepts:Untagged trafficTagged trafficTagged traffic with priority setVLAN 0 trafficVLAN 0 traffic with priority set |
| **priority-tagged-or-tagged** | Accepts:Tagged trafficTagged traffic with priority setVLAN 0 trafficVLAN 0 traffic with priority set |
| **tagged** | Accepts:Tagged trafficTagged traffic with priority set |
| **untagged-or-tagged** | Accepts:Untagged trafficTagged trafficTagged traffic with priority set |

:::danger
如果将 `VLAN-format` 设置为 `any`，那么将 `customer-vid``/``service-vid` 设置为 `0` 会以 VLAN 0 流量触发交换规则。此时，交换规则会查找未标记流量或带有 VLAN 0 标记的流量，并且只有 `untagged-or-tagged` 会过滤掉 VLAN 0 流量。
:::
