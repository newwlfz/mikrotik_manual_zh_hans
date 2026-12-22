---
sidebar_key: "cli-reference/interface/ethernet/switch/mac-based-vlan"
sidebar_position: 10
title: "mac-based-vlan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/mac-based-vlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/mac-based-vlan 
**系统能力：** musicswitch
**类型：** 目录

基于 MAC 的 VLAN 表用于根据源 MAC 地址分配 VLAN。

所有 CRS1xx/2xx 系列交换机支持多达 1024 个基于 MAC 的 VLAN 表条目。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-mac-address" typ="macAddr" mandatory="1">匹配基于 MAC 的 VLAN 规则的源 MAC 地址。</ArgTableRow>
<ArgTableRow arg="new-service-vid" typ="num">对于匹配的数据包，新的服务 VLAN ID 将替换原来的服务 VLAN ID。</ArgTableRow>
<ArgTableRow arg="new-customer-vid" typ="num">对于匹配的数据包，新的客户 VLAN ID 将替换原来的服务 VLAN ID。如果设置为 4095，则丢弃流量。</ArgTableRow>
</ArgTable>
