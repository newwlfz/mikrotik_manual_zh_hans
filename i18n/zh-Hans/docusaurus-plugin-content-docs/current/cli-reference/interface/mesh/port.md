---
sidebar_key: "cli-reference/interface/mesh/port"
sidebar_position: 2
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/interface/mesh/port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/mesh/port 
**类型：** Directory

属于 mesh 接口的接口。请参阅 [HWMP+ mesh](/docs/wireless/abgn/hwmpplus-mesh)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">接口名称，将包含在 mesh 中。</ArgTableRow>
<ArgTableRow arg="mesh" typ="iface_enum" mandatory="1">该端口所属的 Mesh 接口。</ArgTableRow>
<ArgTableRow arg="path-cost" typ="num">接口的路径开销，路由协议用它来确定“最佳”路径。默认值：`10`。</ArgTableRow>
<ArgTableRow arg="hello-interval" typ="time">发送 HWMP+ Hello 消息的最大间隔。仅用于 Ethernet 类型端口。默认值：`10s`。</ArgTableRow>
<ArgTableRow arg="port-type" typ="enum (auto | WDS | wireless | ethernet) { auto:0, WDS:1, wireless:2, ethernet:3 }">
要使用的端口类型
- `auto`（默认）：根据底层接口的类型自动确定端口类型。
- `WDS`：无线分布式系统接口。从无线连接数据中获知远端 MAC 地址。
- `ethernet`：通过 HWMP+ Hello 消息或接收、转发的流量中的源 MAC 地址获知远端 MAC 地址。
- `wireless`：从无线连接数据中获知远端 MAC 地址。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="active-port-type" typ="enum (wireless | WDS | ethernet-mesh | ethernet-bridge | ethernet-mixed) { wireless:1, WDS:2, ethernet-mesh:3, ethernet-bridge:4, ethernet-mixed:5 }">实际使用的端口类型和状态。</ArgTableRow>
<ArgTableRow arg="dr-address" typ="macAddr"></ArgTableRow>
</ArgTable>
