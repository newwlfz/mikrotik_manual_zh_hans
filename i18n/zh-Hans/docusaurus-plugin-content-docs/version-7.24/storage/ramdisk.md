---
title: "Ramdisk"
description: "RAMdisk 可将内存用作存储块设备，支持 RAID 配置，并需要 Storage 软件包。重启或断电后其内容会被清除，大小可通过 ramdisk-size 属性配置。"
tags:
  - 'storage'
  - 'ramdisk'
source: https://manual.mikrotik.com/docs/7.24/storage/ramdisk
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T21:38:06.969Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage/ramdisk) 软件包。
:::

RAMdisk 允许将一部分 RAM 用作附加设备（块设备）。与 tmpfs 相比，这样可以将 RAM 用作 RAID 的一部分，或用于其他任何需要设备而非文件夹的配置。

:::warning

重启或断电后，RAMdisk 中的数据将被清除。
:::

## 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **ramdisk-size** | 要创建的块设备的大小 |

## 配置示例 {#configuration-example}

```ros
/disk/add type=ramdisk ramdisk-size=500M
```

使用 Ramdisk 前，请先将其格式化：

```routeros
/disk/format ramdisk1
```
