---
sidebar_key: "cli-reference/system/swos"
title: "swos"
source: https://manual.mikrotik.com/docs/cli-reference/system/swos
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/swos 
**Conditions:** !i386, !mmips, !powerpc, !tile, !smips
**系统能力：** swos
**类型：** Settings Directory

SwOS 双启动交换机的 SwOS 设置，从 RouterOS 进行管理：这些是 SwOS 在下次启动进入 SwOS 后所使用的地址、身份和访问设置。请参阅 [Marvell Prestera 交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address-acquisition-mode" typ="enum (dhcp-with-fallback | static | dhcp-only) { dhcp-with-fallback:0, static:1, dhcp-only:2 }">
SwOS 如何获取 IP 地址。
- `dhcp-with-fallback`（默认）- 在前 10 秒内尝试 DHCP Client。如果请求不成功，则使用 `static-ip-address`。
- `dhcp-only` - 仅使用 DHCP Client。
- `static` - 使用 `static-ip-address`。
</ArgTableRow>
<ArgTableRow arg="static-ip-address" typ="ipAddr">当 `address-acquisition-mode` 为 `dhcp-with-fallback` 或 `static` 时交换机的 IP 地址。设置该地址不会更改地址获取模式：在默认的 `dhcp-with-fallback` 下，仅当没有 DHCP Server 响应时才使用该地址。默认值：`192.168.88.1`。</ArgTableRow>
<ArgTableRow arg="identity" typ="string">交换机名称，用于 MikroTik Neighbor Discovery。默认值：`Mikrotik`。</ArgTableRow>
<ArgTableRow arg="allow-from" typ="composite { address: ipAddr
, netmask: [ num [ .. 32]]
 }">可访问交换机的 IP 地址或网络。默认值：`0.0.0.0/0`（任意地址）。</ArgTableRow>
<ArgTableRow arg="allow-from-ports" typ="ubit (p1, p2, p3, p4, p5, p6, p7, p8, p9, p10, p11, p12, p13, p14, p15, p16, p17, p18, p19, p20, p21, p22, p23, p24, p25, p26, p27, p28, p29, p30, p31, p32)">可访问交换机的交换机端口。默认：所有端口。</ArgTableRow>
<ArgTableRow arg="allow-from-vlan" typ="num">可访问交换机的 VLAN ID。`0` 允许所有 VLAN。范围：0..4094。默认：`0`。</ArgTableRow>
</ArgTable>
