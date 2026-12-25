---
sidebar_key: "cli-reference/interface/mesh/fdb"
sidebar_position: 1
title: "fdb"
source: https://manual.mikrotik.com/docs/cli-reference/interface/mesh/fdb
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/mesh/fdb 
**类型：** 目录

网状接口的转发数据库：每个 MAC 地址的可达位置。请参阅 [HWMP+ 网状网络](../../../wireless/abgn/hwmpplus-mesh.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="A" typ="active">active</ArgTableRow>
<ArgTableRow arg="R" typ="root">root</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="mesh" typ="iface_enum">该 FDB 表项所属的 mesh 接口。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (local | outsider | direct | mesh | neighbor | larval | unknown) { local:1, outsider:2, direct:3, mesh:4, neighbor:5, larval:6, unknown:7 }">
该 FDB 表项的类型
- `local` - MAC 地址属于本地路由器自身。
- `outsider` - MAC 地址属于 mesh 网络外部的设备。
- `direct` - MAC 地址属于 mesh 网络中某个接口上的无线客户端。
- `mesh` - MAC 地址属于可通过 mesh 网络到达的设备；该设备可位于 mesh 网络内部或外部。
- `neighbor` - MAC 地址属于与本路由器直接相邻的 mesh 路由器。
- `larval` - MAC 地址属于可通过 mesh 网络到达的未知设备。
- `unknown` - MAC 地址属于未知设备。
</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">与该 FDB 表项对应的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="on-interface" typ="iface_enum">用于流量转发的 mesh 端口，类似于下一跳值。</ArgTableRow>
<ArgTableRow arg="lifetime" typ="time">如果此条目未用于流量转发，剩余生存时间。</ArgTableRow>
<ArgTableRow arg="age" typ="time">此 FDB 条目的生存时间。</ArgTableRow>
<ArgTableRow arg="metric" typ="num">路由协议用于确定“最佳”路径的度量值。</ArgTableRow>
<ArgTableRow arg="seq-number" typ="num">路由协议用于避免环路的序列号。</ArgTableRow>
</ArgTable>
