---
sidebar_key: "cli-reference/ip/hotspot/ip-binding"
sidebar_position: 4
title: "ip-binding"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/ip-binding
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/hotspot/ip-binding 
**类型：** Directory

`/ip/hotspot/ip-binding` 菜单用于设置 HotSpot 如何处理单个设备：允许其免登录通过、阻止其访问，或转换其地址。请参阅 [HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该绑定已禁用。</ArgTableRow>
<ArgTableRow arg="P" typ="bypassed">该绑定的 `type=bypassed`。</ArgTableRow>
<ArgTableRow arg="B" typ="blocked">该绑定的 `type=blocked`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr">设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="address" typ="ipRange">设备的 IP 地址或地址范围。</ArgTableRow>
<ArgTableRow arg="to-address" typ="ipAddr">设备地址所转换到的 IP 地址。</ArgTableRow>
<ArgTableRow arg="server" typ="enum (all) { all:0 }">绑定适用的 HotSpot 服务器。默认值：`all`。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (regular | bypassed | blocked) { regular:0, bypassed:1, blocked:2 }">
HotSpot 对设备执行的操作：
- `regular` - 设备正常登录；其地址转换为 `to-address`
- `bypassed` - 设备无需登录即可访问网络
- `blocked` - 丢弃设备的数据包
</ArgTableRow>
</ArgTable>
