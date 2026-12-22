---
sidebar_key: "cli-reference/interface/bridge/msti"
title: "msti"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/msti
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/msti
**类型：** 目录

运行 MSTP 的网桥的 MST 实例。每个实例对 VLAN ID 进行分组，使 MSTP 区域内的每个 VLAN 组都能拥有各自的区域根网桥和路径。关于 MSTP 如何使用这些实例，请参阅 [Spanning Tree Protocol](../../../bridging-and-switching/user-guides/spanning-tree-protocol.md#mst-instances)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">动态条目。RouterOS 为每个 MSTP 网桥添加 MSTI0 条目（标识符 0），其中包含网桥优先级以及所有未被其他实例映射的 VLAN ID。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="identifier" typ="num" mandatory="1">MST 实例标识符，取值范围为 1 到 31。该标识符仅在 MSTP 区域内有效：其他区域可以将同一标识符映射到其他 VLAN。</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" mandatory="1">该 MST 实例所属的网桥。</ArgTableRow>
<ArgTableRow arg="priority" typ="alt { priority: enum (0x0000 | 0x1000 | 0x2000 | 0x3000 | 0x4000 | 0x5000 | 0x6000 | 0x7000 | 0x8000 | 0x9000 | 0xa000 | 0xb000 | 0xc000 | 0xd000 | 0xe000 | 0xf000) { 0x0000:0x0000, 0x1000:0x1000, 0x2000:0x2000, 0x3000:0x3000, 0x4000:0x4000, 0x5000:0x5000, 0x6000:0x6000, 0x7000:0x7000, 0x8000:0x8000, 0x9000:0x9000, 0xa000:0xa000, 0xb000:0xb000, 0xc000:0xc000, 0xd000:0xd000, 0xe000:0xe000, 0xf000:0xf000 }
, priority: num [0 .. 65535]
 }">MST 实例优先级，用于选举 MSTP 区域内该实例 VLAN 组的区域根网桥。仅接受以 4096（`0x1000`）为步进的值：`0x0000`、`0x1000`、`0x2000` ... `0xf000`，或其十进制等值。区域根网桥 ID 会在优先级后加上实例标识符，例如优先级为 `0x1000`、标识符为 2 时显示为 `0x1002`。默认：0x8000。</ArgTableRow>
<ArgTableRow arg="vlan-mapping" typ="multi { vlan-range: range [1 .. 4094]
 }" mandatory="1">MST 实例的 VLAN ID。接受 VLAN 范围和逗号分隔的值，例如 `vlan-mapping=100-115,120`。一个 VLAN ID 只能属于一个实例。未被任何实例映射的 VLAN ID 属于 MSTI0。MSTP 区域内所有网桥上的 VLAN 映射、区域名称和区域修订级别必须一致。</ArgTableRow>
</ArgTable>
