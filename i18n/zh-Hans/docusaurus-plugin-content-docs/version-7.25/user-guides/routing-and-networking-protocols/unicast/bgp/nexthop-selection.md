---
title: "下一跳选择"
description: "BGP 在输入和输出方向上的下一跳选择过程。"
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/unicast/bgp/nexthop-selection
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "下一跳选择"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

RouterOS 不会对 BGP 输入执行严格的下一跳检查，而是依赖用户创建的[过滤规则](../../../../cli-reference/routing/filter/rule.md)。

对输入执行的操作：

- 从 BGP **NEXT_HOP** 属性读取下一跳。
- 对于多协议 NLRI，检查下一跳长度是否有效：
  - 如果长度无效，发送 Update 错误通知并退出。
  - 存储下一跳值。
  - 如果更新报文中出现链路本地下一跳：
    - 确定连接接口。
    - 存储链路本地地址和接口。
- 应用输入过滤规则中的下一跳操作。
- 将路由发送到主计算进程，由该进程确定下一跳可达性。

## BGP 输出 {#bgp-output}

- 如果 [`nexthop-choice`](../../../../cli-reference/routing/bgp/connection.md#nexthop-choice) 不是 `force-self`，或者路由 AFI 不是 IPv4 或 IPv6：
  - 如果对端是路由反射器，或者 [`nexthop-choice`](../../../../cli-reference/routing/bgp/connection.md#nexthop-choice) 为 `propagate`，或者对端不是 eBGP：
    - 检查下一跳 AFI，并尝试设置出方向的链路本地下一跳。
    - 检查下一跳 AFI，并尝试设置出方向的下一跳。
  - 如果出方向的下一跳仍未设置，且 BGP 对端不是 multihop：
    - 遍历可用的直连下一跳，并尝试设置出方向的下一跳和 LL 下一跳。
  - 如果出方向的下一跳等于远端的 [`router-id`](../../../../cli-reference/routing/bgp/instance.md#router-id)，则取消设置出方向的下一跳。
  - 如果出方向的下一跳等于远端对端的地址，则取消设置出方向的下一跳。
  - 如果对端地址所在接口与 LL 下一跳的接口不同，则取消设置出方向的 LL 下一跳。
  - 如果出方向的 LL 下一跳等于远端对端的地址，则取消设置出方向的 LL 下一跳。
- 如果出方向的下一跳仍未设置，则检查 AFI 并设置对端的 local-address。
- 如果出方向的下一跳仍未设置，且路由 AFI 为 IPv6 或 L2VPN：
  - 如果对端的本地地址为 IPv4，则将出方向的下一跳设置为 IPv6 映射的对端本地地址。
