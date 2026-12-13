---
title: "加密存储（dm-crypt）"
description: "加密存储（dm-crypt）使用 `dm_crypt` 为块设备提供透明磁盘加密，并支持槽名称、加密密钥和后端驱动器等属性。示例演示了如何在 USB 或 RAID1 阵列上创建加密文件系统，并给出格式化操作说明。"
tags:
  - 'dm-crypt'
  - 'encryption'
  - 'storage'
source: https://manual.mikrotik.com/docs/7.24/storage/encrypted-storage
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "加密存储（dm-crypt）"
translated_at: "2026-12-13T21:38:06.969Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage/encrypted-storage) 软件包。
:::

驱动器或设备与 `type=crypted` 配合使用，以创建 `dm_crypt` 加密存储。`dm-crypt` 是一种透明磁盘加密子系统，旨在为块设备提供加密。

## 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **slot** *(string;* Default: ) | 文件系统的名称 |
| **encryption-key** *(string;* Default: ) | 用于解密的密钥 |
| **crypted-backend** *(string;* Default: ) | 要加密的驱动器或分区 |

## 示例 {#examples}

### 简单加密文件系统 {#simple-crypted-file-system}

要创建加密文件系统：

```ros
/disk
add crypted-backend=usb1 encryption-key=<secret_key> slot=crypted-usb1 type=crypted
```

创建完成后，格式化该文件系统即可使用。

```ros
/disk/format crypted-usb1 file-system=ext4 
```

### 带完整性校验的加密 RAID1 阵列 {#crypted-raid1-array-with-integrity-check}

创建 RAID1 阵列，并在其上创建加密文件系统：

```routeros
/disk
add raid-device-count=2 raid-type=1 slot=raid1 type=raid
set nvme3 raid-master=raid1 raid-role=0
set nvme4 raid-master=raid1 raid-role=1
add crypted-backend=raid1 encryption-key=<secret_key> slot=crypted-raid1 type=crypted  crypt-mode=encryption-and-integrity

```

将加密文件系统格式化为 Btrfs：

```routeros
/disk
 format crypted-raid1 file-system=btrfs  
```
