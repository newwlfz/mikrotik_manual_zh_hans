---
sidebar_key: "storage/encrypted-storage"
sidebar_position: 3
title: "加密存储（dm-crypt）"
description: "加密存储（dm-crypt）可为 RouterOS 中的块设备提供透明磁盘加密，通过 `type=crypted` 和加密密钥进行配置。示例展示了如何在 USB 驱动器上或 RAID1 阵列之上创建加密文件系统。"
tags:
  - 'dm-crypt'
  - 'encryption'
  - 'storage'
source: https://manual.mikrotik.com/docs/storage/encrypted-storage
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "加密存储（dm-crypt）"
---

:::info
该功能需要 `rose-storage` 软件包；详情请参阅 [Storage](/docs/storage)。
:::

RouterOS 支持使用 `dm-crypt` 进行透明的块设备加密。添加 `type=crypted` 的磁盘项，并将 `crypted-backend` 指向要加密的驱动器或分区；解密通过 `encryption-key` 完成。写入后端磁盘的数据会被加密，后端磁盘在 `/disk/print` 中会带有 `c`（已加密）标志。

RouterOS 将密钥保存在其配置中，并在启动时无需任何输入即可打开加密设备。因此，该加密保护的是从路由器上拆下的磁盘中的数据，而不是与磁盘一起被带走的路由器中的数据。`/disk/export` 会隐藏密钥；`/disk/export show-sensitive` 会显示密钥。

## 示例 {#examples}

### Encrypted file system on a disk

在 `usb1` 上创建加密设备。磁盘上的所有数据都将丢失：

```routeros
/disk/add crypted-backend=usb1 encryption-key=<secret_key> \
    slot=crypted-usb1 type=crypted
```

格式化加密设备：

```routeros
/disk/format crypted-usb1 file-system=ext4
```

### Encrypted RAID 1 array

创建 RAID 1 阵列，并在其上建立加密文件系统：

```routeros
/disk/add raid-device-count=2 raid-type=1 slot=raid1 type=raid
/disk/set nvme3 raid-master=raid1 raid-role=0
/disk/set nvme4 raid-master=raid1 raid-role=1
/disk/add crypted-backend=raid1 encryption-key=<secret_key> \
    slot=crypted-raid1 type=crypted
```

将加密设备格式化为 Btrfs：

```routeros
/disk/format crypted-raid1 file-system=btrfs
```
