---
title: "dhcp-server"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ipv6/dhcp-server
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/dhcp-server
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="prefix-pool" typ="alt { prefix-pool-static: enum (static-only) { static-only:0xffffffff }
, prefix-pool-name: enum
 }">动态前缀绑定将从中获取前缀的地址池</ArgTableRow>
<ArgTableRow arg="address-pool" typ="alt { address-pool-static: enum (static-only) { static-only:0xffffffff }
, address-pool-name: enum
 }">动态地址绑定将从中获取地址的地址池（地址池前缀长度必须为 128）</ArgTableRow>
<ArgTableRow arg="lease-time" typ="time">新建和延长绑定的持续时间</ArgTableRow>
<ArgTableRow arg="rapid-commit" typ="bool">追加 Rapid Commit 选项，以使用两个数据包的 Solicit-Reply 交换</ArgTableRow>
<ArgTableRow arg="use-radius" typ="enum (no | yes | accounting)">使用 RADIUS 服务器进行认证</ArgTableRow>
<ArgTableRow arg="preference" typ="num">通告消息优先级；优先级值最高的服务器优先于其他所有服务器</ArgTableRow>
<ArgTableRow arg="binding-script" typ="alt { script: string
 }"></ArgTableRow>
<ArgTableRow arg="dhcp-option" typ="multi { array-id, option: alt { option: enum
, option-set: enum
 }
 }"></ArgTableRow>
<ArgTableRow arg="insert-queue-before" typ="enum (first | bottom) { first:0, bottom:0xffffffff }"></ArgTableRow>
<ArgTableRow arg="parent-queue" typ="enum (none) { none:0 }"></ArgTableRow>
<ArgTableRow arg="route-distance" typ="num">路由表中已下发客户端绑定的 distance</ArgTableRow>
<ArgTableRow arg="allow-dual-stack-queue" typ="bool"></ArgTableRow>
<ArgTableRow arg="use-reconfigure" typ="bool"></ArgTableRow>
<ArgTableRow arg="address-lists" typ="multi { array-id, address-list: string
 }">将绑定前缀/地址添加到的地址列表（可由绑定级 address-lists 参数覆盖）</ArgTableRow>
<ArgTableRow arg="ignore-ia-na-bindings" typ="bool">服务器将忽略客户端发送消息中的 IA_NA 选项，并将其视为消息中不含这些选项。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="duid" typ="string"></ArgTableRow>
</ArgTable>
