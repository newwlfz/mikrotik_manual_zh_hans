---
sidebar_key: "cli-reference/zerotier/controller/member"
sidebar_position: 1
title: "member"
source: https://manual.mikrotik.com/docs/cli-reference/zerotier/controller/member
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## zerotier/controller/member 
**软件包：** zerotier
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">成员是否处于非活动状态。</ArgTableRow>
<ArgTableRow arg="A" typ="authorized">成员是否已获得授权。</ArgTableRow>
<ArgTableRow arg="B" typ="bridge">成员是否充当网桥。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="disabled" typ="bool">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="name" typ="string">成员的名称。</ArgTableRow>
<ArgTableRow arg="network" typ="enum" mandatory="1">成员所属的网络。</ArgTableRow>
<ArgTableRow arg="zt-address" typ="string" mandatory="1">成员的 ZeroTier 地址。</ArgTableRow>
<ArgTableRow arg="authorized" typ="bool">成员是否已授权加入网络。</ArgTableRow>
<ArgTableRow arg="bridge" typ="bool">成员是否充当网桥。</ArgTableRow>
<ArgTableRow arg="ip-address" typ="multi { array-id, addr: address (flags=46)
 }">分配给成员的 IP 地址。未配置该地址的成员在通过授权后，会从网络的 `ip-range` 中获取一个地址。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="lost" typ="bool">与成员的连接是否丢失。</ArgTableRow>
<ArgTableRow arg="last-seen" typ="time">距上次看到成员的时间。</ArgTableRow>
</ArgTable>
