---
sidebar_key: "cli-reference/user-manager/attribute"
sidebar_position: 2
title: "attribute"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/attribute
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/attribute {#user-managerattribute}
**包：** userman-5
**类型：** 目录

User Manager 可发送给路由器的 RADIUS 属性。用户和组在 `attributes` 中为这些属性命名。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">预定义属性。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">属性的名称，与用户和组中 `attributes` 所使用的名称一致。</ArgTableRow>
<ArgTableRow arg="vendor-id" typ="enum (standard | Cisco | Microsoft | Mikrotik) { standard:0, Cisco:9, Microsoft:311, Mikrotik:14988 }">属性的厂商编号，或以下名称之一：`standard`、`Mikrotik`、`Microsoft`、`Cisco`。默认：`standard`。</ArgTableRow>
<ArgTableRow arg="type-id" typ="num" mandatory="1">该属性在厂商字典中的编号。</ArgTableRow>
<ArgTableRow arg="value-type" typ="enum (ip-address | string | uint32 | hex | ip6-prefix | macro)" mandatory="1">值格式：`string`、`uint32`、`ip-address`（IPv4 或 IPv6）、`ip6-prefix`、`hex` 或 `macro`。</ArgTableRow>
<ArgTableRow arg="packet-types" typ="ubit (access-accept, access-challenge)">可包含该属性的消息：`access-accept`、`access-challenge`。默认值：`access-accept`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string">预定义属性的原始名称。</ArgTableRow>
<ArgTableRow arg="standard-name" typ="string">当供应商和编号已知时，该属性在 RADIUS 字典中的名称。</ArgTableRow>
</ArgTable>
