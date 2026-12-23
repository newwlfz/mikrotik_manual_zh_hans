---
sidebar_key: "cli-reference/routing/rip/interface-template"
sidebar_position: 2
title: "interface-template"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rip/interface-template
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/rip/interface-template 
**类型：** Directory

接口模板用于选择 RIP 实例运行的接口，并设置 RIP 如何使用这些接口。`/routing/rip/interface` 列出匹配的接口。详情请参阅 [RIP](/docs/user-guides/routing-and-networking-protocols/unicast)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum" mandatory="1">该模板所属的 RIP 实例。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">RIP 运行所在的接口或接口列表。</ArgTableRow>
<ArgTableRow arg="source-addresses" typ="object { address: address (flags=46)
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="cost" typ="num">该值会加到从该接口接收的每条路由的 metric 中。默认值：1。</ArgTableRow>
<ArgTableRow arg="split-horizon" typ="bool"></ArgTableRow>
<ArgTableRow arg="poison-reverse" typ="bool">启用 poison reverse（默认）时，在该接口上学到的路由会以 metric 16 通告回该接口。使用 `poison-reverse=no` 时，这些路由完全不会在该接口上通告。默认值：yes。</ArgTableRow>
<ArgTableRow arg="key-chain" typ="enum" unset="1">用于 MD5 身份验证的密钥链，来自 `/routing/rip/keys`。链路两端需要相同的密钥 ID 和密钥。未携带密钥或密钥错误的更新会记录为 `route,rip,warning` 消息，其路由不会被接受。两端的密钥链名称不需要匹配。若同时设置了 `password`，则使用密钥链。</ArgTableRow>
<ArgTableRow arg="password" typ="string" unset="1">用于明文身份验证的密码。每次更新中都会以未加密方式发送。仅在需要明文身份验证时才应设置。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (passive | strict)" unset="1">
RIP 如何使用接口：
- `passive` - 不在接口上发送更新，但接收更新。
- `strict` - 仅以单播方式向静态邻居发送更新，并忽略组播更新。
未设置 `mode` 时，会将更新发送到 224.0.0.9，并接收来自接口上所有路由器的更新。
</ArgTableRow>
<ArgTableRow arg="use-bfd" typ="bool" unset="1">是否对此接口上的邻居使用 BFD。BFD 需要一个允许该接口的 `/routing/bfd/configuration` 条目。BFD 会话中断时，将移除从该邻居学习到的路由。</ArgTableRow>
</ArgTable>
