---
sidebar_key: "system-information-and-utilities/partitions"
sidebar_position: 11
title: "分区"
description: "RouterOS 支持在兼容设备上重新划分 NAND 闪存分区，以便安装多个操作系统并实现自动回退，从而确保升级期间的系统可靠性。该功能最多支持 8 个分区，对存储容量有最低要求，并包含用于管理活动分区、克隆配置和恢复备份的命令。"
tags:
  - 'partitions'
  - 'storage'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/partitions
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "分区"
---

NAND 闪存分区支持 ARM、ARM64、MIPS、TILE 和 PowerPC 架构的 RouterBOARD 设备。

RouterOS 可以将 NAND 闪存划分为多个分区。这为您提供：

- 每个分区上独立的 RouterOS 安装。
- 每个分区都有一个用于启动的活动分区和一个备用分区。

如果某个分区启动失败（原因可能是升级失败、配置问题或软件错误），路由器将改为启动下一个分区。可将其用作可启动的备份：在一个分区上保留经过验证且可正常工作的安装，仅升级另一个分区。当新配置稳定后，使用 `save-config-to` 将其复制到其他分区。

:::warning

重新分区 NAND 需要最新的 bootloader 版本。
:::

## 检查分区 {#check-the-partitions}

```ros
[admin@MikroTik] > /partitions/print proplist=name,fallback-to,size
Flags: A - ACTIVE; R - RUNNING
Columns: NAME, FALLBACK-TO, SIZE
#    NAME   FALLBACK-TO  SIZE  
0 AR part0  next         128MiB
```

`A` 标志标记活动分区，即路由器启动时所用的分区。`R` 标志标记路由器当前运行所在的分区。该路由器只有一个分区 `part0`，占用全部 128 MiB 存储空间。直接执行 `print` 也会显示每个分区上安装的 RouterOS 版本。

在不支持分区的设备（例如 CHR）上，不存在 `/partitions` 菜单。查看列表不会更改任何内容，即使 [设备模式](./device-mode.md) 中的 `partitions` 设置处于关闭状态也是如此。

### 在 WinBox 中检查分区 {#check-the-partitions-in-winbox}

在左侧菜单中打开 **Partition**：

1. 在列表中检查分区名称、**Fallback To** 以及已安装的 RouterOS 版本。`A` 标志标识活动启动分区，`R` 标识当前运行的分区。截图中显示了一个分区 `part0`，同时带有这两个标志。
2. 右侧面板包含 **Repartition**、**Copy To**、**Save Config To** 和 **Restore Config From**。这些操作会更改存储或配置：在选择其中一项之前，请阅读下一节中对它们的说明。

![WinBox Partition overview with partition details and available actions](/img/1ae61fb9deda8d20.webp)

查看列表不会对路由器重新分区。**Repartition** 会重新格式化存储并重启设备，而 **Copy To** 会替换目标位置的内容。在规划分区更改之前，请检查硬件支持和设备模式。

## 更改分区 {#change-the-partitions}

:::warning

要使用分区，请将[设备模式](./device-mode.md)更新为启用 `partitions`。更改设备模式需要物理接触路由器。禁用 `partitions` 时，路由器不允许更改分区数量，但如果无法启动，它仍可从其他分区启动。
:::

`/partitions` 命令：

- `repartition` - 重启路由器，并将 NAND 重新格式化为指定数量的分区（1 到 8 个），仅保留活动分区。
- `activate` - 将另一个分区设为活动分区，路由器将从该分区启动。仅当设备模式中启用 `partitions` 时，此命令可用。
- `copy-to` - 将正在运行的 RouterOS 及其配置复制到指定分区。该分区之前存储的数据将被删除。
- `save-config-to` - 将正在运行的配置复制到指定分区。该分区上的其他所有内容保持不变。
- `restore-config-from` - 将指定分区中的配置复制到正在运行的分区。

使用 `fallback-to` 设置分区启动失败时的行为。设置为 `next`（默认）时，路由器尝试下一个分区。设置为 `etherboot` 时，切换到 Etherboot。设置为分区名称时，从该分区启动。全部设置请参阅 [`/partitions` CLI 参考](./partitions.md)。

## 前提条件与限制 {#prerequisites-and-limits}

- 重新分区前，设备需要至少 128 MiB 的存储空间。
- 重新分区时，每个 RouterOS 分区必须至少有 60 MiB。
- 一台设备最多可有 8 个分区。

对于本应隐藏 Partitions 菜单、但此前已重新分区的设备：

- 仍可将这些设备重新分区为单个分区。
- 下次重启后，Partitions 菜单将被隐藏。

### 示例：具有四个分区的 128 MiB 设备 {#example-a-128-mib-device-with-four-partitions}

此前已拆分为四个 32 MiB 分区、且 RouterOS 可容纳于 32 MiB 的 128 MiB NAND 设备：

- 与之前一样，继续使用全部四个分区，所有分区功能均可用。
- 重新分区时，只能选择单个 128 MiB 分区或两个 64 MiB 分区。所有分区功能仍然可用。
