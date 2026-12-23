---
sidebar_key: "cli-reference/iot/bluetooth/advertisers/ad-structures"
sidebar_position: 1
title: "ad-structures"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/advertisers/ad-structures
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/advertisers/ad-structures 
**软件包：** iot
**类型：** 目录

AD 结构：[广播者](../advertisers.md) 广播的有效载荷片段。在此处创建这些结构，然后在广播者的 `ad-structures` 属性中列出它们的名称。删除结构也会将其从广播者中移除。请参阅 [Bluetooth](../../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">AD 结构的名称。广播者通过此名称引用该结构。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (short-local-name | complete-local-name | service-data | manufacturer-data) { short-local-name:8, complete-local-name:9, service-data:22, manufacturer-data:255 }" mandatory="1">
AD 结构的类型。它设置结构的类型八位组以及 `data` 的格式。
- `short-local-name` - 缩短的本地名称（0x08），`data` 为文本。
- `complete-local-name` - 完整本地名称（0x09），`data` 为文本。
- `service-data` - 服务数据（0x16），`data` 为十六进制格式。
- `manufacturer-data` - 制造商特定数据（0xFF），`data` 为十六进制格式，并以公司 ID 的两个字节开头。
</ArgTableRow>
<ArgTableRow arg="data" typ="string" mandatory="1">AD 结构的内容：名称类型为文本，`service-data` 和 `manufacturer-data` 为十六进制字符。空文本和无效的十六进制数据将被拒绝。</ArgTableRow>
</ArgTable>
