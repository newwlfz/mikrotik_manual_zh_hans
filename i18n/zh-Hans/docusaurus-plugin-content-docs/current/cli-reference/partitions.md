---
sidebar_key: "cli-reference/partitions"
title: "partitions"
source: https://manual.mikrotik.com/docs/cli-reference/partitions
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## partitions
**条件：** !i386, !smips, !mmips
**系统能力：** partitions
**类型：** 目录

RouterBOARD 设备上支持分区的 NAND 闪存分区，每个分区都有独立的 RouterOS 安装。有关要求和 Device-mode 设置，请参阅[分区](./partitions.md)。

分区的设置（`set`）：

- `name` - 分区名称。
- `fallback-to` - 该分区启动失败时的处理方式：`next`（默认）尝试下一个分区，`etherboot` 切换到 Etherboot，指定分区名称则启动该分区。
- `comment` - 分区的注释。

只读属性：

- `active` - 该分区为活动分区，路由器从该分区启动（标志 `A`）。
- `running` - 路由器正在从该分区运行（标志 `R`）。
- `size` - 分区大小，单位为 MiB。
- `version` - 该分区上安装的 RouterOS 版本。
