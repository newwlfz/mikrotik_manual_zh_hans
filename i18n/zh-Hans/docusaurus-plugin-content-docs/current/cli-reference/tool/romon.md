---
sidebar_key: "cli-reference/tool/romon"
title: "romon"
source: https://manual.mikrotik.com/docs/cli-reference/tool/romon
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## tool/romon 
**类型：** 设置目录

RoMON（Router Management Overlay Network）服务的设置。请参阅 [RoMON](./romon.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">禁用或启用 RoMON 功能。</ArgTableRow>
<ArgTableRow arg="id" typ="macAddr">用作此路由器 ID 的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="secrets" typ="multi { array-id, name: string
 }">用于 RoMON 消息哈希计算的全局密钥列表。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="current-id" typ="macAddr">当前使用的 RoMON ID；未设置 `id` 时，自动从端口 MAC 地址中选择。</ArgTableRow>
</ArgTable>
