---
sidebar_key: "cli-reference/ip/hotspot/ip-binding"
sidebar_position: 4
title: "ip-binding"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/ip-binding
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T09:20:21.021Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/hotspot/ip-binding
**类型：** 目录

`/ip/hotspot/ip-binding` 菜单用于设置 HotSpot 如何处理单个设备：允许其免登录通过、阻止其访问，或转换其地址。请参阅 [HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The binding is disabled.</ArgTableRow>
<ArgTableRow arg="P" typ="bypassed">The binding has `type=bypassed`.</ArgTableRow>
<ArgTableRow arg="B" typ="blocked">The binding has `type=blocked`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr">MAC address of the device.</ArgTableRow>
<ArgTableRow arg="address" typ="ipRange">IP address or address range of the devices.</ArgTableRow>
<ArgTableRow arg="to-address" typ="ipAddr">IP address to which the address of the device is translated.</ArgTableRow>
<ArgTableRow arg="server" typ="enum (all) { all:0 }">HotSpot server to which the binding applies. Default: `all`.</ArgTableRow>
<ArgTableRow arg="type" typ="enum (regular | bypassed | blocked) { regular:0, bypassed:1, blocked:2 }">
What the HotSpot does with the device:
- `regular` - the device logs in as usual; its address is translated to `to-address`
- `bypassed` - the device has network access without login
- `blocked` - the packets of the device are dropped
</ArgTableRow>
</ArgTable>
