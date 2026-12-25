---
title: "路由区分符和路由目标"
description: "Route Distinguisher（RD）为客户地址添加唯一前缀，以便区分 VRF；而 Route Targets 控制实例之间的 BGP 路由信息交换。"
tags:
  - 'bgp'
  - 'routing'
  - 'vrf'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "路由区分符与路由目标"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

## Route Distinguisher

Route Distinguisher（路由区分符）是添加到客户目标地址的唯一前缀，用于区分原本可能看起来相同的通告。例如，重叠的 VRF 子网可以通过唯一的路由区分符加以区分。

RD 是一个 64 位（8 字节）整数，分为三个部分：

- 类型（始终为 2 字节）。
- 管理子字段。
- 值或服务提供商子字段。

目前定义了三种格式类型。

| **2 bytes**   |            |              |
|:--|:--|:--|
| **Type 0**    | 2-byte ASN | 4-byte value |
| **Type 1**    | 4-byte IP  | 2-byte value |
| **Type 2**    | 4-byte ASN | 2-byte value |

## Route Targets

路由目标是一种 BGP 扩展团体，用于控制路由实例之间路由信息的导入和导出。
