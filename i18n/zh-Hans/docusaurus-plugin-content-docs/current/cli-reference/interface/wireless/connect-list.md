---
sidebar_key: "cli-reference/interface/wireless/connect-list"
sidebar_position: 5
title: "connect-list"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/connect-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wireless/connect-list 
**软件包：** wireless-rep
**类型：** Directory

站点选择接入点时检查的规则，以及接入点建立 WDS 链路前检查的规则。参见 [Connect list](/docs/wireless/abgn/wireless-interface)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">连接列表中的每条规则仅适用于由此设置指定的一个无线接口。</ArgTableRow>
<ArgTableRow arg="connect" typ="bool">
可用选项：
- `yes`（默认）- 连接到与此规则匹配的接入点。
- `no` - 不连接到任何与此规则匹配的接入点。
</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">规则仅匹配具有指定 MAC 地址的 AP。值 *00:00:00:00:00:00* 始终匹配。默认：`00:00:00:00:00:00`。</ArgTableRow>
<ArgTableRow arg="ssid" typ="string">规则匹配具有此 SSID 的接入点。空值匹配任意 SSID。仅当 station 模式接口的 **ssid** 为空，或接入点模式接口的 **wds-ignore-ssid**=*yes* 时，此属性才会生效。</ArgTableRow>
<ArgTableRow arg="signal-range" typ="composite { min: num [-120 .. 120]
, max: num [-120 .. 120]
 }">当接入点的信号强度在指定范围内时，规则匹配。如果 station 与匹配该规则的接入点建立连接，那么当信号强度超出指定范围时，它将与该接入点断开连接。默认值：`-120..120`。</ArgTableRow>
<ArgTableRow arg="allow-signal-out-of-range" typ="alt { signal-out-of-range-always: enum (always) { always:0 }
, signal-out-of-range-time: time
 }">允许接入点的信号始终或在一段时间内超出该范围。</ArgTableRow>
<ArgTableRow arg="area-prefix" typ="string">当 AP 的 area 值（专有扩展）以指定值开头时，规则匹配。**area** 值为专有扩展。默认值：`""`。</ArgTableRow>
<ArgTableRow arg="security-profile" typ="enum (none) { none:0xffffffff }">连接到匹配接入点时使用的安全配置文件名称。如果该属性的值为 *none*，则使用接口配置中指定的安全配置文件。在 station 模式下，规则仅匹配支持所指定安全配置文件的接入点。值 *none* 将匹配支持接口配置中所指定安全配置文件的接入点。在接入点模式下，该属性的值不用于匹配远程设备。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="wireless-protocol" typ="enum (any | 802.11 | nstreme | tdma) { any:0, 802.11:1, nstreme:2, tdma:3 }">Default: `any`.</ArgTableRow>
<ArgTableRow arg="interworking" typ="enum ()"></ArgTableRow>
<ArgTableRow arg="iw-network-type" typ="enum (private | private-with-guest | public-chargeable | public-free | personal-device | emergency-only | test | wildcard)"></ArgTableRow>
<ArgTableRow arg="iw-venue" typ="enum (any | assembly | business | educational | industrial | institutional | mercantile | residential | storage | utility | vehicular | outdoor) { any:0xffffffff, assembly:0x0001ffff, business:0x0002ffff, educational:0x0003ffff, industrial:0x0004ffff, institutional:0x0005ffff, mercantile:0x0006ffff, residential:0x0007ffff, storage:0x0008ffff, utility:0x0009ffff, vehicular:0x000affff, outdoor:0x000bffff }"></ArgTableRow>
<ArgTableRow arg="iw-hessid" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="iw-internet" typ="enum ()"></ArgTableRow>
<ArgTableRow arg="iw-asra" typ="enum ()"></ArgTableRow>
<ArgTableRow arg="iw-esr" typ="enum ()"></ArgTableRow>
<ArgTableRow arg="iw-uesa" typ="enum ()"></ArgTableRow>
<ArgTableRow arg="iw-hotspot20" typ="enum ()"></ArgTableRow>
<ArgTableRow arg="iw-hotspot20-dgaf" typ="enum ()"></ArgTableRow>
<ArgTableRow arg="iw-roaming-ois" typ="multi { array-id, iw-roaming-oi: string
 }"></ArgTableRow>
<ArgTableRow arg="iw-authentication-types" typ="object { iw-authentication-type-indicator: enum (terms-and-conditions | online-enrollment | https-redirection | dns-redirection) { terms-and-conditions:0, online-enrollment:1, https-redirection:2, dns-redirection:3 }
 }"></ArgTableRow>
<ArgTableRow arg="iw-ipv4-availability" typ="enum (any | not-available | public | port-restricted | single-nated | double-nated | port-restricted-single-nated | port-restricted-double-nated | unknown) { any:0xffffffff, not-available:0, public:1, port-restricted:2, single-nated:3, double-nated:4, port-restricted-single-nated:5, port-restricted-double-nated:6, unknown:7 }"></ArgTableRow>
<ArgTableRow arg="iw-ipv6-availability" typ="enum (any | not-available | available | unknown) { any:0xffffffff, not-available:0, available:1, unknown:2 }"></ArgTableRow>
<ArgTableRow arg="iw-realms" typ="object { realm: composite { iw-realm-name: string
, iw-realm-authentication: enum (not-specified | eap-sim | eap-tls | eap-aka)
 }
 }"></ArgTableRow>
<ArgTableRow arg="3gpp" typ="string">Default: `""`.</ArgTableRow>
<ArgTableRow arg="iw-connection-capabilities" typ="object { iw-connection-cap: composite { protocol: num
, port: num
 }
 }"></ArgTableRow>
</ArgTable>
