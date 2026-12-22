---
sidebar_key: "cli-reference/zerotier/controller"
title: "controller"
source: https://manual.mikrotik.com/docs/cli-reference/zerotier/controller
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## zerotier/controller 
**包：** zerotier
**类型：** 目录

由路由器自身的 ZeroTier 控制器托管的网络。配置示例请参阅 [在 hAP ax³ 上自托管 ZeroTier 控制器](../../virtual-private-networks/zerotier-controller.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">控制器是否处于非活动状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="disabled" typ="bool">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="instance" typ="enum" mandatory="1">ZeroTier 实例名称。</ArgTableRow>
<ArgTableRow arg="name" typ="string" mandatory="1">网络名称。成员在 `/zerotier/interface` 中将其视为 `network-name`。</ArgTableRow>
<ArgTableRow arg="network" typ="string">16 位网络 ID。若不指定，路由器会在添加网络时创建该 ID；前 10 位是该实例的 ZeroTier 地址。</ArgTableRow>
<ArgTableRow arg="private" typ="bool">网络的访问控制。设为 `yes` 时，设备只有在 `/zerotier/controller/member` 中的对应条目为 `authorized=yes` 后才能加入。设为 `no` 时，任何知道网络 ID 的设备在加入时都会获得授权。</ArgTableRow>
<ArgTableRow arg="broadcast" typ="bool">允许接收广播（FF:FF:FF:FF:FF:FF）数据包。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">网络 MTU。</ArgTableRow>
<ArgTableRow arg="multicast-limit" typ="num">组播数据包的最大接收方数量。</ArgTableRow>
<ArgTableRow arg="ip-range" typ="super { first: address (flags=4)
, [last] [ -address (flags=4)]
 }">为没有 `ip-address` 的成员设置的地址范围，例如 172.16.16.1-172.16.16.254。</ArgTableRow>
<ArgTableRow arg="ip6-range" typ="super { first: address (flags=6)
, [last] [ -address (flags=6)]
 }">IPv6 范围，例如 `fd00:feed:feed:beef::-fd00:feed:feed:beef:ffff:ffff:ffff:ffff`。</ArgTableRow>
<ArgTableRow arg="ip6-rfc4193" typ="bool">rfc4193 模式在 /88 网络上为每个成员分配一个 /128。</ArgTableRow>
<ArgTableRow arg="ip6-6plane" typ="bool">在 /40 网络内为每个成员分配一个 /80，并使用 NDP 仿真，将该 /80 下的所有 IP 路由到其所有者。</ArgTableRow>
<ArgTableRow arg="routes" typ="object { route: super { dst: address (flags=46/)
, [gw] [ @address (flags=46)]
 }
 }">成员获得的路由，格式为 `Routes ::= Route[,Routes] Route ::= Dst[@Gw]`。仅当 `routes` 包含某个子网且该子网覆盖某个地址时，成员才会从 `ip-range` 中获得该地址；例如，`ip-range=172.27.27.10-172.27.27.20` 与 `routes=172.27.27.0/24` 搭配使用。</ArgTableRow>
</ArgTable>
