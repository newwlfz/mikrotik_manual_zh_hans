---
sidebar_key: "cli-reference/routing/pimsm/uib-sg"
sidebar_position: 9
title: "uib-sg"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/uib-sg
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/pimsm/uib-sg 
**Conditions:** !smips
**类型：** Directory

源特定 (S,G) 条目：向组发送数据的源，以及 IGMPv3/MLDv2 接收者的 (S,G) 加入。只读。请参阅 [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="K" typ="keepalive">keepalive</ArgTableRow>
<ArgTableRow arg="S" typ="spt-bit">最短路径树（SPT）位指示转发是沿 (S,G) 最短路径树进行，还是沿 (\*,G) 树进行。在源特定树构建期间，路由器可以具有 (S,G) 状态，同时仍在 (\*,G) 状态上转发。当 SPT 位为 false 时，仅使用 (\*,G) 转发状态转发从 S 到 G 的数据包。当 SPT 位为 true 时，同时使用 (\*,G) 和 (S,G) 转发状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">创建组播组所在的 PIM 实例的名称。</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46i)">组播组地址。</ArgTableRow>
<ArgTableRow arg="source" typ="address (flags=46i)">组播组的源 IP 地址。</ArgTableRow>
<ArgTableRow arg="rpf" typ="address (flags=46i)">朝向源的逆向路径转发（RPF）邻居，格式为 `address%interface`：本路由器向该路由器发送其 (S,G) Join 消息，而该接口即通往该路由器的接口。</ArgTableRow>
<ArgTableRow arg="register" typ="enum (join | join-pending | prune)">
发送方网络的指定路由器上该源的 Register 机制状态（[RFC 7761](https://www.rfc-editor.org/rfc/rfc7761) 第 4.4 节）。
- `join` - 路由器向 RP 注册该源：通过 Register 消息将数据发送给 RP。
- `join-pending` - RFC 7761 第 4.4 节中的 Join-Pending 状态。
- `prune` - RP 要求路由器停止注册（Register-Stop）。
</ArgTableRow>
</ArgTable>
