---
sidebar_key: "cli-reference/interface/wifi/datapath"
sidebar_position: 8
title: "datapath"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/datapath
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/datapath 
**类型：** Directory

数据路径配置：Wi-Fi 接口的流量去向（网桥、VLAN、接口列表），以及使用 CAPsMAN 时的处理位置。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该配置文件已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum { none }" unset="1">要将接口作为网桥端口添加到的网桥。使用 `traffic-processing=on-cap` 时，为 CAP 的网桥；流量处理位于 CAPsMAN 时，为 CAPsMAN 的网桥。</ArgTableRow>
<ArgTableRow arg="bridge-cost" typ="num" unset="1">接口的网桥端口开销。默认值：10。</ArgTableRow>
<ArgTableRow arg="bridge-horizon" typ="num" unset="1">接口的网桥 horizon。默认值：none。</ArgTableRow>
<ArgTableRow arg="openflow-switch" typ="enum" unset="1" syscap="openflow"></ArgTableRow>
<ArgTableRow arg="client-isolation" typ="bool" unset="1">此接口的客户端之间是否相互隔离。访问列表规则可为单个客户端覆盖此设置。默认值：no。</ArgTableRow>
<ArgTableRow arg="traffic-processing" typ="enum (on-cap | on-capsman | on-capsman-secure)" unset="1">
CAP 接口的流量在何处处理。
- `on-cap`（默认）- CAP 转发流量。
- `on-capsman` - CAP 以未加密方式（UDP，端口 5248）将其发送给 CAPsMAN，CAPsMAN 将该接口添加到 `bridge`。
- `on-capsman-secure` - 与上相同，但经过加密。
`wifi-qcom-ac` CAP 和 MLD 接口仅支持 `on-cap`。
</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" unset="1">此接口客户端的 VLAN。使用 `traffic-processing=on-cap` 时，`wifi-qcom` CAP 会用它标记客户端流量；当流量处理位于 CAPsMAN 时，它是 CAPsMAN 网桥中该接口端口的 PVID。`wifi-qcom-ac` 接口不支持该选项；请将其作为带 PVID 的网桥端口加入 VLAN。</ArgTableRow>
<ArgTableRow arg="interface-list" typ="enum" unset="1">要添加接口的接口列表。</ArgTableRow>
<ArgTableRow arg="batman-adv" typ="iface_enum { none }" unset="1"></ArgTableRow>
</ArgTable>
