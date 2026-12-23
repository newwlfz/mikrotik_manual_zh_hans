---
sidebar_key: "cli-reference/snmp"
title: "snmp"
source: https://manual.mikrotik.com/docs/cli-reference/snmp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## snmp 
**类型：** Settings Directory

`/snmp` 菜单用于启用 SNMP 代理并设置其常规行为：用于向 SNMPv3 客户端标识路由器的引擎 ID、代理应答所使用的地址和 VRF，以及 Trap 的发送方式。该代理默认关闭。实际可进行读写的团体（community）在 `/snmp/community` 菜单中定义。配置示例请参阅 [SNMP 指南](/docs/cli-reference/snmp)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">SNMP 代理是否应答查询并发送 trap。默认值：no。</ArgTableRow>
<ArgTableRow arg="contact" typ="string">管理联系人信息，任何采集器均可读取。默认值：空。</ArgTableRow>
<ArgTableRow arg="location" typ="string">管理位置信息，任何采集器均可读取。默认值：空。</ArgTableRow>
<ArgTableRow arg="engine-id-suffix" typ="string">代理 SNMP 引擎 ID 的后缀。路由器使用前缀 `80003a8c04` 和以 ASCII 十六进制形式写入的给定值构建完整引擎 ID；例如后缀 `1234` 生成的引擎 ID 为 `80003a8c0431323334`。将后缀留空则使用自动生成的引擎 ID，该 ID 在每台路由器上各不相同，并在重启后保持不变。默认值：空。</ArgTableRow>
<ArgTableRow arg="src-address" typ="alt { ip: ipAddr
, ip6: ip6Addr
 }">SNMP 消息的源地址。设置该值后，代理仅应答发往该地址的请求；若设置为 IPv4 地址，代理将不再应答 IPv6 请求。默认值：`::`——应答来自接收请求的接口地址。</ArgTableRow>
<ArgTableRow arg="trap-target" typ="object { ip-addresses: alt { ipv6: ip6Addr
, ip: ipAddr
 }
 }">接收 SNMP trap 的收集器地址列表；trap 会发送到每个地址的 UDP 端口 162。默认值：空。</ArgTableRow>
<ArgTableRow arg="trap-community" typ="enum">用于发送 trap 的 community。该 community 必须存在于 `/snmp/community` 菜单中；其安全级别决定 trap 的保护方式。默认值：`public`。</ArgTableRow>
<ArgTableRow arg="trap-version" typ="enum (1 | 2 | 3) { 1:0, 2:1, 3:3 }">
trap 协议的版本。
- `1`（默认）——SNMPv1 trap。
- `2`——SNMPv2c trap。
- `3`——SNMPv3 trap，使用 `trap-community` 的认证和加密。
</ArgTableRow>
<ArgTableRow arg="trap-generators" typ="multi { array-id, generator: enum
 }">
生成 trap 的事件；可组合多个值。
- `interfaces` - 接口状态变化时生成 `linkDown`/`linkUp` trap；可用 `trap-interfaces` 缩小范围。
- `start-trap` - SNMP 服务启动时生成 trap。
- `temp-exception`（默认）- CPU 温度达到 `/system/health` 阈值时生成 trap。
</ArgTableRow>
<ArgTableRow arg="trap-interfaces" typ="object { interface: iface_enum
 }">状态变化时生成 `interfaces` trap 的接口列表；其他接口保持静默。为空表示任意接口。默认：空。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">SNMP 代理运行所在的 VRF。到达其他 VRF 的请求不会得到回复。默认：`main`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="engine-id" typ="string">代理的完整 SNMP engine ID：前缀 `80003a8c04` 后接以 ASCII 十六进制表示的 `engine-id-suffix` 值；后缀为空时使用自动生成的 ID。SNMPv3 客户端使用该值寻址代理，并在每个请求中都包含该值。</ArgTableRow>
</ArgTable>
