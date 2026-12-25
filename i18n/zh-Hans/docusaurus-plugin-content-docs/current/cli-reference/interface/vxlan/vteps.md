---
sidebar_key: "cli-reference/interface/vxlan/vteps"
sidebar_position: 2
title: "vteps"
source: https://manual.mikrotik.com/docs/cli-reference/interface/vxlan/vteps
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/vxlan/vteps
**类型：** 目录

查看并配置远程 VXLAN 隧道端点（VTEP）。静态条目为广播、未知单播和组播流量提供头端复制，并可携带 `comment`；动态条目可由 EVPN 提供。转发和配置示例请参阅 [VXLAN 指南](../../../bridging-and-switching.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="D" typ="dynamic">该 VTEP 条目是否为动态，而不是静态配置。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该 VTEP 条目是否已禁用。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded">该 VTEP 条目是否在支持的设备上进行了硬件卸载。</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">该远程 VTEP 条目所属的 VXLAN 接口的名称。</ArgTableRow>
<ArgTableRow arg="remote-ip" typ="alt { address: ipAddr
, ipv6-address: ip6Addr
 }" mandatory="1">用于广播、未知单播和组播（BUM）泛洪的远程 VTEP 的 IPv4 或 IPv6 地址。在没有组播底层网络的情况下，路由器会将 BUM 流量复制到每个静态 VTEP。静态条目不限制接收的数据包，也不是访问控制规则。地址族必须与 VXLAN 接口的 `vteps-ip-version` 匹配；地址族相反的条目会被忽略。</ArgTableRow>
</ArgTable>
