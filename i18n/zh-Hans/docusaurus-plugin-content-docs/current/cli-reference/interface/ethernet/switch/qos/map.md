---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/map"
title: "map"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/map
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T23:07:38.462Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/qos/map
**系统能力：** rbswitch 和 crs_prestera
**类型：** 目录

用于可信数据包的优先级到配置映射表（一个或多个）。所有交换芯片都有一个内置映射表，即 **default**。此外，某些型号允许用户定义自定义映射表，并通过 **qos-map** 属性将不同的映射表分配给各个交换机端口：

- 基于 **Marvell Prestera **98DX224S, 98DX226S**** 或 ****98DX3236**** 交换芯片型号的设备仅支持一个映射表，即 default。
- 基于 **Marvell Prestera 98DX8xxx**、**98DX4xxx** 交换芯片或 **98DX325x** 型号的设备最多支持 12 个映射表（默认映射表 + 11 个用户定义映射表）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded"></ArgTableRow>
<ArgTableRow arg="I" typ="inactive"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">The user-defined name of the mapping table.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-id" typ="num"></ArgTableRow>
</ArgTable>
