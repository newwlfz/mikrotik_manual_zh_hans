---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/map"
title: "map"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/map
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/qos/map
**系统能力：** rbswitch 和 crs_prestera
**类型：** 目录

受信任数据包的优先级到配置文件映射表。所有交换芯片都有一个内置映射表：**default**。部分型号还支持用户定义的映射表，可通过 [QoS 端口](./port.md) 的 `map` 属性将其分配给交换机端口：

- 基于 **Marvell Prestera 98DX224S**、**98DX226S** 或 **98DX3236** 交换芯片的设备仅支持默认映射表。在 98DX3236 上，用户定义的映射表会保持未激活状态（`I` 标志）。
- 基于 **Marvell Prestera 98DX8xxx** 和 **98DX4xxx** 交换芯片的设备，以及 **98DX325x** 设备，最多支持 12 个映射表（默认映射表和 11 个用户定义的映射表）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded"></ArgTableRow>
<ArgTableRow arg="I" typ="inactive"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">映射表的用户自定义名称。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-id" typ="num"></ArgTableRow>
</ArgTable>
