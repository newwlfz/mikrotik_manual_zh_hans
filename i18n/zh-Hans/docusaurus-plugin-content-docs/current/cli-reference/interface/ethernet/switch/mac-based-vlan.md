---
sidebar_key: "cli-reference/interface/ethernet/switch/mac-based-vlan"
sidebar_position: 10
title: "mac-based-vlan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/mac-based-vlan
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T23:07:38.462Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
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
<ArgTableRow arg="src-mac-address" typ="macAddr" mandatory="1">Matching source MAC address for MAC based VLAN rule.</ArgTableRow>
<ArgTableRow arg="new-service-vid" typ="num">The new service VLAN ID replaces the original service VLAN ID for matched packets.</ArgTableRow>
<ArgTableRow arg="new-customer-vid" typ="num">The new customer VLAN ID replaces the original service VLAN ID for matched packets. If set to 4095, then traffic is dropped.</ArgTableRow>
</ArgTable>
