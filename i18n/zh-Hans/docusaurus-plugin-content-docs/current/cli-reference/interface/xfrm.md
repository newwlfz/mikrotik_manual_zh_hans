---
sidebar_key: "cli-reference/interface/xfrm"
sidebar_position: 44
title: "xfrm"
source: https://manual.mikrotik.com/docs/cli-reference/interface/xfrm
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T04:46:32.543Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/xfrm
**类型：** 目录

XFRM 接口提供基于路由的 IPsec 端点。将 IPsec 策略组绑定到该接口，然后通过该接口路由远程网络的流量。策略组中的策略对进入该接口的流量进行加密，解密后的流量通过同一接口传递。

配置示例请参阅 [基于路由的 IPsec 与 XFRM 接口](/docs/virtual-private-networks/ipsec/route-based-ipsec-xfrm)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Whether the interface is disabled.</ArgTableRow>
<ArgTableRow arg="R" typ="running">Whether the interface is running. The flag appears when an IPsec SA that uses the interface is established.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Interface name.</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">Layer 3 maximum transmission unit. Default: `1400`.</ArgTableRow>
</ArgTable>
