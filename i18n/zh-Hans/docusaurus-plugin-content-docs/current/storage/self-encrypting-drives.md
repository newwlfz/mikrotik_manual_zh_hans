---
sidebar_key: "storage/self-encrypting-drives"
sidebar_position: 10
title: "自加密硬盘（SED）"
description: "RouterOS 通过 TCG-Opal 标准支持自加密硬盘（Self-Encrypting Drive，SED），需要安装 Storage 软件包。受支持的硬盘会在 `/disk/print` 中显示 `o`（未激活）/ `O`（已激活）标志，并且可使用 `self-encryption-password` 启用加密。"
source: https://manual.mikrotik.com/docs/storage/self-encrypting-drives
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "自加密硬盘（SED）"
---

:::info
此功能需要 [Storage](/docs/storage) 软件包。
:::

使用 SED 时，硬盘必须符合 [Opal](https://en.wikipedia.org/wiki/Opal_Storage_Specification) 规范。购买硬盘前，请查阅硬盘制造商的文档，确认特定硬盘是否支持此功能。

在使用 USB 网桥的配置中不支持 SED；磁盘必须直接连接（SATA 或 NVMe）。

RouterOS 用 **o（支持 TCG-OPAL，加密未启用）** 或 **O（支持 TCG-OPAL 且加密已启用）** 标志来标记受支持的硬盘：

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

要在驱动器上启用自加密，请设置 `self-encryption-password`：

```ros
/disk/set sata1 self-encryption-password=securepassword
```

设置后，驱动器在断电时会自行锁定，并且每次连接时都需要该密码；RouterOS 会自动提供该密码（标志将变为 `O`）。

要禁用自加密，请清除密码：

```ros
/disk/unset sata1 self-encryption-password
```

or:

```ros
/disk/set sata1 !self-encryption-password
```
