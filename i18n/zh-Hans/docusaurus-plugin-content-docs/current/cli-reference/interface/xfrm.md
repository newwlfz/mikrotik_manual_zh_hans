---
sidebar_key: "cli-reference/interface/xfrm"
sidebar_position: 44
title: "xfrm"
source: https://manual.mikrotik.com/docs/cli-reference/interface/xfrm
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/xfrm
**类型：** 目录

XFRM 接口提供基于路由的 IPsec 端点。将 IPsec 策略组绑定到该接口，然后通过该接口路由远程网络的流量。策略组中的策略对进入该接口的流量进行加密，解密后的流量通过同一接口传递。

配置示例请参阅 [基于路由的 IPsec 与 XFRM 接口](../../virtual-private-networks/ipsec/route-based-ipsec-xfrm.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">接口是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。当使用该接口的 IPsec SA 建立时，该标志会出现。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">三层最大传输单元。默认值：`1400`。</ArgTableRow>
</ArgTable>
