---
title: "Tmpfs"
description: "Tmpfs 允许将 RAM 用作文件系统，最大大小可配置，但在重启或断电后会被清空。"
tags:
  - 'storage'
  - 'tmpfs'
source: https://manual.mikrotik.com/docs/7.24/storage/tmpfs
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T22:07:17.937Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage/tmpfs) 软件包。
:::

Tmpfs 允许将部分 RAM 用作文件系统。它不能用作块设备。

:::warning

重启或断电后，tmpfs 会被清空。
:::

## 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **tmpfs-max-size** | Tmpfs 文件系统的最大大小 |

## 配置示例 {#configuration-example}

```ros
add type=tmpfs tmpfs-max-size=10G
```
