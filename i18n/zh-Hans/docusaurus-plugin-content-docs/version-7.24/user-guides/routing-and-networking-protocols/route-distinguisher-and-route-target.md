---
title: "Route Distinguisher and Route Target"
description: 'Route Distinguisher (RD) adds unique prefixes to customer addresses for VRF differentiation, while Route Targets control BGP routing information exchange between instances.'
tags:
  - 'bgp'
  - 'routing'
  - 'vrf'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T00:15:52.874Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## Route Distinguisher

Route Distinguisher（路由区分符）是添加到客户目标地址的唯一前缀，用于区分原本可能看起来相同的通告。例如，重叠的 VRF 子网可以通过唯一的路由区分符加以区分。

RD 是一个 64 位整数，分为三个部分：

- 类型（始终为 2 字节）。
- 管理子字段。
- 值或服务提供商子字段。

目前定义了三种格式类型。

| **2 字节**   | 2 字节     | 4 字节      |          |
|:--|:--|:--|:--|
| **Type 0**    | ASN        | 4 字节值    |          |
| **Type 1**    | 4 字节 IP  | 2 字节值    |          |
| **Type 2**    | 4 字节 ASN | 2 字节值    |          |

## Route Targets

路由目标是一种 BGP 扩展团体，用于控制路由实例之间路由信息的导入和导出。
