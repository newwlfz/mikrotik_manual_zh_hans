---
sidebar_key: "cli-reference/iot/bluetooth/connections/characteristics"
sidebar_position: 2
title: "characteristics"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/connections/characteristics
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/connections/characteristics
**软件包：** iot
**类型：** 目录

已连接设备所支持的特征。请参阅 [Bluetooth](../../../../internet-of-things.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">特征名称，例如 `Device Name`。</ArgTableRow>
<ArgTableRow arg="uuid" typ="string">特征的 UUID，例如 `2a00`。`read`、`write`、`subscribe` 和 `unsubscribe` 命令使用该值。</ArgTableRow>
<ArgTableRow arg="handle" typ="num"></ArgTableRow>
<ArgTableRow arg="service-name" typ="string"></ArgTableRow>
<ArgTableRow arg="service-uuid" typ="string"></ArgTableRow>
<ArgTableRow arg="props" typ="multi { array-id, props: enum (bcast | read | write-no-resp | write | notify | indicate | write-signed | ext) { bcast:0x01, read:0x02, write-no-resp:0x04, write:0x08, notify:0x10, indicate:0x20, write-signed:0x40, ext:0x80 }
 }"></ArgTableRow>
<ArgTableRow arg="pdev" typ="enum">该特征所属的已连接设备。</ArgTableRow>
</ArgTable>
