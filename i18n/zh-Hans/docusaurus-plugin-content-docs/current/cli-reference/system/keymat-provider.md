---
sidebar_key: "cli-reference/system/keymat-provider"
title: "keymat-provider"
source: https://manual.mikrotik.com/docs/cli-reference/system/keymat-provider
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/keymat-provider
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (qkd | hkdf)"></ArgTableRow>
<ArgTableRow arg="key-size" typ="num">以 bit 为单位</ArgTableRow>
<ArgTableRow arg="qkd-address" typ="string">KME 设备地址</ArgTableRow>
<ArgTableRow arg="qkd-kme-id" typ="string">应与接收到的 TLS 证书中的 KME ID 一致</ArgTableRow>
<ArgTableRow arg="qkd-certificate" typ="enum (none)">该值同时指定 SAE ID</ArgTableRow>
<ArgTableRow arg="qkd-peer-sae-id" typ="string">对端（master 或 slave）SAE ID</ArgTableRow>
<ArgTableRow arg="qkd-cache-size" typ="num">缓存中保留的未使用密钥数量</ArgTableRow>
<ArgTableRow arg="hkdf-secret" typ="string"></ArgTableRow>
<ArgTableRow arg="hkdf-hash" typ="enum (sha256 | sha512)"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="qkd-cache-state" typ="num">缓存中当前未使用的密钥数量</ArgTableRow>
<ArgTableRow arg="qkd-total-keys-received" typ="num">已接收密钥的总数</ArgTableRow>
</ArgTable>
