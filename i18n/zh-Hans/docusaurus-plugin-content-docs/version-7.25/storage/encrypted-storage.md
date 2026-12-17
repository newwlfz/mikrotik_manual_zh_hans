---
title: "加密存储 (dm-crypt)"
description: "加密存储（dm-crypt）可为 RouterOS 中的块设备提供透明磁盘加密，通过 `type=crypted` 和加密密钥进行配置。示例展示了如何在 USB 驱动器上或 RAID1 阵列之上创建加密文件系统。"
tags:
  - 'dm-crypt'
  - 'encryption'
  - 'storage'
source: https://manual.mikrotik.com/docs/7.25/storage/encrypted-storage
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "加密存储 (dm-crypt)"
translated_at: "2026-12-17T08:14:39.054Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
该功能需要 [Storage](/docs/storage/encrypted-storage) 软件包。
:::

RouterOS 支持使用 `dm-crypt` 进行透明的块设备加密。添加一个 `type=crypted` 的磁盘项，并将 `crypted-backend` 指向要加密的驱动器或分区；解密通过 `encryption-key` 完成。

## 示例 {#examples}

### 简单加密文件系统 {#simple-crypted-file-system}

要创建加密文件系统：

```ros
/disk/add crypted-backend=usb1 encryption-key=<secret_key> slot=crypted-usb1 type=crypted
```

创建完成后，格式化文件系统即可使用：

```ros
/disk/format crypted-usb1 file-system=ext4
```

### 带完整性校验的加密 RAID1 阵列 {#crypted-raid1-array-with-integrity-check}

创建 RAID1 阵列，并在其上部署加密文件系统：

```routeros
/disk/add raid-device-count=2 raid-type=1 slot=raid1 type=raid
/disk/set nvme3 raid-master=raid1 raid-role=0
/disk/set nvme4 raid-master=raid1 raid-role=1
/disk/add crypted-backend=raid1 encryption-key=<secret_key> slot=crypted-raid1 type=crypted
```

将加密设备格式化为 Btrfs：

```routeros
/disk/format crypted-raid1 file-system=btrfs
```
