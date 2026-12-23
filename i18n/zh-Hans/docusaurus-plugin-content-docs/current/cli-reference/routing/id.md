---
sidebar_key: "cli-reference/routing/id"
sidebar_position: 7
title: "id"
source: https://manual.mikrotik.com/docs/cli-reference/routing/id
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/id 
**类型：** Directory

全局 Router ID 选举配置。Router ID 既可显式配置，也可从路由器的某个 IP 地址中选举产生。

对于每个 VRF 表，RouterOS 都会添加一个动态 ID 实例，从该 VRF 中的某个 IP 地址中选举 Router ID：

```text
[admin@rack1_b33_CCR1036] /routing/id> print
Flags: D - DYNAMIC, I - INACTIVE
Columns: NAME, DYNAMIC-ID, SELECT-DYNAMIC-ID, SELECT-FROM-VRF
#   NAME   DYNAMIC-ID      SELECT-D   SELE
0 D main   111.111.111.2   only-vrf   main

```

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">如果获取有效 ID 时出现问题，则该项可能会变为非活动状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="id" typ="ipAddr" unset="1">显式设置 Router ID。如果未设置 Router ID，RouterOS 可以从已配置的 IP 地址中选择一个。请参阅 `select-dynamic-id` 和 `select-from-vrf`。</ArgTableRow>
<ArgTableRow arg="select-dynamic-id" typ="ubit (any, only-static, only-loopback, only-vrf, only-active, lowest)" unset="1">
选择 RouterOS 用于 Router ID 选举的 IP 地址：
- `any` - 路由器上找到的任意地址均可被选为 Router ID。
- `lowest` - 选择最低的 IP 地址。
- `only-static` - 仅选取静态配置的地址。
- `only-active` - 仅从活动 IP 地址中选择 ID。
- `only-loopback` - 仅从环回地址中选择 ID（环回地址是任意非点对点的 /32 地址）。
- `only-vrf` - 仅从选定的 VRF 中选择 ID。需与 `select-from-vrf` 配合使用。
</ArgTableRow>
<ArgTableRow arg="select-from-vrf" typ="enum" unset="1">用于 ID 选举时选择 IP 地址的 VRF。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="dynamic-id" typ="ipAddr">当前选中的 ID。</ArgTableRow>
</ArgTable>
