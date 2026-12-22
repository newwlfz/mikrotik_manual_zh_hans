---
sidebar_key: "cli-reference/interface/bridge/port/mst-override"
title: "mst-override"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/port/mst-override
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/port/mst-override 
**类型：** 目录

每个 MST 实例的网桥端口优先级和路径开销，用于选择 MSTP 区域内各 VLAN 组的路径。仅当网桥运行 MSTP 时才能添加条目。请参阅 [Spanning Tree Protocol](../../../../bridging-and-switching/user-guides/spanning-tree-protocol.md#mst-override)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">动态条目。RouterOS 会为每个网桥端口和 MST 实例添加一个条目。针对同一端口和实例配置的条目会替换它。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">该条目适用的网桥端口。</ArgTableRow>
<ArgTableRow arg="identifier" typ="num" mandatory="1">MST 实例标识符，与 `/interface/bridge/msti` 中相同。</ArgTableRow>
<ArgTableRow arg="priority" typ="enum (0x00 | 0x10 | 0x20 | 0x30 | 0x40 | 0x50 | 0x60 | 0x70 | 0x80 | 0x90 | 0xa0 | 0xb0 | 0xc0 | 0xd0 | 0xe0 | 0xf0) { 0x00:0x00, 0x10:0x10, 0x20:0x20, 0x30:0x30, 0x40:0x40, 0x50:0x50, 0x60:0x60, 0x70:0x70, 0x80:0x80, 0x90:0x90, 0xa0:0xa0, 0xb0:0xb0, 0xc0:0xc0, 0xd0:0xd0, 0xe0:0xe0, 0xf0:0xf0 }">MST 实例的端口优先级，步长为 16（`0x10`）。在区域根网桥背向它的端口上设置：下游网桥优先选择优先级较低的端口。默认值：0x80。</ArgTableRow>
<ArgTableRow arg="internal-path-cost" typ="num">该端口在 MST 实例中的路径开销。在朝向区域根网桥的端口上设置：优先选择路径开销较低的端口。未设置值时，端口将根据接口速率和网桥 `port-cost-mode` 使用自动路径开销。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="debug-info" typ="string"></ArgTableRow>
</ArgTable>
