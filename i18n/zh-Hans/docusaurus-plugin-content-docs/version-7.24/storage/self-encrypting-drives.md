---
title: "自加密硬盘（SED）"
description: "本页介绍 MikroTik RouterOS 对自加密硬盘（SED）的支持，使用该功能需要安装 Storage 软件包。文中说明 Opal 合规性，以标志（o/O）显示支持的硬盘，并提供用于为 SATA 设备设置或清除加密密码的命令。"
source: https://manual.mikrotik.com/docs/7.24/storage/self-encrypting-drives
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "自加密硬盘（SED）"
translated_at: "2026-12-13T22:07:17.937Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage/self-encrypting-drives) 包。
:::

使用 SED 时，驱动器必须符合 [Opal](https://en.wikipedia.org/wiki/Opal_Storage_Specification) 规范。购买驱动器前，请查阅驱动器制造商的文档，以确认特定驱动器是否支持此功能。

RouterOS 会为支持的驱动器添加 **o (supported inactive)** 或 **O (supported active)** 标志：

```ros
/disk/print
Flags: B - BLOCK-DEVICE; M, F - FORMATTING; o - TCG-OPAL-SELF-ENCRYPTION-SUPPORTED (inactive); O - TCG-OPAL-SELF-ENCRYPTION-SUPPORTED (active)
Columns: SLOT, MODEL, SERIAL, INTERFACE, SIZE, FREE, FS, RAID-MASTER
#     SLOT   MODEL                  SERIAL           INTERFACE                   SIZE             FREE  FS    RAID
0 BMo sata1  Samsung SSD 860 2.5in  S3Z9NX0N414510L  SATA 6.0 Gbps  1 000 204 886 016  983 351 111 680  ext4  none
1 BMo sata2  Samsung SSD 860        S5GENG0N307602J  SATA 6.0 Gbps  1 000 204 886 016  983 351 128 064  ext4  none
2 BMO sata3  Samsung SSD 860        S5GENG0N307604H  SATA 6.0 Gbps  1 000 204 886 016  983 351 128 064  ext4  none
3 BMO sata4  Samsung SSD 860 2.5in  S4CSNX0N838150B  SATA 6.0 Gbps  1 000 204 886 016  983 351 128 064  ext4  none
```

要设置 TCG-OPAL-SELF-ENCRYPTION：

```ros
/disk
/disk/set sata1 self-encryption-password=securepassword
```

取消设置：

```ros
/disk
/disk/unset sata1 self-encryption-password
```

or

```ros
/disk
/disk/set sata1 !self-encryption-password

```
