---
sidebar_key: "cli-reference/routing/id"
sidebar_position: 7
title: "id"
source: https://manual.mikrotik.com/docs/cli-reference/routing/id
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:45:06.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/id {#routingid}
**类型：** 目录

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
<ArgTableRow arg="I" typ="inactive">If there was a problem getting a valid ID, then the item can become inactive.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="id" typ="ipAddr" unset="1">Router ID to set explicitly. If the Router ID is not set, RouterOS can elect it from one of the configured IP addresses. See `select-dynamic-id` and `select-from-vrf`.</ArgTableRow>
<ArgTableRow arg="select-dynamic-id" typ="ubit (any, only-static, only-loopback, only-vrf, only-active, lowest)" unset="1">
Select which IP addresses RouterOS uses for Router ID election:
- `any` - any address found on the router can be elected as the Router ID.
- `lowest` - select the lowest IP address.
- `only-static` - pick only statically configured addresses.
- `only-active` - select an ID only from active IP addresses.
- `only-loopback` - select an ID only from loopback addresses (loopback address is any non-point-to-point /32 address).
- `only-vrf` - select an ID only from the selected VRF. Works with `select-from-vrf`.
</ArgTableRow>
<ArgTableRow arg="select-from-vrf" typ="enum" unset="1">VRF from which to select IP addresses for the ID election.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="dynamic-id" typ="ipAddr">Currently selected ID.</ArgTableRow>
</ArgTable>
