---
title: "分区"
description: "RouterOS 支持在兼容设备上重新划分 NAND 闪存分区，以便安装多个操作系统并实现自动回退，从而确保升级期间的系统可靠性。该功能最多支持 8 个分区，对存储容量有最低要求，并包含用于管理活动分区、克隆配置和恢复备份的命令。"
tags:
  - 'partitions'
  - 'storage'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/partitions
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "分区"
translated_at: "2026-12-13T22:36:41.953Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

支持分区的设备为使用 NAND flash 的 ARM、ARM64、MIPS、TILE 和 PowerPC RouterBOARD 设备。

RouterOS 允许对 NAND flash 重新分区，从而实现：

- 在每个分区上安装独立的 RouterOS。
- 指定主分区和备用分区。

如果某个分区启动失败（例如升级失败、配置问题或软件错误），则会自动从下一个分区启动，从而提供故障回退。该功能相当于一种交互式备份，可以保留一份经验证可正常工作的安装，仅在辅助分区上执行升级。

确认新配置稳定后，可使用 “Save Config To” 功能将其复制到其他分区。

:::warning
对 NAND 重新分区需要最新版本的 bootloader
:::

#### 要求与限制 {#requirements-and-limits}

- 从 RouterOS 7.20beta2 开始，重新分区的最小存储大小为 128 MiB。
- 重新分区时 RouterOS 分区的最小大小：60 MiB。
- 允许的最大分区数为 8。

对于本应隐藏 Partitions 菜单、但此前已重新分区的设备：

- 可以将其重新分区为单一分区。

- 重启后，Partitions 菜单将被隐藏。

#### 示例 {#example}

对于具有 128 MiB NAND 且此前使用 4\*32 MiB 分区的设备，如果 RouterOS 可容纳在 32 MiB 以内，则从 RouterOS 7.20beta2 开始，升级后的行为如下：

- 将继续使用全部 4 个分区，并保留完整的分区选项，与重新分区前相同。
- 如果重新分区，唯一可用的选项将是 1\*128 MiB 或 2\*64 MiB 分区，完整的分区功能仍然可用。

```ros
[admin@MikroTik] > /partitions/print
Flags: A - ACTIVE; R - RUNNING
Columns: NAME, FALLBACK-TO, VERSION, SIZE
# NAME FALL VERSION SIZE 
0 AR part0  next         RouterOS v7.18.2 2025-03-11 11:59:04  128MiB
```

:::warning
从 RouterOS 7.17 版本开始，要使用分区，需更新 [device-mode](/docs/system-information-and-utilities/device-mode)。
:::

## 命令 {#commands}

| 属性 | 说明 |
| :-- | :-- |
| **activate** (*partition*) | 将另一个分区指定为活动分区。仅当设备模式中启用了“partitions”设置时，该选项才可用（自 RouterOS 7.17 起）。 |
| **repartition** (*integer*) | 将重启路由器并重新格式化 NAND，只保留活动分区。 |
| **copy-to** (*partition*) | 将**运行中**的操作系统及其配置克隆到指定分区。该分区上先前存储的数据将被擦除。 |
| **save-config-to** (*partition*) | 将 **running-config** 克隆到指定分区。其他内容保持不变。 |
| **restore-config-from** (*partition*) | 将配置从指定分区复制到**运行中**分区。 |

## 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **name**（*string*；默认值：） | 分区的名称 |
| **fallback-to**（*etherboot \| next \| partition-name*；默认值：**next**） | 活动分区启动失败时的处理方式：<ul><li><strong>etherboot</strong> - 切换到 etherboot</li><li><strong>next</strong> - 尝试下一个分区</li><li>回退到指定的分区</li></ul> |

### Read-only

| 属性 | 描述 |
| :-- | :-- |
| **active**（*yes \| no*） | 分区处于活动状态 |
| **running**（*yes \| no*） | 当前正在运行的分区 |
| **size**（*integer[MiB]*） | 分区大小 |
| **version**（*string*） | 该分区上安装的当前 RouterOS 版本 |
