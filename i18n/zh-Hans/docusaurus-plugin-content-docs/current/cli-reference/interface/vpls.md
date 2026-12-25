---
sidebar_key: "cli-reference/interface/vpls"
title: "vpls"
source: https://manual.mikrotik.com/docs/cli-reference/interface/vpls
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/vpls 
**条件：** !smips
**类型：** 目录

所有 VPLS 接口的列表。该菜单还会显示基于 BGP 的 VPLS 所创建的动态接口。请参阅 [VPLS](./vpls.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="R" typ="running">running</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="B" typ="bgp-signaled">bgp-signaled</ArgTableRow>
<ArgTableRow arg="C" typ="cisco-bgp-signaled">cisco-bgp-signaled</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">接口的名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">三层最大传输单元。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">接口的静态 MAC 地址。未设置时自动生成。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp)">地址解析协议。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">ARP 条目的过期时间。设置为 `auto` 以使用接口类型的默认值。</ArgTableRow>
<ArgTableRow arg="disable-running-check" typ="bool">指定是否检测接口是否处于运行状态。如果设置为 `no`，接口将始终带有 `running` 标志。</ArgTableRow>
<ArgTableRow arg="peer" typ="address (flags=46v)" mandatory="1">远程对端的 IP 地址（RFC 4762 第 3.1 节）。</ArgTableRow>
<ArgTableRow arg="vpls-id" typ="address (flags=R)" unset="1">标识 VPLS 隧道的唯一编号。编码为 2 字节 + 4 字节或 4 字节 + 2 字节的数字（RFC 4762 第 3.2 节）。</ArgTableRow>
<ArgTableRow arg="cisco-static-id" typ="num" unset="1">Cisco 风格的 VPLS 隧道 ID（RFC 4447 FEC 类型 0x80）。</ArgTableRow>
<ArgTableRow arg="pw-type" typ="enum (tagged-ethernet | raw-ethernet | vpls)" unset="1">伪线类型（RFC 4447 第 5.2 节）。默认使用 `raw-ethernet`。</ArgTableRow>
<ArgTableRow arg="pw-l2mtu" typ="num" unset="1">向远端对等体通告的 L2MTU 值（RFC 4447 第 5.2 节）。</ArgTableRow>
<ArgTableRow arg="pw-control-word" typ="enum (default | enabled | disabled)" unset="1">
伪线是否使用 Control Word（RFC 4623 第 4 节），该机制允许路由器对超出 MPLS MTU 的帧进行分片和重组。详情请参阅 [VPLS Control Word](../../user-guides/routing-and-networking-protocols/mpls/vpls/control-word.md) 一文。
- `default`（默认）- LDP 信令和 BGP 信令的 VPLS 使用 Control Word。Cisco 风格的 VPLS 不使用。
- `enabled` - 使用 Control Word。
- `disabled` - 不使用 Control Word。
</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" unset="1">VPLS 接口所属的网桥。</ArgTableRow>
<ArgTableRow arg="bridge-cost" typ="num" unset="1">网桥端口的开销。</ArgTableRow>
<ArgTableRow arg="bridge-horizon" typ="num" unset="1">`bridge` 中接口的网桥 horizon。网桥不会在具有相同 horizon 值的端口之间转发帧。设置为 `none` 时，不使用网桥 `horizon`。</ArgTableRow>
<ArgTableRow arg="bridge-pvid" typ="num" unset="1">分配给动态网桥接口的端口 VLAN ID（pvid）。仅当网桥的 `vlan-filtering` 设置为 `yes` 时生效。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="bgp-vpls" typ="enum">用于创建动态 VPLS 接口的 [BGP VPLS](./vpls.md) 实例的名称（RFC 4761 第 3.2 节）。</ArgTableRow>
<ArgTableRow arg="bgp-vpls-prfx" typ="string">用于创建动态 VPLS 接口的 [BGP VPLS](./vpls.md) 实例的前缀（RFC 4761 第 3.2 节）。</ArgTableRow>
</ArgTable>
