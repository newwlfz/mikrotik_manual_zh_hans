---
sidebar_key: "cli-reference/iot/bluetooth/whitelist"
sidebar_position: 7
title: "whitelist"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/whitelist
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/whitelist
**包：** iot
**类型：** 目录

当扫描器的 `filter-policy` 为 `whitelist` 时，扫描器接受的广播者地址（参见 [`scanners`](./scanners.md)）。条目可以带有注释，该注释会在条目匹配的广播报告中显示为 `filter-comment`。参见 [Bluetooth](../../../internet-of-things.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用，扫描器不会使用它。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="device" typ="enum" mandatory="1">该条目所适用的 Bluetooth 设备，来自 [`/iot/bluetooth`](/docs/cli-reference/iot/bluetooth/docs/cli-reference/iot/bluetooth)。</ArgTableRow>
<ArgTableRow arg="address-type" typ="enum (public | random | any) { public:0, random:1, any:2 }" mandatory="1">
广播者必须使用的地址类型。
- `public` - 匹配使用公共地址的广播者。
- `random` - 匹配使用随机地址的广播者。
- `any` - 匹配两种地址类型。
</ArgTableRow>
<ArgTableRow arg="address" typ="string" mandatory="1">要接受的 Advertiser 地址，由冒号分隔的六个八位组。用星号替代某个八位组可匹配任意值，且星号只允许出现在地址末尾：`AA:BB:CC:DD:EE:*`、`AA:BB:CC:DD:*:*`、`AA:*:*:*:*:*` 和 `*:*:*:*:*:*` 有效，而 `AA:*:*:BB:*:*` 会被拒绝并返回 `invalid mac/wildcard format`。</ArgTableRow>
</ArgTable>
