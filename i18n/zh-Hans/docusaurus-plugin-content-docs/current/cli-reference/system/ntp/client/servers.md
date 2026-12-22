---
sidebar_key: "cli-reference/system/ntp/client/servers"
sidebar_position: 2
title: "servers"
source: https://manual.mikrotik.com/docs/cli-reference/system/ntp/client/servers
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/ntp/client/servers 
**类型：** 目录

客户端的 NTP 服务器。静态条目在此处添加，或在 [`/system/ntp/client`](/docs/cli-reference/system/ntp/client/docs/cli-reference/system/ntp/client) 中通过 `servers` 添加；从 DHCP 学习到的条目（DHCP Client 启用 `use-peer-ntp=yes` 时）为动态条目。详情请参阅 [NTP](../../../../system-information-and-utilities.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">动态条目，从 DHCP 学习。动态条目无法编辑。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="address (flags=46D)" mandatory="1">NTP 服务器的 IP 地址或域名。IPv4 和 IPv6 地址可带有 `@vrf` 后缀，链路本地 IPv6 地址可带有 `%interface` 后缀。域名通过 `/ip/dns` 解析，结果显示在 `resolved-address` 中。</ArgTableRow>
<ArgTableRow arg="min-poll" typ="num">对该服务器两次查询之间的最短间隔，以 2 的幂次（秒）表示（6 表示每 64 s 一次）。必须小于 `max-poll`。范围：3..17。默认值：6。</ArgTableRow>
<ArgTableRow arg="max-poll" typ="num">发往该服务器的查询之间的最长间隔，以 2 的幂次表示秒数（10 表示 1024 秒）。范围：3..17。默认值：10。</ArgTableRow>
<ArgTableRow arg="iburst" typ="bool">启用后，客户端会在添加服务器后立即发送一段间隔约 1 秒的突发查询，以便快速获得初始估计值。默认值：yes。</ArgTableRow>
<ArgTableRow arg="auth-key" typ="enum (none) { none:0 }">用于验证该服务器回复的密钥，取自 [`/system/ntp/key`](../key.md)。未通过验证的回复会被拒绝（crypto NAK），客户端也不会进行同步。默认值：none。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="resolved-address" typ="address (flags=46)">`address` 中的域名所解析到的 IP 地址。</ArgTableRow>
</ArgTable>
