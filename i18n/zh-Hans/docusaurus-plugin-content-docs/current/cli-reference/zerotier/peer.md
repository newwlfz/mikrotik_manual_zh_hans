---
sidebar_key: "cli-reference/zerotier/peer"
title: "peer"
source: https://manual.mikrotik.com/docs/cli-reference/zerotier/peer
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## zerotier/peer
**软件包：** zerotier
**类型：** 目录

ZeroTier 的对等节点（peer）是一个信息性区域，列出你的节点已知的节点。ZeroTier 的根服务器具有 `PLANET` 角色。节点只有在加入并获授权于同一网络后，才能相互通信。示例请参阅 [ZeroTier](../../virtual-private-networks.md)。

```ros
[admin@MikroTik] > /zerotier/peer/print
Columns: INSTANCE, ZT-ADDRESS, LATENCY, ROLE
# INSTANCE  ZT-ADDRESS  LATENCY  ROLE
0 zt1       778cde7190  138ms    PLANET
1 zt1       cafe04eba9  29ms     PLANET
2 zt1       cafe80ed74  161ms    PLANET
3 zt1       cafefd6717  250ms    PLANET
4 zt1       e47058aa3e  15ms     LEAF
```

在更宽的终端中，列表还会显示 `PATH` 列：通往每个节点的路径，包含其标志（例如 `active,preferred`）、节点的 IP 地址和 UDP 端口（例如 `50.7.73.34/9993`），以及自上次从该节点接收数据包和向其发送数据包以来经过的时间（例如 `recvd:4s526ms,sent:9s766ms`）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="B" typ="bonded">该对端是否已绑定。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">ZeroTier 实例名称。</ArgTableRow>
<ArgTableRow arg="zt-address" typ="string">对等节点的 ZeroTier 地址。</ArgTableRow>
<ArgTableRow arg="bonded" typ="bool">对等节点是否已绑定。</ArgTableRow>
<ArgTableRow arg="latency" typ="time">到对等节点的延迟。</ArgTableRow>
<ArgTableRow arg="role" typ="string">对等节点的角色（PLANET、MOON 或 LEAF）。</ArgTableRow>
<ArgTableRow arg="path" typ="multi { array-id, path: string
 }">到对等体的活动路径。</ArgTableRow>
</ArgTable>
