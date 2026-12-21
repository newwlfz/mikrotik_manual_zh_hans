---
sidebar_key: "cli-reference/zerotier/peer"
title: "peer"
source: https://manual.mikrotik.com/docs/cli-reference/zerotier/peer
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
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

在较宽的终端窗口中，该列表还包含 `PATH` 列：每个 peer 的路径及其标志（例如 `active,preferred`）、peer 的 IP 地址和 UDP 端口（例如 `50.7.73.34/9993`），以及自收到来自该 peer 的数据包和向该 peer 发送数据包以来经过的时间（例如 `recvd:4s526ms,sent:9s766ms`）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="B" typ="bonded">Whether the peer is bonded.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">ZeroTier instance name.</ArgTableRow>
<ArgTableRow arg="zt-address" typ="string">ZeroTier address of the peer.</ArgTableRow>
<ArgTableRow arg="bonded" typ="bool">Whether the peer is bonded.</ArgTableRow>
<ArgTableRow arg="latency" typ="time">Latency to the peer.</ArgTableRow>
<ArgTableRow arg="role" typ="string">Role of the peer (PLANET, MOON, or LEAF).</ArgTableRow>
<ArgTableRow arg="path" typ="multi { array-id, path: string
 }">Active path to the peer.</ArgTableRow>
</ArgTable>
