---
title: "controller"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/zerotier/controller
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## zerotier/controller 
**包：** zerotier
**类型：** 目录

ZeroTier 配置控制器。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">控制器是否处于非活动状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="disabled" typ="bool">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="instance" typ="enum" mandatory="1">ZeroTier 实例名称。</ArgTableRow>
<ArgTableRow arg="name" typ="string" mandatory="1">此控制器的短名称。</ArgTableRow>
<ArgTableRow arg="network" typ="string">16 位网络 ID。</ArgTableRow>
<ArgTableRow arg="private" typ="bool">启用访问控制。</ArgTableRow>
<ArgTableRow arg="broadcast" typ="bool">允许接收广播（FF:FF:FF:FF:FF:FF）数据包。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">网络 MTU。</ArgTableRow>
<ArgTableRow arg="multicast-limit" typ="num">组播数据包的最大接收方数量。</ArgTableRow>
<ArgTableRow arg="ip-range" typ="super { first: address (flags=4)
, [last] [ -address (flags=4)]
 }">IP 范围，例如 172.16.16.1-172.16.16.254。</ArgTableRow>
<ArgTableRow arg="ip6-range" typ="super { first: address (flags=6)
, [last] [ -address (flags=6)]
 }">IPv6 范围，例如 `fd00:feed:feed:beef::-fd00:feed:feed:beef:ffff:ffff:ffff:ffff`。</ArgTableRow>
<ArgTableRow arg="ip6-rfc4193" typ="bool">rfc4193 模式在 /88 网络上为每个成员分配一个 /128。</ArgTableRow>
<ArgTableRow arg="ip6-6plane" typ="bool">在 /40 网络内为每个成员分配一个 /80，并使用 NDP 仿真，将该 /80 下的所有 IP 路由到其所有者。</ArgTableRow>
<ArgTableRow arg="routes" typ="object { route: super { dst: address (flags=46/)
, [gw] [ @address (flags=46)]
 }
 }">使用以下格式推送路由：`Routes ::= Route[,Routes] Route ::= Dst[@Gw]`。</ArgTableRow>
</ArgTable>
