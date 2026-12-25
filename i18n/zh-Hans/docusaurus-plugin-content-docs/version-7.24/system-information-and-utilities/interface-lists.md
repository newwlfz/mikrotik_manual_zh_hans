---
title: "接口列表"
description: "RouterOS 中的 Interface Lists 允许定义接口集合，从而在各种配置中简化管理。主菜单列出预定义和自定义的接口列表，而 member 子菜单用于处理静态配置的成员。动态接口会根据标志位自动加入或排除，使用网桥时需谨慎处理，以避免出现非预期的行为。"
tags:
  - 'interface-lists'
  - 'firewall'
  - 'bridging'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/interface-lists
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "接口列表"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

可定义一组接口，以便在 Neighbor Discovery、防火墙、网桥和 Internet Detect 等基于接口的配置部分中更方便地管理接口。

## Lists

**子菜单：** `/interface/list`

该菜单包含路由器上所有可用接口列表的信息。共有四个预定义列表：`all`（包含所有接口）、`none`（不包含任何接口）、`dynamic`（包含动态接口）和 `static`（包含静态接口）。也可创建其他接口列表。

:::info
动态接口是带有 “dynamic” 标志的接口。任何没有 dynamic 标志的接口都将属于 `static` 接口列表。
:::

| 属性 | 说明 |
| :-- | :-- |
| **name** (*string*) | 接口列表的名称 |
| **include** (*string*) | 定义其成员被包含到该列表中的接口列表。可以用逗号分隔添加多个列表 |
| **exclude** (*string*) | 定义其成员被从该列表中排除的接口列表。可以用逗号分隔添加多个列表 |

成员按以下顺序添加到接口列表：

1. 将 include 的成员添加到接口列表。
2. 将 exclude 的成员从列表中移除。
3. 将静态配置的成员添加到列表。

## Members

**子菜单：** `/interface/list/member`

本子菜单包含有关每个接口列表中静态配置的接口成员的信息。请注意，通过 include 和 exclude 语句动态添加的接口不会显示在此子菜单中。

| 属性 | 描述 |
| :-- | :-- |
| **interface**（*string*） | 接口的名称 |
| **list**（*string*） | 接口列表的名称 |

:::info
在处理网桥和列表时务必格外小心。将网桥添加为成员并不等同于添加其所有端口！而将所有从属端口添加为成员也不等同于添加网桥本身。这尤其会影响 neighbor discovery 的功能。
:::
